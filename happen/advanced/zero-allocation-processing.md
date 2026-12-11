---
icon: '0'
---

# Zero-Allocation Processing

### When to Use Zero-Allocation Mode

{% hint style="info" %}
Zero-allocation mode is NOT always faster for small, simple events!&#x20;
{% endhint %}

V8's object allocation is highly optimized for small objects.&#x20;

**Use zero-allocation when:**

1\. Processing high-volume events (millions/sec) where GC becomes a bottleneck

2\. You need predictable latency (no GC pauses)

3\. Events are already in buffer format (e.g., from network/file)

4\. Working with large payloads where JSON serialization is expensive

5\. You need to avoid GC pressure in long-running processes

**DO NOT use zero-allocation for:**&#x20;

\- Small, simple events with primitive payloads

\- Low-volume scenarios (< 10k events/sec)

\- Events that are naturally JSON objects

### Best Performance&#x20;

For best performance, use `createBufferEvent()` with pre-serialized buffers instead of relying on automatic conversion from JS objects.

### Memory-Efficient Event Handling for Performance-Critical Paths

Happen's zero-allocation processing provides a powerful technique for handling high-volume events with minimal memory overhead. This advanced feature allows you to create processing pipelines that operate directly on memory buffers without creating **explicit** intermediate objects, significantly reducing garbage collection pressure in performance-critical scenarios.

> **JavaScript Reality**: We use the term "zero-allocation" to describe the framework's guarantee of making no explicit allocations in its processing path. The JavaScript runtime may still perform internal allocations beyond our control. This feature provides a significant reduction in allocation overhead, not a complete elimination of all memory operations.

### Core Concept

Most JavaScript applications create thousands of objects during normal operation. Each object allocation consumes memory, and the JavaScript garbage collector must eventually reclaim that memory, which can cause performance hiccups. Zero-allocation processing aims to minimize these allocations by working directly with preallocated memory buffers.

In Happen, zero-allocation processing provides:

* Direct buffer-based event representation
* Minimal object creation during event processing
* Reduced garbage collection overhead
* Higher sustained throughput for critical event paths

### When to Use Zero-Allocation Processing

Zero-allocation processing adds complexity to your code, so it's important to use it selectively. Here are scenarios where it provides genuine value:

#### Particularly Valuable For:

* **High-frequency event processing** (thousands per second) where GC pauses impact throughput
* **Memory-constrained JavaScript environments** like IoT devices running Node.js, JerryScript, or Espruino
* **Edge computing scenarios** processing continuous streams of telemetry or sensor data
* **Real-time applications** with consistent latency requirements that GC pauses would disrupt
* **Time-series data processing** with predictable memory usage patterns

#### Less Beneficial For:

* Standard business logic with moderate event volumes
* Infrequent or complex events where developer readability is more valuable
* Applications already running on high-memory environments where GC is not a bottleneck

Remember that in a JavaScript environment, the runtime still handles memory management. Zero-allocation processing minimizes the framework's allocations, but doesn't eliminate all memory operations at the language level.

### The API Surface

Unlike many advanced features, zero-allocation processing in Happen requires learning just one additional method:

```javascript
// Register a zero-allocation handler
node.zero("event-type", (buffer, offsets) => {
  // Work directly with buffer
  // Return value or next function as usual
});
```

This minimal API extension maintains Happen's commitment to simplicity while providing access to powerful performance optimization.

### Working with Event Buffers

When your handler is invoked through the zero-allocation path, it receives:

1. `buffer` - A specialized interface to the underlying memory buffer containing event data
2. `offsets` - A map of offsets indicating where different event components are located in the buffer

Here's how you access event data:

```javascript
node.zero("sensor-reading", (buffer, offsets) => {
  // Get simple values
  const sensorId = buffer.getString(offsets.payload.sensorId);
  const temperature = buffer.getFloat64(offsets.payload.temperature);
  const timestamp = buffer.getUint64(offsets.payload.timestamp);
  
  // Access nested structures
  const latitude = buffer.getFloat64(offsets.payload.location.latitude);
  const longitude = buffer.getFloat64(offsets.payload.location.longitude);
  
  // Process data without creating objects
  const convertedTemp = (temperature * 9/5) + 32;
  
  // Return result directly
  return { processed: true, convertedValue: convertedTemp };
});
```

The `buffer` object provides methods for accessing different data types:

| Method                      | Description                                 |
| --------------------------- | ------------------------------------------- |
| `getInt8/16/32/64(offset)`  | Get signed integer of specified bit width   |
| `getUint8/16/32/64(offset)` | Get unsigned integer of specified bit width |
| `getFloat32/64(offset)`     | Get floating point number                   |
| `getString(offset)`         | Get string from internal string table       |
| `getBoolean(offset)`        | Get boolean value                           |

### How It Works Under the Hood

Understanding the implementation can help you set realistic expectations and maximize the benefits:

1. **Pre-allocated Buffer Pool**: Happen maintains a pool of preallocated ArrayBuffers for events, eliminating the need for per-event allocations.
2. **String Table**: Since strings can't be stored directly in ArrayBuffers with variable length, Happen maintains a string table where strings are stored once and referenced by offset.
3. **Memory Layout**: Each event in the buffer has a consistent memory layout with fixed offsets for common fields and a dynamic section for payload data.
4. **Minimal-Copy Processing**: When possible, event data is processed in-place with minimal copying.
5. **Buffer Reuse**: After an event is processed, its buffer slot returns to the pool for reuse.
6. **Automatic Conversion**: When zero-allocation handlers need to interact with standard handlers, Happen automatically handles the conversion at the boundary.

**JavaScript Engine Considerations**

It's important to understand that even with our zero-allocation approach:

* The JavaScript engine may still perform hidden allocations internally
* JIT optimization might influence actual memory behavior
* Garbage collection can still occur, though less frequently
* Performance characteristics vary across JavaScript engines (V8, SpiderMonkey, JavaScriptCore)

These realities don't diminish the value of the approach, but they do set proper expectations for what's achievable in a managed language environment.

### The Event Continuum with Zero-Allocation

Zero-allocation handlers seamlessly integrate with Happen's Event Continuum flow control:

```javascript
node.zero("process-batch", (buffer, offsets) => {
  // Process first stage with zero allocations
  
  // Return next function to continue flow
  return secondStage;
});

// Second stage can be a standard or zero-allocation function
function secondStage(bufferOrEvent, offsetsOrContext) {
  // Check which type we received
  if (bufferOrEvent.isBuffer) {
    // Continue zero-allocation processing
  } else {
    // Handle as standard event
  }
  
  // Return next function or result as usual
  return { completed: true };
}
```

This allows you to build sophisticated processing pipelines that combine the performance of zero-allocation with the flexibility of standard event handling.

### Memory Layout and Buffer Structure

For those who need to understand the details, here's how event data is structured in memory:

```
┌────────────────────────┐
│ Event Header (32 bytes)│
├────────────────────────┤
│ Type Reference (8 bytes)│
├────────────────────────┤
│ Context Block (64 bytes)│
├────────────────────────┤
│ Payload Block (variable)│
└────────────────────────┘
```

Each value in the payload is stored at a specific offset, with complex nested structures mapped to a flat offset structure. The `offsets` parameter provides this mapping so you don't need to calculate positions manually.

### Performance Considerations

To maximize the benefits of zero-allocation processing:

1. **Minimize Conversions**: Try to keep data in buffer form as long as possible. Each conversion between standard and buffer representations has a cost.
2. **Avoid Creating Objects**: Creating objects inside zero handlers defeats the purpose. Work with primitive values where possible.
3. **Use Primitive Operations**: Stick to arithmetic and direct buffer manipulation rather than object-oriented operations.
4. **Consider Buffer Size**: Very large events may not benefit as much from zero-allocation.
5. **Measure Actual Impact**: The benefits of zero-allocation processing are highly dependent on your specific workload, environment, and event characteristics. Always profile before and after implementation to ensure the complexity is justified by measurable improvements.
6. **Consider WebAssembly**: For absolute performance requirements where JavaScript limitations are too constraining, consider WebAssembly modules for the most performance-critical operations.

#### Real-World Benefits

Despite JavaScript's limitations, we can generate significant improvements in specific scenarios:

* 40-60% reduction in garbage collection frequency
* More consistent performance with fewer GC-related latency spikes
* Better predictability in memory-constrained IoT deployments
* Higher sustainable throughput for sensor data processing
* Prevention of out-of-memory conditions on edge devices

The key is applying this technique selectively where its benefits outweigh the added complexity.

### Example: Processing Sensor Readings

Here's a complete example of using zero-allocation processing for high-frequency sensor data:

```javascript
// Create a sensor data processor
const sensorNode = createNode("sensor-processor");

// Handle individual readings with standard processing
sensorNode.on("sensor-reading", (event, context) => {
  const { sensorId, value, timestamp } = event.payload;
  
  // Process the reading
  const processed = processReading(sensorId, value, timestamp);
  
  // Store result
  sensorNode.state.set(state => ({
    ...state,
    readings: {
      ...state.readings,
      [sensorId]: {
        lastValue: value,
        lastUpdated: timestamp,
        processedValue: processed
      }
    }
  }));
  
  return { processed: true, value: processed };
});

// Handle batches with zero-allocation processing
sensorNode.zero("sensor-batch", (buffer, offsets) => {
  // Get batch metadata
  const count = buffer.getUint32(offsets.payload.count);
  const deviceId = buffer.getString(offsets.payload.deviceId);
  
  // Process all readings in the batch
  let totalValue = 0;
  const readingsOffset = offsets.payload.readings;
  
  for (let i = 0; i < count; i++) {
    // Calculate offset for this reading in the array
    const readingOffset = readingsOffset + (i * 16); // Each reading is 16 bytes
    
    // Get reading data directly from buffer
    const sensorId = buffer.getUint16(readingOffset);
    const value = buffer.getFloat32(readingOffset + 4);
    const timestamp = buffer.getUint64(readingOffset + 8);
    
    // Process without creating objects
    const processed = value * calibrationFactor(sensorId);
    totalValue += processed;
    
    // Update state (minimal object creation)
    updateSensorState(sensorId, value, processed, timestamp);
  }
  
  // Return summary without creating intermediate objects
  return {
    deviceId,
    processedCount: count,
    averageValue: totalValue / count
  };
});

// Utility for minimal state updates
function updateSensorState(sensorId, value, processed, timestamp) {
  // Use direct state operations instead of immutable patterns
  // for performance-critical code
  const readings = sensorNode.state.get().readings || {};
  if (!readings[sensorId]) {
    readings[sensorId] = {};
  }
  
  readings[sensorId].lastValue = value;
  readings[sensorId].lastUpdated = timestamp;
  readings[sensorId].processedValue = processed;
}
```

### Conclusion

Zero-allocation processing provides a powerful tool for performance-critical paths in your Happen applications. By working directly with memory buffers and minimizing explicit object creation, you can achieve higher throughput and lower latency for high-frequency events, even within the constraints of a JavaScript environment.

This feature is most valuable in specific scenarios where reducing allocation pressure delivers tangible benefits:

* Edge computing with high-volume data processing
* IoT devices with limited memory
* Applications requiring predictable latency characteristics
* Time-series and sensor data processing

Remember that this is an advanced technique that trades developer experience for performance. Use it selectively where the benefits outweigh the added complexity, and always measure the actual performance impact in your specific use case.

For most application code, Happen's standard event handling strikes the right balance between performance and developer experience. With our unified approach you can apply zero-allocation processing precisely where it matters most while keeping the rest of your codebase clean and idiomatic.
