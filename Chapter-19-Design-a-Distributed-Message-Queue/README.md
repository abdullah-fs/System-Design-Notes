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



## Step 3: Design Deep Dive

To achieve high throughput and support long-term data retention, we make the following design decisions:

- Use an on-disk data structure optimized for sequential disk access.
- Keep messages immutable to avoid unnecessary copying.
- Use batching to reduce network and disk I/O overhead.

---

### 1. Data Storage

Message data has the following characteristics:

- Write-heavy and read-heavy workload.
- No update operations and no deletion before retention expires.
- Predominantly sequential read and write access patterns.

**Storage Options:**

- **Database:** Traditional databases are not ideal for handling both high-volume reads and writes efficiently in this use case.
- **Write-Ahead Log (WAL):** An append-only file that stores messages sequentially, making it efficient for HDDs.

#### WAL Segments

- Each partition is divided into multiple segments to avoid maintaining one extremely large file.
- New messages are written only to the latest segment.
- Older segments become read-only.
- Old segments can be deleted when their retention period expires.

**Example:** Instead of storing all messages in one huge file, a partition stores them in smaller segment files. Only the latest segment accepts new messages.

**Why WAL?**

- Sequential disk access provides good HDD performance.
- Operating systems aggressively cache disk data in memory.
- WAL avoids the overhead of random disk operations.

---

### 2. Message Data Structure

The message format should remain consistent between producers, the message queue, and consumers to avoid unnecessary data conversion and copying.

#### Message Fields

| Field | Description |
|---|---|
| Key | Determines which partition receives the message. |
| Value | Actual message payload, either plaintext or compressed binary data. |
| Topic | Topic to which the message belongs. |
| Partition | ID of the partition containing the message. |
| Offset | Position of the message within a partition. |
| Timestamp | Time when the message is stored. |
| Size | Size of the message. |
| CRC | Checksum used to verify message integrity. |

#### Partition Selection

A partition can be selected using:

`hash(key) % numberOfPartitions`

Producers can also override the default partition key to control message distribution.

**Important:**
- Message keys do not need to be unique.
- Duplicate or missing keys are allowed.
- The key is used for partition routing, not necessarily for identifying unique messages.

**Example:** Using `user_id` as the key routes messages from the same user to the same partition, helping preserve their order.

---

### 3. Batching

Batching is critical for improving system performance. It is applied at the producer, message queue, and consumer levels.

**Benefits:**
- Reduces expensive network round trips.
- Allows the operating system to process messages together.
- Writes messages to WAL in groups using sequential disk operations.
- Improves disk caching efficiency and overall throughput.

#### Throughput vs. Latency

| Batch Size | Throughput | Latency |
|---|---|---|
| Large | High | High |
| Small | Low | Low |

A system optimized for traditional messaging can use smaller batches to reduce latency. A system optimized for high throughput may require more partitions to compensate for slower sequential disk writes.

**Example:** Sending 100 messages in one batch reduces network requests compared to sending each message separately.

---

### 4. Producer Flow

A producer must identify the correct broker when sending a message to a partition.

#### Routing Layer Approach

Initially, a separate routing layer can be introduced:

1. The routing layer reads the replica distribution plan from metadata storage and caches it locally.
2. The producer sends a message to the routing layer.
3. The routing layer forwards it to the leader broker of the target partition.
4. Follower replicas pull the message from the leader.
5. After receiving the required confirmations, the leader commits the message and responds to the producer.

**Drawbacks:**
- Adds an extra network hop.
- Makes producer-side batching more difficult.

#### Routing Layer Embedded in Producer

A better approach is to embed routing logic directly into the producer.

**Benefits:**
- Reduces network hops and latency.
- Allows producers to select partitions.
- Provides an in-memory buffer for batching messages.
- Improves throughput by sending larger requests.

**Example:** The producer identifies the leader broker for a partition and sends a batch of messages directly to it.

#### Batch Size Trade-off

- Larger batches require more waiting time before being sent, increasing latency.
- Smaller batches are sent sooner but provide lower throughput.

---

### 5. Consumer Flow

Consumers specify a partition and offset to fetch messages.

#### Push Model vs. Pull Model

**Push Model:**
- The broker pushes messages to consumers as soon as they arrive.
- Provides lower latency.
- Consumers may become overwhelmed if messages arrive faster than they can process them.
- Difficult to handle consumers with different processing capacities.

**Pull Model:**
- Consumers request messages from brokers.
- Consumers control their own consumption rate.
- Supports large batches and is suitable for batch processing.
- Avoids overwhelming slow consumers.
- Can introduce extra network calls and higher latency when no messages are available.

Long polling can reduce unnecessary network calls.

**Our Design:** We choose the pull model because it gives consumers control over their processing rate and supports efficient batch consumption.

#### Consumer Subscription Workflow

1. A consumer subscribes to a topic and joins a consumer group.
2. The group coordinator is identified by hashing the group name.
3. The coordinator confirms membership and assigns partitions.
4. The consumer fetches messages from its last committed offset.
5. After processing messages, the consumer commits its updated offset.

**Note:** The consumer group coordinator is different from the ZooKeeper-based coordination service.

**Example:** A consumer joins the `orders` group, receives partition 2, fetches messages from offset 100, processes them, and commits offset 110.

---

### 6. Consumer Rebalancing

Consumer rebalancing redistributes partitions among consumers in a group.

It occurs when:
- A consumer joins or leaves a group.
- A partition is added or removed.
- A consumer stops sending heartbeats.

#### Rebalancing Workflow

1. All consumers in a group connect to the same coordinator.
2. The coordinator is identified by hashing the group name.
3. When membership changes, the coordinator triggers rebalancing.
4. The coordinator elects a group leader.
5. The group leader calculates a new partition assignment plan.
6. The leader sends the plan to the coordinator.
7. The coordinator distributes the plan to other consumers.

Partition assignment strategies include:
- Round-robin
- Range

**Consumer Joining Example:**

1. Initially, Consumer A consumes all partitions.
2. Consumer B sends a request to join the group.
3. The coordinator notifies group members to rebalance.
4. Consumers rejoin the group, and a group leader is elected.
5. The leader calculates a new partition assignment plan.
6. Consumers receive their new assignments and resume processing.

**Consumer Leaving Example:**

1. Consumer A and Consumer B belong to the same group.
2. Consumer B requests to leave the group.
3. The coordinator triggers rebalancing.
4. A new partition assignment plan is generated.
5. Remaining consumers receive their updated assignments.

If a consumer stops sending heartbeats for a long time, the coordinator detects its failure and triggers rebalancing.

---

### 7. State Storage

State storage maintains:

- Mapping between partitions and consumers.
- Last consumed offsets for each consumer group.

#### Data Access Characteristics

- Frequent read and write operations.
- Low data volume.
- Frequent updates and rare deletions.
- Random read and write access.
- Strong consistency requirements.

A fast key-value store such as ZooKeeper can be used for this purpose.

**Example:** If a consumer group has committed offset 6, a replacement consumer can continue processing from the saved offset after a failure.

---

### 8. Metadata Storage

Metadata storage maintains topic configurations and properties.

It stores information such as:
- Number of partitions.
- Message retention period.
- Replica distribution plan.

**Characteristics:**
- Metadata changes infrequently.
- Data volume is relatively small.
- Strong consistency is important.

ZooKeeper is a suitable choice for managing this metadata.

---

### 9. ZooKeeper

ZooKeeper is a distributed hierarchical key-value store commonly used for:

- Distributed configuration management.
- Synchronization.
- Naming registry and service discovery.
- Leader election.

In our design:
- Message data is stored by brokers.
- Consumer state and metadata are maintained in ZooKeeper.
- ZooKeeper also helps coordinate leader election among broker replicas.

**Example:** When a broker fails, ZooKeeper helps the system coordinate the election of a new partition leader.

---

### 10. Replication

Replication improves availability and durability by maintaining multiple copies of each partition across different brokers.

#### How Replication Works

1. Each partition has multiple replicas but only one leader replica.
2. Producers send messages to the leader.
3. Followers pull new messages from the leader.
4. Once the required replicas synchronize the message, the leader acknowledges it to the producer.

The distribution of replicas across brokers is called the **Replica Distribution Plan**.

The partition leader creates this plan and saves it in ZooKeeper.

**Example:** A partition has three replicas on three different brokers. If one broker fails, the remaining replicas can help keep the data available.

---

### 11. In-Sync Replicas (ISR)

In-Sync Replicas (ISR) are replicas that remain sufficiently synchronized with the partition leader.

The `replica.lag.max.messages` setting defines how far a replica can lag behind the leader before being considered out of sync.

#### Message Commit Process

- A message is written to the leader.
- Followers replicate the new message.
- A message becomes committed when all replicas in the ISR have synchronized it.
- Replicas that fall too far behind are removed from the ISR.

**Example:** If the committed offset is 13, the leader receives two new messages. Replicas 2 and 3 synchronize them, while Replica 4 falls behind and is temporarily removed from the ISR.

ISR represents a trade-off between performance and durability.

---

### 12. Acknowledgment (ACK) Configuration

Producers can configure acknowledgment requirements to balance performance and durability.

#### ACK = all

- The leader waits until all replicas in the ISR synchronize the message.
- Provides the highest durability among these settings.
- Message delivery can be slower.

**Example:** Important financial messages can use ACK=all to reduce the risk of losing acknowledged data.

#### ACK = 1

- The producer receives acknowledgment once the leader receives the message.
- Provides faster delivery.
- Data can be lost if the leader fails before followers replicate the message.

**Example:** A normal application event can use ACK=1 when lower latency is preferred.

#### ACK = 0

- The producer does not wait for acknowledgment from the leader.
- Provides the fastest message sending.
- Offers the lowest delivery durability.

**Example:** High-volume telemetry data may use ACK=0 when occasional message loss is acceptable.

---

### 13. Consumer Replication Strategy

Consumers generally read messages from the leader replica of a partition.

**Benefits:**
- Keeps the architecture simple.
- Makes operations easier.
- Limits connections to partition leaders because each partition is assigned to one consumer per group.
- Hot topics can be scaled by increasing partitions and consumers.

In some scenarios, consumers may read from an ISR replica, such as when they are located in a different data center.

The partition leader maintains the ISR list by tracking replica lag.

---

### 14. Scalability

#### Producer Scalability

- Producers are relatively lightweight.
- Their scalability can be achieved by adding or removing producer instances.
- Producer instances can operate independently.

**Example:** During a sale, additional application instances can produce messages to handle increased traffic.

#### Consumer Scalability

- Consumer groups are isolated from each other.
- New consumer groups can be added or removed independently.
- Rebalancing distributes partitions when consumers join or leave.
- Consumer groups improve scalability and fault tolerance.

**Example:** Additional consumers can be added to an order-processing group when the message backlog increases.

#### Broker Scalability and Failure Recovery

When a broker fails:

1. Remaining replicas help prevent partition data loss.
2. A new leader is elected.
3. The coordinator redistributes affected partitions to existing replicas.
4. New followers synchronize with the leader.
5. Once caught up, they become part of the ISR.

**Additional Considerations:**
- Minimum ISR settings balance latency and durability.
- Replicas should be distributed across different brokers.
- Replicas across data centers improve protection but increase latency.
- Data mirroring can help protect against complete data center failures.

---

### 15. Broker Replica Redistribution

When a new broker is added, existing replicas can be redistributed to use the new resources.

**Workflow:**
1. Temporarily allow additional replicas beyond the configured number.
2. Synchronize the new replica with the leader.
3. Once caught up, remove an unnecessary old replica.

**Example:** When Broker 5 joins the cluster, some partition replicas can be moved to it to balance the workload.

---

### 16. Partition Management

#### Adding Partitions

- When a new partition is added, producers are notified.
- Consumer rebalancing is triggered.
- New messages can be stored in the new partition.
- Existing messages do not need to be copied.

**Example:** Increasing an `orders` topic from four to five partitions allows new messages to be distributed across five partitions.

#### Decreasing Partitions

Reducing partitions is more complicated.

1. The decommissioned partition stops receiving new messages.
2. Consumers can continue reading its existing messages.
3. Producers write to active partitions while consumers read from all partitions.
4. After the configured retention period expires, old data is truncated and storage is freed.
5. Consumers are rebalanced to reflect the remaining partitions.

**Example:** Reducing a topic from five partitions to four requires keeping the fifth partition available until its retained messages can be consumed.

---

### 17. Data Delivery Semantics

Delivery semantics define how messages are delivered and processed.

#### A. At-Most-Once

- A message is delivered zero or one time.
- Producers do not retry failed message delivery.
- Consumers commit offsets before processing messages.
- If a consumer crashes before processing, the message may be lost.

**Example:** A consumer fetches a message and commits its offset. If it crashes before processing, the message will not be processed again.

#### B. At-Least-Once

- Every message should be delivered at least once.
- Producers retry sending messages using ACK=1 or ACK=all.
- Consumers commit offsets only after processing messages.
- Duplicate processing is possible if a consumer crashes after processing but before committing its offset.

**Example:** A consumer processes a payment event but crashes before committing its offset. After restarting, it may process the same event again.

This approach is suitable when duplicate processing is acceptable or can be handled through deduplication.

#### C. Exactly-Once

- Ensures that message processing has exactly one effect.
- It is significantly more complex and expensive to implement.
- Often requires additional mechanisms such as transactions, idempotency, and deduplication.

**Example:** A payment system should not deduct money twice when the same payment message is retried.

---

### 18. Advanced Feature: Message Filtering

Some consumers may want to receive only specific types of messages from a partition.

#### Separate Topics Approach

Creating separate topics for every message type is possible but has disadvantages:

- Stores duplicate messages across multiple topics.
- Increases resource consumption.
- Couples producers to consumer requirements.
- Requires producer changes whenever new consumer requirements appear.

#### Message Filtering Approach

- Messages can contain tags.
- Consumers subscribe to specific tags.
- Brokers filter messages based on those tags.
- Filtering can also use message payloads, but encrypted or serialized payloads make this difficult.
- Complex filtering may require grammar parsers or script execution, which can add unnecessary overhead.

**Example:** A notification consumer subscribes only to messages tagged `payment_success`, ignoring other event types.

---

### 19. Advanced Feature: Delayed and Scheduled Messages

Delayed messaging allows messages to become available after a specified time.

#### Implementation

- Messages are initially stored in temporary broker storage.
- Temporary storage can consist of special message topics.
- A timing mechanism moves messages to their actual partitions when the scheduled time arrives.
- Dedicated delay queues or a hierarchical time wheel can manage scheduling.

**Example:** A payment verification message is scheduled for 30 minutes later. After that time, it becomes available to a consumer that checks whether the payment succeeded.

---

### Key Takeaways

- **WAL and Segments:** Provide efficient sequential disk storage and long-term retention.
- **Immutable Messages:** Avoid unnecessary copying and improve processing efficiency.
- **Batching:** Improves throughput by reducing network and disk I/O overhead.
- **Producer Routing:** Sends messages directly to the correct partition leader.
- **Pull Model:** Allows consumers to control their own processing rate.
- **Consumer Rebalancing:** Redistributes partitions when group membership changes.
- **ZooKeeper:** Manages metadata, consumer state, coordination, and leader election.
- **Replication and ISR:** Improve availability and durability.
- **ACK Configuration:** Controls the trade-off between latency and message durability.
- **Partition Management:** Helps scale message storage and processing.
- **Delivery Semantics:** Define at-most-once, at-least-once, and exactly-once processing guarantees.
- **Advanced Features:** Filtering and scheduled messages support more flexible messaging workflows.



## Step 4: Wrap Up

In this chapter, we designed a **Distributed Message Queue** that supports high throughput, low latency, message ordering, durability, and multiple consumer groups.

### Additional Talking Points

#### 1. Protocol of Communication

A communication protocol defines how producers, message queue brokers, and consumers exchange messages.

Important considerations:
- Support different use cases and high data volumes.
- Ensure reliable communication between components.
- Verify message integrity to detect corrupted messages.

Popular protocols include:
- **AMQP (Advanced Message Queuing Protocol):** A messaging protocol commonly used by systems such as RabbitMQ.
- **Kafka Protocol:** A protocol designed for communication with Apache Kafka brokers.

#### 2. Retry Consumption

Sometimes a consumer cannot process a message immediately because of temporary failures or unavailable services.

A common solution is to send the failed message to a dedicated **Retry Topic**.

- The retry topic temporarily stores messages that need another processing attempt.
- Consumers can retrieve these messages later and retry processing.
- Retry limits and delays can prevent endless processing attempts.

#### 3. Historical Data Archive

Message queues may retain messages for a limited period, such as two weeks. However, some applications need to preserve historical messages for longer periods.

Old messages can be archived in high-capacity storage systems, such as:
- **HDFS (Hadoop Distributed File System)**
- **Amazon S3 (Object Storage)**

This approach reduces the storage burden on message queue brokers while keeping historical data available for future analysis or recovery.

### Final Takeaway

A distributed message queue provides reliable and scalable communication between producers and consumers. Features such as replication, consumer groups, delivery semantics, retry topics, and historical data archiving help build a robust messaging system.
