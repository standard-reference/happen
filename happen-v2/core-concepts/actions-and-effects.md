---
description: Every piece of work is a node, and what it does are its effects.
---

# Actions and effects

When a handler runs, the work it does is an _action_. In most frameworks, work in progress lives somewhere you can't see: a stack frame, a queue entry, a row in the framework's own tables, a line in a log. In V2 an action is a node, built from the same primitives as the rest of the system. The same tools you use to build a system (subscriptions, contracts, references) are the tools you use to watch it, question it and debug it.

### Actions are nodes

Every action is a node, and a child of the node or action that started it.

**Actions are virtual nodes.** A busy system starts millions of actions, and it can't run a live process for each one. So an action node always exists logically, but it's only _activated_ when something touches it: when it's started, when an answer it's waiting for arrives, when someone asks about it. When it's idle, it's stored. A finished or waiting action costs storage, not a running process. Microsoft Orleans calls the same model "virtual actors".

**An action has a contract,** like any node. It covers the input the action was started with, the result it produces, and the errors it's allowed to produce (see [Contracts and challenges](contracts-and-challenges.md)).

**Node primitives apply to it.**

* **Watching** an action is subscribing to it, exactly as you'd subscribe to any node.
* **Asking** about an action means asking the node itself how it's going.
* **Recovering** an action after a crash means reactivating it, just as an idle node is reactivated when something needs it.

### Effects

What an action does shows up as its _effects_: events on the action node.

| Effect      | Meaning                                                                                                                                                  |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `started`   | The action began.                                                                                                                                        |
| `waiting`   | It's waiting for an answer from another node.                                                                                                            |
| `answered`  | An answer it was waiting for has arrived.                                                                                                                |
| `done`      | It finished with a result.                                                                                                                               |
| `failed`    | It finished with an error instead of a result.                                                                                                           |
| `escalated` | It handed a problem up to its parent, as a recorded decision.                                                                                            |
| `parked`    | It stopped with everything kept, until it's resumed, resolved by hand or cancelled. See [Errors and parking](../writing-handlers/errors-and-parking.md). |

Anything interested can subscribe to an action's effects: its parent, a dashboard, an alerting node, a test.

**Effects are not actions.** An effect is something an action reports about itself, not a new piece of work. If recording "this step failed" were itself an action, it would have effects of its own, which would be actions, and so on forever. Keeping effects as plain events on the action node stops that regress.

**Effects are not side effects.** The two words are close, so it's worth being precise:

* **Effects** are what an action records about itself: started, waiting, done, and so on.
* **Side effects** are what an action does to the outside world: charging a card, sending an email, writing to a database.

Effects are Happen's business. Side effects are where Happen's guarantees meet the outside world, covered in [Handlers and lines](../writing-handlers/handlers-and-lines.md) and [Guarantees](../guarantees-and-state/guarantees.md).

#### Which errors lead where

Errors are part of the contract, and where an error goes depends on whether the contract declared it:

* **Declared errors** are handled by the action's origin.
* **Transient failures and timeouts** are handled by Happen itself. Every contract covers them implicitly, so nobody has to declare them.
* **An error that fits nothing the contract declares is a defect,** a bug. By default, a defect parks the action.

See [Errors and parking](../writing-handlers/errors-and-parking.md) for the full treatment.

### The action tree

Actions form a tree. When an action calls another node, the work that call starts is a child action of the caller, unless the call is fire-and-forget, in which case it's detached as its own root (see [Calls and answers](../communication/calls-and-answers.md)). Each action's _origin_ is its parent in the tree.

```
OrderPlaced #42      (handled by orders)
├── HoldStock        (handled by inventory)
├── Charge           (handled by payments)
│   └── Capture      (handled by capture, part of payments)
└── Ship             (handled by shipping)
```

**Origins are error boundaries.** When a child fails, the error doesn't bubble up a call stack. The parent sees the child's effects and decides what happens next: retry, compensate or escalate. Callers check how their action went rather than having errors thrown at them.

**Escalation is explicit.** A parent that can't deal with a child's failure escalates it, and its own parent sees an `escalated` effect. It can look a little like bubbling, but it isn't. Every hand-off is a recorded decision made by a parent, not a stack silently unwinding, and it survives crashes, because a parent waiting on its children has written its state to storage.

**Two trees, same primitives.** The deployment tree is made of the nodes that do the work; its parents look after node health. The action tree is made of the work itself; its parents look after what their children do. Both are ordinary nodes, subscribed to and referenced the same way. See [Nodes and trees](nodes-and-trees.md).

### A live network, not a history

The action tree is live state, held the same way any node holds its state. It isn't an append-only history of everything that ever happened.

An action's state is small, and it's overwritten as the action goes rather than appended to:

* **Its current checkpoint:** what runs next, and with which arguments.
* **The answers recorded for its current step:** the results of the calls it has made so far, so a re-run can be handed them instead of repeating them.
* **The waits it has open:** the calls it's still waiting on.

**Outcomes are kept.** When an action finishes, it keeps its outcome (its result or its error) until it's pruned. A subscriber that turns up late still gets the outcome, and a repeated call finds the outcome instead of doing the work again.

{% hint style="info" %}
How long finished actions keep their outcomes, how pruning works, and whether a detailed history can be kept on top are still being designed.
{% endhint %}

### Paying for durability only when it's needed

Writing to storage on every line would make durability expensive for work that doesn't need it. So an action writes its state only when losing it would matter:

* **When it starts waiting.** A waiting action may sleep for seconds or days, and it has to outlive the process that started it.
* **Just before it runs a side effect that mustn't simply repeat,** a line marked `once` or `check`. If the process dies partway through, Happen then knows the line had started and can apply its policy.

Everything else is tracked in memory. A handler that runs straight through writes nothing beyond acknowledging that its event was delivered.

**If a process dies partway through such a handler,** the event is redelivered and the handler runs again. Inside the system that's safe:

* Each line's wrapper says whether repeating it is safe, and `once` and `check` lines were written down before they ran.
* Calls to other nodes carry ids derived from the action and their position in it, so the receiving node recognises a repeated call and returns the answer it already gave instead of doing the work twice.

Side effects outside the system that aren't declared as lines are your choice at the edge; see [Guarantees](../guarantees-and-state/guarantees.md).

### Recovering from a crash

Durable execution engines recover from crashes in one of two ways, and Happen uses the second.

|                                   | Replay                                                                                                    | Checkpoint                                                       |
| --------------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| After a crash                     | Re-run the work's code from the top, substituting recorded results for completed steps                    | Load the latest checkpoint and continue from there               |
| Rules for your code               | Must be deterministic: no reading the clock, no randomness, no changing the logic while work is in flight | Nothing extra for code between steps, because it never re-runs   |
| Changing code with work in flight | Needs explicit versioning or patch markers                                                                | New code only has to accept the recorded input, checked by shape |

**Checkpoints come from the Continuum's shape.** A step ends by returning either data (finish) or the next step with its input (continue). That return value _is_ the checkpoint, recorded on the action node. On reactivation, Happen finds the latest one and carries on from there. The code between steps doesn't need to be re-run, so it doesn't need to be deterministic.

Within a step, the handler's calls to its node's lines and to other nodes are recorded, so a re-run gets their results back instead of repeating them. See [Handlers and lines](../writing-handlers/handlers-and-lines.md).

**Resuming on new code.** If you ship a fix while actions are paused or waiting, they can still resume, as long as each one's recorded input fits the contract of the step it resumes into. Happen can check that by shape. If the recorded input doesn't fit the new code, Happen won't resume it on that code.
