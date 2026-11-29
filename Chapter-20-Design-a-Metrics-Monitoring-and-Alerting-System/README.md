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
