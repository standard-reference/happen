---
hidden: true
icon: paper-plane
---

# The Transport Layer

Happen's transport extends the event-driven model across process boundaries while remaining largely invisible to developers. Built around embedded NATS JetStream, the transport layer provides robust message passing capabilities that scale from local development to production systems.

### Embedded NATS JetStream

At the heart of Happen's transport layer is NATS with JetStream, an embedded message broker and persistence system that provides the foundation for distributed event flows:

```javascript
// Create a node in one process
const orderNode = createNode("order-service");

// Handle orders
orderNode.on("create-order", (event) => {
  // Process order creation
  const orderId = generateOrderId();
  // ...
  // Emit event - works the same locally or distributed
  orderNode.broadcast({
    type: "order-created",
    payload: { orderId, items: event.payload.items },
  });
});

// In another process, with no special code:
const shippingNode = createNode("shipping-service");

// Listen for order events - same API as local events
shippingNode.on("order-created", (event) => {
  // Handle cross-process event the same way as local
  createShipment(event.payload.orderId, event.payload.items);
});
```

The embedded nature of the transport is key to its simplicity. There's no separate message broker to configure, no external dependencies to manage. The system automatically establishes the necessary infrastructure when nodes start up, creating a self-organizing network of communicating agents.

### Zero Configuration Approach

Happen is designed to be virtually invisible from a transport perspective:

```javascript
// The transport layer automatically configures itself
// No manual setup of channels, queues, or connections
// Simply creating nodes establishes the necessary infrastructure
const node1 = createNode("service-1");
const node2 = createNode("service-2");

// Events flow between nodes with no explicit configuration
node1.broadcast({ type: "example-event", payload: { data: "value" } });
```

When more control is needed, configuration happens at the system level:

```javascript
// Transport configuration happens at initialization
const happen = initializeHappen({
  transport: {
    type: "nats", // Using NATS as transport
    servers: ["nats://localhost:4222"], // Optional external servers
    reconnect: true,
    connectionTimeout: 5000
  }
});

// Create nodes that work the same regardless of transport
const { createNode } = happen;
```

### Dynamic Discovery

Discovery of peers happens dynamically through event flow. Rather than requiring explicit node discovery, the transport leverages NATS subject-based routing:

```javascript
// Nodes discover each other automatically through event flow
// No need to explicitly register services
const newNode = createNode("dynamic-service");

// Existing nodes become aware of the new node through events
newNode.on("system-event", (event) => {
  // Will receive relevant events as soon as the node starts
  // No manual discovery or connection setup required
});
```

This interest-based routing means:

1. Nodes express interest in event types, not other nodes
2. If a node can receive events, it's part of the system
3. No central registry or discovery protocol is needed

### Causal Consistency Preservation

The transport layer maintains Happen's commitment to causal event flows. Each event carries its lineage regardless of where it travels:

```javascript
// Original event
orderNode.broadcast({
  type: "order-created",
  payload: { orderId: "ORD-123" }
  // System automatically handles context:
  // context: {
  //   causal: {
  //     id: 'evt-789',
  //     sender: 'order-service',
  //     causationId: 'evt-456',
  //     correlationId: "order-123",
  //     path: ["user-node", "order-service"]
  //   }
  // }
});

// Even across process boundaries, causality is preserved
inventoryNode.on("order-created", (event) => {
  inventoryNode.broadcast({
    type: "inventory-allocated",
    payload: {
      orderId: event.payload.orderId,
      items: [...]
    }
    // System automatically adds causal links:
    // context: {
    //   causal: {
    //     id: 'evt-912', // New unique ID
    //     sender: 'inventory-service', // Current sender
    //     causationId: event.context.causal.id, // Links to original event
    //     correlationId: "order-123", // Maintains transaction context
    //     path: [...event.context.causal.path, 'inventory-service'] // Updated path
    //   }
    // }
  });
});
```

This causal consistency across process boundaries is what allows complex interactions to remain comprehensible even as they span multiple processes or machines.

### Event Persistence

NATS JetStream provides optional persistence for events, enabling several powerful capabilities:

```javascript
// Configure event persistence
const happen = initializeHappen({
  transport: {
    type: "nats",
    jetstream: {
      enabled: true,
      streams: {
        // Define persistent event streams
        'orders': {
          subjects: ['happen.node.*.event.order.*'],
          retention: 'limits',
          maxAge: 30 * 24 * 60 * 60 * 1000 // 30 days
        }
      }
    }
  }
});
```

Event handlers work the same for both live and persisted events—the system doesn't distinguish between them at the API level.

### FAIR Principle: First-Arrive, First-Process

Happen embraces the FAIR principle (First-Arrive, First-Process) for handling events:

1. **Process Events as They Arrive**: Events are processed in the order they're received
2. **No Artificial Sequencing**: Events aren't delayed to maintain global ordering
3. **Local Consistency Over Global Ordering**: Each node maintains its own consistent view

This approach is more resilient and scalable than trying to maintain global ordering of all events across a distributed system.

### Event Processing and Recovery

#### Idempotent Processing

For robustness, especially in distributed scenarios, event handlers should be idempotent:

```javascript
// Idempotent event handling
orderNode.on('payment.completed', async (event, context) => {
  const { orderId, paymentId } = event.payload;
  
  // Get current order state
  const order = orderRepository.findById(orderId);
  
  if (!order) {
    // Can't process now - log or handle appropriately
    logUnprocessableEvent(event);
    return;
  }
  
  // Check if already processed - makes handler idempotent
  if (order.processedPaymentIds.includes(paymentId)) {
    return; // Already processed this payment
  }
  
  // Update order with payment
  order.status = 'paid';
  order.processedPaymentIds.push(paymentId);
  order.updatedAt = Date.now();
  
  orderRepository.save(order);
});
```

Idempotent processing means:

1. Processing the same event multiple times is safe
2. The system can handle duplicates gracefully
3. State consistency is maintained regardless of event delivery patterns

#### Event Storage During Node Downtime

When a node is unavailable, events intended for it are handled through JetStream's persistence layer:

```javascript
// Configure persistent streams and consumers
const happen = initializeHappen({
  transport: {
    type: "nats",
    jetstream: {
      enabled: true,
      streams: {
        'orders': {
          subjects: ['happen.node.*.event.order.*'],
          retention: 'workqueue', // Messages remain until acknowledged
          maxAge: 7 * 24 * 60 * 60 * 1000, // 7-day maximum
        }
      },
      consumers: {
        'order-service': {
          stream: 'orders',
          durable: true, // Remembers delivery position
          ackPolicy: 'explicit', // Must acknowledge processing
          maxDeliver: 3, // Retry limit for unacknowledged messages
        }
      }
    }
  }
});
```

When a node is down:

1. Events are persisted in the corresponding stream
2. Delivery position is tracked through the consumer configuration
3. Events remain available for when the node returns

#### Recovery Process

When a node restarts after failure:

```javascript
// Node reconnects and resubscribes upon restart
const orderNode = createNode("order-service");

// Regular event handlers process events - both new and backlogged
orderNode.on('order.created', (event, context) => {
  // Process order creation
  processOrder(event.payload);
});
```

The recovery follows these steps:

1. The node reconnects to the NATS system
2. JetStream delivers unacknowledged events from the consumer's last position
3. The node processes these events through its normal handlers
4. The FAIR principle ensures events are processed as they arrive
5. Idempotent handlers ensure safe processing even with duplicates

This approach doesn't require perfect ordering—it relies on causality tracking, the FAIR principle, and idempotent processing to create resilient systems.

### Use Cases for Event Persistence

#### System Recovery After Failure

JetStream's persistence allows nodes to recover their state after failures by processing events that occurred while they were down:

```javascript
// Same handler processes both live and recovered events
orderNode.on('order.created', (event, context) => {
  // Update local state
  orderState[event.payload.orderId] = {
    ...event.payload,
    status: 'created'
  };
  
  // Conditional notifications based on business needs
  if (isBusinessHours()) {
    notifyNewOrder(event.payload);
  }
});
```

#### New Node Initialization

When adding a new node to an existing system, it can build its state from historical events:

```javascript
// Configure a new analytics node with historical processing
const analyticsNode = createNode("order-analytics", {
  transport: {
    consumers: {
      'analytics-consumer': {
        stream: 'orders',
        deliverPolicy: 'all', // Start from beginning of stream
        ackPolicy: 'none' // No need to acknowledge historical events
      }
    }
  }
});

// Regular event handlers process both historical and new events
analyticsNode.on("order.created", (event, context) => {
  // Update analytics counts
  analytics.totalOrders++;
  analytics.ordersByCustomer[event.payload.customerId] =
    (analytics.ordersByCustomer[event.payload.customerId] || 0) + 1;
});
```

The node builds its state by processing events from the beginning, then seamlessly transitions to handling live events.

#### Event Sourcing Patterns

For systems using event sourcing, Happen's persistence provides a natural foundation:

```javascript
// Define aggregate that builds state from events
const orderAggregate = {
  orders: {},
  
  // Apply methods update state based on events
  apply: {
    'order.created': (state, event) => {
      state.orders[event.payload.orderId] = {
        ...event.payload,
        status: 'created',
        createdAt: Date.now()
      };
    },
    
    'order.paid': (state, event) => {
      const order = state.orders[event.payload.orderId];
      if (order) {
        order.status = 'paid';
        order.paidAt = Date.now();
      }
    }
  }
};

// Event handlers apply events to the aggregate
orderNode.on('order.created', (event, context) => {
  // Apply the event to the aggregate
  orderAggregate.apply['order.created'](orderAggregate, event);
});

orderNode.on('order.paid', (event, context) => {
  // Apply the event to the aggregate
  orderAggregate.apply['order.paid'](orderAggregate, event);
});
```

#### Debugging and Auditing

Persistent events provide a complete audit trail for debugging:

```javascript
// Configure event logging for auditing
const happen = initializeHappen({
  transport: {
    jetstream: {
      enabled: true,
      streams: {
        'audit-log': {
          subjects: ['happen.node.*.*'],
          retention: 'limits',
          maxAge: 90 * 24 * 60 * 60 * 1000 // 90 days for compliance
        }
      }
    }
  }
});

// Audit service can analyze the event stream
const auditNode = createNode("audit-service");

// Query events by correlation ID to trace transactions
function traceTransaction(correlationId) {
  // This would be implemented using JetStream's filtering capabilities
  // to retrieve all events with the given correlationId
  return jetStreamClient.fetchEventsByCorrelationId(correlationId);
}
```

### Queue and Backlog Management

JetStream provides robust queue management capabilities:

```javascript
// Queue management configuration
const happen = initializeHappen({
  transport: {
    type: "nats",
    jetstream: {
      enabled: true,
      streams: {
        'orders': {
          maxBytes: 1 * 1024 * 1024 * 1024, // 1GB maximum storage
          discard: 'old', // Discard oldest messages if limit reached
          maxMsgsPerSubject: 10000, // Maximum messages per subject
          maxAge: 7 * 24 * 60 * 60 * 1000 // 7-day maximum age
        }
      }
    }
  }
});
```

This configuration allows the system to manage backlog through:

* Storage limits (maxBytes)
* Message count limits (maxMsgsPerSubject)
* Time-based retention (maxAge)
* Discard policies when limits are reached

### Practical Deployment Patterns

#### Development Mode

```javascript
// For development, use embedded mode with minimal persistence
const happen = initializeHappen({
  transport: {
    type: 'nats',
    embedded: true, // Run NATS in-process
    jetstream: { 
      enabled: true,
      memoryStorage: true // Use memory instead of disk for development
    }
  }
});
```

#### Production Microservices

```javascript
// For production microservices
const happen = initializeHappen({
  transport: {
    type: 'nats',
    servers: ['nats://nats-1:4222', 'nats://nats-2:4222'], // Cluster
    jetstream: {
      enabled: true,
      streams: {
        'orders': {
          replicas: 3, // Replicate across servers
          storage: 'file'
        }
      }
    }
  }
});
```

#### Hybrid Cloud Deployment

```javascript
// For hybrid cloud deployment
const happen = initializeHappen({
  transport: {
    type: 'nats',
    servers: ['nats://on-prem:4222', 'nats://cloud:4222'],
    reconnect: true,
    maxReconnect: -1, // Unlimited reconnect attempts
    jetstream: {
      enabled: true,
      // Stream configuration for hybrid deployment
      streams: {
        'orders': {
          replicas: 2,
          placement: {
            cluster: 'on-prem'
          }
        },
        'analytics': {
          replicas: 3,
          placement: {
            cluster: 'cloud'
          }
        }
      }
    }
  }
});
```

### Conclusion

By leveraging NATS and JetStream's capabilities while keeping them largely invisible to application code, Happen provides a seamless event-driven experience that scales from single-process applications to complex distributed systems.

The event-driven model extends naturally across process boundaries, with events flowing wherever they're needed. The FAIR principle ensures events are processed efficiently as they arrive, while causality tracking maintains the logical relationships between events. Together with idempotent processing, these approaches create systems that are both simpler to reason about and more resilient to failures—a rare combination of greater power with less complexity.
