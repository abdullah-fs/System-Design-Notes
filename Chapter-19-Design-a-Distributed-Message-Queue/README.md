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


## Step 2: Propose High-Level Design and Get Buy-In

### Key Components of a Message Queue

A message queue consists of three main components:

- **Producer:** Sends messages to a message queue.
- **Consumer:** Subscribes to a queue and consumes messages.
- **Message Queue:** Acts as a middle layer between producers and consumers, allowing them to scale independently.

Producers and consumers are clients, while the message queue acts as the server.

**Example:** An Order Service sends messages to a queue, and an Email Service consumes those messages to send order confirmation emails.

---

### Messaging Models

There are two common messaging models:

#### 1. Point-to-Point Model

In this model, messages are sent to a queue and consumed by exactly one consumer.

- A producer sends a message to a queue.
- Multiple consumers can be connected to the queue, but each message is consumed by only one consumer.
- Once a message is acknowledged as consumed, it is removed from the queue.
- Traditional message queues commonly use this model.
- This model generally does not provide long-term message retention.

**Example:** An e-commerce application sends payment tasks to a queue. Multiple workers are available, but each payment task is processed by only one worker.

#### 2. Publish-Subscribe Model (Pub/Sub)

In this model, messages are associated with topics instead of being sent directly to individual consumers.

- Producers publish messages to a topic.
- Consumers subscribe to topics to receive messages.
- Multiple consumer groups can independently consume the same messages.
- Messages can be retained for repeated consumption.

**Example:** An order event is published to the `orders` topic. Email Service, Analytics Service, and Inventory Service can independently consume the same event.

---

### Topics, Partitions and Brokers

When a topic contains a large volume of messages, it can be divided into multiple partitions to distribute data and improve scalability. This process is also known as sharding.

#### Important Concepts

- **Topic:** A logical category used to organize related messages.
- **Partition:** A smaller part of a topic that stores a subset of its messages.
- **Broker:** A server responsible for hosting multiple partitions.
- **Offset:** The position of a message within a partition.
- **Partition Key:** Determines which partition receives a message.

#### Message Ordering

- Messages within each partition follow FIFO (First In, First Out) ordering.
- Ordering is guaranteed within a partition, not necessarily across all partitions.
- A partition key helps route related messages to the same partition.

**Example:** Consider an `orders` topic with four partitions. If `user_id` is used as the partition key, messages belonging to the same user can be routed to the same partition, helping preserve their order.

---

### Consumer Groups

A consumer group is a collection of consumers working together to consume messages from a topic.

#### How Consumer Groups Work

- Messages are independently available to each consumer group, not copied separately for every consumer.
- Each consumer group maintains its own offset.
- Multiple consumers in a group can process different partitions in parallel.
- Parallel processing improves throughput but can affect overall ordering.
- To preserve ordering within a partition, only one consumer from a group should consume that partition at a time.
- Therefore, a consumer group cannot have more active consumers than the number of partitions.

**Example:** If a topic has four partitions, a consumer group can have up to four active consumers, with each consumer assigned one partition.

If there are two consumer groups, both groups can independently consume messages from all four partitions.

---

### High-Level Architecture

The distributed message queue architecture consists of the following components:

#### 1. Clients
- Producers push messages to designated topics.
- Consumer groups subscribe to topics and consume messages.

#### 2. Brokers
- Brokers are servers that host multiple partitions.
- Each partition stores a subset of messages belonging to a topic.

#### 3. Data Storage
- Stores messages inside partitions.
- Provides persistent storage for message data.

#### 4. State Storage
- Maintains consumer states.
- Stores consumer group offsets to track message consumption progress.

#### 5. Metadata Storage
- Stores topic configurations and properties.
- Maintains metadata required by the message queue system.

#### 6. Coordination Service
- Handles service discovery by tracking which brokers are alive.
- Performs leader election to determine which broker becomes the leader.
- Helps manage partition assignments across brokers.

**Example:** If a broker fails, the coordination service detects the failure and helps elect another broker as the leader for affected partitions.

---

### Key Takeaways

- Message queues decouple producers and consumers.
- Point-to-Point delivers each message to one consumer, while Pub/Sub allows multiple consumer groups to consume the same message.
- Topics organize messages, partitions distribute them, and brokers host partitions.
- Offsets track message positions within partitions.
- Partition keys help preserve message ordering for related messages.
- Consumer groups enable independent and parallel message consumption.
- Data, state, and metadata storage manage different types of information.
- Coordination services handle broker discovery and leader election.
