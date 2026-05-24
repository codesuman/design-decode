# 🔗 Designing a URL Shortener: A Comprehensive Engineering Narrative

---

## 📑 Table of Contents

1. [🎯 The Problem, Precisely Stated](#1-the-problem-precisely-stated)
2. [📐 Defining the Boundaries](#2-defining-the-boundaries)
3. [🧮 Back-of-Envelope Math: Why Scale Shapes Everything](#3-back-of-envelope-math-why-scale-shapes-everything)
4. [🔑 The Core Challenge: Generating Short Codes](#4-the-core-challenge-generating-short-codes)
5. [📜 The API as a Contract](#5-the-api-as-a-contract)
6. [🗄️ Data Modeling: PostgreSQL, Redis, and Why](#6-data-modeling-postgresql-redis-and-why)
7. [🏗️ Architecture: Following a Request Through the System](#7-architecture-following-a-request-through-the-system)
8. [⚡ Caching: The Performance Multiplier](#8-caching-the-performance-multiplier)
9. [📈 Scaling the System](#9-scaling-the-system)
10. [⚖️ Trade-offs and Design Decisions](#10-trade-offs-and-design-decisions)
11. [🔮 What Comes Next](#11-what-comes-next)

---

## 1. 🎯 The Problem, Precisely Stated

A URL shortener looks deceptively simple on the surface. A user pastes a long URL, and the system hands back a short one. When someone visits the short URL, the system redirects them to the original. That is the entire user-facing behavior. Two operations: shorten, and redirect.

But underneath that simplicity lies a genuinely interesting distributed systems problem. Strip away the product features and what remains is this: we need to generate a unique, compact key for every long URL that enters the system, store the mapping, and retrieve it under heavy load with minimal latency. Everything else -- analytics, custom aliases, expiration, user accounts -- is built on top of that foundation.

> [!IMPORTANT]
> What makes this problem compelling from a system design perspective is the combination of constraints it imposes simultaneously. The system is overwhelmingly read-heavy: for every URL that gets created, it will be redirected hundreds or thousands of times. Redirect latency must be extremely low because every millisecond of delay sits between a user clicking a link and arriving at their destination. The system must generate globally unique identifiers without coordination bottlenecks. And the data grows continuously -- there is no natural pruning mechanism unless we build one.

This document walks through every significant design decision for such a system, explaining not just what we chose but why, and what we deliberately chose *not* to do.

---

## 2. 📐 Defining the Boundaries

### ✅ What the System Must Do

At its core, the system has two jobs that form the foundation. Without either one working reliably and quickly, nothing else matters.

**Core Features (Must Have):**
- 🔗 **Shorten** -- Accept a long URL and return a shortened version
- ↪️ **Redirect** -- When someone visits the short URL, look up the original and redirect the browser there

**Extended Features (Nice to Have):**
- 🏷️ **Custom Aliases** -- Users can provide their own alias (e.g. `sho.rt/my-brand`) instead of accepting a generated code
- ⏳ **Expiration** -- URLs can have a time-to-live, so a marketing campaign link automatically stops working after a deadline
- 📊 **Analytics** -- Track how many times a link was clicked, from where, on what devices, and when
- 👤 **User Accounts** -- Authenticated users get higher rate limits, a dashboard to manage URLs, and detailed analytics. Anonymous users can still shorten URLs, but with tighter restrictions
- 📱 **QR Codes** -- Generate scannable QR codes for any short URL

### 🏋️ What the System Must Be

The non-functional requirements are where the real engineering constraints live, because they determine *how* we build rather than *what* we build.

- **⏱️ Latency** -- The most critical constraint for the redirect path. When a user clicks a short link, they expect to arrive at their destination almost instantly. We target less than 50 milliseconds at the 95th percentile when the URL is cached, and less than 200 milliseconds even on a cache miss.
- **🌍 Scale** -- We target 100 million daily active users, with the system storing up to 1 billion URLs. Given a read-to-write ratio of roughly 100:1, the system will handle far more redirects than URL creations. This read-heavy characteristic fundamentally shapes our caching strategy.
- **🟢 Availability** -- Takes precedence over strong consistency. We can tolerate a brief propagation delay for new URLs, but the system must never be down. We target 99.9% uptime (< 8.76 hours downtime/year). Every component must be either redundant or gracefully degradable.
- **🔒 Uniqueness** -- Non-negotiable. Every short code must be globally unique. Two different long URLs must never map to the same short code. The mechanism by which we guarantee this has profound implications for the architecture, which is why it gets its own dedicated section later.

### 🚫 What We Explicitly Exclude

We deliberately exclude link editing (changing where a short URL points after creation), A/B testing through link rotation, team collaboration features, and advanced security capabilities like malware scanning of destination URLs. These are legitimate product features, but they add complexity that would obscure the core system design lessons. The architecture we describe can be extended to support them later without fundamental restructuring.

### 📋 Requirements at a Glance

| Category | Requirement | Target / Detail | Priority |
|----------|------------|-----------------|----------|
| **Functional** | Shorten URL | Long URL → short code | Must Have |
| **Functional** | Redirect | Short code → 302 redirect to original | Must Have |
| **Functional** | Custom Aliases | User-defined short codes (e.g. `my-brand`) | Nice to Have |
| **Functional** | Expiration | TTL per URL, auto-deactivate | Nice to Have |
| **Functional** | Analytics | Clicks, geography, devices, referrers | Nice to Have |
| **Functional** | User Accounts | Auth, dashboard, URL management | Nice to Have |
| **Non-Functional** | Redirect Latency | < 50ms (p95, cache hit), < 200ms (p95, miss) | Critical |
| **Non-Functional** | Throughput | 10,000+ reads/sec per instance | Critical |
| **Non-Functional** | Scale | 100M DAU, 1B URLs stored | High |
| **Non-Functional** | Availability | 99.9% uptime | High |
| **Non-Functional** | Uniqueness | Zero collisions, globally unique codes | Critical |
| **Non-Functional** | Consistency | Eventual (availability over consistency) | Medium |
| **Excluded** | Link editing, A/B rotation, teams, malware scanning | -- | Out of Scope |

---

## 3. 🧮 Back-of-Envelope Math: Why Scale Shapes Everything

Before drawing a single architecture diagram, we need to understand the numbers. Back-of-envelope estimation is not about precision -- it is about developing intuition for which problems are real and which are imaginary.

### 🚦 Traffic: From Users to Requests Per Second

We start with 100 million daily active users. If each user triggers one redirect per day on average (a conservative assumption -- many users click multiple short links), we get a baseline of 100 million redirects daily.

Converting to requests per second: a day has 86,400 seconds, but for quick estimation we round to 100,000 seconds (10^5). That gives us:

```
100,000,000 redirects / 100,000 seconds = 1,000 redirects/second (baseline)
```

But traffic is not evenly distributed. Peak hours might see 10x to 100x the average, depending on geography and usage patterns. At 10x peak, we are looking at 10,000 redirects per second. At 100x (a viral link scenario), we could face 100,000 redirects per second. We design for the 10x case and ensure the architecture can scale horizontally to handle the 100x case.

On the write side, if 10 million new URLs are created daily:

```
10,000,000 URLs / 86,400 seconds ≈ 116 URLs/second
Peak (3x): ≈ 350 URLs/second
```

This asymmetry -- 116 writes/second versus 10,000+ reads/second -- is what makes this a read-heavy system. The ratio is roughly 100:1, and that single fact drives many of our architectural choices: aggressive caching, the possibility of splitting read and write services independently, and the decision to keep the write path simple while optimizing the read path relentlessly.

### 💾 Storage: How Much Data Are We Holding?

Each URL record needs to store the short code, the original URL, a user reference, timestamps, and status flags. A reasonable estimate for a single record is about 500 bytes when we account for the URL itself (averaging around 100 bytes), the short code (8 bytes), timestamps (8 bytes each), metadata, and padding for future fields.

At 10 million new URLs per day:

```
10,000,000 URLs/day x 365 days = 3.65 billion URLs/year
3.65 billion x 500 bytes ≈ 1.8 TB/year
Over 5 years: ≈ 9 TB
```

For the analytics data, each click event records a timestamp, IP address, user-agent string, referrer, geographic information, and device classification. That comes to roughly 200 bytes per event. With 1 billion clicks per day:

```
1,000,000,000 clicks/day x 200 bytes = 200 GB/day
200 GB/day x 365 ≈ 73 TB/year
```

The URL data itself is modest -- 9 TB over five years is well within what a single modern database server can handle. But the analytics data at 73 TB per year is substantial and demands a strategy: partitioning, retention policies, or a dedicated analytics store.

Total storage for 5 years of URLs plus 1 year of analytics: approximately 82 TB.

### 📡 Bandwidth: Is the Network a Bottleneck?

For URL creation, each request carries roughly 1 KB (the long URL plus metadata). At 116 requests per second, that is about 116 KB/sec inbound -- under 1 Mbps. Negligible.

For redirects, each response is a small HTTP redirect (about 500 bytes of headers). At 11,574 requests per second:

```
11,574 x 500 bytes ≈ 5.8 MB/sec ≈ 46 Mbps
```

This is well within the capacity of any modern server's network interface. Network bandwidth is not a bottleneck for this system. The bottlenecks are database lookup latency and, at extreme scale, the number of concurrent connections a single server can handle.

### 🧊 Cache Sizing: The 80/20 Rule

URL access patterns follow a power-law distribution. A small fraction of URLs generate the vast majority of traffic. The classic 80/20 rule applies: roughly 20% of URLs account for 80% of all redirects.

If we cache the top 20% of daily active URLs:

```
10,000,000 daily active URLs x 20% = 2,000,000 URLs to cache
2,000,000 x 1 KB per cached entry ≈ 2 GB
With overhead and metadata: ≈ 5 GB per cache instance
```

Five gigabytes of cache memory can absorb 80% of all redirect traffic. That is a remarkably efficient use of resources, and it is why caching is the single most impactful optimization in this system.

### 💡 What the Numbers Tell Us

Several architectural decisions fall directly out of these calculations. The read-to-write ratio demands that we optimize the read path above all else. The modest URL storage size means a single database can hold all the data, so we do not *need* to shard -- but we should design so that sharding is possible if requirements change. The analytics volume requires partitioning and retention policies. And the cache size is small enough that a single Redis instance can handle it, though we will want replication for availability.

---

## 4. 🔑 The Core Challenge: Generating Short Codes

Everything in a URL shortener revolves around one question: how do we generate a unique, compact identifier for each URL? This is the central algorithmic problem of the system, and the strategy we choose ripples through every other design decision.

The input is a long URL like `https://example.com/products/category/shoes?color=red&size=10`. The output is a short code like `Ab3Kx9`. We need to produce these codes at scale, without collisions, across potentially many servers simultaneously.

### 🔤 Why Base62?

Before comparing generation strategies, we need to understand the encoding. Base62 uses 62 characters: lowercase letters (a-z), uppercase letters (A-Z), and digits (0-9). This alphabet is URL-safe, requires no escaping, and is case-sensitive, which doubles the effective alphabet compared to case-insensitive schemes.

The key insight is how dramatically the encoding affects the available key space for a given code length:

| Encoding | Characters | Combinations (6 chars) |
|----------|-----------|----------------------|
| Base10 | 0-9 | 1,000,000 (1 million) |
| Base36 | a-z, 0-9 | 2,176,782,336 (~2.1 billion) |
| Base62 | a-z, A-Z, 0-9 | 56,800,235,584 (~56 billion) |

With just 6 Base62 characters, we have 56 billion possible codes. With 7 characters, we reach 3.5 trillion. With 8, 218 trillion. Each additional character multiplies the space by 62 -- this is exponential growth, and it is why we can represent enormous numbers with very short strings.

A critical subtlety: increasing the code length from 6 to 8 characters adds only 2 bytes of storage per record (linear cost) but increases the key space by 62 x 62 = 3,844 times (exponential benefit). Storage cost grows linearly; key space grows exponentially. This asymmetry is one of the most important mental models in system design.

### 🔢 Strategy 1: Auto-Increment ID + Base62 Encoding

The simplest approach: insert the URL into the database, take the auto-incremented primary key, and convert it to Base62.

If the database assigns ID 125,789, we encode it as Base62 to get something like `Ab3Kx9`. Every ID is unique by definition (the database guarantees it), so every short code is unique by construction. No collision checking, no retries, no coordination.

This is elegant in its simplicity. It is fast, deterministic, and easy to reason about. Systems like Bitly and TinyURL are conceptually based on this idea.

The drawback is that the codes are sequential. If someone gets code `Ab3Kx9`, they can try `Ab3Ky0` and likely find another valid URL. This makes the entire URL database scrapeable by anyone willing to iterate through IDs. For many applications this is acceptable (the URLs are meant to be public anyway), but for some it is a security concern. The mitigation is to add a random offset or shuffle the encoding alphabet, which preserves uniqueness while hiding the sequence.

The deeper limitation is that auto-increment ties us to a single database sequence. In a distributed system with multiple database instances, coordinating a global auto-increment counter becomes a bottleneck or a single point of failure.

### #️⃣ Strategy 2: Hash Truncation (MD5 / SHA)

Take the long URL, compute its cryptographic hash (MD5 or SHA-256), and use the first 6-8 characters of the hash output as the short code.

This approach has an attractive property: the same URL always produces the same short code, which means we get deduplication for free. If two users shorten the same URL, they get the same short link.

But the problem is severe: truncating a hash introduces collisions. Two completely different URLs might produce the same first 6 characters. The system must check for collisions on every insert, and when a collision occurs, it must rehash with a salt and retry. At scale, collision frequency grows, and the retry logic adds unpredictable latency to the write path.

More fundamentally, the collision probability is governed by the Birthday Paradox. With a 6-character hex output (24 bits of entropy), collisions become likely after only about 4,000 entries -- far too small. Even with Base62 encoding of 6 characters (about 35.7 bits), collisions become problematic in the hundreds of millions of entries. This strategy does not scale cleanly, and we do not recommend it as the primary generation mechanism.

### 🎲 Strategy 3: Random String Generation

Generate a random 6-character Base62 string by picking each character independently from the 62-character alphabet. Check if the code already exists in the database. If it does, generate another. If not, use it.

This is conceptually simple and produces hard-to-predict codes (good for security). With 56 billion possible 6-character codes, the collision probability starts vanishingly small.

But "vanishingly small" is not "zero," and the Birthday Paradox strikes again. The probability of a collision depends not on the total key space but on the square root of the key space relative to the number of existing entries. With 1 billion URLs in a 56-billion-entry key space, we are filling 1.7% of the space. The collision probability per generation is low, but across millions of daily insertions, collisions will occur regularly enough to require robust retry logic.

Increasing to 8 characters transforms the picture dramatically. The key space jumps to 218 trillion, and 1 billion URLs occupies only 0.00000046% of the space. Collision probability becomes astronomically small -- but never zero. And every insert still requires a database lookup to confirm uniqueness, adding latency.

The fundamental tradeoff: random generation trades guaranteed uniqueness for probabilistic uniqueness. That tradeoff must be made consciously.

### ❄️ Strategy 4: Snowflake ID + Base62 (Our Choice)

Twitter's Snowflake algorithm generates unique [64-bit IDs](WHY_64_BIT_IDS.md) without any centralized coordination. Each ID is composed of three parts packed into a single long integer:

```
┌──────────────────────────────────────────────────────────────┐
│ 1 bit   │  41 bits      │ 10 bits    │ 12 bits              │
│ Unused  │  Timestamp    │ Machine ID │ Sequence Number      │
│  (0)    │  (ms since    │ (0-1023)   │ (0-4095)             │
│         │   epoch)      │            │                      │
└──────────────────────────────────────────────────────────────┘
```

The 41-bit timestamp (milliseconds since a custom epoch) gives us about 69 years of operation before rollover. The 10-bit machine ID supports up to 1,024 distinct generator instances running simultaneously. The 12-bit sequence number allows up to 4,096 IDs per millisecond per machine. Multiply those out: the theoretical maximum throughput is 1,024 machines x 4,096 IDs/ms = 4,194,304 IDs per millisecond, or over 4 billion IDs per second across the cluster.

After generating the 64-bit ID, we encode it in Base62 to produce the short code. A 64-bit number encodes to at most 11 Base62 characters, though in practice (with a recent custom epoch) the codes will be 7-8 characters.

This approach gives us everything we need:

✅ **Guaranteed uniqueness** -- the combination of timestamp, machine ID, and sequence number is unique by construction. No collision checking, no retries, no database lookups during generation.

✅ **No centralized coordination** -- each application server generates IDs independently using only its local clock and its assigned machine ID. There is no shared counter to become a bottleneck.

✅ **Time-ordering** -- because the most significant bits are the timestamp, IDs are roughly chronological. This is valuable for database indexing: B-tree indexes on time-ordered keys have better locality, which translates to faster range queries and more efficient storage.

✅ **Horizontal scalability** -- adding a new application server requires only assigning it a unique machine ID (0-1023). It can immediately begin generating IDs without consulting any other server.

⚠️ The one thing to watch is clock drift. If a server's clock moves backward (due to NTP adjustment, for example), the generator could produce duplicate timestamps. The implementation handles this by refusing to generate IDs if the clock has moved backward, throwing an exception instead. In practice, this is rare and can be mitigated by using a monotonic clock source.

Here is the core implementation:

```java
@Service
public class ShortCodeGenerator {

    private static final long EPOCH = 1609459200000L; // 2021-01-01
    private static final long MACHINE_ID_BITS = 10L;
    private static final long SEQUENCE_BITS = 12L;

    private final long machineId;
    private long sequence = 0L;
    private long lastTimestamp = -1L;

    public synchronized long generateId() {
        long timestamp = System.currentTimeMillis();

        if (timestamp < lastTimestamp) {
            throw new RuntimeException("Clock moved backwards");
        }

        if (timestamp == lastTimestamp) {
            sequence = (sequence + 1) & ((1L << SEQUENCE_BITS) - 1);
            if (sequence == 0) {
                timestamp = waitNextMillis(lastTimestamp);
            }
        } else {
            sequence = 0L;
        }

        lastTimestamp = timestamp;

        return ((timestamp - EPOCH) << (MACHINE_ID_BITS + SEQUENCE_BITS))
            | (machineId << SEQUENCE_BITS)
            | sequence;
    }

    public String generateShortCode() {
        long id = generateId();
        return Base62.encode(id);
    }
}
```

And the Base62 encoder:

```java
public class Base62 {
    private static final String ALPHABET =
        "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
    private static final int BASE = ALPHABET.length();

    public static String encode(long num) {
        StringBuilder sb = new StringBuilder();
        while (num > 0) {
            sb.append(ALPHABET.charAt((int)(num % BASE)));
            num /= BASE;
        }
        return sb.reverse().toString();
    }

    public static long decode(String str) {
        long num = 0;
        for (char c : str.toCharArray()) {
            num = num * BASE + ALPHABET.indexOf(c);
        }
        return num;
    }
}
```

### 📊 Comparing the Strategies

| Aspect | Auto-Increment + Base62 | Hash Truncation | Random String | Snowflake + Base62 |
|--------|------------------------|-----------------|---------------|-------------------|
| Uniqueness | Guaranteed | Must check | Must check | Guaranteed |
| Collision risk | None | Medium (truncation) | Low but nonzero | None |
| DB dependency for generation | Yes (sequence) | No | Yes (existence check) | No |
| Horizontal scaling | Difficult (single sequence) | Easy | Easy | Easy (up to 1024 nodes) |
| Predictability | Sequential, scrapeable | Deterministic per URL | Unpredictable | Roughly time-ordered |
| Performance | O(1) | O(1) + collision handling | O(1) + collision handling | O(1) |
| Production readiness | Good for single-node | Not recommended | Acceptable with retries | Excellent |

For a system that must scale horizontally, guarantee uniqueness, and avoid coordination bottlenecks, Snowflake + Base62 is the clear winner. It is more complex to implement than auto-increment, but the complexity is contained within the ID generator and does not leak into the rest of the system.

---

## 5. 📜 The API as a Contract

The API defines the contract between the system and its consumers. Every design choice in the API has downstream consequences for caching, security, and system behavior.

### ✏️ URL Creation

```http
POST /api/v1/urls
Content-Type: application/json
Authorization: Bearer <token> (optional)

{
  "longUrl": "https://www.example.com/very/long/url/path",
  "customAlias": "my-link",
  "expiresAt": "2026-12-31T23:59:59Z"
}
```

We use POST because creating a short URL is not idempotent -- calling it twice with the same long URL produces two different short codes (we intentionally chose not to deduplicate, because different users may want independent tracking for the same destination). The response includes the full short URL, the short code, creation timestamp, expiration, and a QR code URL.

Custom aliases require a uniqueness check before insertion. To prevent race conditions where two users simultaneously try to claim the same alias, we use a Redis-based reservation with a short TTL. The first request reserves the alias in Redis (a fast, atomic operation), creates the database record, and then releases the reservation. The second request sees the reservation and immediately returns a 409 Conflict.

### ↪️ Redirect

```http
GET /{shortCode}

Response: 302 Found
Location: https://www.example.com/very/long/url/path
```

This is the most performance-critical endpoint. Every millisecond matters. The response is a simple HTTP redirect -- no body, no rendering, just a `Location` header.

The choice between 301 (Moved Permanently) and 302 (Found) is consequential. A 301 tells the browser to cache the redirect permanently, so subsequent visits to the same short URL never reach our servers again. This is great for reducing server load but devastating for analytics -- we never see the repeat visits. A 302 tells the browser that the redirect is temporary, so every visit hits our servers and gets recorded.

We default to 302 because analytics are a core feature. The small additional server load from repeat visits is a worthwhile trade for complete click tracking. For URLs that are genuinely permanent and where analytics are not needed, we could offer 301 as an option.

### 📊 Analytics

```http
GET /api/v1/urls/{shortCode}/analytics?from=2026-01-01&to=2026-02-28&granularity=day
Authorization: Bearer <token>
```

Analytics endpoints require authentication because click data belongs to the URL's creator. The response includes total clicks, unique clicks, and breakdowns by date, country, device type, and referrer. The `granularity` parameter controls time-series resolution, which directly affects the query strategy on the backend (hourly aggregation hits many more rows than monthly).

### 🛑 Rate Limiting

Anonymous users are limited to 10 URL creations per hour per IP, and 1,000 redirects per hour per IP. Authenticated users get 100 creations and 10,000 redirects per hour. These limits are enforced using counters in Redis, where each key has a TTL matching the rate-limit window.

Every response includes rate-limit headers:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1708689000
```

This transparency lets well-behaved clients back off before hitting limits, reducing unnecessary 429 responses.

---

## 6. 🗄️ Data Modeling: PostgreSQL, Redis, and Why

### 🐘 Why PostgreSQL

The choice of a relational database over a NoSQL store is deliberate and grounded in the workload characteristics.

URL mappings are structurally simple -- a short code maps to a long URL, with some metadata. This is a natural fit for a relational table with a fixed schema. We need ACID transactions to guarantee that a short code and its URL are always stored atomically (no orphaned codes, no orphaned URLs). We need efficient secondary indexes on `short_code` for lookups and on `user_id` for user dashboard queries. And our analytics queries involve aggregations, grouping, and filtering that are naturally expressed in SQL.

NoSQL databases like MongoDB or Cassandra offer easier horizontal scaling, but for this system the trade-off is not worthwhile. Our URL data fits comfortably on a single server (500 GB for 1 billion URLs). The read path is dominated by caching, so the database handles primarily cache misses and writes. And PostgreSQL's partitioning capabilities handle the analytics data volume effectively.

### 🔗 The URLs Table

```sql
CREATE TABLE urls (
    id BIGSERIAL PRIMARY KEY,
    short_code VARCHAR(10) UNIQUE NOT NULL,
    original_url TEXT NOT NULL,
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    click_count BIGINT DEFAULT 0,

    CONSTRAINT check_short_code_length CHECK (length(short_code) >= 6)
);

CREATE INDEX idx_short_code ON urls(short_code);
CREATE INDEX idx_user_id ON urls(user_id);
CREATE INDEX idx_created_at ON urls(created_at);
CREATE INDEX idx_expires_at ON urls(expires_at) WHERE expires_at IS NOT NULL;
CREATE INDEX idx_user_active ON urls(user_id, is_active) WHERE is_active = TRUE;
```

Every column earns its place. The `id` is the internal primary key (the Snowflake-generated number before Base62 encoding). The `short_code` has a UNIQUE constraint that serves as a last line of defense against duplicates, even though our generation strategy already guarantees uniqueness. The `click_count` is a denormalized counter maintained for fast reads on the user dashboard -- computing click counts from the analytics table on every request would be prohibitively expensive.

The indexes deserve attention. The `short_code` index is the most critical -- it supports the redirect lookup, which is the system's hottest query. The partial index on `expires_at` (WHERE expires_at IS NOT NULL) is a space optimization: most URLs have no expiration, so indexing only the ones that do avoids wasting space on NULL entries. The composite partial index on `(user_id, is_active)` supports the user dashboard query "show me my active URLs" without scanning inactive ones.

We partition the URLs table by creation date (yearly partitions). This is forward-looking: it allows us to efficiently drop old data if retention policies are introduced, and it keeps each partition's indexes smaller and faster.

### 👤 The Users Table

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_email ON users(email);
```

Straightforward. The email index supports login lookups. We store only the password hash, never the plaintext.

### 📈 The Analytics Table

```sql
CREATE TABLE analytics (
    id BIGSERIAL PRIMARY KEY,
    url_id BIGINT NOT NULL REFERENCES urls(id) ON DELETE CASCADE,
    clicked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address INET,
    user_agent TEXT,
    referrer TEXT,
    country_code VARCHAR(2),
    city VARCHAR(100),
    device_type VARCHAR(50),
    browser VARCHAR(50),
    os VARCHAR(50)
) PARTITION BY RANGE (clicked_at);

CREATE INDEX idx_url_id_clicked_at ON analytics(url_id, clicked_at DESC);
CREATE INDEX idx_clicked_at ON analytics(clicked_at);

CREATE TABLE analytics_2026_03 PARTITION OF analytics
    FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
```

This table receives the highest write volume in the system -- up to 1 billion inserts per day. We partition by month so that each partition is independently manageable. Old partitions can be archived or dropped without affecting current data. The composite index on `(url_id, clicked_at DESC)` supports the most common analytics query: "show me clicks for this URL in reverse chronological order."

PostgreSQL's `INET` type for IP addresses is a deliberate choice over `VARCHAR(45)` -- it enables range queries on IP addresses and takes less storage.

### 🔴 Redis Cache Structure

Redis serves multiple roles in the system, each with its own key structure and TTL policy.

**URL Cache**: The primary use case. When a redirect request comes in, we check Redis before PostgreSQL. Each cached URL is stored as a simple key-value pair:

```
Key:   url:{shortCode}
Value: {original_url, expires_at, is_active}
TTL:   1 hour
```

The 1-hour TTL balances freshness against cache hit rate. Popular URLs will be re-cached naturally within the hour as they receive traffic.

**Click Count Cache**: Dashboard queries need fast access to click counts. Rather than querying the analytics table (billions of rows) or updating the `click_count` column in real-time (write amplification), we maintain a counter in Redis:

```
Key:   clicks:{shortCode}
Value: 1234
TTL:   5 minutes
```

The 5-minute TTL means the dashboard might show a count that is up to 5 minutes stale, which is acceptable for this use case.

**Rate Limit Counters**: Each rate-limited action has a counter with a TTL matching the rate-limit window:

```
Key:   ratelimit:{userId or IP}:{endpoint}
Value: 5
TTL:   3600 (1 hour)
```

**Alias Reservations**: To prevent race conditions during custom alias creation, we use a short-lived reservation:

```
Key:   alias:reserved:{customAlias}
Value: user:{userId}
TTL:   300 (5 minutes)
```

### 🔀 The Relationship Model

The data model has three entities with straightforward relationships. Users own URLs (one-to-many). URLs have analytics events (one-to-many). A URL can exist without a user (anonymous creation), which is why `user_id` uses `ON DELETE SET NULL` rather than `ON DELETE CASCADE`.

```
Users (1) ──── (N) URLs (1) ──── (N) Analytics
```

---

## 7. 🏗️ Architecture: Following a Request Through the System

The best way to understand the architecture is to follow a request through it. Let us trace both the read path (redirect) and the write path (URL creation) from the client to the response.

### 🗺️ The High-Level View

```
┌──────────────────────────────────────────────────────────────┐
│                         Client Layer                         │
│                    (Web Browser / Mobile)                     │
└───────────────────────────┬──────────────────────────────────┘
                            │
                            v
┌──────────────────────────────────────────────────────────────┐
│                         CDN / DNS                            │
│                  (CloudFlare / Route 53)                      │
└───────────────────────────┬──────────────────────────────────┘
                            │
                            v
┌──────────────────────────────────────────────────────────────┐
│                      Load Balancer                           │
│                   (Nginx / AWS ALB)                           │
│  ┌─────────────────────────────────────────────────────┐     │
│  │            Rate Limiting & DDoS Protection           │     │
│  └─────────────────────────────────────────────────────┘     │
└───────────────────────────┬──────────────────────────────────┘
                            │
                ┌───────────┴───────────┐
                │                       │
                v                       v
┌──────────────────────┐    ┌──────────────────────┐
│  Application Server  │    │  Application Server  │
│   (Spring Boot)      │    │   (Spring Boot)      │
│  ┌────────────────┐  │    │  ┌────────────────┐  │
│  │  URL Service   │  │    │  │  URL Service   │  │
│  │  Auth Service  │  │    │  │  Auth Service  │  │
│  │  Analytics Svc │  │    │  │  Analytics Svc │  │
│  └────────────────┘  │    │  └────────────────┘  │
└──────────┬───────────┘    └──────────┬───────────┘
           │                           │
           └───────────┬───────────────┘
                       │
       ┌───────────────┼───────────────┬────────────┐
       │               │               │            │
       v               v               v            v
┌────────────┐  ┌────────────┐  ┌──────────┐  ┌────────────┐
│   Redis    │  │ PostgreSQL │  │  Kafka   │  │    S3      │
│   Cache    │  │  Primary   │  │  Event   │  │  (QR Codes │
│            │  │   Store    │  │  Stream  │  │   Exports) │
└────────────┘  └────────────┘  └────┬─────┘  └────────────┘
                                     │
                                     v
                            ┌────────────────┐
                            │   Analytics    │
                            │   Consumer     │
                            │   Service      │
                            └────────┬───────┘
                                     │
                                     v
                            ┌────────────────┐
                            │   Analytics    │
                            │   Database     │
                            │  (PostgreSQL)  │
                            └────────────────┘
```

### 📖 The Read Path: Anatomy of a Redirect

A user clicks `https://sho.rt/Ab3Kx9`. Here is what happens, step by step:

**1️⃣ DNS Resolution**: The browser resolves `sho.rt` through DNS, which returns the IP of our CDN or load balancer. If we use CloudFlare, it also provides DDoS protection at this layer.

**2️⃣ Load Balancer**: The request arrives at the load balancer, which applies the first line of rate limiting and routes the request to a healthy application server using round-robin or least-connections. SSL termination happens here, so the app servers receive unencrypted traffic over the internal network.

**3️⃣ Application Server -- L1 Cache Check**: The app server first checks its local in-memory cache (Caffeine). This cache holds the 1,000 most popular URLs with a 5-minute TTL. If the URL is there, we have our answer in under 1 millisecond with zero network hops.

**4️⃣ Application Server -- L2 Cache Check**: On an L1 miss, we check Redis. This is a network round-trip to the Redis instance, typically 1-5 milliseconds. Redis holds up to 2 million cached URLs with a 1-hour TTL. At an 80% cache hit rate, most requests are satisfied here.

**5️⃣ Application Server -- Database Query**: On a Redis miss (roughly 20% of requests), we query PostgreSQL. The `short_code` index makes this a fast B-tree lookup, typically completing in 10-50 milliseconds depending on load. After getting the result, we populate both the Redis cache and the L1 cache for future requests.

**6️⃣ Validation**: Before redirecting, we check whether the URL is active and not expired. If the URL has an `expires_at` timestamp in the past, or `is_active` is false, we return a 404.

**7️⃣ Analytics Event**: We publish a click event to Kafka asynchronously. This is a fire-and-forget operation from the redirect path's perspective -- we do not wait for Kafka to acknowledge the event before sending the redirect response. This is critical for keeping redirect latency low.

**8️⃣ Redirect Response**: We send an HTTP 302 response with the `Location` header set to the original URL. The browser follows the redirect, and the user arrives at their destination.

The entire sequence, from request arrival to redirect response, targets under 50 milliseconds at the 95th percentile with a cache hit, and under 200 milliseconds on a cache miss.

### ✍️ The Write Path: Creating a Short URL

A user submits a long URL through the web interface or API.

**1️⃣ URL Validation**: The system validates the submitted URL. Is it syntactically valid? Does the domain resolve? Is it on a blocklist? These checks prevent the system from storing obviously broken or malicious URLs.

**2️⃣ Custom Alias Handling**: If the user requested a custom alias, we check its availability. First we check Redis for an active reservation, then PostgreSQL for an existing record. If available, we reserve it in Redis with a 5-minute TTL to prevent race conditions.

**3️⃣ Short Code Generation**: If no custom alias is requested, the Snowflake ID generator produces a unique 64-bit ID, which we encode in Base62 to get the short code. This happens entirely in-memory with no external calls.

**4️⃣ Database Insert**: We insert the URL record into PostgreSQL within a transaction. If the user provided a custom alias, the UNIQUE constraint on `short_code` serves as a final safety net against duplicates.

**5️⃣ Cache Population (Optional)**: For custom aliases and high-priority URLs, we proactively populate the Redis cache. For generated codes, we let the cache populate lazily on the first redirect.

**6️⃣ QR Code Generation (Async)**: If QR code generation is enabled, we dispatch it asynchronously to avoid blocking the creation response.

**7️⃣ Response**: We return the short URL, short code, creation timestamp, and QR code URL to the user.

### 📊 The Analytics Pipeline

The analytics path is deliberately decoupled from the redirect path. When a redirect occurs, the application server publishes a lightweight click event to a Kafka topic. That event contains the short code, a timestamp, the client's IP, user-agent string, and referrer header.

A separate analytics consumer service reads events from Kafka in batches (typically 100 events at a time). For each event, the consumer enriches the data: parsing the user-agent to extract device type, browser, and OS; performing a GeoIP lookup to determine country and city; and extracting the referrer domain. The enriched events are bulk-inserted into the analytics PostgreSQL table.

After a successful batch insert, the consumer updates the click counter in Redis and commits the Kafka offset. If processing fails, the offset is not committed, and Kafka will redeliver the batch on the next poll -- this gives us at-least-once processing semantics.

```
Redirect Service                    Kafka                  Analytics Consumer
      │                               │                          │
      │  publish click event (<1ms)   │                          │
      ├──────────────────────────────>│                          │
      │                               │  poll batch (100 events) │
      │                               │<─────────────────────────┤
      │                               │                          │
      │                               │       enrich events      │
      │                               │   (user-agent, GeoIP)    │
      │                               │                          │
      │                               │    bulk insert to DB     │
      │                               │                          │
      │                               │   update Redis counter   │
      │                               │                          │
      │                               │    commit Kafka offset   │
      │                               │<─────────────────────────┤
```

This architecture has several important properties. The redirect response time is completely independent of analytics processing. If the analytics consumer falls behind, events queue up in Kafka (which can buffer enormous volumes) without affecting user-facing latency. If the consumer crashes, it resumes from the last committed offset without data loss. And we can add additional consumers -- perhaps one that feeds a real-time dashboard, another that detects anomalous click patterns -- without modifying the redirect service at all.

---

## 8. ⚡ Caching: The Performance Multiplier

Caching is not a feature of this system; it is the single most important performance mechanism. Without caching, every one of the 11,574 redirects per second would hit PostgreSQL. With caching, 80% or more are served from memory in single-digit milliseconds. That is the difference between a system that needs dozens of database replicas and one that needs essentially one.

### 🏔️ Three Levels of Cache

We use a multi-level caching architecture where each level trades capacity for speed:

```
┌──────────────────────────────────────┐
│         Application Server           │
│                                      │
│  ┌─────────────────────────────┐     │
│  │   L1: In-Memory (Caffeine)  │     │    Capacity: ~1,000 URLs
│  │   Fastest, smallest         │     │    Latency: < 1ms
│  └─────────────┬───────────────┘     │    TTL: 5 minutes
│                │ Miss                │
│                v                     │
│  ┌─────────────────────────────┐     │
│  │   L2: Redis                 │     │    Capacity: ~2M URLs
│  │   Fast, shared              │     │    Latency: 1-5ms
│  └─────────────┬───────────────┘     │    TTL: 1 hour
│                │ Miss                │
│                v                     │
│  ┌─────────────────────────────┐     │
│  │   L3: PostgreSQL            │     │    Capacity: All URLs
│  │   Complete, slowest         │     │    Latency: 10-50ms
│  └─────────────────────────────┘     │    No TTL
└──────────────────────────────────────┘
```

**L1: In-memory cache (Caffeine)** lives inside each application server's JVM heap. It holds approximately 1,000 of the most-accessed URLs with a 5-minute TTL. Because it is in-process, there is no network overhead -- a cache hit is a HashMap lookup, completing in microseconds. The trade-off is that each server has its own independent L1 cache, so a URL cached on Server A is not cached on Server B. With consistent hashing at the load balancer, repeated requests for the same short code tend to land on the same server, improving L1 hit rates.

**L2: Redis cache** is a shared, network-accessible cache. It holds about 2 million URLs with a 1-hour TTL. Every application server talks to the same Redis instance (or cluster), so a URL cached by any server is available to all of them. The 1-hour TTL is a compromise: long enough that popular URLs stay warm, short enough that stale data does not linger. A Redis cache lookup completes in 1-5 milliseconds over the internal network.

**L3: PostgreSQL** is the source of truth. Every URL ever created is here. It has no TTL because it is not a cache -- it is the primary data store. A database lookup takes 10-50 milliseconds depending on current load and whether the relevant index pages are in PostgreSQL's own buffer pool.

### 💥 Cache Invalidation

The hardest problem in computer science (after naming things and off-by-one errors) is cache invalidation. We use three strategies, each suited to different situations:

**⏳ Time-based (TTL)**: The simplest and most reliable. Every cached entry has a time-to-live. After it expires, the next request triggers a fresh database lookup. This handles the common case: data changes infrequently, and brief staleness is acceptable. A user changes their URL's expiration time, and within an hour all caches reflect the change.

**📢 Event-based**: When a URL is deleted or deactivated, we explicitly remove it from Redis. This provides faster consistency for destructive operations -- a user deactivates their URL and it stops working within seconds, not an hour. L1 caches will still serve the old value until their shorter TTL expires, which is an acceptable window.

**😴 Lazy**: For expired URLs, we check the `expires_at` timestamp on every read, even from cache. If a cached URL has passed its expiration time, we treat it as a 404 and evict it from cache. This means we never redirect to an expired URL, regardless of cache state.

### 🔥 Cache Warming

Cold caches are a problem. After a deployment or cache failure, every request hits the database until the cache naturally fills up. This can create a "thundering herd" effect where a surge of database queries arrives simultaneously.

We mitigate this with scheduled cache warming. A nightly job (running at 2 AM, during low traffic) queries the analytics service for the 1,000 most popular URLs and preloads them into Redis:

```java
@Scheduled(cron = "0 0 2 * * *")
public void warmCache() {
    List<String> popularUrls = analyticsService.getTopUrls(1000);

    popularUrls.forEach(shortCode -> {
        Url url = urlRepository.findByShortCode(shortCode);
        redisTemplate.opsForValue().set(
            "url:" + shortCode,
            url.getOriginalUrl(),
            1, TimeUnit.HOURS
        );
    });
}
```

This ensures that the most frequently accessed URLs are always warm in cache, even after a restart.

---

## 9. 📈 Scaling the System

The beauty of this architecture is that different components scale differently, each according to its own bottleneck.

### 🖥️ Application Servers: Horizontal Scaling

A typical EC2 instance (T3 medium, for example) can handle approximately 1,000 concurrent requests. With peak loads of 10,000 to 100,000 redirects per second, we need 10 to 100 application server instances.

But not all requests are equal. The read path (redirects) sees 100x the traffic of the write path (URL creation). This asymmetry suggests splitting the system into two independently scalable services:

**Read Service**: Handles `GET /{shortCode}` requests. This service is stateless (all state is in Redis and PostgreSQL), so we can spin up as many instances as needed. With a good caching layer, each instance can handle 10,000+ requests per second because most of the work is a Redis lookup, not computation.

**Write Service**: Handles `POST /api/v1/urls` requests. This service needs far fewer instances because write volume is orders of magnitude lower. Each instance runs its own Snowflake ID generator (with a unique machine ID), so there is no coordination bottleneck.

An API gateway sits in front of both services, routing requests to the appropriate one based on the HTTP method and path. In a cloud environment, both services use autoscaling groups that adjust instance counts based on CPU utilization and request rate.

### 🗃️ Database Scaling

Our back-of-envelope math showed that 1 billion URLs occupy roughly 500 GB. Modern SSDs on cloud database instances can handle terabytes without difficulty. A single PostgreSQL instance is sufficient for the URL and user data.

The read load on the database is modest because Redis absorbs 80%+ of redirect traffic. The remaining 20% (cache misses) translates to roughly 2,000-7,000 database reads per second -- well within PostgreSQL's capabilities with proper indexing.

If we ever outgrow a single instance, the sharding strategy is straightforward: shard by short code using a modulus hash (e.g., `hash(short_code) % N` for N shards). Since every redirect query includes the short code, each query hits exactly one shard. There are no cross-shard joins in the redirect path.

For the analytics table, partitioning by time (monthly partitions) handles the write volume and keeps each partition's indexes manageable. Old partitions can be archived to cold storage when they fall outside the retention window.

### 🔴 Redis Scaling

Our cache requires approximately 5 GB, which fits comfortably in a single Redis instance. For availability, we run Redis with a replica. If the primary fails, the replica is promoted automatically.

If cache requirements grow beyond a single instance's memory, Redis Cluster provides horizontal scaling by partitioning the key space across multiple nodes.

Importantly, Redis is a *cache*, not a primary data store. If Redis goes down entirely, the system still works -- every request falls through to PostgreSQL. Latency increases (from ~5ms to ~50ms) but there is no data loss and no outage. This is what "graceful degradation" looks like in practice.

### 🟢 High Availability

Every component has a redundancy story:

🖥️ **Application servers**: Multiple instances behind a load balancer. If one crashes, the load balancer routes traffic to the remaining instances. Autoscaling replaces the failed instance within minutes.

🐘 **PostgreSQL**: A primary-replica configuration. The replica receives streaming replication from the primary. If the primary fails, the replica is promoted. Regular snapshots are stored in S3 for disaster recovery.

🔴 **Redis**: Primary-replica with automatic failover using Redis Sentinel. As noted above, Redis failure degrades performance but does not cause an outage.

📨 **Kafka**: Multi-broker deployment with topic replication. If a broker fails, other brokers hold replicas of every partition. Consumer groups rebalance automatically.

❄️ **The Snowflake ID generator**: This is the one component that requires careful attention. The generator state (last timestamp and sequence number) is in-memory and per-machine. If a server restarts, the generator resumes with the current timestamp and sequence 0, which is safe because time has advanced. The critical invariant is that machine IDs are never reused simultaneously. Machine ID assignment should go through a coordination service (like ZooKeeper or a simple configuration file) that ensures uniqueness.

---

## 10. ⚖️ Trade-offs and Design Decisions

Every design is a collection of trade-offs. Making them explicit helps us understand the system's strengths and weaknesses, and helps future engineers understand *why* it was built this way.

### ❄️ vs 🎲 — Snowflake + Base62 vs. Random Strings

We chose Snowflake because it guarantees uniqueness without database lookups during generation. The cost is slightly longer codes (7-8 characters versus the theoretical minimum of 6) and time-ordered patterns that a determined observer could analyze. For a URL shortener, the uniqueness guarantee and performance advantage far outweigh the minor increase in code length. If URL unpredictability were a strict security requirement (say, for generating password reset links), we would add an entropy suffix to the Snowflake-generated code.

### ↪️ vs ➡️ — 302 Redirect vs. 301 Redirect

We chose 302 (temporary redirect) as the default because it ensures every click reaches our servers and gets recorded. The alternative -- 301 (permanent redirect) -- would reduce server load by letting browsers cache the redirect, but would make our analytics data incomplete. For a system where analytics are a primary feature, this is an easy call. We leave the door open for users to opt into 301 for specific URLs where analytics are not needed.

### 🐘 vs 🍃 — PostgreSQL vs. NoSQL

We chose PostgreSQL over MongoDB or Cassandra for three reasons. First, ACID transactions protect the integrity of URL-to-code mappings and user data. Second, SQL's aggregation capabilities are essential for analytics queries. Third, the data volume fits a single instance, so we do not need the horizontal scaling that NoSQL databases are designed for. If the system grows to the point where a single PostgreSQL instance is insufficient, we would shard by short code rather than migrating to a different database.

### 🔄 Asynchronous Analytics vs. Synchronous Writes

We chose to decouple analytics from the redirect path using Kafka. The alternative -- writing click records synchronously during the redirect -- would add 10-50ms to every redirect. Given that redirects happen 100x more often than URL creations, this latency tax would dominate the system's performance characteristics. The cost of asynchronicity is slightly delayed analytics (seconds to minutes, depending on consumer throughput) and additional infrastructure (Kafka brokers, consumer services). For a system where redirect latency is the primary performance metric, this is the right trade-off.

### 🛡️ Aggressive Caching + Read Replicas

We chose to use both Redis caching and PostgreSQL read replicas, rather than one or the other. Redis handles the top 80% of traffic with single-digit millisecond latency. Read replicas handle the remaining 20% without impacting write performance on the primary. Either one alone would work, but together they provide defense in depth: if Redis fails, read replicas prevent the primary from being overwhelmed. If a read replica lags, Redis has already served the vast majority of requests.

### 🧱 vs 🧩 — Modular Monolith vs. Microservices

We chose a modular monolith -- a single deployable unit with logically separated internal services (URL service, auth service, analytics service). This is a pragmatic choice for a learning project. Microservices add operational complexity (service discovery, distributed tracing, inter-service communication) that would obscure the core system design lessons. The internal service boundaries are clean enough that extracting them into separate deployable units later is straightforward.

When the system graduates to production scale, the natural split point is between the URL/redirect service and the analytics service. These have different scaling characteristics (the redirect service is latency-critical and read-heavy; the analytics service is throughput-oriented and write-heavy) and different release cadences.

---

## 11. 🔮 What Comes Next

This design covers the foundational architecture, but a production system needs more. Here are the areas that warrant further investment, roughly in priority order.

### 👁️ Monitoring and Observability

We need comprehensive visibility into system behavior. This means structured logging (not just `System.out.println`), metrics collection (Prometheus or Micrometer), and distributed tracing (Jaeger or Zipkin). The key metrics to track are: redirect latency at p50/p95/p99, cache hit rate, database query latency, Kafka consumer lag, error rate by endpoint, and rate-limit trigger frequency. Alerting thresholds should be set conservatively at first and tuned based on observed baselines.

### 🔐 Security Hardening

Beyond rate limiting and input validation, we need to consider: URL scanning (checking destination URLs against malware and phishing databases), HTTPS enforcement everywhere, security headers (HSTS, X-Content-Type-Options, X-Frame-Options), audit logging for administrative actions, and secrets management (rotating database credentials, JWT signing keys).

### 🚀 Deployment Strategy

The system should be containerized with Docker and orchestrated with Docker Compose for local development. For production, Kubernetes provides the orchestration, autoscaling, and rolling deployment capabilities we need. A CI/CD pipeline should run tests (unit, integration, load) on every push and deploy to staging automatically. Production deployments should be blue-green or canary to minimize rollout risk.

### 💰 Cost Estimation

Running this system at the target scale involves: 10-100 application server instances (EC2 T3.medium at ~$30/month each), 1 PostgreSQL primary + 1 replica (RDS db.r5.xlarge at ~$500/month), 1 Redis primary + 1 replica (ElastiCache cache.r5.large at ~$250/month), 3 Kafka brokers (MSK at ~$150/month each), S3 for QR codes and backups, load balancer, and network transfer. A rough monthly estimate at moderate scale: $3,000-$10,000.

### 🗓️ Implementation Phases

The implementation follows three phases, designed to build complexity incrementally:

**🟩 Phase 1 (Week 1) -- Core Functionality**: Short URL creation, redirect, basic REST API, PostgreSQL setup, Docker environment. At the end of this phase, you have a working URL shortener.

**🟨 Phase 2 (Week 2) -- Advanced Features**: Custom aliases, user authentication, URL expiration, Redis caching, rate limiting. At the end of this phase, the system is feature-complete for a single-user scenario.

**🟧 Phase 3 (Week 3) -- Analytics and Optimization**: Click tracking, analytics dashboard, Kafka integration, QR code generation, database indexes and partitioning, load testing. At the end of this phase, the system demonstrates the key system design concepts at a meaningful scale.

### 🎯 Success Criteria

The design succeeds when these metrics are achieved:

| Category | Metric | Target |
|----------|--------|--------|
| Performance | Redirect latency (p50) | < 20ms |
| Performance | Redirect latency (p95) | < 50ms |
| Performance | Redirect latency (p99) | < 200ms |
| Performance | Cache hit rate | > 80% |
| Scalability | Throughput per instance | 10,000 req/sec |
| Scalability | Total URLs stored | 1M+ (test scale) |
| Reliability | Uptime | > 99.9% |
| Reliability | Data loss | Zero |
| Reliability | Error rate | < 0.1% |

---

## 🧠 Final Thoughts

The URL shortener is deceptive in its simplicity. The product is trivial -- paste a URL, get a short one back. But the engineering beneath it touches nearly every major concept in distributed systems design: unique ID generation across nodes, caching at multiple levels, asynchronous event processing, database partitioning, horizontal scaling, and the constant balancing of consistency against availability.

The most important lesson from this design is that constraints drive architecture. The 100:1 read-to-write ratio demanded aggressive caching and led us to a multi-level cache hierarchy. The need for globally unique codes without coordination led us to Snowflake IDs. The requirement for analytics without affecting redirect latency led us to Kafka and asynchronous processing. Every major architectural decision traces back to a specific constraint.

If you understand *why* each piece exists in this system -- not just *what* it is -- you understand the fundamentals of designing any read-heavy, low-latency, distributed system.
