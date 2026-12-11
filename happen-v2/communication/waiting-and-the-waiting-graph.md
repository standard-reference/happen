---
description: >-
  Waiting is awaiting an answer, and every unanswered call is an edge in a live
  graph.
---

# Waiting and the waiting graph

Real processes spend most of their time waiting: for a payment to clear, for a manager's approval, for a webhook, for 24 hours to pass before cancelling an unpaid order. In many systems waiting is a separate feature with its own API: timers, signals, sagas, a scheduler. In V2 it isn't a feature at all. Every event is a call that gets an answer (see [Calls and answers](calls-and-answers.md)), so waiting is just awaiting an answer.

{% hint style="info" %}
Examples on this page use event types such as `HoldStock` and `PaymentConfirmed` without showing how they're defined, and narrow them by calling them with part of a shape. How event types are defined, named and narrowed is still being designed, so treat those parts of the examples as placeholders. The `clock` node is illustrative.
{% endhint %}

### Waiting is durable

```ts
orders.on(OrderPlaced, async (event) => {
  const { orderId } = event.payload;
  const approval = await orders.send('approvals', { type: ApproveOrder, payload: { orderId } });
  // may be answered in a minute, or in three days
});
```

That `await` can last as long as it needs to:

* **The call is recorded,** so the wait survives a crash.
* **The action sleeps in storage.** It isn't holding a process, a thread or a connection open.
* **Its node is free.** Waiting isn't engaged, so the node takes other work in the meantime (see [Nodes and trees](../core-concepts/nodes-and-trees.md)).
* **When the answer arrives, the action wakes,** and its handler runs again with its recorded results, reaching the `await` and continuing with the answer.

Timers, approvals and webhooks are all the same thing: a node that answers later.

### Parallel waits

A wait is registered when the call starts, not when it's awaited. Waits are hidden state in a container that Happen keeps, so an action can hold as many at once as it likes, and nothing about the code has to change to make that happen:

```ts
orders.on(OrderPlaced, async (event) => {
  const { orderId, items, total } = event.payload;

  // both calls start now; both waits are registered now
  const hold    = orders.send('inventory', { type: HoldStock, payload: { items } });
  const payment = orders.send('payments',  { type: Charge,    payload: { orderId, total } });

  // ...other work...

  await hold;
  const receipt = await payment;
  return { orderId, receiptId: receipt.id };
});
```

The container is hidden from your code, but not from you: every open wait is visible in the graph described below.

### Joins and races

Joins and races are plain JavaScript:

```ts
// join: continue when both answers are in
const [hold, receipt] = await Promise.all([
  orders.send('inventory', { type: HoldStock, payload: { items } }),
  orders.send('payments',  { type: Charge,    payload: { orderId, total } }),
]);

// race: whichever answers first
const outcome = await Promise.race([
  orders.on(PaymentConfirmed({ orderId })).then(() => 'paid'),
  orders.send('clock', { type: After, payload: { hours: 24 } }).then(() => 'expired'),
]);
```

**A race picks the same winner every time.** On a re-run after a crash, recorded answers are handed back in the order they originally arrived, so `Promise.race` settles the same way it did the first time.

**The loser is cleaned up.** The wait that lost is held by the step that awaited it, and it's released when that step ends. Anything the losing call started unwinds, running its compensations. See [Lifetimes](waiting-and-the-waiting-graph.md#lifetimes) below.

### Wait references

A wait reference is data. It can be:

* **passed to the next step,** so a wait started in one step can be awaited in a later one;
* **put in an event payload,** so another node, including an adapter node for an external system, can wait on it.

Whoever holds a reference can attach to it and get the answer when it arrives. Dependencies are then expressed through the graph itself, rather than tracked by hand in each piece of code:

```ts
orders.on(OrderPlaced, async (event) => {
  const { orderId, total } = event.payload;
  const payment = orders.send('payments', { type: Charge, payload: { orderId, total } });

  // hand the payment wait to shipping as data
  orders.send('shipping', { type: PrepareShipment, payload: { orderId, payment } });

  return await payment;
});

shipping.on(PrepareShipment, async (event) => {
  const receipt = await event.payload.payment;
  // attached to the same wait: the payment isn't charged twice,
  // and shipping doesn't need to know how orders asks for payment
});
```

Waiting and being answered also show up as effects on the action node (`waiting` and `answered`), so attaching to a waiting action, rather than to one particular call, is just subscribing to its effects (see [Actions and effects](../core-concepts/actions-and-effects.md)).

### Lifetimes

A wait lives as long as anything is attached to it. The rule that decides when that stops comes from call stacks, run in reverse.

**Dependents hold what they wait on.** A wait doesn't keep a list of its subscribers and count them. Instead, each thing waiting holds the wait it depends on, the way a caller's stack frame sits on top of the frame it called.

**When a frame unwinds, it lets go.** An action that finishes, loses a race or is cancelled releases every wait it was holding.

**A wait that nothing holds unwinds too.** The work that was going to answer it is no longer needed, so it's released and its compensations run in reverse order, most recent first.

Deletion is automatic. There's no counter to get wrong: the edges already in the graph are the count.

A few consequences:

* **Shared waits make it a cactus stack, not a plain stack.** A wait that several things depend on has several frames above it, and it unwinds only when the last of them does.
* **A reference in flight holds its wait.** When a reference is sent in a payload, it holds the wait until the receiver attaches to it or drops it. The sender can finish in the meantime without the wait being released mid-handoff.
* **The stack is stored, not in memory.** It's the action tree in storage, not the JavaScript call stack. After a crash, work is reactivated, not unwound.
* **Answers outlive their waits.** When a wait unwinds, its answer stays on the node that produced it, as that node's outcome, until it's pruned. A late subscriber still gets it, and a repeated call finds it (see [Actions and effects](../core-concepts/actions-and-effects.md)).

**One unwinding mechanism.** Losing a race, cancelling work, answering a call by reference and resolving a parked action all come down to the same thing: a wait was decided, so whatever was working towards it unwinds, compensating in reverse. It's structured concurrency, generalised from a tree to a graph.

### The waiting graph

Every unanswered call is an edge from the thing waiting to the thing it's waiting on. Together, the edges are a live graph of what everything in the system is waiting on. Because it's built from calls that exist anyway, it's always complete and always current, and it gives you:

**"Why is this stuck?"** Follow the edges from any action to whatever it's ultimately waiting on: a parked defect, a node that's down, a person who hasn't approved, a timer, or a call nothing fits yet.

**Blast radius.** Follow them the other way. When something parks or a node goes down, you can list everything that depends on it, directly or through others.

**Deadlines.** Every call has a deadline, with a configurable default, and deadlines live on the edges. When one expires, the caller gets a timeout as its answer, through the system umbrella that covers transient failures and timeouts in every contract (see [Errors and parking](../writing-handlers/errors-and-parking.md)). Deadlines also stop calls that nobody ever listens for from piling up.

**Deadlocks are refused.** A call or subscriber that would close a cycle, where an action ends up waiting, directly or through others, on itself, is rejected when it's made, instead of hanging forever. (Node A calling node B, which calls A back, isn't a cycle: the second call is new work on A, and waiting frees the node.)

**Load.** The edges coming into a node show how much is waiting on it. A call that only one node fits waits on that node without holding up anything else.

**Request coalescing.** Two actions that need the same answer can share one wait, rather than asking twice.

### Prior art

* **Resonate's durable promises** and **Restate's awakeables** are persisted promises with ids that any holder can complete. Happen's waits add subscribers, the graph, and meeting by shape.
* **Erlang's `gen_server`** separates a call's reply handle (`From`) from the process that received it, so any process holding it can answer.
* **NATS reply subjects** give every request a place its answer can be sent, by whoever has it.
