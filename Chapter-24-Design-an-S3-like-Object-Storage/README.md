# Chapter 24: Design an S3-like Object Storage

## 1. Introduction

Object storage is a distributed storage system designed to store and retrieve large amounts of unstructured data.

Examples of unstructured data include:

- Images and videos
- Documents and PDFs
- Backups
- Audio files
- Application logs
- Database snapshots

Amazon S3 is a well-known example of object storage.

An S3-like system allows users and applications to upload, store, retrieve, and delete objects through APIs.

### Real-world example

A social media application stores user profile pictures and uploaded videos in object storage instead of saving them directly on application servers.

The application database stores information about each file, while object storage stores the actual file content.

---

## 2. Storage Types

There are three common storage types.

### 2.1 Block Storage

Data is stored in fixed-size or variable-size blocks.

Common use cases:

- Virtual machine disks
- Databases
- Operating system storage

Example: A database stores its data on a block storage volume.

### 2.2 File Storage

Data is organized into files and directories.

Common use cases:

- Shared folders
- Network file systems
- User home directories

Example:

```text
documents/
  report.pdf
  notes.txt
```

### 2.3 Object Storage

Data is stored as objects inside buckets.

Each object contains:

- Object data
- Metadata
- A unique object key

Common use cases:

- Images and videos
- Backups
- Static website assets
- Large datasets

Object storage is designed for high durability, scalability, and cost-effective storage.

---

## 3. Object Storage Data Model

### 3.1 Bucket

A bucket is a logical container for objects.

Example:

```text
my-photo-bucket
```

A bucket may contain millions or billions of objects.

### 3.2 Object

An object is the actual stored data along with its metadata.

An object can be represented as:

```text
Object {
    object_id
    bucket_name
    object_key
    data
    metadata
    size
    version_id
}
```

### 3.3 Object Key

An object key uniquely identifies an object within a bucket.

Example:

```text
bucket: user-photos

object key:
users/123/profile.jpg
```

The object key looks like a file path, but object storage generally treats it as a string rather than a real directory structure.

### 3.4 Object Metadata

Metadata describes the object.

Example:

```json
{
  "object_key": "users/123/profile.jpg",
  "content_type": "image/jpeg",
  "size": 204800,
  "last_modified": "2026-11-30T10:00:00Z"
}
```

Metadata helps the system locate, manage, and serve objects without reading the entire object data.

---

## 4. System Requirements

### 4.1 Functional Requirements

The system should support:

- Create and delete buckets
- Upload objects
- Download objects
- Delete objects
- List objects in a bucket
- Retrieve object metadata
- Support object versioning
- Support large file uploads

### 4.2 Non-Functional Requirements

The system should provide:

- High durability
- High availability
- Scalability to petabytes or more
- Strong consistency for object operations
- Low-latency object retrieval
- Fault tolerance
- Cost-effective storage

### 4.3 Scale Estimation

Assume the system needs to store approximately 100 PB of data.

If each object is replicated three times:

```text
Logical data:
100 PB

Replication factor:
3

Total physical storage:
100 PB × 3 = 300 PB
```

This estimate excludes metadata, temporary storage, and additional operational overhead.

A large object storage system must distribute data across many storage servers and failure domains.

---

## 5. High-Level Architecture

The system separates metadata management from object data storage.

```text
                  Client
                    |
                    v
              Load Balancer
                    |
                    v
                API Servers
                    |
          +---------+---------+
          |                   |
          v                   v
   Metadata Service     Data Routing
          |                   |
          v                   v
   Metadata Database     Storage Nodes
                              |
                    +---------+---------+
                    |         |         |
                    v         v         v
                 Node A    Node B    Node C
```

### Main Components

**API Servers**

Handle client requests such as upload, download, delete, and list objects.

**Metadata Service**

Stores object information and determines where object data is located.

**Metadata Database**

Stores object metadata, mappings, bucket information, and version information.

**Data Routing Service**

Determines which storage nodes should store or serve an object.

**Storage Nodes**

Store the actual object data.

**Replication Service**

Maintains copies of data across different storage nodes and failure domains.

---

## 6. Metadata and Data Separation

Object storage separates metadata from object content.

### Metadata

Metadata may contain:

```text
object_id
bucket_id
object_key
size
checksum
storage_location
version_id
created_at
```

### Object Data

The actual file content is stored on storage nodes.

For example:

```text
Metadata:
profile.jpg → Storage Node 12

Object Data:
Actual image bytes stored on Storage Node 12
```

### Why Separate Them?

Metadata is usually much smaller than object data.

Separating them allows the system to:

- Scale metadata and storage independently
- Search objects without reading their content
- Manage object locations efficiently
- Move object data between storage nodes
- Optimize metadata database performance

---

## 7. Object Upload Flow

Consider a user uploading a 10 MB image.

### Step-by-Step

1. Client sends an upload request to the API server.
2. API server authenticates and validates the request.
3. Metadata service creates a pending object record.
4. Data routing service selects suitable storage nodes.
5. Client uploads the object data to the selected storage destination.
6. Storage nodes write the data and calculate checksums.
7. Replication service creates additional copies.
8. Metadata service marks the object as successfully uploaded.
9. API server returns the object identifier to the client.

### Example API

```http
PUT /bucket-name/users/123/profile.jpg
Content-Type: image/jpeg
```

Response:

```json
{
  "object_key": "users/123/profile.jpg",
  "status": "uploaded"
}
```

### Important Design Point

The system should not mark an object as fully available before the required data durability conditions are satisfied.

For example, if the system requires three replicas, it may wait until the required replicas have been successfully written before confirming the upload.

---

## 8. Object Download Flow

When a client downloads an object:

1. Client sends a GET request.
2. API server authenticates the request.
3. Metadata service looks up the object.
4. Metadata service returns the object's storage locations.
5. Data routing service selects a healthy storage node.
6. Storage node reads the object data.
7. API server or storage node streams the data to the client.

### Example API

```http
GET /bucket-name/users/123/profile.jpg
```

The system should stream large objects instead of loading the entire object into application-server memory.

This reduces memory usage and improves scalability.

---

## 9. Data Routing and Placement

The system needs to decide where each object should be stored.

A placement system considers:

- Available storage capacity
- Storage node health
- Network distance
- Failure domains
- Replication requirements
- Storage performance

### Example

Suppose the system has three storage nodes:

```text
Node A
Node B
Node C
```

An object may be stored as:

```text
Replica 1 → Node A
Replica 2 → Node B
Replica 3 → Node C
```

The placement system should avoid placing all replicas on the same physical server or rack.

### Failure Domains

A failure domain is a group of infrastructure components that may fail together.

Examples:

- Disk
- Server
- Rack
- Availability zone
- Data center

For better durability, replicas should be placed across independent failure domains.

Example:

```text
Replica 1 → Rack 1
Replica 2 → Rack 2
Replica 3 → Rack 3
```

If Rack 1 fails, the other replicas remain available.

---

## 10. Replication

Replication creates multiple copies of object data.

### Replication Factor

The replication factor defines how many copies are stored.

For example:

```text
Replication factor = 3
```

Each object has three copies.

### Advantages

- High durability
- Fast recovery from failures
- Better read availability
- Simple data reconstruction

### Disadvantages

- Higher storage cost
- More network traffic
- More write operations

### Example

If an object is 1 GB and the replication factor is 3:

```text
Logical object size = 1 GB
Physical storage = 3 GB
```

Replication is easy to understand and provides strong fault tolerance, but it increases storage requirements.

---

## 11. Strong Consistency

Strong consistency means that after a successful write, subsequent reads should return the latest committed version of the object.

### Example

A client uploads:

```text
profile.jpg = Version A
```

The upload succeeds.

The client then uploads:

```text
profile.jpg = Version B
```

After the second upload is committed, a subsequent read should return Version B rather than Version A.

### Metadata Consistency

The metadata service must coordinate updates to object records and object locations.

Distributed consensus protocols such as Raft or Paxos can help coordinate metadata changes among replicated metadata servers.

The metadata system should ensure that object updates are committed consistently.

---

## 12. Write-Ahead Log (WAL)

A Write-Ahead Log records changes before they are applied to the final storage structure.

WAL can help protect data against crashes during writes.

### Example

A storage node receives an object write.

```text
1. Write operation to WAL
2. Confirm WAL is durable
3. Write object data
4. Update metadata
5. Mark operation completed
```

If the storage node crashes after step 2, it can use the WAL during recovery to determine which operation needs to be completed.

### Small Object Optimization

Writing many small objects individually can create significant disk overhead.

A storage system may combine small objects into larger storage segments.

Example:

```text
Object A: 10 KB
Object B: 20 KB
Object C: 15 KB

Combined storage segment:
45 KB
```

The metadata database stores the location of each object within the segment.

This reduces the overhead of managing many small files.

---

## 13. Object Mapping Table

When objects are stored inside larger storage files or segments, the system needs a mapping table.

Example:

| Object ID | Storage File | Offset | Size |
|---|---|---:|---:|
| obj-101 | segment-01 | 0 KB | 10 KB |
| obj-102 | segment-01 | 10 KB | 20 KB |
| obj-103 | segment-01 | 30 KB | 15 KB |

The mapping allows the system to locate an object without scanning the entire storage file.

### Example

To retrieve `obj-102`:

```text
Storage file: segment-01
Offset: 10 KB
Size: 20 KB
```

The storage node reads the required range and returns the object data.

---

## 14. Replication vs. Erasure Coding

Replication is not the only way to protect object data.

Erasure coding divides data into data fragments and parity fragments.

### Example: 8+4 Erasure Coding

The object is divided into:

```text
8 data fragments
4 parity fragments
```

Total fragments:

```text
8 + 4 = 12
```

The system can reconstruct the original object even if up to four fragments are lost, assuming the erasure code's required fragment conditions are met.

### Storage Overhead

For 8+4 erasure coding:

```text
Storage overhead = 12 / 8 = 1.5
```

If logical data is 100 PB:

```text
Physical storage = 100 PB × 1.5
                 = 150 PB
```

Compare this with three-way replication:

```text
100 PB × 3 = 300 PB
```

### Advantages of Erasure Coding

- Lower storage overhead
- Better storage efficiency for large objects
- Can tolerate multiple fragment failures

### Disadvantages

- More computational overhead
- More complex reconstruction
- Higher network cost during recovery
- Small objects may not benefit as much

### Practical Design

A system may use replication for small or frequently accessed objects and erasure coding for large objects or less frequently accessed data.

---

## 15. Checksums and Data Integrity

A checksum helps detect corrupted data.

When an object is uploaded, the system calculates a checksum.

Example:

```text
Object data → Checksum calculation → Stored checksum
```

During later reads or background verification:

```text
Stored object → Recalculate checksum
                         |
                         v
                 Compare checksums
```

If the checksums differ, the data may be corrupted.

The system can then:

1. Identify a healthy replica or valid set of fragments.
2. Reconstruct the correct data.
3. Replace the corrupted copy.
4. Update storage health information.

Checksums help detect corruption, but they do not independently provide durability. Replication or erasure coding is needed to recover damaged data.

---

## 16. Metadata Sharding

A single metadata database may become a bottleneck when the system stores billions of objects.

Metadata can be partitioned across multiple database shards.

### Example

```text
Shard 1 → Object IDs 0–999
Shard 2 → Object IDs 1000–1999
Shard 3 → Object IDs 2000–2999
```

In practice, hash-based or range-based partitioning can be used.

### Hash-Based Partitioning

```text
shard_id = hash(object_id) % number_of_shards
```

This distributes metadata across shards.

### Benefits

- Higher write throughput
- More storage capacity
- Independent shard scaling
- Reduced load on individual databases

The system must also handle shard rebalancing when new metadata servers are added.

---

## 17. Listing Objects

Clients often need to list objects inside a bucket.

Example:

```http
GET /bucket-name?prefix=users/123/
```

The metadata service searches for object keys matching the prefix.

Example results:

```text
users/123/profile.jpg
users/123/avatar.png
users/123/documents/report.pdf
```

### Listing Challenges

- Buckets may contain billions of objects.
- Listing all objects at once is expensive.
- Metadata may be distributed across multiple shards.

### Pagination

The API should return a limited number of objects per request.

Example:

```json
{
  "objects": [
    "users/123/profile.jpg",
    "users/123/avatar.png"
  ],
  "next_token": "page-token-123"
}
```

The client uses the continuation token to retrieve the next page.

---

## 18. Object Versioning

Versioning allows the system to keep multiple versions of the same object.

### Example

```text
profile.jpg
  ├── Version 1
  ├── Version 2
  └── Version 3
```

When a client uploads a new object with the same key, the system creates a new version.

### Benefits

- Recover deleted or overwritten data
- Maintain historical versions
- Protect against accidental changes

### Delete Markers

In a versioned system, deleting an object may create a delete marker rather than immediately removing all versions.

Example:

```text
Version 1 → Existing object
Version 2 → Existing object
Delete marker → Object appears deleted
```

Older versions can remain available until explicitly removed.

Versioning increases storage usage, so lifecycle policies may be used to remove old versions.

---

## 19. Multipart Upload

Large objects should not necessarily be uploaded in one request.

Multipart upload divides an object into smaller parts.

### Example

A 100 MB file is divided into:

```text
Part 1 → 20 MB
Part 2 → 20 MB
Part 3 → 20 MB
Part 4 → 20 MB
Part 5 → 20 MB
```

The client uploads each part independently.

### Multipart Upload Flow

1. Client initiates multipart upload.
2. Server returns an upload ID.
3. Client divides the file into parts.
4. Client uploads parts, possibly in parallel.
5. Server stores each part and its checksum or ETag.
6. Client sends a completion request.
7. Server assembles or finalizes the object.
8. Metadata is updated to mark the object as complete.

### Advantages

- Resumable uploads
- Parallel upload
- Better throughput
- Recovery from failed parts

If Part 4 fails, the client can retry Part 4 instead of uploading the entire file again.

### ETag

An ETag can be used to identify or validate an uploaded part or completed object.

For multipart uploads, an ETag is not necessarily the simple MD5 checksum of the entire object.

---

## 20. Garbage Collection

Object storage may contain data that is no longer referenced by metadata.

Examples:

- Failed uploads
- Abandoned multipart uploads
- Old object versions
- Deleted objects
- Unreferenced storage segments

Garbage collection identifies and removes data that is no longer needed.

### Example

```text
Metadata:
obj-101 → segment-01

Storage:
segment-01 contains obj-101
segment-02 contains obj-102
```

If metadata no longer references `obj-102`, the system may eventually reclaim its storage.

### Important Consideration

Garbage collection should not delete data that is still referenced by a valid object version or an active upload.

A safe process may include:

1. Identify unreferenced data.
2. Mark it as eligible for deletion.
3. Wait for a safety period.
4. Recheck references.
5. Delete the data.

---

## 21. Compaction

When small objects are stored in larger segments, deleted or updated objects may leave unused space.

Compaction reorganizes storage segments.

### Example

Before compaction:

```text
segment-01:
[obj-A][deleted obj-B][obj-C][unused space]
```

After compaction:

```text
segment-02:
[obj-A][obj-C]
```

The metadata mapping table is updated to point to the new locations.

### Benefits

- Reclaim unused space
- Reduce storage fragmentation
- Improve read efficiency
- Reduce the number of storage segments

Compaction should be performed carefully because it requires reading and rewriting data and may consume significant disk and network resources.

---

## 22. Reliability and Availability

A distributed object storage system must continue operating when individual components fail.

### Common Failures

- Disk failure
- Storage server failure
- Rack failure
- Network partition
- Metadata server failure
- Data corruption

### Reliability Techniques

- Replicate metadata
- Replicate object data
- Use erasure coding
- Store data across failure domains
- Monitor storage-node health
- Perform background integrity checks
- Automatically repair missing replicas
- Use durable write acknowledgments

### Example

If one storage node fails:

```text
Before failure:
Replica 1 → Node A
Replica 2 → Node B
Replica 3 → Node C

Node B fails.

Remaining:
Replica 1 → Node A
Replica 3 → Node C
```

The repair service creates a replacement replica on another healthy node.

---

## 23. Security

Object storage should provide:

- Authentication
- Authorization
- Bucket-level access policies
- Object-level access control
- Encryption in transit
- Encryption at rest
- Audit logging

### Example

A private bucket should not allow anonymous users to download objects.

The API server verifies the user's permissions before returning object data.

Applications may also use temporary access credentials or signed URLs to allow controlled access to specific objects.

---

## 24. Final Architecture

```text
                         Client
                           |
                           v
                    Load Balancer
                           |
                           v
                       API Servers
                           |
              +------------+------------+
              |                         |
              v                         v
       Metadata Service          Data Routing
              |                         |
              v                         v
      Metadata Database          Storage Nodes
       (Sharded/Replicated)            |
                                        |
                    +-------------------+-------------------+
                    |                   |                   |
                    v                   v                   v
                 Node A              Node B              Node C
                    |                   |                   |
                    +-------------------+-------------------+
                                        |
                                        v
                              Replication / Repair
                                        |
                                        v
                             Integrity Check / GC
```

### Final Design Summary

- API servers handle client operations.
- Metadata service stores object information and locations.
- Metadata database is sharded and replicated.
- Data routing selects storage nodes.
- Storage nodes store object bytes.
- Replication or erasure coding protects data.
- Checksums detect data corruption.
- Multipart upload supports large files.
- Versioning protects historical object versions.
- Garbage collection removes unused data.
- Compaction reclaims storage space.

---

## 25. Key Takeaways

1. Object storage is designed for large-scale unstructured data.
2. Buckets contain objects identified by object keys.
3. Metadata and object data should be managed separately.
4. Data placement must consider capacity, health, and failure domains.
5. Replication improves durability but increases storage cost.
6. Erasure coding provides better storage efficiency for large datasets.
7. Strong consistency requires coordinated metadata and object updates.
8. Checksums help detect data corruption.
9. Metadata sharding supports billions of objects.
10. Multipart uploads make large file uploads reliable.
11. Versioning protects against accidental overwrites and deletions.
12. Garbage collection and compaction help control storage usage.

**Core idea:** An S3-like object storage system combines a scalable metadata service with distributed storage nodes, while replication or erasure coding, consistency mechanisms, integrity checks, and background repair keep objects durable and available.
