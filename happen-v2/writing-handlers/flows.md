---
description: >-
  Return a function to continue, return data to finish, and registered steps are
  recorded, resumable and routable.
---

# Flows

v1's Event Continuum had one move that was worth everything else: a handler returns a function to continue, or data to finish. It meant the path through a process could be decided at runtime, one step at a time, by ordinary code. V2 keeps that move and calls the result a _flow_. What changes is that every registered step is now recorded, can be resumed after a crash, and can run on whichever node fits it.

### The Continuum, as it was

In v1, a handler returned the next function to run, and a non-function value finished the flow:

```javascript
// v1
orderNode.on("process-order", validateOrder);

function validateOrder(event, context) {
  if (!isValid(event.payload)) {
    return { success: false, reason: "Invalid order" };   // finish
  }
  context.validatedAt = Date.now();
  return processPayment;                                   // continue
}

function processPayment(event, context) {
  const payment = processTransaction(event.payload.payment);
  context.payment = payment;
  return payment.success ? createShipment : { success: false, reason: "Payment failed" };
}
```

Two things in that code don't survive a distributed system:

* **The shared `context` object.** It's mutable state passed between steps. It can't be checked by a type, and it lives only in the memory of the process running the flow.
* **The returned function is raw code.** A closure can't be written down, so a flow that crashes halfway can't be resumed from it, and it can't be sent to another node, so the next step can only ever run where the last one did.

V2 fixes both without giving up the move itself.

### Steps

A step is a typed transformation from an input to a result: from `A` to `Result<B>`. Its contract says what it accepts, what it produces and which errors it may return.

**Where a step runs isn't the step's concern.** If the current node fulfils the step, it runs locally. If not, it becomes a challenge: an event routed to whichever node has a contract it fits. Either way, the step behaves as if it were remote:

* it's asynchronous;
* it's allowed to fail;
* its result is recorded.

The code is the same whether the work happens in the same process or three machines away. That follows directly from moving the work to the data (see [Nodes and trees](../core-concepts/nodes-and-trees.md)).

### Continue or finish

A step ends in one of two ways:

* **Return data to finish.** The flow's result is the data, and it becomes the answer to whoever started the flow (see [Calls and answers](../communication/calls-and-answers.md)).
* **Return a step to continue.** The flow carries on with that step.

The fix for "a closure can't be written down" is to treat a continuation as data. A returned step isn't raw code: it's a reference to a registered step, optionally with data bound to it. Because it's data, Happen can:

* **record it,** so it's the checkpoint a crashed flow resumes from;
* **route it,** as a challenge to whichever node fits the next step's contract.

"Return the next step" and "emit a challenge that fits the next step's contract" are then the same thing, and the Continuum folds straight into the event model. The technique is old: it's Reynolds' defunctionalisation, from 1972.

### Deciding the next step at runtime

The Continuum's power was that the next step is chosen by running code. That survives, at three levels:

1. **Choosing among registered steps, with runtime data.** A step looks at its input and returns one registered step or another, with whatever data the next one needs. Crash-safe, and the next step can run anywhere.
2. **Building a whole plan at runtime.** Code (or an agent) composes a sequence of registered steps on the fly. Happen type-checks the plan before it runs, since each step's output must fit the next step's input. Also crash-safe.
3. **Brand-new code at runtime,** such as an anonymous closure or generated code. This is allowed, with a warning: it pins the flow to the current node, because the code can't travel, and it won't survive a crash, because it can't be recorded.

The weird-and-powerful option stays open, and its cost is visible.

### No shared state between steps

v1's writable `context` bag is gone. Data moves between steps in two ways:

* **As results.** A step receives the results of earlier work.
* **Bound to the next step.** A step that continues hands the next step exactly the data it needs.

This makes each step's contract tell the whole story. A step can be understood, tested and reused on its own, because everything it depends on is in its input. It also keeps checkpoints small: a checkpoint is the next step plus the data bound to it, not a growing bag of everything the flow has touched.

### Crash recovery between steps

Because every step ends by returning its continuation as data, the return value is the checkpoint. It's recorded on the action node, and after a crash Happen reactivates the action, finds the latest checkpoint and carries on. Nothing between steps re-runs, so there's no determinism rule for that code.

Within a step, the handler's calls to its node's lines and to other nodes are recorded (see [Handlers and lines](handlers-and-lines.md)). Between steps, checkpoints do the work. See [Actions and effects](../core-concepts/actions-and-effects.md) for how the two fit together, and for why Happen checkpoints rather than replays.

### Changing steps on work in flight

A step can be swapped while actions are using it, for example when a fixed version ships while actions are waiting.

A step swapped on an in-flight action is allowed if the replacement's input and result contract still fit what was already recorded. Happen checks that by shape, the same way it checks everything else.

### Opt-in chaining

If every step declares the type it takes and the type it gives, the system could find a chain of steps on its own: ask for a shipping label from an order, and it finds order → address → label across whichever nodes offer those steps.

That's powerful, and implicit chains are hard to debug, so chaining by type is **opt-in**. Flows are explicit by default: each step says what comes next.

{% hint style="info" %}
Still being designed: the syntax for registering steps and binding data to the next one; where a flow runs as instances come and go; whether an opt-in chain is resolved once into a pinned, inspectable plan; and what happens when several chains fit. This page describes flows without V2 code until those are settled.
{% endhint %}
