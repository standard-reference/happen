---
description: >-
  State lives in nodes, work in progress is live state, and storage is written
  only when it matters.
---

# State and persistence

Every node holds its own state. That's true of the nodes you create, and it's true of actions, because actions are nodes too. This page covers what that means, what an action's state consists of, when anything is written to storage, and why V2 doesn't keep an event log at its core.

### State lives in nodes

A node's state belongs to the node. Other nodes don't reach into it; across machines they can't, because a memory address only means something inside the process that owns it. Instead they hold references to it, which describe the data through a contract and accept commands that fit that contract. The work runs where the data lives (see [Nodes and trees](../core-concepts/nodes-and-trees.md)).

Keeping state with its node means data doesn't travel to the code. Commands travel to the data, and the contract and the commands are what cross the boundary.

### Work in progress is live state

Actions are nodes, so an action's progress is its node's state. It's small, and it's overwritten as the action goes rather than appended to:

| Part                         | What it is                                            | Why it's kept                                             |
| ---------------------------- | ----------------------------------------------------- | --------------------------------------------------------- |
| Current checkpoint           | What runs next, and with which arguments              | So a reactivated action carries on from where it was      |
| Answers for the current step | Results of the calls the current step has made so far | So a re-run is handed them instead of repeating the calls |
| Open waits                   | The calls it's still waiting on                       | So answers find it, and the waiting graph can show it     |

When an action finishes, it keeps its outcome, its result or its error, until it's pruned. That's what late subscribers and repeated calls read. See [Actions and effects](../core-concepts/actions-and-effects.md).

### What gets written, and when

An action writes its state to storage only when losing it would matter:

| Moment                                    | Why it's written                                                                                                |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| The action starts waiting                 | A waiting action may sleep for seconds or days, and has to outlive the process that started it                  |
| Just before a `once` or `check` line runs | If the process dies partway through, Happen has to know the line had started, so it can apply the line's policy |

Everything else is tracked in memory. That's safe because of what's left to lose: a plain read or a `retry` line whose result wasn't written just runs again, which is exactly what their policies allow (see [Handlers and lines](../writing-handlers/handlers-and-lines.md)).

A handler that runs straight through, without waiting and without a `once` or `check` line, writes nothing beyond acknowledging that its event was delivered. If the process dies, the event is redelivered and the handler runs again. Calls it made to other nodes are recognised by their ids and not repeated (see [Guarantees](guarantees.md)).

The effect is that **storage tracks live work, not throughput.** High-volume, fire-and-forget traffic, like telemetry, costs almost nothing to make safe, and the cost of durability shows up only where work actually waits or does something that mustn't repeat.

### Why not an event log?

A natural alternative is event sourcing: keep an append-only record of every call, answer and step, and derive every node's state by reading it back. It gives history, audit and time travel for free, and it was considered for V2.

It was rejected on volume. An order-sized piece of work (three calls, one recorded line and one step) produces ten to thirteen entries. At 100 top-level actions a second, that's roughly 12 GB (compact binary) to 42 GB (JSON) of new records every day, before anything is pruned. Most of it is only ever needed while the work is in flight.

Holding state in nodes turns that around. Storage holds what's live, and it's overwritten as work moves on, instead of growing without end.

### Crash recovery

Recovery reads live state, not a log:

1. The action is reactivated from its stored state.
2. It continues from its latest checkpoint, so nothing between steps re-runs.
3. Within the current step, the handler runs again, and calls that already completed are handed back their recorded results.
4. When it reaches the call that was in flight, that call's policy decides: run it again, park, or check first.

See [Actions and effects](../core-concepts/actions-and-effects.md) for why this uses checkpoints rather than replay.

{% hint style="info" %}
Still being designed: how a node's state is persisted (for example, a snapshot written when it changes) and whether persistence is opt-in per node; how long finished actions keep their outcomes; pruning, and hydrating pruned work back when someone needs it; whether a detailed history can be kept by a node that subscribes to effects; and what commands on references look like, including whether they fully replace v1's Views.
{% endhint %}
