---
hidden: true
icon: repeat
---

# Event Logging and Replay

Happen's logging and replay capabilities emerge naturally from its core primitives while leveraging the embedded NATS JetStream infrastructure that already powers the transport layer.

### Transparent Capture

Events flow through the system naturally, with logging happening behind the scenes:

1. **JetStream Mirroring** - For high-volume events, we leverage NATS JetStream's built-in mirroring capabilities:

{% code overflow="wrap" %}
```javascript
// Configured once during system setup
setupJetStreamMirroring('HAPPEN_EVENTS', 'HAPPEN_EVENT_LOG', 'happen.events.domain-*');
```
{% endcode %}

This configuration creates a mirror stream that automatically captures all events matching the specified patterns, with zero performance impact on normal event processing.

2. **Transport Layer Hooks** - For events that require additional context or selective logging:

```javascript
// Create a transport node during system initialization
const transportNode = createNode('transport', {
  
  // Configure with JetStream backing
  jetstream: {
    server: 'nats://localhost:4222',
    // Other JetStream configuration options
  }
});

// Add hooks to the transport node
transportNode.on('*', {
  
  // Lifecycle hooks group
  lifecycle: {
    
    // Hook that runs after an event has been broadcast
    postEmit: (context) => {
      const event = context.event;
      
      // Explicit event logging decision with clear criteria
      if (
        
        // Only log domain events, not system events
        event.type.startsWith('domain-') || 
        event.type.startsWith('user-') ||
        
        // Always log critical events
        event.metadata?.importance === 'critical'
      ) {
        // Add explicit context to the event
        const enhancedEvent = {
          ...event,
          metadata: {
            ...event.metadata,
            logged: true,
            loggingTimestamp: Date.now(),
            environment: process.env.NODE_ENV
          }
        };
        
        // Store to JetStream with explicit stream target
        transportNode.emit('event-log-stream', enhancedEvent);
      }
    },
    
    // Error hook as part of the lifecycle group
    error: (context) => {
      const { error, event } = context;
      
      // Log transport errors
      console.error(`Transport error on event ${event.type}:`, error);
      
      // Report to monitoring system
      transportNode.emit('monitoring.error', {
        component: 'transport',
        error: error.message,
        eventType: event.type
      });
      
      // Return true to indicate error was handled
      return true;
    }
  },
  
  // State hooks group
  state: {
    // Hook that runs before state changes
    preSet: (context) => {
      // Transport-specific state validation
      const { newState, currentState } = context;
      
      // Verify state transitions are valid
      if (currentState.status === 'disconnected' && 
          newState.status === 'connected') {
        // Log reconnection events
        console.log(`Transport reconnected after ${
          newState.connectedAt - currentState.disconnectedAt
        }ms`);
      }
    }
  }
});
```

3. **Observer Nodes** - For specialized logging needs that require application-specific logic:

```javascript
// Create a standard node for specialized logging
const securityAuditLogger = createNode('security-audit-logger');

// Configure observation patterns
const patterns = ['auth-*', 'permission-*'];

// Register a handler for each pattern
patterns.forEach(pattern => {
  securityAuditLogger.on(pattern, event => {
    // Special security audit logging logic
    logSecurityEvent(event);
  });
});
```

### Selective Logging

The Workflows module provides a clean, unified interface for selective logging:

```javascript
// Create a standard node
const orderNode = createNode('order-service');

// Register a workflow as a sequence of handlers for an event type
orderNode.on('create-order', [
  // Step 1: Validate the order
  (event) => {
    console.log(`Validating order: ${event.payload.orderId}`);
    // Validation logic
    if (!event.payload.items || event.payload.items.length === 0) {
      throw new Error('Order must contain at least one item');
    }
    // Return modified event for next handler in sequence
    return {
      ...event,
      payload: {
        ...event.payload,
        validated: true
      }
    };
  },
  
  // Step 2: Check inventory
  async (event) => {
    console.log(`Checking inventory for order: ${event.payload.orderId}`);
    // Inventory check logic
    const inventoryResult = await inventoryNode.request({
      type: 'check-inventory',
      payload: { items: event.payload.items }
    });
    
    if (!inventoryResult.payload.available) {
      throw new Error('Items not available in inventory');
    }
    
    return {
      ...event,
      payload: {
        ...event.payload,
        inventoryChecked: true
      }
    };
  },
  
  // Step 3: Process payment
  async (event) => {
    console.log(`Processing payment for order: ${event.payload.orderId}`);
    // Payment processing logic
    // Each step can modify the event as it passes through the workflow
    return {
      ...event,
      payload: {
        ...event.payload,
        paymentProcessed: true
      }
    };
  }
]);
```

This approach allows for fine-grained control over what gets logged, minimizing storage and processing overhead.

### Replay Capabilities

The replay functionality allows for reconstructing the exact sequence of events that occurred in the system:

```javascript
// Create a system node for logging and replay
const systemNode = createNode('system', {
  // System-wide logging configuration
  logging: {
    patterns: ['domain-*', 'user-*'],
    excludePatterns: ['heartbeat-*', 'metrics-*'],
    storage: {
      retention: '30d',
      maxBytes: 1024 * 1024 * 1024
    }
  }
});

// System-wide replay method
systemNode.on('replay-events', (event) => {
  const { filter, options } = event.payload;
  // Replay logic using the specified filter and options
  // ...
  return { status: 'replay-started', replayId: generateReplayId() };
});
```

During replay, events are re-emitted through the transport layer with special metadata indicating they are replayed events. Nodes can choose to process these events normally or handle them differently based on this metadata.
