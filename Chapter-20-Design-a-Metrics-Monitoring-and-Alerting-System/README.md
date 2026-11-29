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
