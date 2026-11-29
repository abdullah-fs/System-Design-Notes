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
