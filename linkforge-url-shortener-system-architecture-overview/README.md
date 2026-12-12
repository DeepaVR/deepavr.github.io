[← Back to Home](../README.md)

# LinkForge URL Shortener: System Architecture Overview
{: .no_toc}

**Table of Contents**
* TOC
{:toc}

## Summary
LinkForge is a distributed, high-throughput, low-latency URL shortening and link management service. It converts long URLs into compact, shareable links and resolves them via HTTP redirects. To handle high read-to-write ratios efficiently, the architecture separates the write path (link creation) from the read path (redirection) and relies on distributed caching to achieve sub-20ms redirect latency.

## System Requirements
### Functional Requirements
- **URL Shortening:** Users submit a valid long URL and receive a unique 7-character short URL.
- **Custom Aliases:** Users can optionally specify a custom short code, subject to availability.
- **URL Redirection:** Navigating to a short URL redirects the client to the original destination URL.
- **Link Expiration:** Users can set a Time-to-Live(TTL) after which the link returns an `HTTP 410 Gone` status.
- **Click Analytics:** The system asynchronously tracks redirect counts, timestamps, geolocation, device type, and referrer headers without slowing down the user redirect.

### Non-Functional Requirements
- **High Availability:** Target 99.99% uptime for the redirection service; link creation can tolerate brief degradation.
- **Low Latency:** Redirection lookups must complete in < 20 ms at the 95th percentile.
- **Read-Heavy Optimization:** Designed for a 100:1 read-to-write ratio (10 million new links/day; 1 billion redirects/day).
- **Scalability:** Built to handle 10 million new links per day and up to 60,000 redirect requests per second during peak traffic spikes.
- **Unpredictability:** Generated short codes must not be strictly sequential to prevent enumeration attacks.

## High-Level Architecture
The system decouples write operations from read operations using stateless microservices behind an API Gateway.

  ![Alt text](linkforge-architecture.drawio.png)
  
**Core Components**
  1. **API Gateway:** Handles SSL termination (decrypting incoming HTTPS traffic at the edge of your network), request routing, and sliding-window rate limiting per IP(restricting an IP to a maximum number of requests within a continuously moving time frame) to prevent abuse.
  2. **Write Service:** Validates incoming URLs, checks custom alias availability, requests unique IDs, and persists mappings.
  3. **Key Generation Service (KGS):** Pre-generates 7-character Base62 strings (`[a-z, A-Z, 0-9]`) and caches them in memory for instant assignment without database duplicate(collision) checks on writes.
  4. **Redirect Service:** A lightweight, read-optimized service that resolves short codes and issues HTTP redirects.
  5. **Redis Cache:** Stores the top 20% most frequently accessed URLs using a Least Recently Used (LRU) eviction policy.
  6. **Primary Data Store (DynamoDB):** A distributed key-value NoSQL store chosen for high write throughput and predictable single-digit millisecond point lookups.
  7. **Analytics Pipeline (Kafka + Analytics Worker):** Decouples click tracking from the critical redirect path.

## Data Model & Storage
Because the workload consists of simple key-value lookups without complex relational joins, a NoSQL database is ideal.

**Table: url_mappings**

| Attribute	| Type | Key	Description |
|----|----|----|
| short_code	| String (7 chars) |	Partition Key	| Unique Base62 identifier or custom alias. |
| long_url | String |	—	 |Destination URL (max 2,048 characters). |
| created_at |	Timestamp (ISO-8601)	| —	| Creation timestamp in UTC. |
| expires_at | Timestamp (Epoch) |	TTL Attribute	| Optional expiration timestamp; triggers automatic cleanup. |
| user_id | String (UUID)	| Global Secondary Index(GSI)	| Optional identifier for authenticated link creators. |

## API Specification

#### 1. Create a Short URL

  **Endpoint:** `POST /api/v1/urls`

  - **JSON Request Body:**
  ```
  {
    "long_url": "https://example.com/documentation/architecture-overview?ref=portfolio",
    "custom_alias": "arch-doc",
    "expires_in_seconds": 2592000
  }
  ```
  
  - **JSON Response (201 Created):**
  ```
  {
    "short_url": "https://lnk.fg/arch-doc",
    "short_code": "arch-doc",
    "long_url": "https://example.com/documentation/architecture-overview?ref=portfolio",
    "expires_at": "2027-01-09T12:00:00Z"
  }
  ```

  - **Error Responses:**
    - **400 Bad Request:** Malformed URL or invalid alias characters.
    - **409 Conflict:** Requested `custom_alias` is already in use.
    - **429 Too Many Requests:** Rate limit exceeded.

#### 2. Resolve a Short URL

  **Endpoint:** `GET /{short_code}`
  
  - **HTTP Response (302 Found):**
  ```
  HTTP/1.1 302 Found
  Location: https://example.com/documentation/architecture-overview?ref=portfolio
  Cache-Control: private, max-age=90
  ```

  - **Error Responses:**
    - **404 Not Found:** The `short_code` does not exist.
    - **410 Gone:** The link existed but has passed its `expires_at` timestamp.

## Key Architectural Trade-Offs

  **1. HTTP 301 vs. HTTP 302 Redirects**
  
  - **Decision:** Use 302 Found (Temporary Redirect).
  - **Rationale:** While 301 Moved Permanently reduces server load by instructing browsers to cache the redirect indefinitely, it bypasses the Redirect Service on subsequent clicks. Using 302 ensures every click hits our edge/service layer so analytics events are accurately captured and expired links can be revoked immediately.
  
  **2. Pre-Generated Keys vs. On-the-Fly Hashing**
  
  - **Decision:** Use a Key Generation Service(KGS) with Base62 encoding.
  - **Rationale:** Hashing a long URL and truncating it to 7 characters introduces hash collisions that require database read-before-write checks. Pre-generating random, non-sequential 7-character keys (62⁷ ≈ 3.5 trillion combinations) guarantees O(1) collision-free writes.

## Security & Failure Mitigation
  -** Malicious URL Filtering:** Outbound URLs are checked asynchronously against threat-intelligence blocklists; flagged links are disabled at the cache and database layers.
  - **Cache Stampede Protection:** If a viral link expires in Redis simultaneously across multiple nodes, request coalescing ensures only one thread queries DynamoDB to repopulate the cache.
  - **Lazy Expiration:** When a user requests an expired link before DynamoDB's background TTL sweeps it, the Redirect Service evaluates `expires_at`, evicts the cache entry, and returns `410 Gone`.


[← Back to Home](../README.md)
