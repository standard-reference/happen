---
description: Lock and key. A handler runs when an event fits its contract.
---

# Contracts and challenges

In v1, a handler ran when an event's type matched a string or pattern. In V2 a handler runs when an event _fits its contract_. The contract is the lock, the event is the key, and the fit is the whole decision.

### Contracts

A contract is the shape an event must fit for a handler to run. It describes the fields an event carries and what each may contain: which fields must be present, which values are allowed, and how nested data is structured.

Three things that are usually separate become one idea here:

* **Pattern matching:** deciding which handler an event belongs to.
* **Schema validation:** checking the event is well formed.
* **Routing conditions:** deciding which node should take the event.

All three reduce to the same question: does this event fit this contract?

#### Shape-first

Contracts are shape-first. You write the shape as an ordinary runtime value, and its TypeScript type is inferred from it:

* **One definition.** There's no separate schema to keep in sync with a type.
* **No build step.** Nothing generates code from the shape.
* **Checked at runtime.** Because the shape exists as a value, Happen can check events against it as they arrive, not only at compile time. A plain TypeScript type would vanish at runtime and couldn't do this.

#### What a contract covers

For a handler, a contract describes the input: the events it will accept. For a piece of work, the contract covers more:

* **The input** the work is started with.
* **The result** it produces.
* **The errors** it's allowed to produce, declared as exact shapes or as families (see [Errors and parking](../writing-handlers/errors-and-parking.md)).

Because results and errors are part of the contract, whoever starts a piece of work knows every result and error it's declared to come back with. Transient failures and timeouts are covered implicitly, and anything else is a defect.

### Challenges

An event trying to fit a contract is a _challenge_. It's lock and key: if the event fits the shape, the handler runs; if it doesn't, that handler doesn't run.

**Several contracts can fit the same event,** and by default the event goes to every one of them. An order being placed might interest a fulfilment handler, an email handler and an analytics handler; each has a contract the event fits, so each runs. The sender doesn't list them and doesn't need to know they exist.

**An event that fits nothing yet isn't dropped.** Every event is a call that expects an answer, and an event that nothing is listening for is held until something does, or until its deadline passes and the sender gets a timeout. That's what lets a webhook arrive before the code waiting for it is ready. See [Calls and answers](../communication/calls-and-answers.md).

### Narrowing

Fan-out is only useful if you can narrow it. Several nodes can share a base contract, with each node wrapping it in conditions of its own. A node's contract then fits only the events that fit both the shared shape and that node's conditions.

Suppose every order event has a `region` field. The fulfilment nodes in Europe and the US can share one base contract for orders, each wrapped with its own region condition:

| Node            | Base contract | Its own conditions | Takes          |
| --------------- | ------------- | ------------------ | -------------- |
| fulfilment (EU) | an order      | `region` is `eu`   | EU orders only |
| fulfilment (US) | an order      | `region` is `us`   | US orders only |
| analytics       | an order      | none               | every order    |

The same kind of event is split across nodes by anything in its shape: region, tenant, size, priority. Nothing about the event or its sender changes.

A partial shape like "any event whose `region` is `eu`" is called a _clause_. Clauses come up again in error handling, where a family of errors is declared as a clause: any error that fits the partial shape belongs to the family.

### Identity by shape

Two contracts with identical shapes are the same contract. If it fits, it is.

This follows from taking shapes seriously. However a contract is named, its identity is its shape. Two parts of a system that describe exactly the same shape are describing the same thing.

The flip side is that things meant to be different must have different shapes. Two results that happen to look alike, say an order's total and its item count, both plain numbers, are only different contracts if their shapes differ. When two kinds of event would otherwise look alike, an id can be added to the shape to make the difference explicit. (That's a field in the shape itself, separate from the stable field ids described below.)

### Contracts are also memory layouts

A contract fixes a memory layout as well as a shape.

**Events travel in that binary layout and are read in place.** An event on the receiving side is a lazy view over the bytes it arrived in. Reading a field reads it from a known position in the buffer; fields nobody reads are never decoded. A handler that reads two fields of a large event only ever decodes those two. This is v1's zero-allocation idea, now resting on a real schema.

**JSON is still there** for debugging and for talking to systems that don't speak the binary layout.

**Every field gets a stable id.** When a contract is first registered, each field is given an id, and that id is recorded. Users never write these ids. Their job is to stop layouts shifting: adding a field later gives it a new id and never reshuffles the layout of the fields that already exist. Protocol Buffers and Cap'n Proto use field numbers for the same reason.

{% hint style="info" %}
How contracts and event types are named, how narrower patterns are written, and the syntax for writing shapes are still being designed, so this page describes contracts without code.
{% endhint %}

### Contracts everywhere

Contracts turn up across the rest of V2, always doing the same job:

* **Routing:** a handler runs when an event fits its contract.
* **Work:** an action's contract covers its input, result and errors ([Actions and effects](actions-and-effects.md)).
* **Errors:** families of errors are clauses ([Errors and parking](../writing-handlers/errors-and-parking.md)).
* **Answers:** an answer has to fit the contract of what was asked for ([Calls and answers](../communication/calls-and-answers.md)).
* **References:** a reference describes the data it points at through a contract, and accepts commands that fit it ([Nodes and trees](nodes-and-trees.md)).
* **Resuming after a code change:** paused work resumes on new code if its recorded input still fits the new step's contract ([Actions and effects](actions-and-effects.md)).
