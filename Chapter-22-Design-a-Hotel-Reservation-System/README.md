# Chapter 22: Hotel Reservation System

## 1. Introduction

A Hotel Reservation System allows users to search for hotels, check room availability, make reservations, process payments, and cancel bookings.

Examples:
- Marriott
- Airbnb
- Booking.com
- Flight and movie ticket reservation systems

### Requirements

- Support 5,000 hotels and 1 million rooms.
- Users pay when making reservations.
- Users can book through websites and mobile apps.
- Users can cancel reservations.
- Support 10% overbooking.
- Hotel room prices can change daily.

### Non-Functional Requirements

- **High Concurrency:** Handle multiple users booking rooms simultaneously.
- **Moderate Latency:** Reservations can take a few seconds to process.

### Example

During summer vacations, thousands of users may try to book rooms in the same hotel. The system must handle these requests without double booking.

---

## 2. Back-of-the-Envelope Estimation

Given:

- Total rooms = 1 million
- Occupancy rate = 70%
- Average stay = 3 days

Daily reservations:

```text
1,000,000 × 0.7 / 3 = 233,333
```

Approximately 240,000 reservations per day.

Average reservation TPS:

```text
240,000 / 86,400 ≈ 2.8
```

Approximately 3 reservations per second.

**Key Point:** Reservation writes are relatively low compared to hotel and room detail page views.

---

## 3. API Design

We use RESTful APIs to manage hotels, rooms, and reservations.

### Hotel APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/hotels/{id}` | Get hotel details |
| POST | `/v1/hotels` | Add a hotel |
| PUT | `/v1/hotels/{id}` | Update hotel |
| DELETE | `/v1/hotels/{id}` | Delete hotel |

### Room APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/hotels/{id}/rooms/{roomId}` | Get room details |
| POST | `/v1/hotels/{id}/rooms` | Add a room |
| PUT | `/v1/hotels/{id}/rooms/{roomId}` | Update room |
| DELETE | `/v1/hotels/{id}/rooms/{roomId}` | Delete room |

### Reservation APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/v1/reservations` | Get reservation history |
| GET | `/v1/reservations/{id}` | Get reservation details |
| POST | `/v1/reservations` | Create reservation |
| DELETE | `/v1/reservations/{id}` | Cancel reservation |

### Example: Create Reservation

```json
{
  "startDate": "2026-12-01",
  "endDate": "2026-12-03",
  "hotelID": "245",
  "roomTypeID": "1001",
  "roomCount": 2,
  "reservationID": "13422445"
}
```

**Important:** `reservationID` works as an idempotency key to prevent duplicate reservations.

---

## 4. Database Design

We use a **Relational Database (MySQL)** because:

- It handles read-heavy workloads efficiently.
- ACID transactions help maintain data consistency.
- It supports structured relationships.
- It helps prevent double booking and duplicate payments.

### Main Access Patterns

- View hotel details.
- Check room availability for a date range.
- Create reservations.
- Retrieve reservation history.

### Example

When a customer books a room, the database must ensure that two customers cannot reserve the same available inventory simultaneously.

---

## 5. High-Level Architecture

We use a Microservices Architecture.

### Main Components

1. **Users:** Book hotel rooms using a website or mobile app.
2. **Admin:** Manage hotels, reservations, refunds, and cancellations.
3. **CDN:** Caches static resources such as images, videos, and JavaScript files.
4. **API Gateway:** Handles authentication, rate limiting, and incoming requests.
5. **Hotel Service:** Provides hotel and room information.
6. **Rate Service:** Manages room prices for different dates.
7. **Reservation Service:** Handles bookings and room inventory.
8. **Payment Service:** Processes payments and updates reservation status.
9. **Hotel Management Service:** Allows authorized staff to manage hotels and reservations.

Services can communicate using RPC frameworks such as gRPC.

### Example

When a user books a hotel:

```text
User
  |
API Gateway
  |
Reservation Service
  |
Payment Service
  |
MySQL Database
  |
Booking Confirmation
```

---

## 6. Improved Data Model

Initially, we considered booking a specific room using `roomID`.

However, hotel customers usually reserve a **room type**, not a specific room number.

For example, customers book a Deluxe Room, and the hotel assigns the actual room number later.

### Updated Reservation API

```json
{
  "startDate": "2026-12-01",
  "endDate": "2026-12-03",
  "hotelID": "245",
  "roomTypeID": "1001",
  "roomCount": 3,
  "reservationID": "13422445"
}
```

### Important Database Tables

- **room:** Stores information about individual rooms.
- **room_type_rate:** Stores prices for different room types and dates.
- **reservation:** Stores customer reservation details.
- **room_type_inventory:** Tracks available and reserved rooms.

### Room Type Inventory

Important columns:

| Column | Description |
|---|---|
| hotel_id | Hotel identifier |
| room_type_id | Room type identifier |
| date | Specific date |
| total_inventory | Total available inventory capacity |
| total_reserved | Number of reserved rooms |

### Example

Suppose a hotel has 100 Deluxe Rooms.

| Date | Total Inventory | Total Reserved |
|---|---:|---:|
| Dec 1 | 100 | 80 |
| Dec 2 | 100 | 85 |
| Dec 3 | 100 | 90 |

Available rooms on December 1 = 20.

The system checks inventory for every date of the requested stay.

### Overbooking

The system allows 10% overbooking.

```text
Maximum Reservations = Total Inventory × 110%
```

For 100 rooms:

```text
100 × 110% = 110 rooms
```

The hotel can accept up to 110 reservations.

---

## 7. Concurrency Issues

Concurrency occurs when multiple users try to access or update the same data simultaneously.

The system must prevent two important problems:

1. The same user clicks the Book button twice.
2. Multiple users try to book the same available rooms simultaneously.

### A. Idempotency Key

An idempotency key ensures that the same booking request is processed only once.

**How it works:**

1. Generate a unique reservation ID.
2. Send it with the booking request.
3. If the user clicks Book again, the same ID is sent.
4. The database checks the unique constraint.
5. Duplicate reservations are rejected.

**Example:**

A user clicks Book twice because the website is slow. Both requests contain the same reservation ID, so only one reservation is created.

### B. Pessimistic Locking

Pessimistic locking locks database records while they are being updated.

In MySQL:

```sql
SELECT *
FROM room_type_inventory
WHERE hotel_id = 245
FOR UPDATE;
```

**Advantages:**
- Prevents simultaneous updates.
- Easy to implement.
- Useful when data contention is high.

**Disadvantages:**
- Deadlocks may occur.
- Long-running transactions reduce performance.
- Not ideal for high scalability.

**Example:**

Two users want the last available room. The first user locks the inventory record. The second user must wait until the first transaction finishes.

### C. Optimistic Locking

Optimistic locking allows multiple users to read data simultaneously but checks for conflicts during updates.

It commonly uses a version number.

**How it works:**

1. Read the current version number.
2. Update the record.
3. Increase the version number.
4. If another transaction already changed the version, reject the update.

**Advantages:**
- No database lock required during reading.
- Prevents updates based on stale data.
- Works well when conflicts are rare.

**Disadvantages:**
- Frequent conflicts cause rollbacks.
- Performance decreases under high contention.

**Example:**

Two users read inventory with version 5. User A updates it to version 6. User B tries updating using version 5, but the database rejects the outdated update.

### D. Database Constraints

Database constraints enforce rules directly at the database level.

Example:

```sql
CONSTRAINT check_room_count
CHECK (total_inventory - total_reserved >= 0)
```

**Advantages:**
- Easy to implement.
- Prevents invalid inventory updates.
- Works well when contention is low.

**Disadvantages:**
- Performance can decrease under high contention.
- Not all databases support every constraint.
- Constraints are less convenient to version-control than application code.

---

## 8. Scalability

If the system grows significantly, we need to scale the application and database.

### A. Database Sharding

Database sharding splits data across multiple database servers.

We can shard using:

```text
hash(hotel_id) % number_of_shards
```

**Example:**

If we have 30,000 QPS and 16 database shards:

```text
30,000 / 16 = 1,875 QPS per shard
```

Each shard handles approximately 1,875 QPS.

### B. Redis Caching

Redis stores frequently accessed inventory data in memory.

Example Redis key:

```text
hotelID_roomTypeID_date
```

Example:

```text
245_1001_2026-12-01 = 20
```

This means 20 rooms are available for that hotel, room type, and date.

**Advantages:**
- Reduces database load.
- Provides faster data access.
- Improves performance.

**Disadvantages:**
- Cache and database can become inconsistent.
- Cache invalidation requires careful management.

### Cache Consistency

The system can use CDC (Change Data Capture) to synchronize database changes with Redis.

**Example:** Debezium reads database changes and updates Redis asynchronously.

Even if Redis temporarily contains outdated inventory, the database remains the final authority and prevents invalid reservations.

---

## 9. Data Consistency in Microservices

In a monolithic application, services can use a shared relational database and ACID transactions.

In microservices, different services may have separate databases, making atomic operations more difficult.

Two important approaches:

### A. Two-Phase Commit (2PC)

2PC is a distributed transaction protocol that coordinates multiple services or databases to commit a transaction together.

**Advantages:**
- Helps guarantee atomic transactions across multiple nodes.

**Disadvantages:**
- Poor performance.
- A slow or unavailable node can block the transaction.

**Example:**

A booking requires updates in two databases. Both must agree to commit before the transaction is completed.

### B. Saga Pattern

Saga handles distributed transactions using a sequence of local transactions.

If one step fails, compensating transactions reverse the previous successful steps.

**Example:**

```text
1. Create Reservation
       |
2. Process Payment
       |
3. Confirm Booking
       |
   If Payment Fails
       |
4. Cancel Reservation
```

If payment fails, the system cancels the reservation to restore consistency.

---

## 10. Final Summary

We designed a scalable Hotel Reservation System with the following important concepts:

- **Relational Database:** Maintains structured data and ACID guarantees.
- **Microservices:** Separates hotel, rate, reservation, and payment responsibilities.
- **Room Inventory:** Tracks room availability by hotel, room type, and date.
- **Idempotency:** Prevents duplicate reservations.
- **Pessimistic Locking:** Locks records during updates.
- **Optimistic Locking:** Detects conflicting updates using version numbers.
- **Database Constraints:** Prevent invalid inventory updates.
- **Database Sharding:** Distributes data across multiple databases.
- **Redis:** Improves read performance through caching.
- **CDC:** Synchronizes database changes with other systems.
- **2PC and Saga:** Handle consistency across distributed services.

### Key Takeaway

A hotel reservation system must handle room availability, dynamic pricing, payments, concurrent bookings, and data consistency while preventing double booking.
