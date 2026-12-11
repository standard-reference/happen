---
icon: bolt
---

# What is Happen?

Happen is a framework for building agent-based systems founded on a philosophy of simplicity. Unlike conventional frameworks that burden developers with complex abstractions, Happen provides just two fundamental building blocks that can be composed to create systems ranging from simple pipelines to complex, adaptive multi-agent ecosystems.

### Core Philosophy

At its core, Happen distills agent-based systems down to their essence, recognizing that true power emerges from simplicity rather than complexity. The framework's philosophy embraces several key principles:

* **Simplicity**: Only include what's absolutely essential; solve specific needs with specialized nodes rather than general framework features
* **Pure Causality**: Everything in a Happen system happens because of something else, creating natural causal chains
* **Decentralized Intelligence**: Smart systems emerge from simple nodes making local decisions
* **Composable Simplicity**: Complex behavior emerges from composing simple, understandable parts
* **Emergence Over Prescription**: Let patterns emerge naturally rather than forcing specific structural approaches

This minimalist approach creates a framework that is both accessible to newcomers and powerful enough for experts, allowing developers to focus on solving domain problems rather than battling framework complexities.

### The Foundation: Nodes and Events

At its foundation lie just two primitives:

1. **Nodes** - Independent, autonomous components that process and respond to information
2. **Events** - Structured messages that transport data and intentions between Nodes

These two simple concepts combine to create systems of surprising power and flexibility. Nodes act as the primary actors in a Happen system - independent, autonomous components that can receive and process events, maintain internal state, and emit new events. Events are structured messages that flow between nodes, representing meaningful occurrences in the domain rather than simple function calls.

### Pure Causality: The Secret to Happen's Power

The most distinctive aspect of Happen is its embrace of pure causality as its organizing principle. This approach eliminates entire categories of complexity found in other systems.

In Happen:

* Events can only be created when their prerequisites exist
* Every event contains references to its causal predecessors
* Each event has a unique identifier that gets referenced by its dependents
* These references form a complete causal web that defines system behavior

This means that knowledge about the system is encoded directly in event flow patterns. Nodes don't need schema definitions or formal contracts to understand how to interact - they simply need to observe the event flow.

When a node receives an event, it automatically knows:

* What event caused this one
* What transaction or process it's part of
* Which node originated the event

The entire history and context are embedded in the event itself.

### Runtime Transparency: Direct Access to Your Environment

Happen embodies simplicity not only in its design but in its relationship with the underlying runtime environment. Unlike conventional frameworks that build abstraction layers over runtime capabilities, Happen takes a fundamentally different approach:

Happen is simply a coordination layer for events. The runtime belongs to your code.

This means:

* No framework-specific abstractions between your code and the runtime
* Direct use of runtime capabilities without performance penalties
* Immediate access to new runtime features without waiting for framework updates
* Seamless integration with the broader ecosystem for your runtime

### Why Happen? The Power of Less

Happen's minimalist approach offers profound advantages:

1. **Cognitive Accessibility**: The entire framework can be understood in minutes, eliminating the steep learning curves associated with complex agent frameworks
2. **Unbounded Flexibility**: The simple primitives can be composed in countless ways, enabling virtually any interaction pattern
3. **Natural Scalability**: Systems grow organically without architectural reimagining, scaling from tiny applications to vast distributed networks
4. **Inherent Resilience**: The decentralized, event-driven nature creates natural recovery patterns and adaptation to changing conditions
5. **Self-Documentation**: The causal web of events documents system behavior automatically

Happen demonstrates that remarkable power can emerge from intentional simplicity. By providing just enough structure through two core concepts, it enables developers to create systems that are both powerful and comprehensible.

As you begin building with Happen, remember that the framework's power comes not from complex features or abstractions, but from how its minimal primitives combine to create emergent behaviors. Start simple, observe how events flow through your system, and let the natural patterns guide your development.
