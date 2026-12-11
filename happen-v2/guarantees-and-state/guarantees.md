---
description: Exactly once inside the system, your choice at the edge.
---

# Guarantees

Happen makes one promise, and it's worth stating exactly:

> **Exactly once inside the system. Your choice at the edge.**

Calls between Happen nodes happen exactly once, even across crashes and re-runs, and nobody has to write anything to make that true. Calls to the outside world happen as safely as the policies you give them. This page explains where the line sits, why it sits there, and how to move it.

### Why the line is at the system boundary

Happen controls both ends of every call between two nodes. It can give the call an identity, make sure the receiver only acts on it once, and keep the answer. It controls neither end of a call to a payment provider's API. If a node dies after the provider charged a card but before Happen recorded it, nothing in Happen's own records can say whether the charge happened. Only the outside world knows.

So the guarantee is drawn where Happen's knowledge ends. Kafka draws the same line for its exactly-once guarantee, which covers reads and writes that stay inside Kafka.

### Inside: every call between nodes is wrapped for you

Sending an event, starting work on another node, emitting an event, querying a reference: every call from one node to another is wrapped by Happen automatically. Nobody writes the wrapping, and nothing about it shows up in handler code.

```ts
orders.on(OrderPlaced, async (event) => {
  const hold = await orders.send('inventory', { type: HoldStock, payload: { items: event.payload.items } });
  const receipt = await orders.send('payments', { type: Charge, payload: { total: event.payload.total } });
  return { holdId: hold.holdId, receiptId: receipt.id };
});
```

Each of those calls gets three things:

1. **An id derived from the action and the call's position in it.** The first `send` in this handler, for this order, always has the same id.
2. **Deduplication at the receiver.** The receiving node recognises the id. If it has already handled the call, it doesn't do the work again.
3. **A recorded answer.** The answer is kept on the node that produced it, so a repeated call gets the same answer back.

Now suppose the process running `orders` dies right after `payments` charged the card. The action is reactivated from its stored state (it wrote it when it started waiting on its first call), and the handler runs again. The first `send` has the same id as before, so `inventory` recognises it and returns the recorded hold. The second has the same id as before, so `payments` returns the recorded receipt instead of charging again. The handler reaches the end with exactly one hold and exactly one charge.

{% hint style="info" %}
Examples on this page use event types such as `HoldStock` without showing how they're defined. How event types are defined and named is still being designed.
{% endhint %}

### Divergence parks instead of doing the wrong thing

On a re-run, recorded calls are matched by their position **and their arguments**. That catches the one way the outside world can leak in and cause damage.

```ts
orders.on(Withdraw, async (event) => {
  const balance = await bankApi.balance(event.payload.account);   // external, not a line
  await orders.send('payments', { type: Charge, payload: { amount: balance } });
});
```

`bankApi.balance` isn't declared as a line, so it isn't recorded. Suppose it returns 100 on the first run, the charge is recorded as `Charge(100)`, and the node dies. On the re-run the balance has changed to 90, and the handler tries to send `Charge(90)`.

That doesn't match the recorded `Charge(100)`. Happen doesn't guess which one is right: the action parks as _divergent_, keeping everything, for someone to resume, resolve or cancel (see [Errors and parking](../writing-handlers/errors-and-parking.md)). An unrecorded external value can make a handler behave differently out in the world, but it can't make Happen do the wrong thing inside the system.

The fix, of course, is to declare `bankApi.balance` as a line, so the re-run sees 100 again (see [Handlers and lines](../writing-handlers/handlers-and-lines.md)).

### The edge: your choice

Calls to the outside world are as safe as you make them, and Happen gives you the tools to decide:

| Outside call                            | What happens on a re-run                                                                                                                 |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Declared as a line, no wrapper (a read) | Completed calls return their recorded result; an interrupted one runs again                                                              |
| Declared as a line with `retry`         | Completed calls return their recorded result; an interrupted one runs again                                                              |
| Declared as a line with `once`          | Completed calls return their recorded result; an interrupted one parks                                                                   |
| Declared as a line with `check`         | Completed calls return their recorded result; an interrupted one asks the verify function first, and runs again only if it finds nothing |
| Not a line, returns nothing             | May run again. Harmless for a log line or a metric                                                                                       |
| Not a line, returns a value             | Treated as always returning the same answer. If it doesn't, and that changes a call to another node, the re-run parks as divergent       |

Handlers that do have side effects outside the system aren't required to declare them as lines, but they can, and anything whose repetition matters should be.

### Moving the edge: adapter nodes

An external system can be brought inside the boundary by wrapping it in a node once. That _adapter node_ deals with the external system's idempotency (for example, by passing the provider an idempotency key) and everything else calls the adapter like any other node, with the full in-system guarantee.

```
before:   orders ──(your choice)──▶ payment provider
          refunds ─(your choice)──▶ payment provider

after:    orders ──(exactly once)──▶ payments adapter ──(handled once, here)──▶ payment provider
          refunds ─(exactly once)──▶ payments adapter
```

The hard part, getting one external API's retry and idempotency rules right, is done once, in one place, instead of in every node that needs it. It's v1's idea of "programs of programs", with a real guarantee attached.

### Durability costs something only when it's needed

Guarantees usually cost writes. Happen keeps that cost down by writing an action's state only at the points where losing it would matter: when the action starts waiting, and just before a `once` or `check` line runs. A handler that runs straight through writes nothing beyond acknowledging delivery. If it's interrupted, the event is redelivered and the handler runs again, and everything above is what makes that re-run safe. See [State and persistence](state-and-persistence.md).

{% hint style="info" %}
The exact delivery baseline (redelivery and deduplication windows, and where deduplication memory lives) is still being settled.
{% endhint %}

### Summary

| Where                                     | Guarantee                                                                           | Who provides it                    |
| ----------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------- |
| Calls between nodes                       | Exactly once                                                                        | Happen, automatically              |
| An adapter node's external calls          | Exactly once, as far as the adapter makes it so                                     | The adapter, once                  |
| Lines with policies                       | As the policy says: re-run, park, or check                                          | You, by choosing the policy        |
| Direct external calls that return nothing | May repeat after a crash                                                            | Nobody: fine for logs and metrics  |
| Direct external calls that return a value | If a different result changes a call to another node, the re-run parks as divergent | Happen, by matching recorded calls |
