---
description: >-
  Errors are declared, origins handle them, and bugs park instead of
  disappearing.
---

# Errors and parking

In most code, errors travel up the call stack: something throws, and every layer above either catches it or lets it pass. That works inside one process. In a distributed system it breaks down:

* **The stack is gone if the caller crashes.** An error thrown into a caller that no longer exists goes nowhere.
* **The stack doesn't cross machines.** A remote call's failure has to be turned back into an exception at every hop.
* **Every layer in between has to deal with errors it can't fix,** catching and rethrowing on behalf of whoever can.

V2 doesn't throw errors up the chain. An error is something that happened to a piece of work, and someone specific is responsible for it.

### Origins are error boundaries

Every action has an origin: its parent in the action tree, the node or action that started it (see [Actions and effects](../core-concepts/actions-and-effects.md)). The origin is the action's error boundary.

When an action fails, nothing is thrown at anyone. The action records a `failed` effect on itself, and its origin, which is subscribed to its children, sees it and decides what happens next:

* **Retry** the work.
* **Compensate:** undo what the failed work had already done.
* **Escalate:** hand the problem to its own origin, as a recorded `escalated` effect.

Callers check how their action went rather than having errors thrown at them. If the origin itself crashes, the failure isn't lost: the effect is on the failed action, and the origin sees it when it's reactivated.

Escalation can look a little like bubbling, but every hand-off is an explicit decision recorded on a node, not a stack unwinding silently in memory, and it survives crashes.

### Two kinds of boundary

The two trees in a Happen system each have a boundary, and they answer different questions:

* **"What do we do about this work?"** is answered by the action's origin, its parent in the action tree: retry the order, refund the customer, escalate.
* **"What do we do about this node?"** is answered by the node's parent in the deployment tree, for a node that keeps crashing or has stopped responding.

A node that crashes mid-handler is looked after by its deployment parent. The work it was running is reactivated, and if it can't be completed, its origin decides.

### Declared errors

Errors are part of a contract, just like results. A contract declares the errors its work is allowed to produce, in two forms:

* **Strict errors:** an exact error shape. "This work can fail with a card declined error, with a reason."
* **Umbrella errors:** a family of errors, declared as a clause (a partial shape). Any error whose shape fits the clause belongs to the family. "This work can fail with any payment provider error from Stripe."

The origin handles each strict error and each umbrella. When an umbrella error occurs, the origin receives whichever member of the family actually happened, with its full shape.

Because the errors are declared, the origin's error handling can be exhaustive over what's declared. Anything else is a defect, handled separately (below).

**Transient failures and timeouts are covered implicitly.** Every contract has a system umbrella for them that nobody declares: a network blip, a node dying mid-call, a call taking too long. Happen handles these itself.

**An error that fits nothing declared is a defect.** It's a bug in the code that produced it: the contract promised one set of errors and the code produced another. Defects are handled differently from every other error.

| What happened                  | Example                                | Who handles it                                                          |
| ------------------------------ | -------------------------------------- | ----------------------------------------------------------------------- |
| A declared error               | Card declined, out of stock            | The origin                                                              |
| A transient failure or timeout | Network blip, node died mid-call       | Happen                                                                  |
| An undeclared error: a defect  | A thrown exception, a broken invariant | By default a person: the action parks (failing fast is opt-in per flow) |

{% hint style="info" %}
The syntax for declaring errors and returning them is still being designed, as is a fuller classification of failures.
{% endhint %}

### Defects park

A retry won't fix a bug, and failing straight away throws away everything the work had done. So by default, a defect _parks_ the action.

A parked action stops at the step that failed and waits, with everything kept:

* its input;
* the steps it had already completed;
* the error;
* the stack trace;
* the version of the code it ran on.

It shows a `parked` effect, so its origin and anyone watching can see it. Nothing retries in a loop and nothing is thrown away. It waits for one of three moves:

| Move        | What it does                                                        | Typical use                                          |
| ----------- | ------------------------------------------------------------------- | ---------------------------------------------------- |
| **Resume**  | Retry from the failed step                                          | After a fix has shipped                              |
| **Resolve** | Supply the failed step's result by hand                             | When a person knows what the result should have been |
| **Cancel**  | Give up; compensations run and the origin sees the action as failed | When the work shouldn't happen after all             |

Parking suits bugs because the usual fix for a bug is new code. You ship the fix, resume the action, and it carries on from where it stopped. It can resume on the new code as long as its recorded input fits the new step's contract (see [Actions and effects](../core-concepts/actions-and-effects.md)).

**A maximum park time** applies, after which a parked action fails to its origin, so nothing is left parked forever.

**Failing fast is an opt-in per flow,** for work where the origin would rather know immediately than wait for someone to look.

Compared with the usual alternatives:

* **Failing fast** ends the work immediately, and whatever it had done is lost apart from compensations.
* **A dead-letter queue** sets the failed message aside but loses the process around it. You get the message back, not the work it was part of.
* **Retrying forever** burns resources, because a bug won't fix itself.

### Other reasons an action parks

Defects aren't the only thing that parks. The same mechanism handles two other situations where Happen can't safely decide on its own:

* **A `once` line was interrupted.** If a crash interrupts a side effect marked `once`, nothing inside Happen can tell whether it happened. The action parks rather than guess. Resolve it if you know the outcome ("the charge did go through"), or resume it to run the line again. See [Handlers and lines](handlers-and-lines.md).
* **A re-run diverged.** If a re-run tries to make a different call to another node from the one recorded on the first run, the action parks as divergent rather than making the wrong call. See [Guarantees](../guarantees-and-state/guarantees.md).

**Policies stop the same question coming back.** A line or an adapter node can be given a policy once, so that a call that parked before resolves itself next time. For example, giving a mail-sending line a `check` policy that asks the mail service whether the message went out means an interrupted send checks instead of parking.

**Resolve is answering by reference.** A parked action is waiting for an answer it can't produce itself. Resolving it by hand is answering that wait from outside, the same mechanism described in [Calls and answers](../communication/calls-and-answers.md).

### Compensation

When work is cancelled or abandoned partway through, the steps that already completed may need undoing: a stock hold released, a charge refunded. Compensations run in reverse order, most recent first, the same way a call stack unwinds. The same unwinding happens when a wait is no longer needed; see [Waiting and the waiting graph](../communication/waiting-and-the-waiting-graph.md).

{% hint style="info" %}
How compensations are declared is still being designed.
{% endhint %}
