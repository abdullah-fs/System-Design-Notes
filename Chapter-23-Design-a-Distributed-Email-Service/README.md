# Chapter 23: Design a Distributed Email Service

## 1. Introduction

In this chapter, we design a distributed email service similar to Gmail or Outlook.

A distributed email service allows billions of users to send, receive, store, search, and manage emails reliably.

At large scale, a traditional mail server is not sufficient because it can become a bottleneck in terms of storage, disk I/O, availability, and processing capacity.

### Goals

- Support billions of users.
- Send and receive emails reliably.
- Store email metadata and attachments.
- Support email search and filtering.
- Prevent spam and malicious emails.
- Scale horizontally.
- Avoid data loss and single points of failure.

---

## 2. Functional Requirements

### Core Features

1. Send emails to one or multiple recipients.
2. Receive emails from other users.
3. Fetch emails from folders.
4. Create and manage folders.
5. Search emails by sender, recipient, subject, or content.
6. Filter read and unread emails.
7. Support email attachments.
8. Protect users from spam and viruses.

Authentication is assumed to be handled separately in this design.

### Example

Alice sends an email to Bob:

- Alice writes an email.
- The system validates and processes it.
- The email is delivered to Bob's mail server.
- Bob receives a notification.
- Bob opens the email and marks it as read.

---

## 3. Non-Functional Requirements

| Requirement | Description |
|---|---|
| Reliability | Emails must not be lost |
| Availability | The system should remain available during failures |
| Scalability | Support increasing users and email traffic |
| Consistency | Email updates should be consistent |
| Flexibility | New features should be easy to add |
| Security | Protect emails, attachments, and user data |

### Reliability vs Availability

Reliability means the system correctly stores and delivers emails.

Availability means users can access the service when they need it.

For example, if a server fails after receiving an email, another server should be able to process the email without losing it.

---

## 4. Back-of-the-Envelope Estimation

Assume:

- 1 billion users
- Each user sends 10 emails per day
- Each user receives 40 emails per day
- Average email metadata size: 50 KB
- 20% of emails contain attachments
- Average attachment size: 500 KB

### Email Sending QPS

Total emails sent per day:

1 billion × 10 = 10 billion emails/day

Average sending QPS:

10 billion / 86,400 ≈ 115,740 emails/second

For a simplified estimate, we can use approximately 100,000 emails/second.

### Metadata Storage

Total received emails per day:

1 billion × 40 = 40 billion emails/day

Daily metadata storage:

40 billion × 50 KB = 2 PB/day

Yearly metadata storage:

2 PB × 365 = 730 PB/year

### Attachment Storage

20% of 40 billion emails contain attachments:

8 billion attachments/day

Daily attachment storage:

8 billion × 500 KB = 4 PB/day

Yearly attachment storage:

4 PB × 365 = 1,460 PB/year

These estimates exclude replication, indexes, backups, and storage overhead.

**Key takeaway:** Attachments consume significantly more storage than email metadata, so they should be stored separately.

---

## 5. Email Protocols

### SMTP — Simple Mail Transfer Protocol

SMTP is used to send emails from clients to mail servers and between mail servers.

Example:

Alice's Outlook server uses SMTP to transfer an email to Bob's Gmail server.

### POP — Post Office Protocol

POP is used to download emails from a remote mail server to a local client.

Traditional POP behavior downloads emails and may remove them from the server, depending on configuration.

### IMAP — Internet Message Access Protocol

IMAP allows clients to access and manage emails stored on the remote mail server.

Emails remain on the server and can be synchronized across multiple devices.

Example:

Bob reads an email on his laptop. The read status can synchronize with his phone through IMAP.

### HTTPS

HTTPS is commonly used by webmail applications to communicate with email service APIs.

Example:

A browser sends an HTTP request to fetch Bob's inbox.

### MX Records

A DNS Mail Exchange (MX) record identifies the mail servers responsible for receiving emails for a domain.

Example:

When Alice sends an email to `bob@gmail.com`, her mail server queries DNS for Gmail's MX records to find the destination mail server.

---

## 6. Traditional Mail Server Architecture

Traditional mail servers often store emails as individual files on a local filesystem.

### Limitations

- Disk I/O becomes a bottleneck.
- A single server has limited storage capacity.
- Server failure can make emails unavailable.
- Local storage creates a single point of failure.
- Scaling to billions of users becomes difficult.

### Example

If millions of users access emails stored on one server, disk operations may become overloaded.

If that server fails, users may lose access to their emails until the server is recovered.

**Solution:** Use distributed storage, replication, queues, and independently scalable services.

---

## 7. Distributed Mail Server Architecture

A distributed email service consists of multiple services that work together.

### Main Components

| Component | Responsibility |
|---|---|
| Load Balancer | Distributes incoming requests |
| Web Servers | Handle email APIs |
| SMTP Servers | Send and receive emails |
| Message Queue | Buffer email processing tasks |
| Processing Workers | Validate and process emails |
| Metadata Database | Store email information |
| Object Storage | Store attachments |
| Redis Cache | Cache recent emails |
| Search Engine | Support email search |
| Real-Time Servers | Notify online users |

### Architecture Overview

```text
                   Email Client
                 Web / Mobile App
                        |
                        v
                  Load Balancer
                        |
                        v
                   Web Servers
                        |
             +----------+----------+
             |                     |
             v                     v
       Metadata DB            Message Queue
                                   |
                                   v
                            SMTP Workers
                                   |
                                   v
                         Recipient Mail Server
```

Supporting services:

```text
Metadata DB
Object Storage
Redis Cache
Search Engine
WebSocket Servers
```

Each component can be scaled independently according to its workload.

---

## 8. Email Service APIs

For web-based email clients, REST APIs over HTTP can be used.

### Send Email

```http
POST /v1/messages
```

Example request:

```json
{
  "to": ["bob@gmail.com"],
  "cc": [],
  "bcc": [],
  "subject": "Project Update",
  "body": "The project is completed."
}
```

The API accepts the email and starts the sending workflow.

### Get Folders

```http
GET /v1/folders
```

Returns folders belonging to the user.

Example:

```json
[
  {
    "id": "folder_1",
    "name": "Inbox",
    "user_id": "user_101"
  },
  {
    "id": "folder_2",
    "name": "Sent",
    "user_id": "user_101"
  }
]
```

### Get Emails in a Folder

```http
GET /v1/folders/{folder_id}/messages?limit=20&cursor=abc
```

Returns emails with pagination.

### Get a Specific Email

```http
GET /v1/messages/{message_id}
```

Example response:

```json
{
  "user_id": "user_101",
  "from": {
    "name": "Alice",
    "email": "alice@example.com"
  },
  "to": [
    {
      "name": "Bob",
      "email": "bob@gmail.com"
    }
  ],
  "subject": "Project Update",
  "body": "The project is completed.",
  "is_read": false
}
```

---

## 9. Email Sending Flow

### Step-by-Step

1. User writes an email and presses Send.
2. Request reaches the load balancer.
3. Load balancer applies rate limiting.
4. Web server validates the email.
5. Spam and policy checks are performed.
6. Attachment is uploaded to object storage.
7. Email metadata or processing reference is added to the outgoing queue.
8. SMTP workers consume messages from the queue.
9. Workers perform additional spam and virus checks.
10. Workers query DNS MX records for the recipient's domain.
11. Email is delivered to the recipient's mail server.
12. Email is stored in the sender's Sent folder.

### Example

Alice sends an email with a PDF attachment to Bob.

```text
Alice
  |
  v
Web Server
  |
  +----> Upload PDF to Object Storage
  |
  v
Outgoing Queue
  |
  v
SMTP Worker
  |
  v
Bob's Mail Server
```

The queue stores the email task, while the attachment is stored separately.

---

## 10. Message Queue and Retry Mechanism

Message queues decouple email submission from actual delivery.

### Why Use a Queue?

- Handle traffic spikes.
- Prevent web servers from waiting for SMTP delivery.
- Retry failed deliveries.
- Scale workers independently.
- Improve fault tolerance.

### Example

Suppose Alice sends an email while Bob's mail server is temporarily unavailable.

Instead of losing the email:

1. The SMTP worker attempts delivery.
2. Delivery fails.
3. The message remains queued.
4. The worker retries later.

### Exponential Backoff

Retry delay increases after each failure.

Example:

```text
Attempt 1: Immediately
Attempt 2: After 1 second
Attempt 3: After 2 seconds
Attempt 4: After 4 seconds
Attempt 5: After 8 seconds
```

This prevents overwhelming an unavailable destination server.

### Queue Monitoring

Monitor:

- Queue length
- Oldest message age
- Delivery failure rate
- Retry count
- Worker processing rate

A growing queue may indicate:

- Recipient mail servers are unavailable.
- There are insufficient workers.
- Workers are failing.
- Traffic is higher than expected.

### Dead Letter Queue

Messages that repeatedly fail can be moved to a dead letter queue for investigation.

This prevents permanently failing messages from blocking normal processing.

---

## 11. Email Receiving Flow

### Step-by-Step

1. Incoming email reaches the SMTP load balancer.
2. Load balancer distributes the email to SMTP servers.
3. SMTP servers validate the recipient and acceptance policy.
4. Invalid recipients are rejected.
5. Email passes spam and virus checks.
6. Large attachments are stored in object storage.
7. Email metadata is stored in the database.
8. Cache and search index are updated.
9. Real-time servers notify online users.
10. Offline users fetch emails later through the HTTP API.

### Example

Bob is offline when Alice sends him an email.

The email is stored in Bob's mailbox. When Bob opens Gmail, the API fetches the email from the database and displays it.

---

## 12. Metadata Database Design

Email metadata includes:

- Email ID
- User ID
- Sender
- Recipients
- Subject
- Body
- Timestamp
- Read/unread status
- Folder ID
- Attachment references

### Database Characteristics

Email metadata has several important characteristics:

1. Headers are small and frequently accessed.
2. Email bodies vary in size.
3. Most operations are user-specific.
4. Recent emails are accessed more frequently.
5. Data loss is unacceptable.
6. The system requires high availability and fault tolerance.

### Database Options

#### Relational Database

Advantages:

- Strong consistency
- Rich query support
- Indexes
- Transactions

Limitations:

- Large-scale write throughput can be challenging.
- Very large datasets may require complex sharding.

#### Distributed Object Storage

Advantages:

- Highly scalable
- Suitable for large files
- Cost-effective storage

Limitations:

- Not suitable for frequent metadata queries.
- Searching and updating read status are inefficient.

#### NoSQL Database

A distributed NoSQL database such as Cassandra or Bigtable can support high write throughput and horizontal scaling.

The database should support:

- Large values
- Strong consistency where required
- Low disk I/O
- High availability
- Fault tolerance
- Incremental backups

---

## 13. Partitioning and Data Modeling

### Partition Key

Use `user_id` as the partition key.

This groups a user's emails together logically and allows efficient user-specific queries.

Example:

```text
Partition: user_101

  email_001
  email_002
  email_003
```

### Clustering Key

A clustering key determines how records are ordered within a partition.

A time-based email ID can help sort emails by creation time.

Example:

```text
Partition Key: user_id
Clustering Key: email_id
```

Emails can be retrieved in chronological order.

### Trade-off

User-based partitioning simplifies most email operations because they are isolated to a single user.

However, very large or highly active users may create hot or oversized partitions. Production systems may need bucketing or additional partitioning strategies.

---

## 14. Denormalization: Read and Unread Emails

In some NoSQL databases, filtering by a non-key field is inefficient or unsupported.

For example, querying all unread emails using only:

```text
user_id = 101
is_read = false
```

may require scanning many records.

### Solution

Maintain separate query-oriented tables:

```text
Emails
ReadEmails
UnreadEmails
```

When an email is marked as read:

1. Remove it from the unread table.
2. Add it to the read table.
3. Update its read status in the main email record.

### Example

Bob has 10,000 emails but only 50 unread emails.

A separate unread table allows the system to fetch those 50 emails directly instead of scanning all 10,000.

### Trade-off

Denormalization improves read performance but increases storage and write complexity.

All duplicated records must be updated consistently.

---

## 15. Conversation Threads

Emails can be grouped into conversations using standard email headers.

Important headers:

- `Message-Id`
- `In-Reply-To`
- `References`

Example:

```json
{
  "Message-Id": "<message_123@example.com>",
  "In-Reply-To": "<message_100@example.com>",
  "References": [
    "<message_100@example.com>"
  ]
}
```

### How It Works

When Bob replies to Alice:

- Bob's email gets a new Message-Id.
- In-Reply-To references Alice's email.
- References contains previous messages in the conversation.

The email client uses these headers to reconstruct the thread.

---

## 16. Attachment Storage

Attachments should be stored separately from email metadata.

### Why Object Storage?

- Handles large files efficiently.
- Scales independently from the metadata database.
- Supports durable storage.
- Reduces database I/O.
- Allows direct or controlled file retrieval.

### Example

```text
Email Metadata:
  email_id: email_123
  subject: Assignment
  attachment_key: attachments/file_001.pdf
```

The metadata database stores the attachment reference.

The actual PDF is stored in object storage.

### Attachment Deduplication

If multiple users send the same attachment, the system can avoid storing duplicate copies.

A content hash can identify identical files.

Example:

```text
File A -> hash_abc
File B -> hash_abc
```

Both emails can reference the same stored object.

This reduces storage consumption.

---

## 17. Email Deliverability

Sending an email does not guarantee that it reaches the recipient's inbox.

Large email providers use spam protection and reputation systems.

### Dedicated IP Addresses

Use dedicated sending IPs to isolate the reputation of the email service.

### IP Warm-Up

Gradually increase sending volume from a new IP address.

Example:

```text
Day 1: Send a small number of emails
Day 2: Increase sending volume
Day 3: Increase further
...
```

The goal is to build a positive sending reputation.

### Separate Email Types

Marketing emails should be separated from important transactional emails.

For example:

- Marketing: newsletters and promotions
- Transactional: password resets and invoices

This reduces the risk that marketing complaints affect important email delivery.

### Spam Account Detection

Detect and ban accounts that send spam.

Monitor:

- Bounce rate
- Complaint rate
- Unusual sending volume
- Suspicious recipient patterns

### Email Authentication

#### SPF — Sender Policy Framework

Specifies which servers are authorized to send emails for a domain.

#### DKIM — DomainKeys Identified Mail

Adds a cryptographic signature to help verify that an email was authorized and has not been modified.

#### DMARC — Domain-based Message Authentication, Reporting, and Conformance

Defines how receiving servers should handle emails that fail SPF or DKIM checks and provides reporting.

These techniques help protect against spoofing and phishing.

---

## 18. Email Search

Email search supports:

- Full-text search
- Search by sender
- Search by recipient
- Search by subject
- Read/unread filters
- Date-based filtering

### Email Search vs Web Search

| Feature | Web Search | Email Search |
|---|---|---|
| Search scope | Entire internet | User's mailbox |
| Sorting | Usually relevance | Often date or attributes |
| Indexing | Can take time | Should be relatively fast |
| Accuracy | Broad results | User-specific and precise |

### Elasticsearch

Elasticsearch can be used for full-text email search.

A user's emails can be partitioned using `user_id`.

Example query:

```text
from:alice@example.com
subject:project
is:unread
```

The search service returns emails matching the query.

### Asynchronous Indexing with Kafka

Email mutations can be published to Kafka.

```text
Email Created
     |
     v
Kafka Event
     |
     v
Search Worker
     |
     v
Elasticsearch Index
```

The email database does not need to wait for the search index to update.

### Why Async Indexing?

- Decouples email storage from search.
- Improves write throughput.
- Allows independent scaling.
- Handles indexing failures through retries.

### Important Trade-off

Search results may be briefly stale because indexing is asynchronous.

The primary email database remains the source of truth.

---

## 19. Custom Search Engine and LSM Trees

Instead of Elasticsearch, a system could build a custom search engine.

One possible storage structure is a Log-Structured Merge Tree (LSM Tree).

### How LSM Trees Work

1. New writes are stored in memory.
2. When memory reaches a threshold, data is flushed to disk.
3. Disk data is organized into sorted structures.
4. Background compaction merges data files.

### Benefits

- Efficient sequential writes.
- Good performance for write-heavy workloads.
- Suitable for large distributed datasets.

LSM-based storage is used in systems such as Cassandra, Bigtable, and RocksDB.

### Elasticsearch vs Custom Search

| Elasticsearch | Custom Search |
|---|---|
| Ready-made solution | Requires significant engineering |
| Supports full-text search | Can be optimized for email |
| Separate service | Can be integrated with custom storage |
| Easier to get started | More control over performance |

For most system design interviews, Elasticsearch is a practical choice.

---

## 20. Cache Strategy

Recent emails are accessed more frequently than old emails.

A distributed cache such as Redis can store:

- Recent inbox emails
- Frequently accessed email metadata
- Folder information
- User-specific unread counts

### Example

Bob opens his inbox several times a day.

Instead of querying the database for the same recent emails repeatedly, the system can return them from Redis.

### Cache Invalidation

When an email is read or deleted:

- Update the database.
- Invalidate or update the corresponding cache entry.

The database remains the source of truth.

---

## 21. Real-Time Email Notifications

WebSocket servers can push new email notifications to online users.

### WebSocket

Maintains a persistent connection between the client and server.

Example:

Alice sends an email to Bob.

```text
Email Received
      |
      v
Real-Time Server
      |
      v
WebSocket Connection
      |
      v
Bob's Browser
```

Bob sees a new email notification without refreshing the page.

### Long Polling

For clients that do not support WebSockets:

1. Client sends a request.
2. Server holds the request until an update is available or a timeout occurs.
3. Client receives the response.
4. Client sends another request.

Offline users do not need a real-time connection. They can fetch emails when they reconnect.

---

## 22. Scalability

Most email operations are isolated to individual users.

This allows different components to scale independently.

### Horizontal Scaling

Add more servers or workers when traffic increases.

Examples:

- Add SMTP workers when the outgoing queue grows.
- Add database nodes when storage or throughput increases.
- Add search nodes when search traffic increases.
- Add cache nodes when cache demand increases.

### Sharding

Partition data across multiple database nodes.

Example:

```text
Shard 1: Users 1 - 1M
Shard 2: Users 1M - 2M
Shard 3: Users 2M - 3M
```

Actual sharding should distribute users according to a suitable partitioning strategy rather than relying on fixed sequential ranges.

### Independent Scaling

Email sending, search, attachment storage, and real-time notifications have different workloads.

They should be scaled independently.

---

## 23. High Availability and Fault Tolerance

### Replication

Maintain multiple copies of important data.

If one database node fails, another replica can serve requests or take over.

### Multi-Data Center Architecture

Deploy services across multiple data centers.

Benefits:

- Survive data center failures.
- Reduce regional latency.
- Improve disaster recovery.
- Increase availability.

### Leader-Follower Replication

A leader handles writes while followers replicate data.

If the leader fails, a follower can be promoted.

### Consistency Trade-off

Email data has strong reliability requirements.

The design can prioritize consistency for critical updates, such as marking emails read or deleting emails.

During a network partition, some affected users may temporarily be unable to perform updates.

This is a trade-off between consistency and availability.

### Failure Scenarios

| Failure | Solution |
|---|---|
| SMTP worker crashes | Queue allows another worker to process the message |
| Recipient server unavailable | Retry with exponential backoff |
| Database node fails | Replication and failover |
| Search index unavailable | Queue indexing events and retry |
| Cache failure | Fetch data from the database |
| Data center failure | Multi-DC failover |

---

## 24. Security and Compliance

Important security considerations:

### Email Encryption

Use TLS to encrypt email communication between supported clients and servers.

For stronger privacy, end-to-end encryption can protect message contents from intermediaries.

### Phishing Protection

Detect suspicious links, spoofed senders, and malicious attachments.

### Access Control

Users should only access their own emails and attachments.

### Data Privacy

Email contains personally identifiable information (PII).

The system should support:

- Data retention policies
- Secure backups
- Access auditing
- GDPR compliance where applicable
- Secure deletion requirements

---

## 25. Final Design

The final distributed email service contains:

```text
                   Email Clients
                        |
                        v
                  Load Balancer
                        |
                        v
                   Web Servers
                        |
           +------------+------------+
           |                         |
           v                         v
      Metadata DB               Message Queue
           |                         |
           |                         v
           |                    SMTP Workers
           |                         |
           |                         v
           |                External Mail Servers
           |
           +------> Redis Cache
           |
           +------> Search Index
           |
           +------> Object Storage
           |
           +------> Real-Time Servers
```

### Design Summary

- SMTP handles email delivery between mail servers.
- HTTP APIs support web and mobile clients.
- Message queues decouple email submission from delivery.
- SMTP workers process queued emails.
- User-based partitioning supports scalable metadata storage.
- Object storage handles large attachments.
- Redis improves access to recent emails.
- Elasticsearch supports full-text email search.
- Kafka supports asynchronous search indexing.
- WebSockets provide real-time notifications.
- Replication and multi-data center deployment improve availability.

---

## 26. Additional Interview Talking Points

### Fault Tolerance

Explain how the system handles failures of databases, SMTP workers, queues, and data centers.

### Compliance

Discuss GDPR, PII protection, retention, and deletion policies.

### Security

Explain encryption, phishing protection, spam detection, and attachment scanning.

### Optimization

Discuss attachment deduplication, caching, indexing, and efficient partitioning.

### Monitoring

Monitor queue length, email delivery latency, bounce rate, spam complaints, database latency, and search indexing lag.

---

## Key Takeaways

1. Distributed systems are required to support billions of email users.
2. Message queues improve reliability and decouple email delivery.
3. User-based partitioning makes most email queries efficient.
4. Denormalization improves read performance in NoSQL databases.
5. Attachments should be stored separately in object storage.
6. Elasticsearch supports full-text email search.
7. Kafka can decouple search indexing from email writes.
8. WebSockets provide real-time notifications.
9. Replication and multi-DC architecture improve availability.
10. Email deliverability requires reputation management and authentication.

**Core system design lesson:** A large email service is not a single mail server. It is a collection of distributed services designed to store, process, deliver, search, and protect email data reliably at scale.
