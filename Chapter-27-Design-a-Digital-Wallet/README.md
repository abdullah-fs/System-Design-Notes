# Chapter 27: Design a Digital Wallet

## 1. Introduction

A digital wallet allows users to store, manage, and transfer money electronically.

Examples:
- Easypaisa
- JazzCash
- PayPal
- Apple Pay

A digital wallet maintains user balances and supports operations such as adding money, transferring money, and viewing transaction history.

### Example

Alice has Rs. 5,000 in her wallet. She transfers Rs. 1,500 to Bob.

After the transfer:

- Alice's balance: Rs. 3,500
- Bob's balance: Rs. 1,500

The system must ensure that money is neither lost nor duplicated, even if a server crashes during the transfer.

---

## 2. Requirements

### Functional Requirements

The system should support:

1. Create a wallet for a user.
2. Add money to a wallet.
3. Transfer money between wallets.
4. Check wallet balance.
5. View transaction history.
6. Prevent duplicate transactions.
7. Maintain accurate balances.

### Non-Functional Requirements

- High availability: 99.99%
- High throughput: approximately 1 million transactions per second at peak
- Low latency for balance queries and transfers
- Strong consistency for money-related operations
- Durability: completed transactions must not be lost
- Fault tolerance: system should handle server and network failures
- Auditability: every balance change must be traceable

### Important Consideration

Money transfers require stronger consistency than ordinary social media operations.

For example, if Alice transfers Rs. 1,000 to Bob, the system must not deduct the amount from Alice without crediting Bob.

---

## 3. API Design

### Transfer Money

```http
POST /v1/wallet/balance_transfer
```

Request:

```json
{
  "transaction_id": "txn_1001",
  "source_user_id": "alice",
  "destination_user_id": "bob",
  "amount": 1000,
  "currency": "PKR"
}
```

Response:

```json
{
  "transaction_id": "txn_1001",
  "status": "SUCCESS"
}
```

### Why is transaction_id important?

The client may retry a request if the network fails.

Without an idempotency key, the same request might be processed multiple times.

### Example

Alice sends Rs. 1,000 to Bob.

The server completes the transfer, but the response is lost due to a network failure.

Alice's app retries the request with the same `transaction_id`.

The system recognizes the previous transaction and returns its result without transferring money again.

This property is called **idempotency**.

### Check Balance

```http
GET /v1/wallet/{user_id}/balance
```

Response:

```json
{
  "user_id": "alice",
  "balance": 4000,
  "currency": "PKR"
}
```

---

## 4. Initial Design: In-Memory Storage

A simple implementation can store wallet balances in memory.

```text
Wallet Service
     |
     v
In-Memory Database
     |
     +-- Alice: 5000
     +-- Bob:   2000
     +-- Carol: 3000
```

For a transfer:

1. Read the sender's balance.
2. Check whether the sender has enough money.
3. Deduct money from the sender.
4. Add money to the receiver.

### Problem: Scalability

A single machine cannot handle millions of transactions per second.

We can scale the system by sharding wallet data across multiple servers.

---

## 5. Redis-Based Sharding

Wallets can be distributed across multiple Redis shards.

```text
              Wallet Service
                    |
          +---------+---------+
          |         |         |
        Redis 1   Redis 2   Redis 3
          |         |         |
        Alice      Bob      Carol
```

A user's wallet can be assigned to a shard using a hash function.

```text
shard_id = hash(user_id) % number_of_shards
```

### Example

Suppose there are 4 shards.

```text
hash("alice") % 4 = 1
hash("bob")   % 4 = 3
```

Alice's wallet is stored on Redis shard 1, while Bob's wallet is stored on shard 3.

### Problem: Cross-Shard Transactions

If Alice and Bob are stored on different shards, a transfer requires updates to two independent Redis instances.

Redis can execute atomic operations on a single shard, but it cannot automatically provide an atomic transaction across multiple independent shards.

A failure may leave the transfer partially completed.

### Example

1. Rs. 1,000 is deducted from Alice.
2. The server crashes before crediting Bob.

Now money has disappeared from the system.

We need a distributed transaction mechanism.

---

## 6. Distributed Transactions

A distributed transaction coordinates operations across multiple independent services or databases.

The goal is to ensure that all participating operations either complete successfully or are safely rolled back.

Three common approaches are:

1. Two-Phase Commit (2PC)
2. Transaction Coordinator / Transaction Commit (TC/C)
3. Saga Pattern

---

## 7. Two-Phase Commit (2PC)

Two-Phase Commit is a distributed transaction protocol that uses a coordinator to manage participating services.

### Phase 1: Prepare

The coordinator asks all participants whether they can commit the transaction.

Each participant:

- Validates the operation.
- Checks whether sufficient funds are available.
- Locks or reserves the required resources.
- Responds with `YES` or `NO`.

### Phase 2: Commit or Abort

If all participants respond `YES`, the coordinator sends `COMMIT`.

If any participant responds `NO`, the coordinator sends `ABORT`.

```text
              Coordinator
                  |
          Prepare Request
             /       \
            v         v
       Alice DB     Bob DB
            |         |
          YES        YES
            \         /
             v       v
             COMMIT
```

### Example

Alice transfers Rs. 1,000 to Bob.

1. Alice's database reserves Rs. 1,000.
2. Bob's database confirms it can receive Rs. 1,000.
3. Both participants vote `YES`.
4. Coordinator sends `COMMIT`.
5. Alice's balance decreases and Bob's balance increases.

### Advantages

- Provides atomicity across participants.
- Prevents partial transfers when implemented correctly.

### Disadvantages

- Participants may remain locked while waiting.
- Coordinator failure can block the transaction.
- Network delays can increase latency.
- Not ideal for very large-scale, highly available systems.

---

## 8. Transaction Coordinator / Transaction Commit (TC/C)

A transaction coordinator manages the lifecycle of a distributed transaction.

It tracks:

- Transaction ID
- Participating services
- Transaction status
- Commit or abort decision

```text
             Transaction Coordinator
                       |
             +---------+---------+
             |                   |
          Wallet A            Wallet B
             |                   |
         Deduct money        Add money
```

### Example

Transaction `txn_1001` transfers Rs. 1,000 from Alice to Bob.

The coordinator records the transaction status:

```text
txn_1001: PREPARING
txn_1001: COMMITTING
txn_1001: COMPLETED
```

If a service crashes, the coordinator can use the recorded state to recover or retry the transaction.

A coordinator must itself be highly available and durable. Otherwise, it can become a single point of failure.

---

## 9. Saga Pattern

Saga divides a distributed transaction into a sequence of local transactions.

Each local transaction has a corresponding compensating transaction that can undo its business effect.

### Example

Alice transfers Rs. 1,000 to Bob.

| Step | Action |
|---|---|
| 1 | Deduct Rs. 1,000 from Alice |
| 2 | Credit Rs. 1,000 to Bob |

If step 2 fails, a compensating transaction refunds Rs. 1,000 to Alice.

```text
Deduct from Alice
       |
       v
Credit to Bob
       |
       v
    Success

If credit fails:

Refund Alice
```

### Advantages

- Avoids long-running database locks.
- Works well across independent services.
- Supports eventual consistency.

### Disadvantages

- Compensation is not always a perfect rollback.
- Temporary inconsistent states may exist.
- Requires careful retry and failure handling.

### 2PC vs Saga

| Feature | 2PC | Saga |
|---|---|---|
| Transaction model | Atomic distributed commit | Sequence of local transactions |
| Consistency | Stronger atomicity | Eventual consistency |
| Locking | May hold locks | Usually avoids global locks |
| Recovery | Coordinator recovery | Retry and compensation |
| Best for | Strict atomic operations | Long-running workflows |

---

## 10. Event Sourcing

Event sourcing stores every state-changing operation as an immutable event instead of storing only the latest state.

### Traditional Approach

```text
Alice's balance = 4000
```

The system stores only the current balance.

It may be difficult to understand how the balance became Rs. 4,000.

### Event Sourcing Approach

```text
Wallet Created:       +5000
Money Sent to Bob:    -1000
Money Added:          +2000
Money Sent to Carol:  -2000
```

Current balance:

```text
5000 - 1000 + 2000 - 2000 = 4000
```

The current state is reconstructed by replaying events.

### Important Concepts

#### Command

A request to perform an action.

Example:

```text
Transfer Rs. 1,000 to Bob
```

#### Event

A record of something that has successfully happened.

Example:

```text
MoneyTransferred(alice, bob, 1000)
```

#### State

The current condition of the wallet.

Example:

```text
Alice's balance = Rs. 4,000
```

#### State Machine

A system that changes its state based on valid events.

```text
Current State + Event = New State
```

### Example

Current balance:

```text
Rs. 5,000
```

Event:

```text
MoneyTransferred(-1000)
```

New balance:

```text
Rs. 4,000
```

### Benefits of Event Sourcing

- Complete transaction history
- Easy auditing
- Reconstruct previous states
- Debugging and recovery
- Rebuilding data after failures

### Important Consideration

Events should be immutable. Corrections should be represented by new events rather than modifying old events.

---

## 11. Command Query Responsibility Segregation (CQRS)

CQRS separates the write model from the read model.

### Write Model

Handles commands that change wallet data.

Examples:

- Add money
- Transfer money
- Withdraw money

### Read Model

Handles queries that retrieve information.

Examples:

- Check balance
- View transaction history
- Display wallet activity

```text
              Client
                |
          Wallet Service
                |
        +-------+-------+
        |               |
     Commands          Queries
        |               |
    Write Model      Read Model
        |               |
    Event Store     Read Database
```

### Example

Alice transfers Rs. 1,000 to Bob.

The write model records the transfer in the event store.

The read model updates Alice's and Bob's displayed balances.

This allows read operations to scale independently from write operations.

### Why CQRS?

A wallet may receive millions of balance queries while processing fewer money transfers.

Separating read and write workloads allows each side to be optimized independently.

---

## 12. Performance Optimizations

### 12.1 Local Disk Append-Only Logs

Events can be written to a local append-only log.

Instead of updating many records randomly, the system appends new events sequentially.

Benefits:

- Efficient disk writes
- Durable event storage
- Fast recovery

### 12.2 Caching

Frequently requested wallet information can be cached.

Example:

```text
Alice's balance = Rs. 4,000
```

A cache can reduce repeated database reads.

However, cached balances must not be treated as the authoritative source for financial decisions.

The write path must validate the actual balance using a consistent storage mechanism.

### 12.3 Memory-Mapped Files (mmap)

Memory mapping allows a process to access file contents through memory-like operations.

It can reduce overhead when reading large data files or logs.

### 12.4 RocksDB

RocksDB is an embedded key-value database optimized for high-performance storage.

It can be used to store wallet events or local state efficiently.

### 12.5 Snapshots

Replaying millions of events can be expensive.

A snapshot stores the wallet state at a particular point in time.

Example:

```text
Events 1 to 1,000,000
          |
          v
       Snapshot
          |
          v
Replay only newer events
```

If a wallet has 1 million events, the system can load a snapshot and replay only the events created afterward.

---

## 13. Replication with Raft

Raft is a consensus algorithm used to replicate data across multiple nodes.

A Raft group typically contains:

- One leader
- Multiple followers

The leader coordinates log replication.

```text
             Raft Leader
             /         \
            v           v
        Follower 1   Follower 2
```

### Example

A wallet event is written to the leader.

The leader replicates the event to followers.

Once the required majority acknowledges the entry, it can be committed.

This improves durability and fault tolerance.

### Multiple Raft Groups

A single Raft group cannot handle unlimited traffic.

The wallet system can be divided into multiple Raft groups.

```text
Wallet Shard 1 -> Raft Group 1
Wallet Shard 2 -> Raft Group 2
Wallet Shard 3 -> Raft Group 3
```

Each group manages a subset of wallets.

This provides horizontal scalability.

### Important Consideration

Raft provides consensus within a group. It does not automatically solve transactions involving wallets in different Raft groups.

Cross-group transfers still require a distributed transaction protocol or another carefully designed coordination mechanism.

---

## 14. Final Architecture

A high-level digital wallet architecture can look like this:

```text
                    Client
                      |
                Reverse Proxy
                      |
                Wallet Service
                      |
          +-----------+-----------+
          |                       |
     Write Model               Read Model
          |                       |
   Transaction Manager       Read Database
          |
   Distributed Transaction
          |
     +----+----+
     |         |
 Wallet A   Wallet B
     |         |
 Raft Group Raft Group
     |         |
 Event Store Event Store
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Reverse Proxy | Routes incoming requests |
| Wallet Service | Validates and processes wallet operations |
| Transaction Manager | Coordinates distributed transfers |
| Write Model | Processes commands |
| Event Store | Stores immutable wallet events |
| Raft Groups | Replicate data for fault tolerance |
| Read Model | Serves balance and history queries |
| Read Database | Stores query-optimized data |
| Cache | Reduces repeated read operations |

---

## 15. End-to-End Transfer Example

Alice transfers Rs. 1,000 to Bob.

Initial balances:

```text
Alice = Rs. 5,000
Bob   = Rs. 2,000
```

### Step 1: Request

The client sends a transfer request with a unique transaction ID.

### Step 2: Validation

The wallet service validates:

- User identities
- Transaction ID
- Amount
- Currency
- Sufficient funds

### Step 3: Transaction Coordination

The transaction manager coordinates the updates to Alice's and Bob's wallets.

### Step 4: Event Creation

The system records events such as:

```text
MoneySent(alice, bob, 1000)
MoneyReceived(bob, alice, 1000)
```

### Step 5: Replication

Events are replicated to the relevant Raft groups.

### Step 6: Commit

The transaction is committed only when the required transaction protocol conditions are satisfied.

### Step 7: Read Model Update

The read model updates the displayed balances.

Final balances:

```text
Alice = Rs. 4,000
Bob   = Rs. 3,000
```

### Step 8: Response

The server returns the transaction status to the client.

---

## 16. Key Takeaways

- Digital wallets require strong correctness guarantees for money transfers.
- Sharding improves scalability but introduces cross-shard transaction challenges.
- Idempotency prevents duplicate transfers during retries.
- 2PC provides distributed atomicity but may block during failures.
- Saga uses local transactions and compensating actions.
- Event sourcing provides an immutable history of balance changes.
- CQRS separates transaction processing from read-heavy workloads.
- Snapshots reduce event replay time.
- Raft provides replication and fault tolerance within a group.
- Multiple Raft groups improve scalability, but cross-group transactions still require coordination.
- Cached balances should not be the authoritative source for financial decisions.

## 17. Real-World Example

Suppose a wallet application like Easypaisa processes a transfer:

```text
User A sends Rs. 2,000 to User B
```

The system must guarantee:

1. User A is not charged twice.
2. User B receives the correct amount.
3. A failed transfer does not silently lose money.
4. The transaction can be audited later.
5. The system can recover after a server failure.

These requirements make digital wallet design a combination of distributed systems, transaction processing, replication, and reliable data storage.
