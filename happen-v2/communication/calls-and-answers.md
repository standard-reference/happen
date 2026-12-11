---
description: Every event is a call, every handler answers, and answers can be handed on.
---

# Calls and answers

Every event in V2 is a call that gets an answer. Emitting an event subscribes the emitter to its answer, and whoever handles the event has to answer it. Most of the time you won't notice, because a handler answers simply by returning. But because every exchange is a call and an answer, waiting needs no special machinery, and the set of unanswered calls becomes something you can see and work with (see [Waiting and the waiting graph](waiting-and-the-waiting-graph.md)).

{% hint style="info" %}
Examples on this page use event types such as `OrderPlaced` and `HoldStock` without showing how they're defined, and narrow them by calling them with part of a shape, as in `PaymentConfirmed({ orderId })`. How event types are defined, named and narrowed is still being designed, so treat those parts of the examples as placeholders.
{% endhint %}

### A handler's return value is its answer

```ts
inventory.on(HoldStock, async (event) => {
  const hold = await inventory.lines.reserve(event.payload.items);
  return { holdId: hold.id };   // the answer
});
```

Whatever a handler returns is the answer to the event it handled. If the handler continues into a flow, the flow's final result is the answer (see [Flows](../writing-handlers/flows.md)).

This makes "whoever listens has to answer" automatic: finishing a handler _is_ answering. Errors are answers too. An action that fails answers with its error, and a declared error arrives with its full shape (see [Errors and parking](../writing-handlers/errors-and-parking.md)).

### Sending returns a wait reference

`send` returns a _wait reference_: a handle on the answer that's coming. Awaiting it gets the answer.

```ts
orders.on(OrderPlaced, async (event) => {
  const hold = await orders.send('inventory', {
    type: HoldStock,
    payload: { items: event.payload.items },
  });
  // hold is inventory's answer: { holdId }
});
```

v1's `send(...).return()` is gone; you await the send itself.

**What happens to a reference depends on what you do with it.** Happen can tell, because the reference is its own awaitable object:

| What you do with the reference                                       | What Happen does                                                            |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Await it (including in `Promise.all` or `Promise.race`)              | The step that awaited it holds the wait. It's released when that step ends. |
| Pass it on (in a payload, as a return value, bound to the next step) | It's held while in flight, then by whoever receives it.                     |
| Never touch it                                                       | It's detached and lives on its own: fire and forget.                        |

```ts
orders.on(OrderPlaced, async (event) => {
  // fire and forget: nothing awaits or passes the reference
  orders.send('analytics', { type: OrderSeen, payload: { orderId: event.payload.orderId } });

  // awaited: this step waits for the answer
  const hold = await orders.send('inventory', { type: HoldStock, payload: { items: event.payload.items } });

  return { orderId: event.payload.orderId, holdId: hold.holdId };
});
```

Sending to an array of nodes collects one answer per node, and `broadcast` is a global emit that reaches every handler the event fits (see [Nodes and trees](../core-concepts/nodes-and-trees.md)).

**Answers are always kept, and only sent when someone's waiting.** Every answer is recorded on the node that produced it, which is what lets a re-run or a repeated call get it back. But it's only sent over the network when something is actually awaiting it, so fire-and-forget traffic doesn't pay for answers nobody reads.

### Listening is a call too

`node.on` with a handler registers a standing handler, as in v1. `node.on` with just a pattern, and no handler, is an _inline listen_: it waits for the next event that fits and returns it.

```ts
orders.on(OrderPlaced, async (event) => {
  const { orderId } = event.payload;
  await orders.send('payments', { type: RequestPayment, payload: { orderId } });

  const confirmation = await orders.on(PaymentConfirmed({ orderId }));
  // continues when a PaymentConfirmed for this order arrives
});
```

A listen is a call in the other direction. An emit waits for something to listen, and a listen waits for something to emit. They meet when the event fits.

**An emit is held until something listens.** This is what makes the classic webhook race go away. If the payment provider's webhook arrives before the order's handler has reached its listen, the `PaymentConfirmed` event isn't dropped: it waits, and the listen picks it up the moment it's made. It also means an event that fits no contract yet isn't lost; it waits for one.

**Timers, approvals and webhooks are just nodes that answer later.** A clock node answers after a delay. An approvals node answers when a person decides, perhaps days later. A payment adapter answers when the provider's webhook arrives. None of these need a special API: they're calls whose answers take a while.

### Delegating an answer

Sometimes the node that receives a call isn't the one that should answer it. There are two ways to hand it on, and they differ in who the rest of the work depends on.

**Return someone else's answer.** The node calls another node and returns what it gets back. It stays in the chain: the caller is waiting on it, and it's waiting on the other node.

```ts
refunds.on(RefundRequested, async (event) => {
  return await refunds.send('approvals', { type: ReviewRefund, payload: event.payload });
});
```

If `refunds` is cancelled here, the work it started at `approvals` is released too.

**Hand on the answer side.** The incoming event carries its _answer side_, written `event.answer` here: the side that answers this particular call. A node can pass it to another node, which then answers the original caller directly.

```ts
refunds.on(RefundRequested, (event) => {
  refunds.send('approvals', {
    type: ReviewRefund,
    payload: { ...event.payload, answer: event.answer },
  });
  // refunds is no longer in the chain: approvals answers the original caller
});

approvals.on(ReviewRefund, (event) => {
  // approvals now holds the answer side, and answers the original caller when a person decides
});
```

Handing on the answer side re-points the caller's wait: it was waiting on `refunds`, and now it waits on whoever holds the answer side. Delegation chains shorten themselves instead of stacking up.

The passer isn't forced to stop. It follows the normal rules, so it can keep working, or keep watching the outcome through the wait side. Two things change for it:

* **Its return value no longer answers.** The answer side has left it.
* **Its lifetime is decoupled from the answer's.** Cancelling it doesn't cancel the work it handed on, because the original caller now holds that work, not the passer.

Erlang has the same move: a `gen_server` can take a call's `From`, reply `noreply`, and let any process holding `From` answer later with `gen_server:reply`.

### Two sides of a wait

Every call has two sides, the way `Promise.withResolvers()` separates a promise from the functions that settle it:

* **The wait side** awaits the answer, or attaches to it.
* **The answer side** answers it. An answer has to fit the contract of what was asked for.

The callee holds the answer side by default, and answers by returning. Anything else only gets the answer side when it's handed over on purpose, by passing it to another node.

### Answering by reference

When something holding the answer side answers a call, three things follow, all from mechanisms that already exist:

1. **The first answer wins.** Moving a call from waiting to answered is a single compare-and-swap. Any later attempt to answer gets "already answered".
2. **Everything attached gets the answer.** Every step or subscriber waiting on that call receives it.
3. **The work that was going to answer is released.** It's no longer needed, so it unwinds, running its compensations, exactly as if it had lost a race (see [Waiting and the waiting graph](waiting-and-the-waiting-graph.md)).

This is also how a parked action is resolved by hand. The parked action is waiting for a result it can't produce; resolving it is answering that wait from outside (see [Errors and parking](../writing-handlers/errors-and-parking.md)).

### Who may answer

Handing out an answer side lets someone else answer. What they may answer, and whose answer is accepted, is a narrowing of the answer's contract, in two ways:

* **What it accepts.** An answer side handed to an approvals node might be narrowed to accept only "approved" or "rejected" with a reason, not any valid answer.
* **Whose answer it accepts,** through a clause on the sender.

Permission to answer is then just a narrowing of the answer's contract, the same lock and key that routes every event.

{% hint style="info" %}
Identity and access, and how wait and answer references are named, are still being designed as part of security.
{% endhint %}
