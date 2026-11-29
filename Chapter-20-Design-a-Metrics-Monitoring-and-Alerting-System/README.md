# Chapter 20: Metrics Monitoring and Alerting System

## Introduction

A **Metrics Monitoring and Alerting System** is designed to collect, store, analyze, and visualize system metrics. It plays a critical role in maintaining high availability, reliability, and performance.

The system helps engineers monitor application health, identify potential issues, and receive alerts when predefined conditions are met.

### Key Responsibilities

- **Metrics Collection:** Collects performance data such as CPU usage, memory usage, response time, and error rates.
- **Monitoring:** Continuously analyzes metrics to track system health and performance.
- **Visualization:** Displays metrics through dashboards and graphs.
- **Alerting:** Sends notifications to engineers when metrics exceed predefined thresholds or unusual behavior is detected.

### Examples

- High CPU or memory usage.
- Increased API response time.
- Server downtime.
- High application error rates.

Popular monitoring tools include **Prometheus, Grafana, and Datadog**.



## Step 1: Understand the Problem and Establish Design Scope

Before designing a metrics monitoring system, we must clearly define its scope and requirements. Metrics monitoring, log aggregation, and distributed tracing are different use cases and should be considered separately.

### 1. Problem Scope and Clarifications

The following questions help establish the system requirements:

**1. Who are we building the system for?**
- The system is designed for internal use within a large tech company.
- It is not a SaaS monitoring platform like Datadog.

**2. Which metrics should we collect?**

We focus on operational infrastructure metrics, including:
- CPU load
- Memory usage
- Data disk space
- Requests per second (RPS)

Business metrics are out of scope.

**3. What is the infrastructure scale?**
- 100 million daily active users (DAU).
- 1,000 server pools.
- 100 machines per pool.
- Approximately 100 metrics per machine.

Total metrics:

\[
1000 \times 100 \times 100 = 10,000,000
\]

The system needs to monitor approximately **10 million metrics**.

**4. How long should we retain the data?**

The system should retain metrics for one year using different data resolutions.

**5. Can we reduce data resolution for long-term storage?**

Yes. The retention policy is:
- First 7 days: Raw metrics.
- Next 30 days: 1-minute resolution.
- Remaining period up to 1 year: 1-hour resolution.

**6. Which alert channels should be supported?**
- Email
- Phone
- PagerDuty
- Webhooks

**7. Do we need to collect logs?**

No. Error logs and access logs are not included.

**8. Do we need distributed tracing?**

No. Distributed system tracing is also out of scope.

### 2. High-Level Requirements and Assumptions

The system will monitor large-scale infrastructure with the following assumptions:

| Requirement | Value |
|---|---:|
| Daily Active Users | 100 million |
| Server Pools | 1,000 |
| Machines per Pool | 100 |
| Metrics per Machine | ~100 |
| Total Metrics | ~10 million |
| Data Retention | 1 year |

**Types of metrics to monitor:**
- CPU load
- Request count
- Memory usage
- Message count in message queues
- Disk space usage

### 3. Data Retention Policy

To optimize storage usage, older metrics are aggregated into lower-resolution data.

| Data Age | Storage Resolution |
|---|---|
| First 7 days | Raw metrics |
| Next 30 days | 1-minute resolution |
| Remaining period up to 1 year | 1-hour resolution |

This process is known as **Downsampling or Rollup**. It reduces storage requirements while preserving historical trends for long-term analysis.

### 4. Non-Functional Requirements

**1. Scalability**
- The system should handle millions of metrics.
- It should scale as the number of machines, metrics, and alerts increases.

**2. Low Latency**
- Dashboard queries should return results quickly.
- Alert evaluation should happen with minimal delay.

**3. Reliability**
- The system should be highly reliable.
- Critical metrics and alerts should not be missed.

**4. Flexibility**
- The system should support integration with new technologies and monitoring tools in the future.

### 5. Out of Scope

**Log Monitoring**

Collecting and analyzing application logs, such as error logs and access logs, is not part of this system. The **ELK Stack** is a popular solution for log monitoring.

**Distributed System Tracing**

Distributed tracing tracks the lifecycle of a request as it travels through multiple services.

For example:

`API Gateway → Order Service → Payment Service → Database`

Tracking the complete request journey across these services is outside the scope of this design.



## Step 2: Propose High-Level Design and Get Buy-In

### 1. Fundamentals

A metrics monitoring and alerting system consists of five core components:

1. **Data Collection:** Collects metrics from different sources.
2. **Data Transmission:** Transfers collected metrics from their sources to the monitoring system.
3. **Data Storage:** Organizes and stores incoming metrics data.
4. **Alerting:** Analyzes incoming data, detects anomalies, and generates alerts.
5. **Visualization:** Presents metrics through graphs, charts, and dashboards.

### 2. Data Model

Metrics data is usually recorded as **Time-Series Data**, which consists of a sequence of values associated with timestamps.

A time series is identified by:
- **Metric Name:** The name of the metric being monitored, such as `CPU.load`.
- **Labels (Tags):** Additional metadata used to identify and filter metrics, such as host and region.
- **Timestamp:** The time when the metric was recorded.
- **Value:** The actual metric measurement.

#### Example 1: CPU Load on a Specific Server

Question: What is the CPU load on production server instance `i631` at 20:00?

The required time-series data can be identified using the metric name, labels, and timestamp.

#### Example 2: Average CPU Load Across Web Servers

Question: What is the average CPU load across all web servers in the `us-west` region over the last 10 minutes?

Example data:

```text
CPU.load host=webserver01,region=us-west 1613707265 50
CPU.load host=webserver01,region=us-west 1613707265 62
CPU.load host=webserver02,region=us-west 1613707265 43
CPU.load host=webserver02,region=us-west 1613707265 53
```

The average CPU load can be calculated by averaging the values in the last column of the matching records.

This format is called **Line Protocol** and is used by popular monitoring systems such as Prometheus and OpenTSDB.

#### Time-Series Visualization

Time-series data can be visualized using a graph:

- **X-axis:** Represents time.
- **Y-axis:** Represents the metric value being queried, such as CPU load.

#### Data Access Pattern

Metrics monitoring systems generally have a **write-heavy workload** because they continuously collect large amounts of metrics.

Reads are less frequent but can occur in bursts, especially during ongoing incidents when engineers investigate system problems.

### 3. Time-Series Database

The data storage system is the heart of a metrics monitoring system.

Using a general-purpose database is not recommended for this use case, although it may achieve good scalability with expert-level tuning.

NoSQL databases can also work in theory, but designing a scalable schema for efficiently storing and querying time-series data can be challenging.

Specialized time-series databases are designed to handle large volumes of time-based data and provide custom query interfaces for efficient analysis.

#### Popular Time-Series Databases

- **OpenTSDB:** A distributed time-series database built on Hadoop and HBase. It can be difficult to adopt without existing Hadoop infrastructure.
- **MetricsDB:** Used by Twitter.
- **Amazon Timestream:** Amazon's time-series database service.
- **InfluxDB:** A popular database designed for storing and querying large volumes of time-series data.
- **Prometheus:** A popular monitoring system with a built-in time-series database.

InfluxDB and Prometheus use a combination of in-memory caching and on-disk storage.

For example, InfluxDB can support more than 250,000 writes per second when provisioned with 8 CPU cores and 32 GB of RAM.

For system design interviews, understanding the concept of time-series data and knowing popular time-series databases such as InfluxDB is generally sufficient. Deep knowledge of their internal implementation is not usually required unless specifically relevant.

#### Label-Based Aggregation and Cardinality

One important feature of time-series databases is their ability to efficiently aggregate and analyze large amounts of data using labels.

For example, we can calculate the average CPU load of all servers in the `us-west` region by filtering metrics using the `region` label.

**Cardinality** refers to the number of unique combinations of labels and their values.

It is important to keep label cardinality low. Using too many unique labels can increase indexing and storage costs and negatively affect query performance.

### 4. High-Level Design

The high-level architecture consists of the following components:

#### 1. Metrics Source
Sources generate metrics that need to be monitored.

Examples:
- Application servers
- SQL databases
- Message queues

#### 2. Metrics Collector
- Collects metrics from different sources.
- Sends the collected metrics to the time-series database.

#### 3. Time-Series Database
- Stores metrics as time-series data.
- Provides a specialized query interface for analyzing large amounts of metrics.

#### 4. Query Service
- Makes it easier to query and retrieve metrics from the time-series database.
- Can be replaced by the database's built-in query interface if it is sufficiently powerful.

#### 5. Alerting System
- Analyzes metrics and detects predefined conditions or anomalies.
- Sends alert notifications to different destinations, such as email, phone, PagerDuty, and webhooks.

#### 6. Visualization System
- Presents metrics through graphs, charts, and dashboards.
- Helps engineers understand system performance and investigate issues.

### Key Takeaways

- Metrics are stored as time-series data containing metric names, labels, timestamps, and values.
- Monitoring systems are write-heavy, with occasional bursts of read queries.
- Specialized time-series databases are better suited for this workload.
- InfluxDB and Prometheus are popular choices.
- Label cardinality should be kept low for efficient storage and querying.
- The main architecture consists of metrics sources, collectors, a time-series database, a query service, an alerting system, and a visualization system.



## Step 3: Design Deep Dive

This section explores the key components of the metrics monitoring system, focusing on metrics collection, data transmission, aggregation, querying, storage, alerting, and visualization.

### 1. Metrics Collection

Metrics collection gathers operational metrics from different services and infrastructure components.

Occasional data loss is acceptable for metrics collection, so clients can use a **fire-and-forget** approach without waiting for acknowledgments.

There are two approaches to metrics collection:

#### A. Pull Model

In the pull model, the metrics collector actively fetches metrics from application servers through predefined HTTP endpoints, such as `/metrics`.

**Service Discovery**

The collector needs an up-to-date list of services and their metrics endpoints. Services can be registered using service discovery systems such as ZooKeeper or etcd.

Service discovery maintains configuration information, including:
- Metrics collection intervals.
- Server IP addresses and endpoints.
- Request timeouts.
- Retry parameters.

**Metrics Collection Flow:**

1. The metrics collector retrieves configuration metadata from service discovery.
2. It fetches metrics from predefined HTTP endpoints.
3. Application client libraries expose metrics through endpoints such as `/metrics`.
4. The collector periodically checks for endpoint configuration changes or registers for change notifications.

**Scaling Pull Collectors**

A single collector is insufficient for large-scale infrastructure. Multiple collector instances are required.

To prevent multiple collectors from collecting the same metrics, we can use **Consistent Hashing**.

Collectors and servers are placed on a consistent hash ring, and each collector is assigned a specific set of servers.

#### B. Push Model

In the push model, services proactively send their metrics to the metrics collector.

Typically, a collection agent is installed alongside each service instance.

**Metrics Collection Flow:**

1. The agent collects metrics from the local server.
2. It can aggregate metrics before transmission.
3. The agent pushes metrics to the metrics collector.

**Advantages:**
- Metrics can be aggregated before transmission, reducing the volume of data processed by collectors.
- Suitable for short-lived jobs.
- Works well with complex network and firewall configurations.

**Challenges:**
- Collectors may reject requests when overloaded.
- Requires load balancing and auto-scaling to handle incoming traffic.

#### Pull vs Push Comparison

| Factor | Pull Model | Push Model |
|---|---|---|
| Debugging | Easy to inspect `/metrics` endpoints | Missing metrics may be caused by network issues |
| Health Checks | Detects unavailable application servers | Cannot easily distinguish server failure from network failure |
| Short-lived Jobs | Jobs may finish before collection | Suitable for short-lived jobs |
| Network Setup | Requires reachable metrics endpoints | Works well with load balancers and auto-scaling |
| Performance | Typically uses TCP | Typically uses UDP for lower-latency transport |
| Data Authenticity | Collectors fetch from predefined trusted servers | Requires authentication or server whitelisting |

**Examples:**
- Prometheus uses a pull architecture.
- Amazon CloudWatch and Graphite use a push architecture.

There is no universally better approach. Large organizations may need to support both models depending on their infrastructure and requirements.

### 2. Scale the Metrics Transmission Pipeline

Metrics collectors are deployed in an **auto-scaling group**, regardless of whether the pull or push model is used.

However, if the time-series database becomes unavailable, incoming metrics may be lost.

To improve reliability, we can introduce a queuing mechanism using **Apache Kafka**.

**Data Flow:**

1. Metrics collectors publish collected metrics to Kafka.
2. Kafka temporarily stores the incoming metrics.
3. Consumer services or stream-processing systems process the data.
4. Processed metrics are written to the time-series database.

Popular stream-processing technologies include:
- Apache Storm
- Apache Flink
- Apache Spark

**Advantages of Kafka:**

- Provides a highly reliable and scalable distributed messaging platform.
- Decouples metrics collection from data processing.
- Retains metrics when the time-series database is temporarily unavailable.
- Supports parallel processing through partitions.

Kafka can be partitioned by metric names so consumers can process and aggregate related metrics together. Further partitioning by labels or tags can improve scalability.

Metrics can also be categorized and prioritized to ensure important metrics are processed first.

**Disadvantage:**

Kafka introduces additional maintenance and operational complexity.

An alternative is to use a large-scale ingestion system such as **Gorilla**, which can provide scalable metrics ingestion without requiring Kafka for queuing.

### 3. Where Aggregations Can Happen

Metrics aggregation can happen at three different stages:

#### A. Collection Agent

Aggregation happens on the client side before metrics are transmitted.

For example, an agent collects a counter for one minute and sends the aggregated result to the metrics collector.

This supports simple aggregation logic and reduces transmitted data.

#### B. Ingestion Pipeline

Aggregation happens before metrics are written to the database.

A stream-processing engine such as Apache Flink can perform this operation.

- Reduces database write volume.
- Reduces storage requirements.
- Raw data precision may be lost because aggregated values are stored instead of original measurements.

#### C. Query Side

Aggregation happens when the visualization system executes a query.

- Preserves raw metrics in storage.
- Provides flexibility for different aggregation requirements.
- Queries may become slower because large amounts of data need to be processed.

### 4. Query Service

A separate query service decouples the visualization and alerting systems from the time-series database.

This provides flexibility because the database can be replaced without requiring major changes to client systems.

**Caching Layer**

A cache can be introduced between the query service and time-series database to reduce database load and improve query performance.

However, a separate query service and cache are not always necessary.

Most time-series databases provide powerful query interfaces and integrations for visualization and alerting systems. With a well-chosen database, its built-in query interface may be sufficient.

#### Query Languages

Most time-series databases do not rely on traditional SQL because SQL is not always efficient for complex time-series operations.

For example, calculating an exponential moving average requires processing values over time.

InfluxDB provides **Flux**, a query language designed for time-series operations.

Example:

```text
from(db:"telegraf")
  |> range(start:-1h)
  |> filter(fn: (r) => r._measurement == "foo")
  |> exponentialMovingAverage(size:-10s)
```

This query:
- Reads data from the `telegraf` database.
- Retrieves data from the last hour.
- Filters records for the `foo` measurement.
- Calculates an exponential moving average.

### 5. Storage Layer

Choosing the right time-series database is critical for system performance.

Research published by Facebook found that approximately 85% of queries to its operational store accessed data from the past 26 hours.

This suggests that optimizing access to recent metrics can significantly improve performance.

InfluxDB is one option that can take advantage of time-based access patterns.

Regardless of the selected database, several storage optimizations can be applied.

#### A. Data Encoding and Compression

Compression reduces storage requirements by representing metrics data more efficiently.

Good time-series databases usually provide built-in encoding and compression mechanisms.

#### B. Delta Encoding

Instead of storing complete timestamps for every data point, we can store timestamp differences (deltas).

This reduces the amount of data required to represent timestamps.

Double-delta encoding can further reduce timestamp storage overhead.

#### C. Downsampling

Downsampling converts high-resolution metrics into lower-resolution data to reduce storage usage.

Example retention policy:

| Retention Period | Data Resolution |
|---|---|
| 7 days | Raw metrics |
| 30 days | 1-minute resolution |
| 1 year | 1-hour resolution |

**Example: Original 10-Second Resolution**

| Metric | Timestamp | Hostname | Value |
|---|---|---|---:|
| CPU | 19:00:00 | host-a | 10 |
| CPU | 19:00:10 | host-a | 16 |
| CPU | 19:00:20 | host-a | 20 |
| CPU | 19:00:30 | host-a | 30 |
| CPU | 19:00:40 | host-a | 20 |
| CPU | 19:00:50 | host-a | 30 |

**After Downsampling to 30-Second Resolution**

| Metric | Timestamp | Hostname | Average Value |
|---|---|---|---:|
| CPU | 19:00:00 | host-a | 19 |
| CPU | 19:00:30 | host-a | 25 |

Downsampling reduces storage requirements while preserving useful historical trends.

The downsampling rules can be configurable based on retention requirements.

#### D. Cold Storage

Old metrics that are rarely accessed can be moved to cold storage.

Cold storage provides a much lower storage cost compared to frequently accessed storage.

### 6. Alerting System

The alerting system analyzes incoming metrics and generates alerts when predefined conditions are met.

Alert configurations are typically stored in YAML format and loaded into cache servers.

**Example Alert Configuration:**

```yaml
- name: instance_down
  rules:
    - alert: instance_down
      expr: up == 0
      for: 5m
      labels:
        severity: page
```

This rule triggers an alert when an instance remains unreachable for more than five minutes.

#### Alert Manager

The alert manager performs the following operations:

1. Fetches alert configurations from cache.
2. Periodically queries the query service to evaluate alert rules.
3. Generates an alert event when a rule is satisfied.
4. Filters, merges, and deduplicates alerts.
5. Controls access to alert-management operations.
6. Retries notification delivery to ensure at-least-once delivery.

**Alert Deduplication**

If the same alert is triggered multiple times for a single instance, the alert manager can generate only one alert event instead of sending repeated notifications.

**Alert Store**

A key-value database such as Cassandra can store the state of alerts.

It helps track alert states and supports reliable notification delivery.

**Alert Delivery Flow:**

1. The alert manager generates an alert event.
2. The event is published to Kafka.
3. Alert consumers retrieve events from Kafka.
4. Consumers send notifications through different channels.

Supported notification channels include:
- Email
- Text messages (SMS)
- PagerDuty
- Webhooks

In real-world systems, many off-the-shelf alerting solutions are available, so building a custom alerting system is often difficult to justify.

### 7. Visualization System

The visualization system displays metrics and alerts over selected time periods through graphs, charts, and dashboards.

It helps engineers:
- Monitor infrastructure performance.
- Analyze historical metrics.
- Identify unusual patterns.
- Investigate ongoing incidents.

**Grafana** is a popular visualization platform that provides ready-made dashboards and integrations with time-series databases.

Building a high-quality visualization system from scratch is complex. Therefore, using an existing solution such as Grafana is generally preferable.

### Key Takeaways

- Metrics collection supports both pull and push architectures.
- Consistent hashing distributes metrics collection across multiple collectors.
- Kafka provides reliable buffering and decouples collection from processing.
- Aggregation can happen at the collection agent, ingestion pipeline, or query side.
- Query services and caching improve flexibility and performance when needed.
- Compression, delta encoding, downsampling, and cold storage optimize the storage layer.
- Alert managers evaluate rules, deduplicate alerts, and ensure reliable notification delivery.
- Grafana is a popular off-the-shelf solution for metrics visualization.



## Step 4: Wrap Up

We have successfully designed a scalable **Metrics Monitoring and Alerting System** that collects, processes, stores, analyzes, and visualizes operational metrics.

### Final Design Components

1. **Metrics Sources:** Application servers, databases, and message queues generate operational metrics.

2. **Metrics Collectors:** Collect metrics using pull or push models. Multiple collector instances are deployed to handle large-scale infrastructure.

3. **Service Discovery:** ZooKeeper or etcd maintains service endpoints and collection configurations for pull-based metrics collection.

4. **Kafka:** Acts as a reliable message queue between metrics collection and processing, preventing data loss during temporary database failures.

5. **Stream Processing:** Apache Flink, Spark, or Storm processes incoming metrics and performs aggregation before storing them.

6. **Time-Series Database:** InfluxDB or Prometheus stores metrics as time-series data and supports efficient querying and analysis.

7. **Query Service:** Retrieves and aggregates metrics for visualization and alert evaluation. A caching layer can reduce database load.

8. **Alerting System:** Evaluates predefined alert rules, filters and deduplicates alerts, and manages notification delivery.

9. **Alert Store:** A key-value database such as Cassandra stores alert states and supports reliable notification handling.

10. **Alert Consumers:** Consume alert events from Kafka and deliver notifications through email, SMS, PagerDuty, and webhooks.

11. **Visualization System:** Grafana displays metrics and alerts through dashboards, graphs, and charts.

### Key Design Decisions

- Support both **Pull and Push** models for metrics collection.
- Use **Consistent Hashing** to distribute collection responsibilities across collectors.
- Use **Kafka** to decouple metrics collection from processing and improve reliability.
- Use **Stream Processing** for aggregation when required.
- Use specialized **Time-Series Databases** for efficient metrics storage and querying.
- Apply compression, downsampling, and cold storage to optimize storage costs.
- Use an alert manager with deduplication and retry mechanisms for reliable notifications.
- Prefer **Grafana** instead of building a custom visualization system.

### Conclusion

The final architecture provides a scalable and reliable way to monitor large-scale infrastructure. It supports efficient metrics collection, reliable data transmission, optimized storage, fast querying, automated alerting, and real-time visualization.
