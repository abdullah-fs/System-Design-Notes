# Chapter 21: Ad Click Event Aggregation

## Introduction

Digital advertising platforms such as Facebook, YouTube, and TikTok generate billions of ad-click events.

An **Ad Click Event Aggregation System** collects, processes, and aggregates these events to provide accurate click counts and reports.

Digital advertising also uses **Real-Time Bidding (RTB)**, where advertising inventory is bought and sold in real time. RTB usually happens within a second, and accuracy is important because it affects advertisers' payments.

Aggregated click data helps advertisers:
- Measure advertisement performance.
- Adjust target audiences.
- Optimize keywords.
- Monitor advertising costs and billing.

**Example:** An advertiser runs an advertisement on YouTube and wants to know how many people clicked it, which countries generated the most clicks, and which advertisement performed best.

---

## Step 1: Understand the Problem and Establish Design Scope

### 1.1 Functional Requirements

The system must support:

1. **Ad Click Aggregation:** Calculate the number of clicks for a specific `ad_id` during the last Y minutes.
2. **Top N Ads:** Return the top 100 most-clicked advertisements every minute. The number of ads and time window should be configurable.
3. **Data Filtering:** Support filtering by:
   - IP address
   - User ID
   - Country

**Example:** An advertiser wants to know how many clicks advertisement `ad001` received in the last 30 minutes, specifically from users in the USA.

### 1.2 Non-Functional Requirements

| Requirement | Description |
|---|---|
| Correctness | Aggregated results must be accurate because they affect billing. |
| Reliability | The system must handle partial failures. |
| Deduplication | Duplicate events must not inflate click counts. |
| Delayed Events | Late-arriving events must be handled. |
| Low Latency | End-to-end aggregation latency should be a few minutes at most. |
| Scalability | The system must support billions of events. |

**Example:** If an advertisement receives 10,000 clicks, the system must not report 10,500 because some events were processed twice.

### 1.3 Back-of-the-Envelope Estimation

Assumptions:

- Daily active users (DAU): 1 billion
- Average clicks per user per day: 1
- Total advertisements: 2 million
- Average click event size: 0.1 KB
- Peak traffic: 5 times average traffic

| Metric | Estimation |
|---|---:|
| Daily ad clicks | 1 billion |
| Average QPS | 10,000 |
| Peak QPS | 50,000 |
| Storage per click | 0.1 KB |
| Daily storage | 100 GB |
| Monthly storage | 3 TB |

**Example:** If one billion users click one advertisement per day, the system must process approximately one billion click events daily.

---

## Step 2: Propose High-Level Design and Get Buy-In

### 2.1 Query API Design

The system provides two main API endpoints.

#### API 1: Aggregate Click Count

```http
GET /v1/ads/{ad_id}/aggregated_count
```

Query parameters:

| Parameter | Description |
|---|---|
| `from` | Starting minute; defaults to now - 1 minute. |
| `to` | Ending minute; defaults to now. |
| `filter` | Identifier for a filtering strategy. |

Response:

```json
{
  "ad_id": "ad001",
  "count": 1500
}
```

**Example:** Retrieve the total clicks for `ad001` between 12:00 and 12:30.

#### API 2: Return Popular Ads

```http
GET /v1/ads/popular_ads
```

Query parameters:

| Parameter | Description |
|---|---|
| `count` | Number of top advertisements to return. |
| `window` | Aggregation window in minutes. |
| `filter` | Filtering strategy identifier. |

Response:

```json
{
  "ad_ids": ["ad001", "ad003", "ad002"]
}
```

**Example:** Return the top 100 most-clicked advertisements during the last 10 minutes.

### 2.2 Data Model

The system maintains two types of data:

#### A. Raw Data

Raw data stores every individual ad-click event.

Example:

| ad_id | click_timestamp | user | IP | country |
|---|---|---|---|---|
| ad001 | 00:00:01 | user1 | 207.148.22.22 | USA |
| ad001 | 00:00:02 | user1 | 207.148.22.22 | USA |
| ad002 | 00:00:02 | user2 | 209.153.56.11 | USA |

Raw events contain complete information about individual clicks.

#### B. Aggregated Data

Aggregated data stores summarized click counts.

| ad_id | click_minute | filter_id | count |
|---|---|---|---:|
| ad001 | 202101010000 | 0012 | 2 |
| ad001 | 202101010000 | 0023 | 3 |
| ad001 | 202101010001 | 0012 | 1 |

The `filter_id` identifies predefined filtering conditions.

Example:

| filter_id | region | IP | user_id |
|---|---|---|---|
| 0012 | US | * | * |
| 0013 | * | 123.1.2.3 | * |

The `*` symbol means all values.

#### C. Most Clicked Ads Structure

To retrieve top N ads quickly, maintain another structure:

| Field | Type | Description |
|---|---|---|
| window_size | Integer | Aggregation window in minutes. |
| update_time_minute | Timestamp | Last update time at minute granularity. |
| most_clicked_ads | Array | List of popular ad IDs. |

### 2.3 Raw Data vs Aggregated Data

| Raw Data | Aggregated Data |
|---|---|
| Stores individual events. | Stores summarized counts. |
| Supports recalculation. | Supports faster queries. |
| Requires more storage. | Requires less storage. |
| Queries can be slower. | Queries are faster. |
| Preserves detailed information. | Some information is lost. |

**Why use both?**

- Raw data is useful for debugging and recalculating results.
- Aggregated data provides fast dashboard queries.
- Raw data can be stored in cold storage to reduce costs.

**Example:** A shop stores every individual purchase receipt as raw data. At the end of the day, it calculates total sales per product as aggregated data. If a calculation error occurs, receipts can be used to recalculate the totals.

### 2.4 Database Selection

Database selection depends on:
- Data structure.
- Read/write workload.
- Transaction requirements.
- Aggregation queries such as `SUM` and `COUNT`.

#### Raw Data Storage

Raw data has:
- Approximately 10,000 average writes per second.
- Approximately 50,000 peak writes per second.
- Relatively low read traffic.

Possible choices:
- Cassandra
- InfluxDB
- Amazon S3 with columnar formats such as ORC, Parquet, or Avro.

For this design, we use **Cassandra** because it supports high write throughput and horizontal scaling.

#### Aggregated Data Storage

Aggregated data has both read and write traffic:
- Aggregation services write results every minute.
- Dashboards and reports continuously query the data.

We use Cassandra for aggregated data as well.

**Example:** A shop receives thousands of purchase transactions daily. It needs a database that can accept many writes while also supporting frequent sales reports.

### 2.5 High-Level Architecture

The system uses asynchronous processing with Kafka to decouple producers and consumers.

<pre>
Ad Click Events
      |
      v
   Kafka 1
      |
      v
MapReduce Aggregation Service
      |
      v
   Kafka 2
      |
      v
   Cassandra
      |
      v
Dashboard / Advertisers
</pre>

**Kafka 1:** Stores incoming raw ad-click events.

Example:

```text
ad_id, click_timestamp, user_id, ip, country
```

**MapReduce Aggregation Service:** Processes events and calculates click counts and popular advertisements.

**Kafka 2:** Stores aggregated results, including:
- Per-minute ad click counts.
- Top N clicked advertisements per minute.

**Cassandra:** Stores aggregated results for querying.

**Example:** A restaurant receives orders from customers. Instead of making the waiter wait for the kitchen to finish each order, orders are placed in a queue. The kitchen processes them independently. Kafka works similarly by separating event producers and consumers.

### 2.6 Why Use a Second Kafka Queue?

The second message queue helps achieve end-to-end exactly-once atomic commit semantics.

It separates aggregation output from database updates and allows the system to coordinate processing and result persistence.

**Example:** A bank records a transaction in a processing queue before updating the account balance. This helps coordinate processing and avoid losing a transaction during failures.

### 2.7 MapReduce Aggregation

MapReduce is used to process large datasets in parallel.

It consists of three main stages:

#### A. Map Node

Responsibilities:
- Read data from the source.
- Filter invalid events.
- Transform and sanitize data.
- Distribute events to aggregation nodes.

Events can be distributed based on:

```text
ad_id % number_of_partitions
```

For example, with three partitions:

```text
ad001 -> Partition 1
ad002 -> Partition 2
ad003 -> Partition 0
```

Another option is to distribute advertisements across Kafka partitions and let aggregation nodes subscribe through a consumer group.

However, a dedicated mapping node provides more control over data validation and transformation.

#### B. Aggregate Node

Responsibilities:
- Receive events for assigned advertisements.
- Count clicks in memory.
- Aggregate results every minute.

Example:

```text
ad001 -> 100 clicks
ad002 -> 200 clicks
ad003 -> 150 clicks
```

#### C. Reduce Node

Responsibilities:
- Collect results from aggregation nodes.
- Combine partial results.
- Produce final aggregated output.

Example:

```text
Node 1: ad001 = 100
Node 2: ad001 = 150

Final Result: ad001 = 250
```

MapReduce converts large datasets into smaller, useful results through distributed parallel processing.

Intermediate data can be stored in memory, while nodes communicate through TCP or shared memory.

**Daily-life example:** Ten school teachers calculate marks for their respective classes. The principal combines all class results to calculate the school's overall performance. Teachers act like aggregation nodes, and the principal acts like the reduce node.

### 2.8 Use Cases

#### Use Case 1: Aggregate Click Count

Advertisements are partitioned using:

```text
ad_id % 3
```

Each aggregation node calculates the click count for its assigned advertisements.

#### Use Case 2: Top N Most-Clicked Ads

Each node maintains a **Heap Data Structure** to efficiently retrieve its local top N advertisements.

The reduce node combines these results to calculate the global top N.

Example:

```text
Node 1: ad001, ad002, ad003
Node 2: ad004, ad005, ad006
Node 3: ad007, ad008, ad009
```

The reduce node combines the candidates and returns the final top 100.

#### Use Case 3: Data Filtering — Star Schema

To support fast filtering, predefined dimensions are used to pre-aggregate data.

Example:

| ad_id | click_minute | country | count |
|---|---|---|---:|
| ad001 | 12:00 | USA | 100 |
| ad001 | 12:00 | UK | 200 |
| ad001 | 12:00 | Others | 3000 |
| ad002 | 12:00 | USA | 10 |
| ad002 | 12:00 | UK | 25 |
| ad002 | 12:00 | Others | 12 |

This technique is called **Star Schema**, commonly used in data warehouses.

Filtering fields such as country, IP, and user ID are called dimensions.

Benefits:
- Simple to understand and implement.
- Existing aggregation services can be reused.
- Queries are faster because results are pre-calculated.

Limitation:
- More dimensions create more buckets and records.
- Storage requirements increase.

**Example:** A supermarket maintains sales totals separately for each country and product category. When the manager asks for sales in the USA, the system can retrieve pre-calculated results instead of scanning every receipt.

---

## Step 3: Design Deep Dive

### 3.1 Streaming vs Batch Processing

There are three major processing models:

| Feature | Online System | Batch System | Streaming System |
|---|---|---|---|
| Responsiveness | Responds quickly to clients. | No client response required. | No client response required. |
| Input | User requests. | Finite, bounded data. | Continuous, unbounded data. |
| Output | Client responses. | Aggregated results and materialized views. | Aggregated results and materialized views. |
| Performance | Availability and latency. | Throughput. | Throughput and latency. |
| Example | Online shopping. | MapReduce. | Apache Flink. |

Our design combines streaming and batch processing.

- **Streaming:** Processes events as they arrive and generates near-real-time aggregation.
- **Batch:** Processes historical data for backup, recalculation, and reconciliation.

#### Lambda Architecture

Lambda architecture uses two separate processing paths:
1. Batch processing.
2. Stream processing.

Disadvantage:
- Two processing paths.
- Two different codebases to maintain.

#### Kappa Architecture

Kappa architecture uses one processing path and a single stream-processing engine for both real-time and historical data.

Our design follows **Kappa Architecture** because historical data is also sent through the same aggregation service.

#### Historical Recalculation Flow

When aggregation logic contains a bug:

1. Recalculation service retrieves raw data from storage.
2. A batch job sends historical events to a dedicated aggregation service.
3. The dedicated service processes the events.
4. Aggregated results are sent to Kafka 2.
5. The aggregation database is updated.

A dedicated service prevents historical recalculation from affecting real-time processing.

**Example:** A company discovers that its sales calculation formula was incorrect last week. It retrieves historical transactions and runs them through the corrected calculation logic.

### 3.2 Event Time vs Processing Time

There are two ways to assign timestamps.

**Event Time:** The time when the actual ad click occurs.

**Processing Time:** The server time when the event is processed.

| Event Time | Processing Time |
|---|---|
| More accurate event timing. | Server timestamp is more reliable. |
| Client clocks may be incorrect. | Delayed events can cause inaccurate results. |
| Requires handling late events. | Easier to implement. |

Because data accuracy is important for advertising billing, we use **Event Time**.

**Example:** A user clicks an ad at 12:00, but network delays cause the server to receive it at 12:03.

- Event Time = 12:00
- Processing Time = 12:03

Using processing time would place the click in the wrong aggregation window.

#### Watermark Technique

A watermark extends an aggregation window to allow delayed events to arrive.

- Short watermark: Lower latency but a higher chance of missing late events.
- Long watermark: Lower chance of missing events but higher latency.

A watermark cannot eliminate every late-event problem. Remaining inconsistencies can be resolved through end-of-day reconciliation.

**Example:** A teacher closes attendance at 9:00 but waits an additional five minutes for students delayed by traffic. That extra waiting period is similar to a watermark.

### 3.3 Aggregation Windows

There are four common window functions:

| Window | Description | Example |
|---|---|---|
| Tumbling Window | Fixed-size, non-overlapping windows. | Count clicks every minute. |
| Hopping Window | Fixed-size windows that move at a specified interval. | Calculate 10-minute counts every 5 minutes. |
| Sliding Window | Continuously moving time window. | Count clicks in the last 10 minutes. |
| Session Window | Groups events based on user activity and inactivity gaps. | Group clicks during one browsing session. |

Our design uses:

- **Tumbling Window:** For per-minute ad click aggregation.
- **Sliding Window:** For calculating the top N clicked advertisements over the last M minutes.

**Example:**
- Tumbling: Calculate electricity consumption separately for every hour.
- Sliding: Continuously calculate electricity consumption during the last 60 minutes.

### 3.4 Delivery Guarantees

Data accuracy is critical because aggregated results are used for billing.

There are three delivery guarantees:

| Guarantee | Description |
|---|---|
| At-most-once | An event is processed zero or one time. |
| At-least-once | An event is processed one or more times. |
| Exactly-once | The event's effect is applied exactly once. |

**At-most-once:** Events may be lost, but duplicates are avoided.

**At-least-once:** Events are not intentionally lost, but duplicates may occur.

**Exactly-once:** Prevents both event loss and duplicate effects through appropriate processing and commit coordination.

Our system requires exactly-once semantics because even a small percentage of duplicate clicks can cause significant financial discrepancies.

**Example:** If an ATM withdraws Rs. 5,000 but processes the same request twice, the customer may lose Rs. 10,000. Exactly-once processing aims to prevent the duplicate effect.

### 3.5 Data Deduplication

Duplicate events can originate from different sources.

**Client-side duplication:**
- A client resends the same event multiple times.
- Malicious users may intentionally generate duplicate clicks.
- Risk engines can help detect malicious activity.

**Server-side duplication:**
- An aggregation node crashes before acknowledging an event.
- The upstream service retries the event.
- The same Kafka offset may be processed again.

#### Handling Duplicate Events

One approach is to store the last processed Kafka offset in HDFS or S3.

However, storing the offset separately from downstream results can create consistency problems. The offset might be saved even though the result never reaches the downstream system.

A better approach is to atomically commit the offset and downstream result using a distributed transaction.

**Alternative:** If the downstream system supports idempotent operations, distributed transactions may not be necessary.

**Idempotency:** Repeating the same operation produces the same final result as performing it once.

**Example:** An online payment API receives the same payment request twice. An idempotency key ensures that the customer is charged only once.

### 3.6 Scaling the System

Our architecture has three independent components:

1. Message Queue.
2. Aggregation Service.
3. Database.

Because they are decoupled, each component can scale independently.

#### A. Scaling Kafka

- Producers can be scaled independently.
- Consumers can be scaled using consumer groups.
- Create enough partitions in advance.
- Consumer rebalancing may take time with thousands of consumers.
- Perform large rebalancing operations during off-peak hours.
- Consider geographical topic partitioning, such as:
  - `topic_na`
  - `topic_eu`

**Example:** A delivery company separates orders by geographical region so different teams can process them independently.

#### B. Scaling Aggregation Service

Two approaches:

**Horizontal Scaling:**
- Add more MapReduce nodes.
- Distribute events among additional nodes.

**Parallel Processing:**
- Use multi-threading to improve throughput.
- Use multi-processing for independent processes.
- Resource managers such as Apache YARN can allocate resources.

Adding nodes is straightforward, while resource-managed multi-processing is widely used in large-scale systems.

#### C. Scaling Cassandra

Cassandra supports horizontal scaling using **consistent hashing**.

When a new node joins:
- Data is redistributed across the cluster.
- Virtual nodes help distribute data.
- Manual sharding is not required.

**Example:** A company adds another warehouse when existing warehouses become overloaded. Inventory is redistributed across the warehouses.

### 3.7 Hotspot Problem

A hotspot occurs when one advertisement receives significantly more clicks than other advertisements.

This can overload a single aggregation node.

#### Basic Solution

1. Detect the overloaded aggregation node.
2. Request additional resources from the resource manager.
3. Split the popular ad's events into multiple groups.
4. Assign each group to a different aggregation node.
5. Collect the partial results.
6. Return the combined result to the original aggregation node.

Other advanced techniques:
- Global-Local Aggregation.
- Split Distinct Aggregation.

**Example:** A supermarket has ten checkout counters, but everyone joins the same counter. The manager distributes customers across multiple counters to prevent one counter from becoming overloaded.

### 3.8 Fault Tolerance

Aggregation nodes process events in memory. If a node crashes, its uncommitted in-memory state can be lost.

To recover:

1. Store Kafka consumer offsets.
2. Create periodic snapshots of ongoing aggregation state.
3. If a node fails, another node takes over.
4. The new node reads the latest committed Kafka offset.
5. It loads the latest snapshot.
6. Processing continues from the recovered state.

Snapshots are especially important for calculations such as top N advertisements over a moving time window.

**Example:** While writing a document, you save your progress regularly. If your computer crashes, you restore the last saved version instead of starting again.

### 3.9 Data Monitoring and Correctness

Continuous monitoring is necessary because the data affects advertising billing.

Important metrics:

| Metric | Purpose |
|---|---|
| End-to-End Latency | Measures the time taken from event generation to final aggregation. |
| Kafka Records Lag | Measures how far consumers are behind producers. |
| CPU Usage | Detects processing overload. |
| Disk Usage | Monitors storage pressure. |
| JVM Metrics | Tracks memory and Java runtime performance. |

If Kafka records lag increases suddenly, additional aggregation capacity may be required.

#### End-of-Day Reconciliation

Reconciliation is a batch job that verifies the correctness of aggregated data.

Process:

1. Read raw click data.
2. Recalculate aggregated results.
3. Compare recalculated results with the aggregation database.
4. Identify inconsistencies.
5. Correct or backfill inaccurate results.

**Example:** A shopkeeper compares the day's receipts with the recorded sales total. If the numbers do not match, the shopkeeper investigates and corrects the difference.

---

## Alternative Design

In general system design interviews, understanding architecture and trade-offs is more important than knowing every internal detail of specialized big-data tools.

An alternative design can use existing technologies:

- **Hive:** Store large volumes of raw ad-click data.
- **Elasticsearch:** Provide faster search and querying.
- **ClickHouse:** Perform analytical queries and aggregations.
- **Druid:** Support fast analytical queries on large datasets.

These tools provide an alternative to building every processing component from scratch.

**Example:** Instead of building a complete reporting engine, a company can use an existing analytical database such as ClickHouse to calculate and retrieve advertising statistics.

---

## Step 4: Wrap Up

### Final System Components

| Component | Responsibility |
|---|---|
| Kafka 1 | Stores incoming ad-click events. |
| Map Node | Reads, filters, transforms, and distributes events. |
| Aggregate Nodes | Calculate per-ad click counts. |
| Reduce Node | Combines partial aggregation results. |
| Kafka 2 | Stores aggregated results and supports coordinated processing. |
| Cassandra | Stores raw and aggregated data. |
| Recalculation Service | Reprocesses historical raw events. |
| Monitoring System | Tracks latency, Kafka lag, and system resources. |
| Reconciliation Job | Verifies aggregation correctness. |

### Key Design Decisions

1. Use Kafka to decouple producers and consumers.
2. Use MapReduce for distributed event aggregation.
3. Maintain both raw and aggregated data.
4. Use Cassandra for high-throughput storage.
5. Use Star Schema for fast filtering.
6. Use Kappa Architecture for streaming and historical reprocessing.
7. Use Event Time and Watermarks to handle delayed events.
8. Use Tumbling and Sliding Windows for aggregation.
9. Use exactly-once semantics and deduplication to protect billing accuracy.
10. Scale Kafka, aggregation nodes, and databases independently.
11. Handle hotspots by distributing popular advertisement events.
12. Use snapshots and Kafka offsets for fault recovery.
13. Monitor system health and perform daily reconciliation.

### Important Technologies to Explore

- **Apache Kafka:** Distributed event streaming and message queues.
- **Apache Spark:** Distributed data processing and batch computation.
- **Apache Flink:** Stateful stream processing and event-time aggregation.
- **Apache Cassandra:** Distributed NoSQL database.
- **Apache YARN:** Cluster resource management.
- **ClickHouse:** Analytical database for large datasets.
- **Elasticsearch:** Search and analytics engine.

### Final Takeaway

Ad Click Event Aggregation is a large-scale Big Data Processing System.

Its main challenge is not simply counting clicks. It must process billions of events while ensuring:

- Accurate aggregation.
- Low latency.
- No duplicate effects.
- Recovery from failures.
- Independent scalability.
- Reliable billing and reporting.
The most important concepts from this chapter are **Kafka, MapReduce, Stream Processing, Event Time, Watermarks, Aggregation Windows, Exactly-Once Processing, Fault Tolerance, and Reconciliation**.
