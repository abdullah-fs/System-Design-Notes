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
