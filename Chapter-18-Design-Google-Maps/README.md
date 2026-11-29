# Chapter 18: Google Maps

## Introduction

Google Maps is a mapping service that helps users find locations, view maps, check traffic conditions, and plan routes from one place to another.

In this chapter, we'll design a simplified version of Google Maps.

## Some Facts About Google Maps

- **Launched:** 2005
- **Services:** Satellite imagery, street maps, real-time traffic, and route planning.
- **Daily Active Users:** Reached 1 billion daily active users by 2021.
- **World Coverage:** Covered approximately 99% of the world.
- **Daily Updates:** Received around 25 million updates daily for real-time location information.

## Example

Suppose a user wants to travel from Peshawar to Islamabad.

Google Maps can:

1. Display both locations on the map.
2. Suggest different routes.
3. Estimate travel time based on distance and traffic.
4. Suggest an alternative route if traffic congestion occurs.

This requires Google Maps to process location data, road information, and traffic updates efficiently to provide accurate and fast results.

## Key Takeaway

Google Maps is a large-scale system that combines mapping data, location services, real-time traffic information, and route planning to help users navigate efficiently.



## Step 1: Understand the Problem and Establish Design Scope

### 1. Functional Requirements

We will focus on three key features:

1. **User Location Update:** Update the user's current location.
2. **Navigation Service:** Find routes and calculate ETA (Estimated Time of Arrival).
3. **Map Rendering:** Display maps smoothly on the user's device.

Out of scope: Multi-stop directions, business places, and photos.

### 2. Non-functional Requirements

- **Accuracy:** Provide correct directions.
- **Smooth Navigation:** Render maps without lag.
- **Low Data Usage:** Minimize mobile data consumption.
- **Low Battery Usage:** Reduce GPS and processing overhead.
- **Availability:** Keep the service available.
- **Scalability:** Support a large number of users.

**Example:** While driving, the map should update smoothly and provide accurate directions without consuming excessive battery.

---

## Map 101

### 3. Positioning System

Earth locations are represented using two coordinates:

- **Latitude:** Measures how far north or south a location is.
- **Longitude:** Measures how far east or west a location is.

**Example:** A location such as Peshawar can be represented using its latitude and longitude coordinates.

### 4. Map Projection

Map projection converts the Earth's 3D surface into a 2D map.

Google Maps uses a modified Mercator projection called **Web Mercator**.

**Example:** Greenland appears larger on a flat map than its actual relative size because map projections introduce distortion.

### 5. Geocoding

Geocoding converts an address into geographic coordinates.

**Example:**
`University of Peshawar → Latitude, Longitude`

**Reverse Geocoding:** Converts coordinates into a readable address.

`Latitude, Longitude → University of Peshawar`

### 6. Geohashing

Geohashing encodes a geographic location into a string of letters and digits.

It recursively divides the world into smaller geographic regions.

**Example:** Nearby businesses can be searched by comparing the geohash regions of the user and the businesses.

### 7. Map Rendering (Tiling)

The world map is divided into small square tiles instead of being stored and rendered as one large image.

- The client downloads only visible or nearby tiles.
- Different zoom levels use different tile details.
- Tiles are combined to display the map.

**Example:** When viewing Peshawar, the client downloads tiles covering Peshawar rather than the entire world.

### 8. Road Data Processing

Road networks are represented as a graph:

- **Nodes:** Intersections.
- **Edges:** Roads connecting intersections.

Routing algorithms such as Dijkstra and A* find suitable routes through this graph.

**Example:** To travel from Peshawar to Islamabad, the algorithm explores connected roads to find a suitable path.

### 9. Routing Tiles

The entire world's road graph is too large to load into memory at once.

To improve performance:

- Divide the road network into routing tiles.
- Store references to neighboring tiles.
- Load only the tiles needed for a route.
- Use different levels of detail for short and long routes.

**Example:** A short city trip uses detailed road data, while a long-distance trip can use less-detailed routing tiles for major roads.

This reduces memory usage and improves pathfinding performance.

---

## Back-of-the-envelope Estimation

| Metric | Estimate |
|---|---:|
| Daily Active Users | 1 billion |
| Map Storage | ~70 PB |
| Navigation Usage | 35 minutes/user/week |
| Average Navigation QPS | ~200k |
| Peak Navigation QPS | ~1 million |

- **PB (Petabyte):** A very large unit of data storage.
- **QPS (Queries Per Second):** Number of requests handled per second.
- GPS updates can be batched to reduce request overhead.

**Example:** At peak load, Google Maps may need to handle approximately 1 million navigation requests per second.

## Key Takeaway

Google Maps uses geographic coordinates, map projection, geohashing, map tiles, road graphs, and routing tiles to provide accurate and scalable navigation.



## Step 2: Propose High-Level Design and Get Buy-In

Google Maps has three main components:

1. Location Service
2. Navigation Service
3. Map Rendering Service

---

### 1. Location Service

The Location Service receives and stores users' location updates.

- Clients send location updates every `t` seconds.
- Multiple updates can be batched into a single request.
- Cassandra can store heavy location writes.
- Kafka processes location streams for further analysis.

Location data can help improve ETA, detect traffic, identify closed roads, and analyze user behavior.

**Example:** A user is driving and the mobile app collects GPS coordinates. Instead of sending every update separately, the client batches several updates and sends them together.

**API Example:**

```http
POST /v1/locations
```

Request contains an array of latitude, longitude, and timestamp values.

---

### 2. Navigation Service

The Navigation Service finds a suitable route between an origin and a destination.

- Receives origin and destination.
- Uses road graphs and routing tiles to calculate a route.
- Returns distance, duration, route path, and navigation instructions.

The route should be accurate and calculated within a reasonable time.

**Example:** A user wants to travel from Peshawar to Islamabad. The service returns a suitable route, estimated travel time, distance, and directions.

**API Example:**

```http
GET /v1/nav?origin=Peshawar&destination=Islamabad
```

**ETA:** Estimated Time of Arrival — the expected time to reach the destination.

Note: Live traffic updates and rerouting are not included in this initial design.

---

### 3. Map Rendering Service

The Map Rendering Service provides map tiles to the client based on location and zoom level.

- The client downloads only the required tiles.
- New tiles are fetched when the user zooms or moves to another area.
- The entire map is not stored on the client because it requires petabytes of storage.

**Example:** When a user views Peshawar, the client downloads tiles for Peshawar. While traveling toward Islamabad, it fetches new tiles for the upcoming areas.

---

### 4. Static Map Tiles and CDN

Generating map tiles dynamically for every request puts heavy load on servers.

Instead, map tiles can be generated in advance, stored as static files, and served through a CDN.

- Tiles are identified using tile IDs or geographic information.
- CDN stores and delivers static map tiles.
- Users receive tiles from nearby CDN servers, reducing latency.

**Example:** A user in Pakistan requests a map tile. A nearby CDN server can deliver the tile instead of sending every request to a central server.

---

### 5. Map Tile URL Calculation

There are two approaches:

**Client-side calculation**
- Client calculates tile IDs and URLs itself.
- Avoids an additional API request.
- Changing the calculation logic later may require client updates.

**Server-side calculation**
- Client sends location and zoom level to an API.
- Server calculates and returns tile URLs.
- Easier to update tile calculation logic, but requires an additional API request.

**Example:** When a user zooms into a map, the client calculates the required tile URLs or asks the server to provide them.

---

## High-Level Design Summary

| Component | Responsibility |
|---|---|
| Location Service | Receive and store location updates |
| Navigation Service | Calculate routes and ETA |
| Map Rendering Service | Deliver map tiles |
| Cassandra | Store heavy location writes |
| Kafka | Process location streams |
| CDN | Deliver static map tiles quickly |

## Key Takeaway

Google Maps uses location services to collect GPS data, navigation services to calculate routes, and map rendering services to deliver map tiles efficiently. Cassandra, Kafka, and CDN help handle large-scale traffic and data.



## Step 4: Wrap Up

We have designed a scalable version of Google Maps that supports location updates, navigation, ETA, and map rendering.

### Final Design Components

- **Location Service:** Receives and stores user GPS updates.
- **Navigation Service:** Calculates routes between origin and destination.
- **Map Rendering Service:** Delivers map tiles based on location and zoom level.
- **Cassandra:** Stores large volumes of user location updates.
- **Kafka:** Streams location data to other services for processing.
- **Redis:** Provides fast address and coordinate lookups.
- **S3 Object Storage:** Stores graph-based routing tiles.
- **CDN:** Delivers static map tiles with low latency.
- **WebSocket:** Supports real-time route and traffic updates.

### Additional Feature: Multi-stop Navigation

Multi-stop navigation allows users to visit multiple destinations in a single trip.

The system can calculate an optimal order for visiting these locations to reduce travel time or distance.

**Example:** An Uber driver needs to pick up five passengers from different locations. Multi-stop navigation can determine an efficient route to visit all pickup points.

### Enterprise Use Cases

Multi-stop navigation can be offered to enterprise customers such as:

- Uber
- Lyft
- Delivery and logistics companies

These companies can use it to optimize routes for drivers and delivery vehicles.

### Key Takeaway

Google Maps combines location services, navigation, map rendering, storage systems, and real-time communication to provide accurate and scalable navigation.

Multi-stop navigation is an additional feature that can create business value for enterprise customers by optimizing routes across multiple destinations.
