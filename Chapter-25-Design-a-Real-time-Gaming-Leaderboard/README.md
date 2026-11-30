# Chapter 25: Design a Real-time Gaming Leaderboard

## 1. Introduction

A gaming leaderboard ranks players based on their scores.

In an online multiplayer game, players earn points by winning matches. The leaderboard displays the highest-scoring players and allows each player to check their current rank.

The system must update scores in real time or near real time while supporting millions of players.

### Real-world Example

Consider a mobile game where players earn one point for every match they win.

```text
Alice wins 3 matches → Score: 3
Bob wins 5 matches   → Score: 5
Mary wins 2 matches  → Score: 2
```

The leaderboard becomes:

| Rank | Player | Score |
|---:|---|---:|
| 1 | Bob | 5 |
| 2 | Alice | 3 |
| 3 | Mary | 2 |

When Alice wins another match, her score becomes 4 and the leaderboard updates accordingly.

---

## 2. Understand the Requirements

### 2.1 Functional Requirements

The system should support:

1. Display the top 10 players.
2. Display a specific player's score and rank.
3. Display players around a specific player.
4. Update scores after a valid match result.
5. Create a new leaderboard every month.
6. Preserve previous tournament results.

### 2.2 Non-Functional Requirements

The system should provide:

- Real-time or near-real-time score updates.
- Low-latency leaderboard reads.
- High availability.
- Scalability for millions of players.
- Reliable score storage.
- Protection against fake score updates.

### 2.3 Tie Handling

If two players have the same score, they should receive the same rank.

Example:

| Player | Score | Rank |
|---|---:|---:|
| Alice | 100 | 1 |
| Bob | 90 | 2 |
| Mary | 90 | 2 |
| John | 80 | 4 |

This is called competition ranking: the next rank after two players tied at rank 2 is rank 4.

---

## 3. Back-of-the-Envelope Estimation

Assume:

- 5 million daily active users (DAU)
- 25 million monthly active users (MAU)
- Each player plays 10 matches per day
- Each win adds one point
- Each player opens the leaderboard once per day

### Average Player Activity

```text
5 million users / 86,400 seconds
≈ 58 active users per second
```

For a simplified estimate, we can round this to approximately 50 users per second.

Assuming peak activity is 5 times the average:

```text
Peak activity ≈ 250 users/second
```

### Score Update QPS

Each player plays 10 matches per day:

```text
Average score update QPS:
50 × 10 = 500 QPS
```

Peak score update QPS:

```text
250 × 10 = 2,500 QPS
```

### Leaderboard Read QPS

If each user opens the leaderboard once per day:

```text
5 million / 86,400
≈ 58 requests/second
```

Approximately 50–60 average requests per second.

These estimates are simplified. Actual traffic may be much higher during tournaments, events, or peak gaming hours.

---

## 4. API Design

### 4.1 Update Score

```http
POST /v1/scores
```

Example request:

```json
{
  "user_id": "alice123",
  "points": 1,
  "match_id": "match_789"
}
```

Example response:

```json
{
  "user_id": "alice123",
  "score": 101,
  "status": "updated"
}
```

**Security:** This endpoint should only be accessible to trusted game servers. Clients must not be allowed to submit arbitrary scores.

The `match_id` can help prevent duplicate score updates when a game server retries a request.

### 4.2 Get Top 10 Players

```http
GET /v1/scores
```

Example response:

```json
{
  "data": [
    {
      "user_id": "alice123",
      "user_name": "Alice",
      "rank": 1,
      "score": 12543
    },
    {
      "user_id": "bob456",
      "user_name": "Bob",
      "rank": 2,
      "score": 11500
    }
  ],
  "total": 10
}
```

### 4.3 Get a Specific Player's Rank

```http
GET /v1/scores/alice123
```

Example response:

```json
{
  "user_info": {
    "user_id": "alice123",
    "score": 1000,
    "rank": 6
  }
}
```

### 4.4 Get Players Around a User

```http
GET /v1/scores/alice123/nearby
```

The system returns players four positions above and below Alice.

For example, if Alice is ranked 6th, the result may contain ranks 2 through 10.

---

## 5. High-Level Architecture

```text
                 Mobile Game Client
                         |
                         v
                    Game Service
                         |
                  Validate Match
                         |
                         v
                Leaderboard Service
                         |
                         v
                  Redis Sorted Set
                         |
              +----------+----------+
              |                     |
              v                     v
        Top 10 Query          Rank Query
              |                     |
              +----------+----------+
                         |
                         v
                   API Response
```

Supporting components:

```text
MySQL
  ├── User profiles
  ├── Match history
  └── Score event records

Redis
  ├── Current leaderboard
  └── Fast ranking queries
```

### Score Update Flow

1. Player completes a match.
2. Game server validates the match result.
3. Game server calls the leaderboard service.
4. Leaderboard service checks whether the match result was already processed.
5. Redis score is incremented.
6. Score event is stored persistently.
7. The updated leaderboard is available to readers.

### Why Should the Client Not Update Scores Directly?

A malicious player could intercept the request and change the score.

Example:

```json
{
  "user_id": "alice123",
  "points": 1000000
}
```

The game server must verify the match result and calculate the score itself.

---

## 6. Relational Database Solution

A relational database can be used for a small leaderboard.

Example table:

```sql
CREATE TABLE leaderboard (
    user_id VARCHAR(64) NOT NULL,
    tournament_id VARCHAR(32) NOT NULL,
    score BIGINT NOT NULL DEFAULT 0,
    PRIMARY KEY (user_id, tournament_id)
);
```

The `tournament_id` identifies the monthly tournament.

### Insert a New Player

```sql
INSERT INTO leaderboard (user_id, tournament_id, score)
VALUES ('alice123', '2026-11', 1);
```

### Increment an Existing Player's Score

```sql
UPDATE leaderboard
SET score = score + 1
WHERE user_id = 'alice123'
  AND tournament_id = '2026-11';
```

### Fetch Top 10 Players

```sql
SELECT user_id, score
FROM leaderboard
WHERE tournament_id = '2026-11'
ORDER BY score DESC
LIMIT 10;
```

An index can improve leaderboard queries:

```sql
CREATE INDEX idx_leaderboard_score
ON leaderboard (tournament_id, score DESC);
```

### Limitations

Finding the rank of a player who is not near the top can be expensive.

The database may need to count how many players have a higher score:

```sql
SELECT COUNT(*) + 1 AS rank
FROM leaderboard
WHERE tournament_id = '2026-11'
  AND score > (
      SELECT score
      FROM leaderboard
      WHERE user_id = 'alice123'
        AND tournament_id = '2026-11'
  );
```

For millions of players and frequent updates, this approach can become inefficient.

---

## 7. Redis Sorted Set Solution

Redis Sorted Set is a suitable data structure for a real-time leaderboard.

A sorted set stores unique members with associated scores and keeps them ordered by score.

Example:

```text
Leaderboard:

Alice → 150
Bob   → 120
Mary  → 100
John  → 80
```

Redis internally uses a combination of a member-to-score mapping and an ordered structure such as a skip list.

### Why Redis?

- Data is stored in memory for fast access.
- Scores remain sorted.
- Score updates are efficient.
- Top K players can be retrieved quickly.
- A player's rank can be queried directly.

### Time Complexity

| Operation | Redis Command | Complexity |
|---|---|---|
| Add or update score | `ZADD` | O(log N) |
| Increment score | `ZINCRBY` | O(log N) |
| Fetch range | `ZRANGE` / `ZREVRANGE` | O(log N + M) |
| Get rank | `ZRANK` / `ZREVRANK` | O(log N) |

`N` is the number of players and `M` is the number of returned players.

---

## 8. Redis Operations

### 8.1 Increment a Player's Score

```redis
ZINCRBY leaderboard:2026-11 1 alice123
```

If Alice has 100 points, her score becomes 101.

If Alice does not exist in the sorted set, Redis creates her with the initial score.

### 8.2 Set a Player's Score

```redis
ZADD leaderboard:2026-11 150 alice123
```

This sets Alice's score to 150.

Use `ZINCRBY` when adding points and `ZADD` when setting an exact score.

### 8.3 Fetch Top 10 Players

```redis
ZREVRANGE leaderboard:2026-11 0 9 WITHSCORES
```

`ZREVRANGE` returns players in descending score order.

### 8.4 Fetch a Player's Rank

```redis
ZREVRANK leaderboard:2026-11 alice123
```

Redis uses zero-based ranking:

```text
Redis rank = 0 → Application rank = 1
Redis rank = 1 → Application rank = 2
Redis rank = 5 → Application rank = 6
```

Therefore:

```text
Application rank = Redis rank + 1
```

### 8.5 Fetch Players Around a User

First get the player's rank:

```redis
ZREVRANK leaderboard:2026-11 alice123
```

Suppose Redis returns:

```text
5
```

Alice is ranked 6th in the application.

To retrieve four positions above and below:

```redis
ZREVRANGE leaderboard:2026-11 1 9 WITHSCORES
```

This returns ranks 2 through 10.

The application should adjust the range near the beginning or end of the leaderboard.

---

## 9. Monthly Leaderboards

Each tournament can have a separate Redis sorted set.

Example:

```text
leaderboard:2026-10
leaderboard:2026-11
leaderboard:2026-12
```

When November ends:

1. Stop accepting score updates for November.
2. Preserve November's final leaderboard.
3. Create the December leaderboard.
4. Start recording new tournament scores.

Older leaderboards can be moved to historical storage or retained for read-only access.

### Example

```redis
ZINCRBY leaderboard:2026-12 1 alice123
```

Alice's December score is updated independently of her November score.

---

## 10. Storage Estimation for Redis

Assume all 25 million monthly active users participate in one tournament.

If each player requires approximately 26 bytes for a user ID and score:

```text
25 million × 26 bytes
= 650 million bytes
≈ 650 MB
```

This is a simplified estimate.

Redis requires additional memory for:

- Sorted set structures
- Hash tables
- Object overhead
- Allocator overhead
- Replication
- Persistence snapshots

If we roughly double the basic estimate:

```text
650 MB × 2 ≈ 1.3 GB
```

The actual memory requirement should be measured with representative data and Redis memory tools.

---

## 11. Redis Reliability

Redis is fast, but the leaderboard should not depend on a single Redis server without recovery mechanisms.

### 11.1 Redis Replication

A Redis replica can help maintain availability if the primary fails.

```text
Redis Primary
     |
     v
Redis Replica
```

The replica can be promoted if the primary becomes unavailable.

Replication alone does not guarantee that every acknowledged update survives a failure, so persistence and recovery strategy are also important.

### 11.2 Redis Persistence

Redis supports persistence mechanisms such as:

- RDB snapshots
- Append-only file (AOF)

Persistence helps recover data after a restart.

### 11.3 Persistent Score Events

Store match results or score events in a durable database.

Example:

```text
match_id
user_id
tournament_id
points
created_at
```

If Redis data is lost, the leaderboard can be reconstructed by replaying the stored score events.

### 11.4 Cache User Profiles

Redis can also cache frequently accessed user information:

```text
user_id → username, avatar_url, display_name
```

This avoids repeatedly querying MySQL for the top 10 players' profile details.

---

## 12. Scaling Redis

At the initial scale, a single Redis instance may handle the estimated storage and update rate.

However, at much larger scale, sharding becomes necessary.

Suppose the system grows to:

```text
500 million DAU
```

The simplified storage estimate becomes:

```text
500 million × 26 bytes
≈ 13 GB
```

With additional data-structure overhead, the actual requirement is higher.

Write traffic could also grow to hundreds of thousands of updates per second.

### 12.1 Range Partitioning

Partition players according to their score ranges.

Example:

```text
Shard 1 → Scores 0–99
Shard 2 → Scores 100–499
Shard 3 → Scores 500–999
Shard 4 → Scores 1000+
```

The application maintains a mapping between users and shards.

#### Fetch Top 10

The highest-score shard is queried first.

If it contains at least 10 players, the top 10 can be retrieved from that shard.

If it contains fewer than 10, the system queries the next-highest shard.

#### Fetch a Specific User's Rank

The system needs:

1. The player's rank within their shard.
2. The total number of players in higher-score shards.

```text
Global rank =
Players in higher-score shards
+ Rank within current shard
```

This approach can make top-player queries efficient, but score changes may move users between shards.

### 12.2 Hash Partitioning

Redis Cluster distributes keys across multiple nodes using hash slots.

Example:

```text
Shard 1 → Some user leaderboard keys
Shard 2 → Other user leaderboard keys
Shard 3 → Remaining leaderboard keys
```

This distributes data and writes across nodes.

However, a single global sorted set cannot be directly sorted across independent Redis shards.

### Fetch Top 10 with Hash Sharding

1. Query each shard for its local top 10.
2. Collect all results.
3. Merge the results in the application.
4. Sort by score.
5. Return the global top 10.

If there are 5 shards:

```text
5 shards × 10 players = 50 candidates
```

The application sorts these 50 candidates and returns the top 10.

### Limitations

- More shards increase network requests.
- Global ranking becomes more complex.
- High K queries require more data from each shard.
- Tie handling must be consistent across shards.

For this use case, score-range partitioning may simplify global ranking, but it requires careful handling of score movement and shard balancing.

---

## 13. DynamoDB / NoSQL Alternative

A NoSQL database can be used when the leaderboard requires high write scalability.

Possible choices include:

- Amazon DynamoDB
- Cassandra
- MongoDB

DynamoDB is a managed NoSQL database that supports partition keys, sort keys, and secondary indexes.

### 13.1 Basic Table Design

Example:

```text
Table: GameLeaderboard

Partition Key: tournament_id
Sort Key: score
```

However, storing every player in one monthly partition may create a hot partition when many players update the same tournament.

### 13.2 Write Sharding

Append a shard number to the partition key.

Example:

```text
2026-11#shard-0
2026-11#shard-1
2026-11#shard-2
2026-11#shard-3
```

The shard can be calculated from the user ID:

```text
shard_id = hash(user_id) % number_of_shards
```

This distributes writes across multiple partitions.

### 13.3 Scatter-Gather

To fetch the global top 10:

1. Query each shard for its local top 10.
2. Collect the results.
3. Merge and sort them.
4. Return the top 10 players.

The more shards we use, the more queries are needed for a global leaderboard read.

### Limitation

Calculating the exact global rank of a specific user is difficult with this design.

A system may instead display a player's percentile.

Example:

```text
Top 10% of players
Top 20% of players
Top 50% of players
```

A background job can analyze score distributions and update percentile ranges.

---

## 14. Serverless Architecture

A managed cloud architecture can reduce infrastructure management.

Example:

```text
Game Client
    |
    v
API Gateway
    |
    v
Game / Leaderboard Lambda
    |
    +----------> Redis
    |
    +----------> MySQL / DynamoDB
```

### Score Update Flow

1. Game service validates the match.
2. API Gateway routes the request.
3. Lambda processes the score update.
4. Redis updates the leaderboard.
5. Persistent storage records the score event.

### Read Flow

1. Client requests the leaderboard.
2. API Gateway routes the request.
3. Lambda queries Redis.
4. Lambda retrieves user details if needed.
5. The response is returned to the client.

Serverless services can scale automatically, but database connections, concurrency limits, cold starts, and cost should be considered.

---

## 15. Handling Duplicate Score Updates

Game servers may retry requests if a network timeout occurs.

Without duplicate protection, a player might receive points more than once for the same match.

### Example

```text
Match ID: match_789
Player: alice123
Points: 1
```

The game server sends the score update, but the response is lost.

The server retries the request.

If the leaderboard increments the score twice, Alice receives 2 points for one match.

### Solution: Idempotency

Store each processed match result using a unique match ID.

```text
ProcessedMatch:
  match_id
  user_id
  points
```

Before applying the score:

1. Check whether the match ID was already processed.
2. If processed, return the previous result.
3. Otherwise, record the event and apply the score.

The event record and score update should be coordinated carefully to avoid inconsistencies during failures.

---

## 16. Handling Tied Scores

The requirements allow players with the same score to share the same rank.

Example:

```text
Alice → 100 points → Rank 1
Bob   → 100 points → Rank 1
Mary  → 90 points  → Rank 3
```

Redis Sorted Set members with identical scores are ordered lexicographically by member value.

This ordering may not match the desired competition ranking.

If the application needs the same rank for tied scores, it should calculate the rank based on the number of players with strictly higher scores, or maintain an additional ranking mechanism.

A possible tie-breaker, if required, is:

```text
1. Higher score
2. Earlier achievement time
```

The tie-breaking rule must be defined consistently across the system.

---

## 17. Final Architecture

```text
                    Game Client
                         |
                         v
                    Game Server
                         |
                  Validate Match
                         |
                         v
               Leaderboard Service
                         |
              +----------+----------+
              |                     |
              v                     v
       Redis Sorted Set       Score Event DB
              |                     |
              v                     v
       Top 10 / Rank          Recovery Source
              |
              v
        API Response
```

Supporting infrastructure:

```text
Redis Replica
Redis Persistence
User Profile Cache
Monitoring and Alerts
Historical Tournament Storage
```

### Final Design Decisions

- Use the game server to validate match results.
- Use Redis Sorted Set for real-time score and rank queries.
- Use a separate sorted set for each monthly tournament.
- Use MySQL or another durable database for score events and user information.
- Use Redis replication and persistence for recovery.
- Use sharding when one Redis instance is no longer sufficient.
- Consider NoSQL write sharding for extremely high write throughput.
- Use caching for frequently accessed player profile information.

---

## 18. Key Takeaways

1. A leaderboard needs fast score updates and ranking queries.
2. Redis Sorted Set is a natural fit for real-time leaderboards.
3. `ZINCRBY` increments a player's score.
4. `ZREVRANGE` retrieves top players.
5. `ZREVRANK` retrieves a player's zero-based rank.
6. The application converts Redis rank to one-based rank.
7. Score updates should come from trusted game servers.
8. Match IDs can prevent duplicate score updates.
9. Monthly tournaments can use separate leaderboard keys.
10. Redis replication and persistence improve recovery.
11. MySQL can store user profiles and durable score events.
12. Sharding improves write scalability but makes global ranking harder.
13. NoSQL write sharding distributes writes but requires scatter-gather reads.
14. Exact ranking and tie handling require clearly defined rules.

**Core idea:** A real-time gaming leaderboard can be built using a trusted game server, a leaderboard service, and Redis Sorted Sets. Redis provides fast score updates and ranking queries, while durable score events and replication help the system recover from failures.
