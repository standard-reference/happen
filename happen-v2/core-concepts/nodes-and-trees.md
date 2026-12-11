---
description: >-
  Every instance is a node, nodes compose into trees, and work goes to nodes
  that are free.
---

# Nodes and trees

Nodes are the actors of a Happen system. A node receives events, runs handlers and sends events to other nodes. That much is the same as in v1.

V2 answers three questions v1 left open:

1. **What counts as a node?** Every running instance.
2. **How do nodes combine?** Into trees.
3. **How does work find a node that's free to do it?** Through each node's _engaged_ entry.

This page covers all three, then how a handler is spread across several nodes, where state lives, and how outside systems are brought inside.

### Every instance is a node

Every running instance is its own node. If you run three copies of a payment service, you have three payment nodes, not one node with three workers hidden behind it. Each has its own state and its own view of what it's doing right now.

This keeps the model honest. There's no hidden layer where "the service" lives, so anything you can say about a running piece of the system, you can say about a node:

* It either is or isn't running a handler right now.
* It holds its own state.
* It can crash, restart or be replaced, and the system can see that happen.

It also means replicas aren't a special case bolted on later. Running more copies of a node just means more nodes, and the structure that organises them is the same structure that organises everything else: trees.

### Nodes compose into trees

A node can be broken down into a tree of nodes. A payment node might be split into its components (authorising, capturing, refunding), each a node of its own, with the payment node as their parent.

```
payments
├── authorise
├── capture
└── refund
```

Each part is a node in its own right, with its own state and its own engaged entry, and the parent is a node too.

The same tree structure can also pool replicas of a node for load balancing:

```
payments
├── payments (instance 1)
├── payments (instance 2)
└── payments (instance 3)
```

Parents in this tree look after the health of their children, for example noticing a child that keeps crashing or has stopped responding. Because this tree is made of the nodes that do the work, it's called the _deployment tree_. There's a second tree made of the work itself, described in [Actions and effects](actions-and-effects.md).

{% hint style="info" %}
How an event is shared out among replicas in a tree, and how a sender can narrow which part of a tree receives an event, are still being designed.
{% endhint %}

### Engaged: who is free to take work

A node that is running code is _engaged_. Engaged is how Happen knows which nodes are free.

**Each node owns its own engaged entry.** A node marks itself engaged while it's running code and clears the mark when it stops, including when it starts waiting for something. Nothing else writes a node's entry for it except to claim it.

**A shared container indexes the entries.** Dispatch reads the container to find nodes that are free, rather than asking each node in turn.

**Claiming a node is a compare-and-swap on its entry.** Reading "node 3 is free" and then sending to node 3 are two separate moments, and another dispatcher can read the same thing in between. So dispatch doesn't just read the entry, it claims it: it swaps the entry from free to engaged only if it's still free. If two dispatchers pick the same node at the same moment, exactly one swap succeeds, so two dispatchers can never both win the same node.

**Engaged means running code, not having work open.** A node that's waiting for an answer from another node isn't engaged; it's free to take other work in the meantime. That matters more than it looks. If waiting kept a node engaged, then node A calling node B, while B's handler calls A back, would leave each waiting for the other forever. Because waiting frees the node, A is free to take B's call.

{% hint style="info" %}
"Lock" is kept for contracts (a contract is the lock, an event is the key). A busy node is always _engaged_, never _locked_.
{% endhint %}

### One handler across several nodes

A handler can be fanned out across several nodes at once, as in v1. Each node runs the handler in its own flow:

```ts
[emails, analytics].on(OrderPlaced, async (event) => {
  // runs on emails and on analytics, each in its own flow
});
```

Sending to an array of nodes collects an answer from each of them:

```ts
const answers = await [emails, analytics].send({ type: OrderPlaced, payload: order });
// one answer per node
```

This is different from broadcasting. `broadcast` is a global emit that reaches anything the event fits, wherever it is. Fanning out chooses the nodes; broadcasting lets the event find them.

```ts
orders.broadcast({ type: OrderPlaced, payload: order });
```

Arrays of nodes get `on` and `send` through `Array.prototype`. To keep that safe:

* The added methods are non-enumerable, so they don't show up in `for…in` loops or anything else that enumerates properties.
* They're typed with a `this: HappenNode[]` parameter, so `.on` and `.send` only type-check on arrays of nodes. On any other array they're a type error.
* The patch can be made opt-in, behind an import.

{% hint style="info" %}
Examples on this page use event types such as `OrderPlaced` without showing how they're defined. How event types are defined and named is still being designed.
{% endhint %}

### State stays with its node

Nodes hold their own state. That applies to actions too, since actions are nodes: an action's progress is held by the action node itself (see [Actions and effects](actions-and-effects.md)).

Across machines, other nodes can't dereference a node's state; a memory address only means something inside the process that owns it. Instead they hold _references_. A reference describes the data at its address through a contract, and accepts commands that fit that contract. The work runs where the data lives:

* The holder sends a command that fits the reference's contract.
* The owning node runs it locally, against its own state.
* The contract and the command are what cross the boundary; the data stays put.

This is the reverse of the usual approach, which ships the data to wherever the code is. Here the code's request goes to the data. It's how actor systems and capability systems treat remote objects, and it's what v1's Views were reaching for.

{% hint style="info" %}
What commands on a reference look like, how nodes are queried, and whether this fully replaces v1's Views are still being designed. See [State and persistence](../guarantees-and-state/state-and-persistence.md) for what's settled about state.
{% endhint %}

### Bringing outside systems inside

Happen's guarantees stop at the system boundary: **exactly once inside the system, your choice at the edge.** Calls between nodes are handled by Happen end to end. Calls to the outside world (a payment provider, a mail service, a legacy API) are only as safe as you make them. See [Guarantees](../guarantees-and-state/guarantees.md) for the full picture.

An external system can be brought inside by wrapping it in a node once. That _adapter node_ handles the external system's idempotency, for example by passing the external API an idempotency key, and every other node then calls the adapter with the same guarantees as any call inside the system.

Without an adapter, every node that charges a card has to get the payment provider's retry rules right on its own. With one, only the adapter does, and everything else just calls a node. The adapter moves the system boundary out to include the external system. That's v1's idea of "programs of programs", with a real guarantee attached.

### Two trees

* **The deployment tree** is made of the nodes that do the work. Its parents look after node health.
* **The action tree** is made of the work itself: every running or waiting action is a node, a child of whatever started it. Its parents look after what their children do: retrying, compensating or escalating.

Both trees are built from the same primitives. The same subscriptions, contracts and references work on either. See [Actions and effects](actions-and-effects.md).
