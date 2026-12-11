---
description: >-
  A handler is plain code over its inputs and its node's lines, and that's what
  makes it resumable.
---

# Handlers and lines

A handler is the code that runs when an event fits a node's contract. In V2 a handler looks almost exactly like it did in v1: an async function of the event. The difference is in what it touches directly, and that one rule is what lets Happen resume a handler after a crash without repeating anything that isn't safe to repeat.

### A handler

```ts
orders.on(OrderPlaced, async (event) => {
  const { orderId, items } = event.payload;
  // ...
  return { orderId, status: 'accepted' };
});
```

* **A handler takes just the event.** v1's second `context` parameter is gone. Causal information (what caused this event, what it's part of) lives on the event itself, as it did in v1.
* **What it returns is its answer.** Whoever sent the event gets the return value back. See [Calls and answers](../communication/calls-and-answers.md).
* **It can return a function instead,** to continue into another step. See [Flows](flows.md).

Happen always knows which action a handler is running for, using async context tracking (Node's `AsyncLocalStorage`). That's why nothing needs to be passed in: anything the handler does through its node is recorded against the right action automatically.

{% hint style="info" %}
Examples on this page use event types such as `OrderPlaced` without showing how they're defined. How event types are defined and named is still being designed.
{% endhint %}

### The problem lines solve

A node can die at any moment, including halfway through a handler. When that happens, the handler has to be run again, and it has to reach the same place without repeating what it already did.

JavaScript can't save a paused async function's local variables, so the only way to get back to where the handler was is to run it again from the top. That's only safe if the second run takes exactly the same path as the first. Three things break that:

**1. A side effect runs twice.**

```ts
orders.on(OrderPlaced, async (event) => {
  await mailer.send(event.payload.email, 'We got your order');   // not recorded
  await stripe.charges.create({ amount: event.payload.total });   // node dies after this
});
```

On the re-run, the customer gets a second email and a second charge.

**2. Time or randomness sends the re-run down a different path.**

```ts
if (Date.now() > event.payload.deadline) return { status: 'too-late' };  // first run: not late yet
await stripe.charges.create({ amount: event.payload.total });            // charged; node dies
// a minute later, the re-run finds the deadline has passed
```

The card was charged, but the re-run reports that the order was too late.

**3. Reading the world directly gives a different answer.**

```ts
const stock = await warehouseApi.stockLevel(sku);   // 3 the first time, 0 on the re-run
if (stock > 0) await warehouseApi.reserve(sku);
```

Stock changed between runs, so the re-run takes a different branch from the one the first run took.

The fix is the same for all three: **record the call,** so a re-run is handed the recorded result instead of making the call again. Lines are how things get recorded.

### Lines

A _line_ is a function declared on a node so that Happen records its calls. Lines are declared once, in the node's config, and reached through the node:

```ts
const orders = createNode('orders', {
  lines: {
    now:     Date.now,
    stock:   (sku: string) => warehouseApi.stockLevel(sku),
    reserve: retry((sku: string) => warehouseApi.reserve(sku)),
    charge:  once((amount: number) => stripe.charges.create({ amount })),
    label:   check(
               (orderId: string) => carrierApi.createLabel(orderId),
               (orderId: string) => carrierApi.findLabel(orderId),
             ),
    notify:  once((email: string, text: string) => mailer.send(email, text)),
  },
});

orders.on(OrderPlaced, async (event) => {
  const { now, stock, reserve, charge, label, notify } = orders.lines;
  const { orderId, sku, total, email, deadline } = event.payload;

  if (now() > deadline) return { orderId, status: 'too-late' };
  if ((await stock(sku)) === 0) return { orderId, status: 'out-of-stock' };

  await reserve(sku);
  const receipt = await charge(total);
  const shipping = await label(orderId);
  await notify(email, `Order ${orderId} is on its way`);

  return { orderId, receiptId: receipt.id, trackingNo: shipping.trackingNo };
});
```

When the handler calls `orders.lines.charge`, it isn't calling Stripe directly. It's calling the recorded version: Happen records the call against the running action, applies the line's policy, and on a re-run hands back the recorded result instead of calling Stripe again. The three problems above disappear:

1. The email and the charge are lines, so a re-run gets their recorded results and doesn't repeat them.
2. The time is a line, so the re-run sees the same time the first run saw and takes the same branch.
3. The stock level is a line, so the re-run sees the value the first run saw.

**What can be a line.** Any function, not just promises, and sync or async. What matters is whether it could return a different result on a second run. Time and randomness aren't special cases: `Date.now` and `Math.random` are just functions you declare as lines.

**Lines are named.** The property names (`now`, `charge`, `label`) are the points where a node's behaviour can be changed. A line can be swapped or overridden by name without touching any handler that calls it: a fake charge in a test, a different payment provider in another region. A handler written at runtime (by an agent, say) can call lines by name too, and is meant to act on the world only through the lines the node offers.

### Omission implies immutability

A function that isn't one of the node's lines is treated as always returning the same result. It isn't recorded, and on a re-run it simply runs again.

```ts
orders.on(OrderPlaced, async (event) => {
  const rate = await taxTables.rateFor(event.payload.country);   // not a line: a fixed table
  const total = applyTax(event.payload.subtotal, rate);          // not a line: pure logic
  // ...
});
```

That's right for pure helpers, constants and module-level configuration, and for reads of data that genuinely never changes, even when the read is a promise. Where a function appears is what tells Happen what kind of thing it is, so nobody writes separate annotations.

### Line policies

A line can be wrapped in a policy that says what should happen if a crash interrupts it. `retry`, `once` and `check` are the only helpers Happen adds; they're v1's Liners in a new form.

| How the function appears  | What it means                                      | Recorded? | If a crash interrupts it                |
| ------------------------- | -------------------------------------------------- | --------- | --------------------------------------- |
| Not a line                | Always returns the same result                     | No        | Just runs again                         |
| A line, no wrapper        | May vary, no side effects: reads, time, randomness | Yes       | Just runs again                         |
| A line wrapped in `retry` | A side effect that's safe to repeat                | Yes       | Runs again                              |
| A line wrapped in `once`  | A side effect that must not repeat                 | Yes       | Parks: nobody knows whether it happened |
| A line wrapped in `check` | A side effect whose outcome can be verified        | Yes       | Asks first, then decides                |

**Plain reads never park.** A line without a wrapper is a read that may vary. It's recorded when it completes, and if a crash interrupts it, it just runs again.

**`retry`** marks a side effect that's safe to repeat, like reserving stock with an API that ignores duplicates. If a crash interrupts it, it runs again.

**`once`** marks a side effect that must never happen twice, like charging a card without an idempotency key. If a crash interrupts it, nothing inside Happen can tell whether the charge went through; only the outside world knows. So Happen doesn't guess. The action _parks_, keeping everything, until someone resumes it (run the line again), resolves it (supply the result by hand: "yes, the charge went through, here's the receipt") or cancels it. See [Errors and parking](errors-and-parking.md).

**`check`** takes the side effect and a second function that looks for its result. If a crash interrupts the line, Happen calls the second function first and only runs the side effect again if it finds nothing. Creating a shipping label is a good fit: if the carrier can look a label up by order id, there's no need to park.

**A wrapper takes a function, not a promise.** By the time a promise exists, the work it represents has already started, so a wrapper handed a promise couldn't skip it or re-run it. That's why lines are written as functions: `once((amount) => stripe.charges.create({ amount }))`, never `once(stripe.charges.create({ amount }))`.

**Arguments must be data.** Pass lines plain data. Wait references count as data (see [Waiting and the waiting graph](../communication/waiting-and-the-waiting-graph.md)); raw promises and live client objects don't.

**Policies can be set once per line.** A policy belongs to the line, not to each handler that calls it. `charge` is a `once` everywhere it's used, and no handler can forget.

### The composition rule

Put together, a handler is **a composition of known functions over a closure of its inputs**. It can see:

* its inputs: the event, and the results of its earlier calls;
* its node's lines, which are recorded;
* functions that always return the same result, which don't need to be.

| Fine to call directly                                     | Must be a line                                            | Should be a line when repeating it matters                             |
| --------------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------- |
| Logic, `if`s and loops over the event and earlier results | Reads of anything that can change: databases, APIs, files | Side effects in the outside world: payments, emails, writes, API calls |
| Pure helper functions                                     | Time and randomness                                       |                                                                        |
| Module constants and configuration                        |                                                           |                                                                        |
| Reads of data that never changes                          |                                                           |                                                                        |

The middle column is about the handler's own correctness: anything there that isn't a line can send a re-run down a different path. The last column is about the outside world, and it's your choice at the edge (see [Guarantees](../guarantees-and-state/guarantees.md)): a side effect that isn't a line may happen again on a re-run.

Given the recorded results of its lines, such a handler always takes the same path. That gives it four properties:

* **Resumable.** A re-run is handed the recorded results and walks the same path to wherever it stopped.
* **Testable.** Swap the lines for fakes by name and the handler is a pure unit test.
* **Visible.** Happen sees every call made through the node's lines and to other nodes.
* **Easier to generate safely.** A handler written at runtime that sticks to the node's lines can only do what they allow.

This is the idea behind effect handlers in languages like Koka and OCaml 5, and in Effect-TS: code declares what it needs from the world, and a runtime decides how to perform it. Happen's version uses plain functions declared on a node, with no monads or generators.

### Calls that return nothing

A direct call that returns nothing can't change which path the handler takes. So as far as the handler's own correctness goes, it's safe on a re-run, whatever it touches.

```ts
logger.info('charging order', orderId);   // not a line: may run again on a re-run
```

It may still run again on a re-run, though. For a log line or a metric, a duplicate is harmless. For anything whose repetition matters outside the system, declare it as a line with a policy. Outside the system is your choice at the edge; see [Guarantees](../guarantees-and-state/guarantees.md).

### Calls to other nodes need nothing

Everything above is about the outside world. Calls to other Happen nodes (sending an event, starting work, querying a reference) are handled by Happen end to end, and nobody wraps them:

```ts
orders.on(OrderPlaced, async (event) => {
  const hold = await orders.send('inventory', { type: HoldStock, payload: { orderId: event.payload.orderId } });
  // recorded, deduplicated and exactly once, with no wrapper
});
```

Each call gets an id derived from the action and the call's position in it, the receiving node deduplicates by that id, and the answer is recorded. See [Guarantees](../guarantees-and-state/guarantees.md) for how that works and what happens if a re-run tries to make a different call from the first run.

### How a handler resumes

After a crash, the action is reactivated and its handler runs again from the top:

1. Calls that completed before the crash return their recorded results instead of running.
2. The handler therefore walks the same path it walked before.
3. When it reaches the call that was in flight, that call's policy decides what happens: run it again, park, or check first.
4. From there, it carries on for real.

The action's state is written to storage only when it matters: when the action starts waiting, and just before a `once` or `check` line runs. Everything else is tracked in memory, and anything lost in a crash is exactly what's safe to run again. See [Actions and effects](../core-concepts/actions-and-effects.md).

**Closures whose state is their arguments** can resume without re-running anything before them. If every local variable a closure uses is one of its arguments, its whole state is its arguments, so Happen can record "run this closure next, with these arguments" and jump straight there. Module-level code and constants may still be referenced; only local runtime values have to be arguments. Steps and lines share this principle, which is also what makes steps resumable between one another (see [Flows](flows.md)).

### Strict mode

For teams that want the compiler involved, there's a strict-mode option where a function's return type carries its kind: whether it's a read, or which policy applies.

{% hint style="info" %}
Still being designed: the details of strict mode, and whether a whole SDK client can be declared as a line so that every nested call is recorded by its path.
{% endhint %}
