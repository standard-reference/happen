---
description: A general event framework where work finds its way by shape.
---

# Welcome to Happen V2

Happen is a framework for building systems out of nodes that exchange events. V2 keeps the surface that made v1 pleasant to write (`createNode`, `on`, `send`, `broadcast`, and returning a function to carry on), and rebuilds what sits underneath it so the ideas hold up in a real distributed system: across machines, through crashes, and over work that takes seconds, hours or days.

{% hint style="info" %}
**Status.** These docs describe what has been decided so far. Several areas are still being designed, among them how event types and contracts are named and defined, identity and access, how compensations are declared, how node state is persisted, how steps are registered, how replicas share work, and batching. Each is flagged where it comes up. Code examples use settled syntax only, except where a hint on the page says otherwise.
{% endhint %}

### The ideas on one page

* **Every instance is a node, and nodes compose into trees.** A node can be split into component nodes, and the same tree structure pools replicas. See [Nodes and trees](core-concepts/nodes-and-trees.md).
* **A handler runs when an event fits its contract.** A contract is the shape an event must fit. An event trying to fit one is a challenge. It's lock and key. See [Contracts and challenges](core-concepts/contracts-and-challenges.md).
* **Every piece of work is a node.** When a handler runs, the work is an _action_: a virtual node in a tree of actions, and what it reports about itself (started, waiting, done…) are its _effects_. See [Actions and effects](core-concepts/actions-and-effects.md).
* **Handlers reach the outside world through their node's lines.** Anything that could come out differently on a second run is declared as a line and recorded, so a handler can be resumed after a crash without repeating anything that isn't safe to repeat. See [Handlers and lines](writing-handlers/handlers-and-lines.md).
* **Flows keep the Event Continuum's best move.** Return a function to continue, return data to finish. Returned registered steps are recorded, resumable and routable. See [Flows](writing-handlers/flows.md).
* **Errors don't bubble.** Contracts declare the errors their work may produce, the origin of an action is its error boundary, and bugs park instead of disappearing. See [Errors and parking](writing-handlers/errors-and-parking.md).
* **Every event is a call that gets an answer.** Sending returns a reference you can await, and a handler's return value is its answer. See [Calls and answers](communication/calls-and-answers.md).
* **Waiting is built in.** Waiting is just awaiting an answer. Unanswered calls form a live graph of what everything is waiting on. See [Waiting and the waiting graph](communication/waiting-and-the-waiting-graph.md).
* **Exactly once inside the system, your choice at the edge.** Happen wraps every call between nodes itself. See [Guarantees](guarantees-and-state/guarantees.md).
* **State lives in nodes, and you pay for durability only when it's needed:** when work waits, or is about to run a side effect that mustn't simply repeat. See [State and persistence](guarantees-and-state/state-and-persistence.md).

### What changed from v1

| v1                                                                           | V2                                                                                                                                                                 |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Two concepts: nodes and events                                               | Nodes and events, joined by contracts (the shape an event must fit), challenges (an event trying to fit one) and actions (work as nodes, with effects)             |
| Handlers matched by event type strings and patterns                          | Handlers run when an event fits a contract. How contracts and event types are named is still being designed                                                        |
| No model for running a node as several instances                             | Every running instance is its own node; trees compose parts and pool replicas                                                                                      |
| The Event Continuum                                                          | Flows: the same return-a-function move, with returned registered steps recorded, resumable and routable                                                            |
| A shared, writable `context` object passed between steps                     | Removed. Data moves between steps as results, or bound to the next step                                                                                            |
| `handler(event, context)`                                                    | `handler(event)`. Recorded functions (lines) are declared on the node and reached through it                                                                       |
| `send(...).return()`                                                         | `await send(...)`. Every send returns a wait reference, and `.return()` is gone                                                                                    |
| Confluence for joins and batches                                             | Joins and races are `Promise.all` and `Promise.race` over answers. Batching is still being designed                                                                |
| Errors thrown up the call chain                                              | Contracts declare errors; origins handle them; defects park until someone resumes, resolves or cancels                                                             |
| Event logging and replay                                                     | Checkpoints held in live action nodes. Code between steps never re-runs, and inside a handler anything that could vary is a line                                   |
| Liners as governance wrappers around handlers                                | Liners reborn as line wrappers: `retry`, `once` and `check`                                                                                                        |
| State persisted in a key-value store, and Views that read other nodes' state | State held by each node, with work in progress written to storage only when it matters. Whether references carrying commands replace Views is still being designed |

### How these docs are organised

**Core concepts**

* [Nodes and trees](core-concepts/nodes-and-trees.md): what a node is, how nodes compose, and how work finds a free one.
* [Contracts and challenges](core-concepts/contracts-and-challenges.md): lock and key, fan-out and narrowing, identity by shape, and contracts as memory layouts.
* [Actions and effects](core-concepts/actions-and-effects.md): work as nodes, the action tree, and recovering from crashes.

**Writing handlers**

* [Handlers and lines](writing-handlers/handlers-and-lines.md): the composition rule, line policies, and why a handler can be resumed.
* [Flows](writing-handlers/flows.md): continuing, finishing, and steps created at runtime.
* [Errors and parking](writing-handlers/errors-and-parking.md): declared errors, error boundaries, and what happens to bugs.

**Communication**

* [Calls and answers](communication/calls-and-answers.md): sending, answering, listening and delegating.
* [Waiting and the waiting graph](communication/waiting-and-the-waiting-graph.md): durable waits, wait references, lifetimes, and what the graph tells you.

**Guarantees and state**

* [Guarantees](guarantees-and-state/guarantees.md): the system boundary, automatic wrapping, and divergence.
* [State and persistence](guarantees-and-state/state-and-persistence.md): state in nodes, and what gets written when.
