# Chapter 19: Distributed Message Queue

## Introduction

A **distributed message queue** is a system that receives messages from producers, stores them, and delivers them to consumers for processing.

### Benefits of Message Queues

- **Decoupling:** Producers and consumers operate independently.
- **Scalability:** Producers and consumers can be scaled separately.
- **Availability:** Messages can remain in the queue if a consumer is temporarily unavailable.
- **Performance:** Producers can send messages without waiting for consumers to finish processing.

### Popular Message Queue Systems

- Apache Kafka
- RabbitMQ
- RocketMQ
- Apache Pulsar
- ActiveMQ
- ZeroMQ

### Message Queue vs. Event Streaming

Traditional message queues generally focus on delivering messages to consumers.

Kafka and Pulsar are technically **event streaming platforms**. They support long-term data retention and repeated message consumption, making them useful for both message queue and event streaming use cases.

### Example: E-commerce Order

When a user places an order:

1. Order Service sends an order message to the queue.
2. Email Service consumes the message and sends a confirmation email.
3. Inventory Service consumes the message and updates stock.

The Order Service does not need to wait for these services to complete their work.

### Chapter Goal

Design a distributed message queue that supports:

- Long-term message retention
- Repeated message consumption
- Distributed message processing

These features allow consumers to read messages again and support more flexible processing workflows.



## Step 1: Understand the Problem and Establish Design Scope

### Basic Components

- **Producer:** Sends messages to the message queue.
- **Consumer:** Receives and processes messages from the queue.

### Functional Requirements

1. Producers can send messages to the queue.
2. Consumers can consume messages once or repeatedly.
3. Messages must be retained for two weeks.
4. Historical messages can be truncated.
5. Message size is usually a few KBs and text-based.
6. Message ordering must be preserved.
7. Delivery semantics must be configurable.

### Message Delivery Semantics

| Delivery Type | Description |
|---|---|
| At-most-once | A message is delivered zero or one time. It may be lost. |
| At-least-once | A message is delivered one or more times. Duplicates are possible. |
| Exactly-once | Message processing takes effect exactly once. |

### Non-Functional Requirements

- **High Throughput / Low Latency:** Support different performance requirements based on use cases.
- **Scalability:** Handle a large number of producers, consumers, and sudden traffic surges.
- **Persistence and Durability:** Store messages on disk and replicate them across nodes to prevent data loss.

### Key Design Considerations

- Support multiple producers and consumers.
- Allow independent message consumption by different consumers.
- Preserve message ordering.
- Retain messages for two weeks.
- Support configurable delivery guarantees.

### Traditional Message Queue vs. Our System

Traditional message queues generally delete messages after consumption and may not support repeated consumption or strict ordering.

Our system will support:
- Long-term message retention.
- Repeated message consumption by different consumers.
- Guaranteed message ordering.

**Example:** Email Service and Analytics Service can independently consume the same order messages without interfering with each other.
