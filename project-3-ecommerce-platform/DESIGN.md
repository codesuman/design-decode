# 🛒 Designing an E-Commerce Platform: A Microservices Engineering Narrative

---

## 📑 Table of Contents

1. [🎯 The Problem, Precisely Stated](#1-the-problem-precisely-stated)
2. [📐 Defining the Boundaries](#2-defining-the-boundaries)
3. [🧮 Back-of-Envelope Math: Why Scale Shapes Everything](#3-back-of-envelope-math-why-scale-shapes-everything)
4. [🧩 The Core Challenge: Decomposing into Services](#4-the-core-challenge-decomposing-into-services)
5. [🚪 The API Gateway: A Single Front Door](#5-the-api-gateway-a-single-front-door)
6. [📜 The APIs as Contracts](#6-the-apis-as-contracts)
7. [🗄️ Data Modeling: Database-per-Service and Why](#7-data-modeling-database-per-service-and-why)
8. [🔀 Inter-Service Communication: Sync, Async, and the Art of Choosing](#8-inter-service-communication-sync-async-and-the-art-of-choosing)
9. [🏗️ Architecture: Following a Request Through the System](#9-architecture-following-a-request-through-the-system)
10. [⚡ Caching: The Performance Multiplier](#10-caching-the-performance-multiplier)
11. [🔍 Search: Making Products Discoverable](#11-search-making-products-discoverable)
12. [📈 Scaling the System](#12-scaling-the-system)
13. [🛡️ Resilience: Designing for Failure](#13-resilience-designing-for-failure)
14. [⚖️ Trade-offs and Design Decisions](#14-trade-offs-and-design-decisions)
15. [🔮 What Comes Next](#15-what-comes-next)

---

## 1. 🎯 The Problem, Precisely Stated

An e-commerce platform appears straightforward on the surface. A seller lists products. A buyer browses, adds items to a cart, pays, and receives the goods. That is the entire user-facing behavior. Browse, cart, checkout, deliver.

But underneath that simplicity lies one of the most demanding distributed systems problems in software engineering. Unlike a URL shortener where the core problem is a single read-heavy lookup, an e-commerce platform must simultaneously coordinate inventory across warehouses, process payments reliably through third-party gateways, guarantee that two buyers cannot purchase the last unit of the same item, search across millions of products in milliseconds, and do all of this while every component could fail at any moment.

> [!IMPORTANT]
> What makes an e-commerce platform the ideal project for learning microservices is that it *demands* service decomposition. A URL shortener can live happily as a modular monolith -- the concerns are few and the data model is simple. An e-commerce platform, however, has genuinely distinct business domains (catalog, inventory, orders, payments, notifications) with different data shapes, different scaling characteristics, different failure modes, and different teams that would own them in a real organization. Microservices are not just possible here -- they are the natural architecture that emerges from the problem's structure.

This document walks through every significant design decision for such a system, explaining not just what we chose but why, what we deliberately chose *not* to do, and what the microservices patterns taught us along the way.

---

## 2. 📐 Defining the Boundaries

### ✅ What the System Must Do

The platform has several business capabilities that form its foundation. Each one maps naturally to a distinct service -- a theme we will revisit in the service decomposition section.

**Core Features (Must Have):**
- 📦 **Product Catalog** -- Sellers list products with descriptions, images, variants (size, color), and pricing. Buyers browse, filter, and search.
- 🔍 **Search & Discovery** -- Full-text search across millions of products with faceted filtering (by category, price range, brand, rating).
- 🛒 **Shopping Cart** -- Buyers add, remove, and update items. Carts persist across sessions for logged-in users and survive browser refreshes for guests.
- 💳 **Checkout & Payment** -- A multi-step flow: validate cart, reserve inventory, process payment, confirm order. This must be atomic from the user's perspective even though it spans multiple services.
- 📋 **Order Management** -- Track order lifecycle from placement through fulfillment to delivery. Support cancellations and returns.
- 📊 **Inventory Management** -- Real-time stock tracking. Prevent overselling. Reserve stock during checkout and release it on cancellation.

**Extended Features (Nice to Have):**
- ⭐ **Reviews & Ratings** -- Product reviews with verified purchase badges, helpful votes, and aggregate star ratings.
- 🔔 **Notifications** -- Order confirmations, shipping updates, promotional emails, and low-stock alerts for sellers.
- 📈 **Analytics** -- Sales dashboards, product performance metrics, user behavior tracking.
- 🎯 **Recommendations** -- "Customers who bought this also bought..." and personalized product suggestions.
- 🏷️ **Promotions** -- Discount codes, flash sales, and dynamic pricing.

### 🏋️ What the System Must Be

The non-functional requirements determine *how* we build, and for a microservices project, they are where the most important learning happens.

- **⏱️ Latency** -- Product page loads must complete in under 500 milliseconds (p95). Search results in under 200 milliseconds. Add-to-cart in under 300 milliseconds. Checkout is more tolerant at under 2 seconds because users expect a brief processing period.
- **🌍 Scale** -- We target 1 million daily active users, with a product catalog of 10 million items. During flash sales, traffic can spike 10-50x. The system must handle these spikes without degradation.
- **🟢 Availability** -- 99.99% uptime for the browsing and search path (revenue-generating). 99.9% for checkout (critical but less frequent). Every service must be independently deployable and independently recoverable.
- **🔒 Consistency** -- Different operations have different consistency requirements. Inventory must be strongly consistent (no overselling). Product catalog can be eventually consistent (a 30-second delay in seeing a new product is acceptable). Order state must be consistent within the order service but can be eventually consistent when viewed from other services.
- **🧩 Service Independence** -- Each service must be deployable, scalable, and recoverable independently. A failure in the Review Service must not prevent checkout. A failure in the Notification Service must not prevent order creation. This is the defining property of a well-designed microservices architecture.

### 🚫 What We Explicitly Exclude

We exclude multi-vendor marketplace features (where sellers compete on the same listing), real-time bidding/auctions, subscription commerce, internationalization (multiple currencies and languages), and machine learning model training for recommendations. These are legitimate features but would obscure the core microservices patterns we want to learn. The architecture we describe can be extended to support them.

### 📋 Requirements at a Glance

| Category | Requirement | Target / Detail | Priority |
|----------|------------|-----------------|----------|
| **Functional** | Product Catalog | CRUD, variants, images, categories | Must Have |
| **Functional** | Search | Full-text, faceted, autocomplete | Must Have |
| **Functional** | Shopping Cart | Add/remove/update, persistence, guest support | Must Have |
| **Functional** | Checkout | Cart validation → inventory → payment → order | Must Have |
| **Functional** | Order Management | Lifecycle tracking, cancellation, returns | Must Have |
| **Functional** | Inventory | Stock tracking, reservation, release | Must Have |
| **Functional** | Reviews & Ratings | Product reviews, verified purchase, aggregation | Nice to Have |
| **Functional** | Notifications | Email, SMS, push for order events | Nice to Have |
| **Functional** | Analytics | Sales, user behavior, product performance | Nice to Have |
| **Non-Functional** | Page Load Latency | < 500ms (p95) | Critical |
| **Non-Functional** | Search Latency | < 200ms (p95) | Critical |
| **Non-Functional** | Checkout Latency | < 2 seconds end-to-end | High |
| **Non-Functional** | Scale | 1M DAU, 10M products | High |
| **Non-Functional** | Availability | 99.99% browse, 99.9% checkout | Critical |
| **Non-Functional** | Inventory Consistency | Strong (no overselling) | Critical |
| **Non-Functional** | Service Independence | Independent deploy, scale, fail | Critical |
| **Excluded** | Multi-vendor marketplace, auctions, i18n, ML training | -- | Out of Scope |

---

## 3. 🧮 Back-of-Envelope Math: Why Scale Shapes Everything

Before drawing architecture diagrams, we need numbers. In a microservices system, the math matters even more than in a monolith because traffic is multiplied: a single user action on the frontend can fan out into 5-10 inter-service calls on the backend. Understanding this amplification factor is essential.

### 🚦 Traffic: From Users to Requests Per Second

We start with 1 million daily active users. Each user session involves browsing (viewing product pages, searching), carting (adding/removing items), and occasionally purchasing.

A typical user session looks like this:
- **10 product page views** per session (each page view triggers calls to Product Service, Inventory Service, and Review Service)
- **3 search queries** per session
- **2 cart operations** (add/update/remove)
- **0.05 purchases** per session (5% conversion rate -- industry average)

That gives us daily totals:

```
Product page views:  1,000,000 × 10 = 10,000,000/day
Search queries:      1,000,000 × 3  = 3,000,000/day
Cart operations:     1,000,000 × 2  = 2,000,000/day
Purchases:           1,000,000 × 0.05 = 50,000/day
```

Converting to requests per second (dividing by 86,400, rounding to 100,000 for estimation):

```
Product views:   100 req/sec baseline, 1,000 req/sec peak (10x)
Search queries:  30 req/sec baseline, 300 req/sec peak
Cart operations: 20 req/sec baseline, 200 req/sec peak
Purchases:       0.5 req/sec baseline, 5 req/sec peak
```

### 🔀 The Amplification Factor

Here is what makes microservices math different. A single product page view on the frontend becomes multiple backend calls:

```
1 product page view = 1 call to Product Service (product details)
                    + 1 call to Inventory Service (stock status)
                    + 1 call to Review Service (ratings summary)
                    + 1 call to Recommendation Service (related products)
                    + 1 call to Price Service (current price, promotions)
                    = 5 inter-service calls
```

At peak load with 1,000 product views per second, the internal network carries 5,000 inter-service requests per second -- just for product page views. Add search (which fans out to Elasticsearch plus Product Service for enrichment), cart operations (Cart Service plus Inventory Service for stock validation), and checkout (which triggers a saga across 4-5 services), and the total internal traffic reaches 10,000-15,000 requests per second at peak.

This amplification is a fundamental characteristic of microservices architecture. It is the price of decomposition. The benefit is that each of those 5,000 calls hits a service that can be independently scaled, deployed, and optimized. The cost is network overhead, latency from multiple hops, and the operational complexity of managing that traffic.

### 💾 Storage: How Much Data Are We Holding?

**Product Catalog:**
Each product has a name (~100 bytes), description (~2,000 bytes), category references (~50 bytes), pricing (~20 bytes), metadata (~200 bytes), and image URLs (~500 bytes). That is roughly 3 KB per product. With 10 million products:

```
10,000,000 products × 3 KB = 30 GB
With variants (avg 5 per product): ~50 GB total
```

**Orders:**
Each order averages 3 items. An order record with items, addresses, and status history is roughly 2 KB. With 50,000 orders per day:

```
50,000 orders/day × 365 days × 2 KB = 36.5 GB/year
Over 5 years: ~180 GB
```

**Reviews:**
Average review is 500 bytes (title + body + metadata). If 10% of purchasers leave reviews:

```
50,000 orders/day × 10% × 500 bytes × 365 = 913 MB/year
```

**Cart Data:**
Carts are ephemeral. At any moment, approximately 100,000 active carts exist (10% of DAU has an active cart), each averaging 500 bytes:

```
100,000 carts × 500 bytes = 50 MB
```

**Search Index:**
Elasticsearch indexes product data plus search-optimized fields. The index is roughly 2x the raw product data:

```
~100 GB for the search index
```

**Total storage over 5 years:** approximately 400-500 GB. This is significant but manageable -- it fits on a single large database server, though we will distribute it across service-specific databases for independence.

### 📡 Bandwidth and Network

Internal network traffic at peak: 15,000 requests/second × average 2 KB per request/response = 30 MB/sec ≈ 240 Mbps. This is well within the capacity of modern cloud networking (10 Gbps between instances in the same VPC). Network bandwidth is not the bottleneck; latency from sequential service calls is.

### 🧊 Cache Sizing

Product data follows a power-law distribution. The top 20% of products account for 80% of page views. Caching 2 million products (20% of 10M):

```
2,000,000 products × 5 KB (enriched cache entry) = 10 GB
```

Cart data: all active carts in Redis:

```
100,000 carts × 500 bytes = 50 MB
```

Session data:

```
1,000,000 sessions × 500 bytes = 500 MB
```

Total cache: approximately 12 GB. This fits in a single Redis instance (common configurations support 64-256 GB), though we will use a Redis Cluster for availability and to separate concerns (product cache vs. session store vs. rate limiting).

### 💡 What the Numbers Tell Us

Several architectural decisions emerge from these calculations:

1. **Product browsing dominates traffic** -- it is the hot path and must be optimized aggressively with caching and read replicas.
2. **The amplification factor means internal network calls must be fast** -- this pushes us toward co-locating services in the same data center and using efficient serialization (not XML).
3. **Checkout is rare but critical** -- 0.5 purchases/second at baseline is tiny, but each purchase triggers a distributed transaction across 4-5 services. Getting this right is architecturally complex even at low volume.
4. **Storage per service is modest** -- no single service needs to handle more than 100 GB. Database-per-service is economically feasible.
5. **Flash sale spikes are the real scaling challenge** -- 10-50x normal traffic for short bursts. Autoscaling must be fast, and caching must absorb the burst.

---

## 4. 🧩 The Core Challenge: Decomposing into Services

If generating unique IDs was the core algorithmic challenge of the URL shortener, then **service decomposition** is the core architectural challenge of a microservices system. Get it wrong, and you end up with a distributed monolith -- all the operational complexity of microservices with none of the benefits.

The question is deceptively simple: where do you draw the lines between services? The answer comes from Domain-Driven Design (DDD), specifically the concept of **Bounded Contexts**.

### 📖 Bounded Contexts: Where Domain-Driven Design Meets Microservices

A Bounded Context is a boundary within which a particular domain model is defined and applicable. The same real-world concept can mean different things in different contexts. Consider "Product":

- In the **Catalog Context**, a product is a rich entity with descriptions, images, categories, and search metadata. It is the thing buyers browse.
- In the **Inventory Context**, a product is a stock-keeping unit (SKU) with a quantity and warehouse location. It is the thing warehouses track.
- In the **Order Context**, a product is a line item with a price, quantity, and snapshot of the product details at the time of purchase. It is the thing the buyer paid for.
- In the **Review Context**, a product is an entity that can be reviewed. It has a product ID and an aggregate rating, but no pricing or inventory information.

Each of these is a valid model of "Product," and each is correct within its context. Trying to create a single Product model that satisfies all four contexts leads to a bloated, tightly coupled entity that changes for four different reasons. DDD tells us: let each context have its own model and manage its own data.

### 🗺️ Our Service Map

Applying Bounded Context analysis to the e-commerce domain, we identify the following services:

```
┌─────────────────────────────────────────────────────────────────┐
│                        API Gateway                               │
│                  (Routing, Auth, Rate Limiting)                   │
└──────┬──────────┬──────────┬──────────┬──────────┬──────────────┘
       │          │          │          │          │
       ▼          ▼          ▼          ▼          ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│   User   │ │ Product  │ │   Cart   │ │  Order   │ │  Search  │
│ Service  │ │ Service  │ │ Service  │ │ Service  │ │ Service  │
│          │ │          │ │          │ │          │ │          │
│ Auth,    │ │ Catalog, │ │ Cart ops,│ │ Orders,  │ │ Full-text│
│ Profiles,│ │ Categories│ │ Pricing, │ │ Saga     │ │ Faceted, │
│ RBAC     │ │ Variants │ │ Guest    │ │ Orchestr.│ │ Suggest  │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
       │          │          │          │          │
       ▼          ▼          ▼          ▼          ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│Inventory │ │ Payment  │ │ Review   │ │Notification│ │Analytics │
│ Service  │ │ Service  │ │ Service  │ │  Service  │ │ Service  │
│          │ │          │ │          │ │           │ │          │
│ Stock,   │ │ Stripe,  │ │ Ratings, │ │ Email,   │ │ Sales,   │
│ Reserve, │ │ Refunds, │ │ Verified │ │ SMS,     │ │ Behavior,│
│ Warehouse│ │ Methods  │ │ Purchase │ │ Push     │ │ Reports  │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
```

### 🔬 Why These Boundaries?

Each service boundary was drawn based on three criteria:

**1. Single Reason to Change:** Each service changes for exactly one business reason. The Product Service changes when catalog requirements evolve (new product attributes, new category hierarchies). The Payment Service changes when we add a new payment provider or change refund policies. These concerns never overlap.

**2. Independent Scaling:** Different services have radically different scaling needs. The Search Service must handle 300 queries/second at peak and needs Elasticsearch. The Payment Service handles 5 transactions/second and needs PCI compliance. Scaling them together would waste resources on one and starve the other.

**3. Independent Data Ownership:** Each service owns its data exclusively. No other service reads from or writes to another service's database. This is the most controversial and most important rule in microservices. We will explore why in the data modeling section.

### 🧬 Service Profiles

| Service | Data Store | Scale Need | Failure Impact | Communication |
|---------|-----------|------------|----------------|---------------|
| **User** | PostgreSQL | Low (auth only) | High (no login) | Sync (JWT validation) |
| **Product** | PostgreSQL | Medium (catalog reads) | High (no browsing) | Sync + Async events |
| **Cart** | Redis + PostgreSQL | Medium (session-tied) | Medium (can't add items) | Sync |
| **Order** | PostgreSQL | Low (purchases are rare) | Critical (lost revenue) | Saga (orchestrated) |
| **Inventory** | PostgreSQL | Medium (stock checks) | Critical (overselling) | Sync + Async events |
| **Payment** | PostgreSQL | Low | Critical (lost revenue) | Sync (external gateway) |
| **Search** | Elasticsearch | High (query-heavy) | Medium (fallback to catalog browse) | Async (index updates) |
| **Review** | MongoDB | Low | Low (no reviews visible) | Async events |
| **Notification** | PostgreSQL + queue | Low | Low (delayed notifications) | Async (fire-and-forget) |
| **Analytics** | PostgreSQL (partitioned) | Medium (writes) | None (offline processing) | Async (Kafka consumer) |

The "Failure Impact" column is critical for microservices design. It tells us which services need circuit breakers, which need fallbacks, and which can simply fail without affecting the user's primary journey. A failure in the Review Service should never prevent a purchase. A failure in the Inventory Service *must* prevent a purchase (we cannot sell what we do not have).

### ⚠️ The Distributed Monolith Anti-Pattern

The most common failure mode in microservices adoption is the **distributed monolith**: you split the code into separate services but they remain tightly coupled through shared databases, synchronous call chains, and coordinated deployments. The result is worse than a monolith -- you have all the operational complexity of distributed systems (network failures, serialization overhead, deployment orchestration) with none of the benefits (independent scaling, independent deployment, fault isolation).

Signs of a distributed monolith:
- Service A cannot deploy without also deploying Service B
- Service A reads directly from Service B's database
- A failure in one service cascades to all others through synchronous call chains
- All services must be deployed together in a specific order

We avoid this by enforcing three rules:
1. **No shared databases.** Each service has its own database. Period.
2. **Prefer asynchronous communication.** Services communicate through events whenever the use case allows.
3. **Design for failure.** Every synchronous call has a timeout, retry policy, and circuit breaker.

---

## 5. 🚪 The API Gateway: A Single Front Door

In a microservices architecture, the client should never need to know about the internal service topology. A mobile app should not need to know that product data comes from one service, inventory from another, and reviews from a third. The API Gateway provides a single entry point that abstracts this complexity.

### 🤔 Why Not Let Clients Call Services Directly?

Without a gateway, a single product page requires the client to make 5 separate HTTP calls to 5 different services, each with its own URL, authentication mechanism, and error format. This creates several problems:

1. **Chatty clients:** Mobile networks are slow and unreliable. Five sequential HTTP calls (each with TCP handshake, TLS negotiation, and DNS resolution) are dramatically slower than one aggregated call.
2. **Coupling:** The client now knows about every service's address and API format. Adding, removing, or restructuring a service requires updating every client.
3. **Cross-cutting concerns:** Authentication, rate limiting, logging, and CORS must be implemented in every service independently, leading to inconsistency and duplication.
4. **Security:** Exposing internal services directly to the internet increases the attack surface.

### 🏗️ Gateway Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                        API Gateway                             │
│                   (Spring Cloud Gateway)                       │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                   Route Definitions                      │  │
│  │  /api/v1/users/**    → USER-SERVICE                     │  │
│  │  /api/v1/products/** → PRODUCT-SERVICE                  │  │
│  │  /api/v1/cart/**     → CART-SERVICE                     │  │
│  │  /api/v1/orders/**   → ORDER-SERVICE                    │  │
│  │  /api/v1/search/**   → SEARCH-SERVICE                   │  │
│  │  /api/v1/reviews/**  → REVIEW-SERVICE                   │  │
│  │  /api/v1/inventory/**→ INVENTORY-SERVICE                │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │   Auth   │ │   Rate   │ │  Circuit │ │   Request        │ │
│  │  Filter  │ │  Limiter │ │  Breaker │ │   Logging        │ │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────────┘ │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              Service Discovery (Eureka)                  │  │
│  │   Gateway discovers service instances dynamically       │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

### 🔑 Authentication at the Gateway

The gateway handles JWT validation so that downstream services do not need to. When a request arrives:

1. The gateway extracts the JWT from the `Authorization` header.
2. It validates the token's signature and expiration using the public key from the User Service.
3. If valid, it extracts the user ID and roles from the token claims and forwards them as headers (`X-User-Id`, `X-User-Roles`) to the downstream service.
4. If invalid or missing (for protected endpoints), it returns 401 immediately.

This means downstream services can trust the `X-User-Id` header without performing their own token validation. They only need to check authorization (does this user have permission to perform this action?), not authentication (is this user who they claim to be?).

```java
@Component
public class AuthenticationFilter implements GatewayFilter {

    private final JwtTokenProvider tokenProvider;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = extractToken(exchange.getRequest());

        if (token != null && tokenProvider.validateToken(token)) {
            Claims claims = tokenProvider.getClaims(token);

            ServerHttpRequest mutatedRequest = exchange.getRequest().mutate()
                .header("X-User-Id", claims.getSubject())
                .header("X-User-Roles", claims.get("roles", String.class))
                .build();

            return chain.filter(exchange.mutate().request(mutatedRequest).build());
        }

        if (isProtectedRoute(exchange.getRequest())) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        return chain.filter(exchange);
    }
}
```

### 🔄 Service Discovery

In a dynamic environment (Kubernetes, auto-scaling groups), service instances come and go. The gateway cannot use hardcoded addresses. Instead, each service registers itself with a **Service Discovery** server (Eureka) on startup, reporting its address and health status. The gateway queries Eureka to find healthy instances and load-balances across them.

```
Service starts → Registers with Eureka ("I am PRODUCT-SERVICE at 10.0.1.42:8080")
                                        ↕
Gateway receives request → Queries Eureka ("Where is PRODUCT-SERVICE?")
                        → Gets [10.0.1.42:8080, 10.0.1.43:8080, 10.0.1.44:8080]
                        → Routes to one instance using round-robin
```

If an instance crashes, it stops sending heartbeats to Eureka, which deregisters it after a configurable timeout (default 90 seconds). The gateway's next request sees only healthy instances.

### ⚡ Rate Limiting at the Gateway

Rate limiting is a gateway concern because it must apply before any work is done by downstream services. We use a **Token Bucket** algorithm backed by Redis:

```
Key:   ratelimit:{userId or IP}:{endpoint-class}
Value: {tokens_remaining, last_refill_timestamp}
TTL:   1 hour
```

| User Type | Browse | Search | Cart | Checkout |
|-----------|--------|--------|------|----------|
| Anonymous | 100/min | 30/min | 10/min | 2/min |
| Authenticated | 500/min | 100/min | 50/min | 10/min |
| Premium | Unlimited | 500/min | Unlimited | 50/min |

Rate limit headers are returned on every response so clients can self-throttle:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1708689000
```

---

## 6. 📜 The APIs as Contracts

In a microservices system, APIs are more than endpoints -- they are the contracts between independently deployed services. Breaking an API contract breaks every service that depends on it. This is why API design in microservices demands more discipline than in a monolith.

### 📦 Product Service API

```http
GET /api/v1/products?category=shoes&brand=nike&minPrice=50&maxPrice=200&page=0&size=20&sort=price,asc
Authorization: Bearer <token> (optional)

Response: 200 OK
{
  "content": [
    {
      "id": 12345,
      "name": "Nike Air Max 90",
      "slug": "nike-air-max-90",
      "description": "Classic sneaker...",
      "brand": "Nike",
      "category": {
        "id": 42,
        "name": "Shoes",
        "path": ["Clothing", "Footwear", "Shoes"]
      },
      "basePrice": 129.99,
      "currentPrice": 109.99,
      "currency": "USD",
      "images": [
        { "url": "https://cdn.example.com/img/12345_1.jpg", "isPrimary": true },
        { "url": "https://cdn.example.com/img/12345_2.jpg", "isPrimary": false }
      ],
      "variants": [
        { "id": 67890, "sku": "NAM90-RED-10", "attributes": { "color": "Red", "size": "10" }, "price": 109.99, "inStock": true },
        { "id": 67891, "sku": "NAM90-BLU-10", "attributes": { "color": "Blue", "size": "10" }, "price": 109.99, "inStock": false }
      ],
      "averageRating": 4.3,
      "reviewCount": 287,
      "createdAt": "2025-06-15T10:30:00Z"
    }
  ],
  "page": { "number": 0, "size": 20, "totalElements": 1523, "totalPages": 77 }
}
```

Note that the product response includes `averageRating` and `reviewCount` even though reviews are owned by the Review Service. This is **data denormalization across service boundaries** -- the Product Service stores a cached copy of the rating data, updated asynchronously via events from the Review Service. We will explore this pattern in the inter-service communication section.

```http
GET /api/v1/products/{productId}

Response: 200 OK
{
  "id": 12345,
  "name": "Nike Air Max 90",
  ... (full product details as above)
  "relatedProducts": [
    { "id": 12346, "name": "Nike Air Max 95", "currentPrice": 139.99, "primaryImage": "..." }
  ]
}
```

The single-product endpoint includes `relatedProducts` -- this data comes from the Recommendation Service. The API Gateway (or the Product Service itself) aggregates data from multiple sources into a single response, saving the client from making multiple calls.

### 🛒 Cart Service API

```http
POST /api/v1/cart/items
Authorization: Bearer <token>
{
  "productId": 12345,
  "variantId": 67890,
  "quantity": 2
}

Response: 200 OK
{
  "cartId": "cart_abc123",
  "items": [
    {
      "productId": 12345,
      "variantId": 67890,
      "productName": "Nike Air Max 90",
      "variantAttributes": { "color": "Red", "size": "10" },
      "quantity": 2,
      "unitPrice": 109.99,
      "totalPrice": 219.98,
      "inStock": true
    }
  ],
  "subtotal": 219.98,
  "itemCount": 2
}
```

The Cart Service stores product names and prices at the time items are added. This is not denormalization for performance -- it is a deliberate snapshot. If the product's price changes after the user adds it to their cart, we show the price they saw when they added it. Price reconciliation happens at checkout time.

```http
PUT /api/v1/cart/items/{productId}
Authorization: Bearer <token>
{ "quantity": 3 }

DELETE /api/v1/cart/items/{productId}
Authorization: Bearer <token>

GET /api/v1/cart
Authorization: Bearer <token>
```

For guest users without a JWT, the Cart Service uses a session cookie (`X-Cart-Session`) to identify the cart. When a guest user later signs in, we merge their guest cart with any existing authenticated cart.

### 💳 Order Service API

```http
POST /api/v1/orders
Authorization: Bearer <token>
{
  "shippingAddressId": 456,
  "paymentMethodId": "pm_789",
  "items": [
    { "productId": 12345, "variantId": 67890, "quantity": 2 }
  ]
}

Response: 202 Accepted
{
  "orderId": "ORD-20260311-ABC123",
  "status": "PROCESSING",
  "message": "Order is being processed. You will receive a confirmation shortly.",
  "estimatedConfirmation": "2026-03-11T14:32:00Z"
}
```

Notice the **202 Accepted** status code, not 201 Created. This is intentional. Order creation triggers a multi-service saga (inventory reservation, payment processing, order confirmation) that takes seconds to complete. The API acknowledges receipt immediately and processes the order asynchronously. The client polls for status or receives a WebSocket/push notification when the order is confirmed or rejected.

```http
GET /api/v1/orders/{orderId}
Authorization: Bearer <token>

Response: 200 OK
{
  "orderId": "ORD-20260311-ABC123",
  "status": "CONFIRMED",
  "items": [...],
  "subtotal": 219.98,
  "shipping": 9.99,
  "tax": 18.70,
  "total": 248.67,
  "shippingAddress": {...},
  "paymentSummary": { "method": "Visa ending in 4242", "status": "CHARGED" },
  "timeline": [
    { "status": "PROCESSING", "timestamp": "2026-03-11T14:30:00Z" },
    { "status": "CONFIRMED", "timestamp": "2026-03-11T14:30:04Z" },
    { "status": "SHIPPED", "timestamp": "2026-03-12T09:15:00Z", "trackingNumber": "1Z999..." }
  ],
  "createdAt": "2026-03-11T14:30:00Z"
}
```

### 🔍 Search Service API

```http
GET /api/v1/search?q=running+shoes&category=shoes&minPrice=50&maxPrice=200&brand=nike,adidas&rating=4&page=0&size=20

Response: 200 OK
{
  "results": [...],
  "facets": {
    "categories": [
      { "name": "Running Shoes", "count": 342 },
      { "name": "Trail Shoes", "count": 87 }
    ],
    "brands": [
      { "name": "Nike", "count": 156 },
      { "name": "Adidas", "count": 128 }
    ],
    "priceRanges": [
      { "range": "$50-$100", "count": 234 },
      { "range": "$100-$200", "count": 189 }
    ]
  },
  "suggestions": ["running shoes for flat feet", "running shoes women"],
  "totalResults": 1523,
  "queryTimeMs": 42
}
```

The Search API returns **facets** -- aggregated counts for each filter dimension. This is what enables the "Filter by" sidebar on e-commerce sites. Elasticsearch computes these aggregations in the same query that returns results, which is one of the key reasons we use it instead of PostgreSQL's full-text search.

### 📐 API Versioning Strategy

We use URL path versioning (`/api/v1/`, `/api/v2/`) because it is explicit, discoverable, and easy to route at the gateway level. When we need to make a breaking change to an API, we deploy the new version alongside the old one and deprecate the old one with a timeline. This allows clients to migrate at their own pace.

Non-breaking changes (adding optional fields, new endpoints) go into the current version without incrementing.

---

## 7. 🗄️ Data Modeling: Database-per-Service and Why

### 🏛️ The Most Important Rule in Microservices

**Each service owns its data. No other service reads from or writes to that database. Ever.**

This is the rule that most teams violate first and regret most. It seems wasteful -- why maintain separate PostgreSQL instances for User and Order when they could share one? Why duplicate product names in the Cart and Order databases when the Product Service already has them?

The answer is coupling. A shared database is a shared contract. If the Product Service changes its `products` table schema (renames a column, changes a data type, splits a table), every service that queries that table must update simultaneously. You have lost independent deployability -- the defining benefit of microservices. You have rebuilt the monolith, just spread across multiple processes.

Database-per-service means:
- **Schema independence:** Each service evolves its schema at its own pace.
- **Technology independence:** The Review Service can use MongoDB (document model suits reviews), while the Order Service uses PostgreSQL (ACID transactions suit financial records).
- **Scaling independence:** The Search Service can have a dedicated Elasticsearch cluster sized for query throughput, while the Notification Service needs only a tiny PostgreSQL instance.
- **Failure independence:** If the Review Service's MongoDB goes down, the Product Service's PostgreSQL is unaffected.

The cost is data duplication and eventual consistency. We accept this cost consciously.

### 👤 User Service Database (PostgreSQL)

```sql
-- The User Service owns authentication and profile data.
-- Other services reference user IDs but never query this database directly.

CREATE TABLE users (
    id          BIGSERIAL PRIMARY KEY,
    email       VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name  VARCHAR(100),
    last_name   VARCHAR(100),
    phone       VARCHAR(20),
    role        VARCHAR(20) DEFAULT 'CUSTOMER',
    is_active   BOOLEAN DEFAULT TRUE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE addresses (
    id            BIGSERIAL PRIMARY KEY,
    user_id       BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    label         VARCHAR(50),
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255),
    city          VARCHAR(100) NOT NULL,
    state         VARCHAR(100),
    country       VARCHAR(100) NOT NULL,
    postal_code   VARCHAR(20) NOT NULL,
    is_default    BOOLEAN DEFAULT FALSE,
    created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE refresh_tokens (
    id          BIGSERIAL PRIMARY KEY,
    user_id     BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token       VARCHAR(500) UNIQUE NOT NULL,
    expires_at  TIMESTAMP NOT NULL,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_addresses_user_id ON addresses(user_id);
CREATE INDEX idx_refresh_tokens_token ON refresh_tokens(token);
CREATE INDEX idx_refresh_tokens_user_expires ON refresh_tokens(user_id, expires_at);
```

The `role` column uses a simple enum (`CUSTOMER`, `SELLER`, `ADMIN`) rather than a full RBAC join table. For a learning project, this simplification is acceptable. In production, a role-permission mapping table would provide finer-grained access control.

### 📦 Product Service Database (PostgreSQL)

```sql
-- The Product Service owns the catalog: products, categories, variants, and images.

CREATE TABLE categories (
    id        SERIAL PRIMARY KEY,
    name      VARCHAR(100) NOT NULL,
    slug      VARCHAR(100) UNIQUE NOT NULL,
    parent_id INT REFERENCES categories(id) ON DELETE SET NULL,
    level     INT NOT NULL DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE TABLE products (
    id             BIGSERIAL PRIMARY KEY,
    name           VARCHAR(255) NOT NULL,
    slug           VARCHAR(255) UNIQUE NOT NULL,
    description    TEXT,
    category_id    INT NOT NULL REFERENCES categories(id),
    brand          VARCHAR(100),
    base_price     DECIMAL(10, 2) NOT NULL,
    current_price  DECIMAL(10, 2) NOT NULL,
    currency       VARCHAR(3) DEFAULT 'USD',
    is_active      BOOLEAN DEFAULT TRUE,
    average_rating DECIMAL(2, 1) DEFAULT 0.0,
    review_count   INT DEFAULT 0,
    created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE product_variants (
    id             BIGSERIAL PRIMARY KEY,
    product_id     BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    sku            VARCHAR(100) UNIQUE NOT NULL,
    attributes     JSONB NOT NULL,
    price_override DECIMAL(10, 2),
    is_active      BOOLEAN DEFAULT TRUE
);

CREATE TABLE product_images (
    id            BIGSERIAL PRIMARY KEY,
    product_id    BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    url           TEXT NOT NULL,
    alt_text      VARCHAR(255),
    is_primary    BOOLEAN DEFAULT FALSE,
    display_order INT DEFAULT 0
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_brand ON products(brand);
CREATE INDEX idx_products_active ON products(is_active) WHERE is_active = TRUE;
CREATE INDEX idx_products_slug ON products(slug);
CREATE INDEX idx_variants_product ON product_variants(product_id);
CREATE INDEX idx_variants_sku ON product_variants(sku);
CREATE INDEX idx_images_product ON product_images(product_id);
```

Notice `average_rating` and `review_count` in the `products` table. This is the denormalized data from the Review Service. When the Review Service publishes a `ReviewCreated` or `ReviewDeleted` event on Kafka, the Product Service's event consumer recalculates the aggregate and updates these columns. The alternative -- calling the Review Service synchronously on every product page view -- would add latency and create a dependency that could take down product browsing if reviews are unavailable.

The `attributes` column in `product_variants` uses PostgreSQL's JSONB type. This is a deliberate trade-off: attributes vary wildly across product types (shoes have size and color; laptops have RAM and storage; books have format), and modeling every possible attribute as a column would be impractical. JSONB gives us schema flexibility while still supporting indexed queries.

### 📊 Inventory Service Database (PostgreSQL)

```sql
-- The Inventory Service owns stock levels and reservations.
-- This is the source of truth for "how many units are available."

CREATE TABLE inventory (
    id              BIGSERIAL PRIMARY KEY,
    product_id      BIGINT NOT NULL,
    variant_id      BIGINT NOT NULL,
    sku             VARCHAR(100) NOT NULL,
    total_quantity  INT NOT NULL DEFAULT 0,
    reserved        INT NOT NULL DEFAULT 0,
    warehouse_code  VARCHAR(20) DEFAULT 'DEFAULT',
    low_stock_threshold INT DEFAULT 10,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT check_available CHECK (total_quantity >= reserved),
    CONSTRAINT check_non_negative CHECK (total_quantity >= 0 AND reserved >= 0),
    UNIQUE(variant_id, warehouse_code)
);

CREATE TABLE inventory_reservations (
    id              BIGSERIAL PRIMARY KEY,
    order_id        VARCHAR(50) NOT NULL,
    variant_id      BIGINT NOT NULL,
    quantity         INT NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'RESERVED',
    reserved_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at      TIMESTAMP NOT NULL,

    CONSTRAINT check_reservation_status CHECK (status IN ('RESERVED', 'CONFIRMED', 'RELEASED', 'EXPIRED'))
);

CREATE INDEX idx_inventory_variant ON inventory(variant_id);
CREATE INDEX idx_inventory_sku ON inventory(sku);
CREATE INDEX idx_inventory_low_stock ON inventory(total_quantity) WHERE total_quantity <= low_stock_threshold;
CREATE INDEX idx_reservations_order ON inventory_reservations(order_id);
CREATE INDEX idx_reservations_status ON inventory_reservations(status) WHERE status = 'RESERVED';
CREATE INDEX idx_reservations_expires ON inventory_reservations(expires_at) WHERE status = 'RESERVED';
```

The inventory schema deserves special attention because it must guarantee strong consistency -- the `CHECK (total_quantity >= reserved)` constraint prevents overselling at the database level.

The `inventory_reservations` table is central to the checkout saga. When a user starts checkout, inventory is *reserved* (not deducted) for a configurable period (e.g., 10 minutes). If payment succeeds, the reservation is *confirmed* and the reserved quantity becomes a permanent deduction. If payment fails or times out, the reservation is *released* and the stock becomes available again. This two-phase approach prevents the scenario where stock is deducted but payment never completes.

```
Available stock = total_quantity - reserved
```

A scheduled job runs every minute to release expired reservations -- the safety net for cases where the saga fails to clean up.

### 📋 Order Service Database (PostgreSQL)

```sql
-- The Order Service owns the complete order lifecycle.

CREATE TABLE orders (
    id                BIGSERIAL PRIMARY KEY,
    order_number      VARCHAR(50) UNIQUE NOT NULL,
    user_id           BIGINT NOT NULL,
    status            VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    subtotal          DECIMAL(10, 2) NOT NULL,
    shipping_cost     DECIMAL(10, 2) DEFAULT 0.00,
    tax               DECIMAL(10, 2) DEFAULT 0.00,
    total             DECIMAL(10, 2) NOT NULL,
    shipping_address  JSONB NOT NULL,
    payment_intent_id VARCHAR(100),
    notes             TEXT,
    created_at        TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at        TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT check_order_status CHECK (status IN (
        'PENDING', 'INVENTORY_RESERVED', 'PAYMENT_PROCESSING',
        'CONFIRMED', 'SHIPPED', 'DELIVERED', 'CANCELLED', 'REFUNDED'
    ))
);

CREATE TABLE order_items (
    id                BIGSERIAL PRIMARY KEY,
    order_id          BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id        BIGINT NOT NULL,
    variant_id        BIGINT,
    product_name      VARCHAR(255) NOT NULL,
    variant_attributes JSONB,
    sku               VARCHAR(100),
    quantity          INT NOT NULL,
    unit_price        DECIMAL(10, 2) NOT NULL,
    total_price       DECIMAL(10, 2) NOT NULL
);

CREATE TABLE order_events (
    id         BIGSERIAL PRIMARY KEY,
    order_id   BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    event_type VARCHAR(50) NOT NULL,
    event_data JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_number ON orders(order_number);
CREATE INDEX idx_orders_created ON orders(created_at DESC);
CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_events_order ON order_events(order_id);
```

The `shipping_address` is stored as JSONB, not as a foreign key to the User Service's addresses table. This is deliberate -- the order must preserve the address as it was at the time of purchase. If the user later updates their address, it should not change the shipping destination of an already-placed order. This is an example of the **snapshot pattern**: capturing a point-in-time copy of data from another context.

Similarly, `order_items` stores `product_name`, `variant_attributes`, and `unit_price` -- snapshots of data from the Product Service at purchase time. If the product is later renamed or repriced, the order record remains accurate.

The `order_events` table implements **event sourcing light**. Every state transition (PENDING → INVENTORY_RESERVED → PAYMENT_PROCESSING → CONFIRMED) is recorded as an event. This gives us a complete audit trail and the ability to debug order issues by replaying the event sequence.

### 🛒 Cart Service Data (Redis + PostgreSQL)

```
Redis (primary store for active carts):
Key:   cart:{userId} or cart:session:{sessionId}
Value: {
    "items": [
        {
            "productId": 12345,
            "variantId": 67890,
            "productName": "Nike Air Max 90",
            "variantAttributes": {"color": "Red", "size": "10"},
            "quantity": 2,
            "unitPrice": 109.99,
            "addedAt": "2026-03-11T14:00:00Z"
        }
    ],
    "updatedAt": "2026-03-11T14:05:00Z"
}
TTL: 30 days (logged-in users), 7 days (guest carts)
```

Carts live in Redis because they are accessed frequently, modified frequently, and have a natural expiration. Redis provides sub-millisecond reads and writes for this use case. For logged-in users, we also persist a backup to PostgreSQL asynchronously (every 5 minutes or on significant changes), so that cart data survives a Redis failure.

### ⭐ Review Service Database (MongoDB)

```javascript
// MongoDB is chosen for reviews because the data is document-shaped,
// has variable structure (some reviews have images, some don't),
// and does not require cross-document transactions.

{
  _id: ObjectId("..."),
  productId: NumberLong(12345),
  userId: NumberLong(789),
  userName: "John D.",
  rating: 4,
  title: "Great shoes for daily running",
  content: "I've been using these for three months...",
  images: [
    "https://cdn.example.com/reviews/img1.jpg",
    "https://cdn.example.com/reviews/img2.jpg"
  ],
  verifiedPurchase: true,
  helpfulVotes: 42,
  status: "APPROVED",
  createdAt: ISODate("2026-02-15T10:30:00Z"),
  updatedAt: ISODate("2026-02-15T10:30:00Z")
}

// Indexes
db.reviews.createIndex({ productId: 1, createdAt: -1 })
db.reviews.createIndex({ userId: 1 })
db.reviews.createIndex({ productId: 1, rating: 1 })
db.reviews.createIndex({ status: 1 })
```

MongoDB is a deliberate choice here. Reviews are self-contained documents. There are no joins needed -- you never query "all reviews for products in category X." You query "all reviews for product Y" -- a simple document lookup. MongoDB's flexible schema also accommodates future review types (video reviews, Q&A) without schema migrations.

### 🔀 How Data Stays in Sync Across Services

Since each service owns its data, how does the Product Service know the average rating from the Review Service? How does the Search Service know about new products?

The answer is **event-driven synchronization**. When data changes in one service, it publishes an event to Kafka. Other services subscribe to relevant topics and update their local copies.

```
Review Service                     Kafka                      Product Service
     │                               │                              │
     │  ReviewCreated event           │                              │
     │  {productId, rating, ...}      │                              │
     ├──────────────────────────────>│                              │
     │                               │  consume event                │
     │                               │─────────────────────────────>│
     │                               │                              │
     │                               │  UPDATE products              │
     │                               │  SET average_rating = ...,   │
     │                               │      review_count = ...      │
     │                               │  WHERE id = productId        │
     │                               │                              │

Product Service                    Kafka                      Search Service
     │                               │                              │
     │  ProductCreated event          │                              │
     │  {id, name, category, ...}    │                              │
     ├──────────────────────────────>│                              │
     │                               │  consume event                │
     │                               │─────────────────────────────>│
     │                               │                              │
     │                               │  Index document in            │
     │                               │  Elasticsearch               │
     │                               │                              │
```

This is **eventual consistency** in action. After a review is submitted, there is a brief delay (typically 1-5 seconds) before the product's average rating updates. For this use case, that delay is invisible to the user. We will explore the patterns and trade-offs of this approach in depth in the inter-service communication section.

---

## 8. 🔀 Inter-Service Communication: Sync, Async, and the Art of Choosing

How services talk to each other is arguably the most consequential decision in a microservices architecture. Get it wrong, and you build a distributed monolith that falls like dominoes when one service stutters. Get it right, and you have a system where services are loosely coupled, independently scalable, and gracefully degradable.

There are two fundamental communication styles: **synchronous** (request-response) and **asynchronous** (event-driven). Neither is universally better. The art is knowing when to use each.

### 📞 Synchronous Communication (REST / gRPC)

In synchronous communication, Service A sends a request to Service B and waits for a response. This is the familiar HTTP request-response pattern.

**When to use synchronous:**
- The caller *needs* the response to proceed. Example: the Cart Service needs the current price from the Product Service before adding an item.
- The operation is part of a user-facing flow where latency is critical and the data must be fresh.
- The interaction is a query (read), not a command (write).

**When NOT to use synchronous:**
- The caller does not need the response to proceed. Example: sending a notification after order confirmation -- the order does not depend on the notification succeeding.
- The call is part of a long chain. A→B→C→D creates a cascading failure risk: if D is slow, C blocks, which blocks B, which blocks A.
- The operation can be retried later. If placing an analytics event can happen in 5 seconds instead of immediately, make it async.

We use **Spring Cloud OpenFeign** for synchronous inter-service calls. Feign provides a declarative HTTP client that looks like calling a local method:

```java
@FeignClient(name = "INVENTORY-SERVICE", fallback = InventoryClientFallback.class)
public interface InventoryClient {

    @GetMapping("/api/internal/v1/inventory/check")
    InventoryStatus checkStock(
        @RequestParam("variantId") Long variantId,
        @RequestParam("quantity") Integer quantity
    );

    @PostMapping("/api/internal/v1/inventory/reserve")
    ReservationResult reserveStock(@RequestBody ReservationRequest request);
}
```

The `fallback` parameter is critical. When the Inventory Service is down or slow, instead of propagating the failure, the Feign client invokes the fallback:

```java
@Component
public class InventoryClientFallback implements InventoryClient {

    @Override
    public InventoryStatus checkStock(Long variantId, Integer quantity) {
        return InventoryStatus.unknown();
    }

    @Override
    public ReservationResult reserveStock(ReservationRequest request) {
        throw new ServiceUnavailableException("Inventory service is unavailable. Please try again.");
    }
}
```

Notice the asymmetry in fallback behavior: for stock *checking* (a read on the product page), we return "unknown" and let the UI show "Check availability" instead of "In Stock." For stock *reservation* (part of checkout), we fail explicitly -- we cannot proceed with checkout if we cannot reserve inventory.

### 📨 Asynchronous Communication (Kafka Events)

In asynchronous communication, Service A publishes an event to a message broker (Kafka), and Service B consumes it at its own pace. The publisher does not wait for any response.

**When to use asynchronous:**
- The action is a notification, not a query. "A new review was created" is a fact about the world -- it does not need a response.
- The downstream action can tolerate delay. Updating the search index 2 seconds after a product changes is fine.
- Decoupling is more important than immediate consistency. The Review Service should not need to know that the Product Service caches ratings.
- Fan-out is needed. A single "OrderConfirmed" event might trigger notifications, analytics recording, and inventory confirmation -- three different consumers, one event.

**Kafka Topic Design:**

```
Topics:
  product-events     → ProductCreated, ProductUpdated, ProductDeleted
  inventory-events   → StockUpdated, LowStockAlert
  order-events       → OrderCreated, OrderConfirmed, OrderShipped, OrderCancelled
  review-events      → ReviewCreated, ReviewUpdated, ReviewDeleted
  payment-events     → PaymentProcessed, PaymentFailed, RefundProcessed
  notification-events → SendEmail, SendSMS, SendPush
```

Each event carries a standard envelope:

```java
public class DomainEvent {
    private String eventId;
    private String eventType;
    private String aggregateId;
    private String aggregateType;
    private Instant timestamp;
    private String payload;     // JSON-serialized event data
    private int version;
}
```

The `version` field enables schema evolution. Consumers check the version and handle older event formats gracefully, preventing the "deploy all services simultaneously" trap.

**Event Consumer Example:**

```java
@Service
public class ProductEventConsumer {

    private final ProductSearchIndexer searchIndexer;

    @KafkaListener(topics = "product-events", groupId = "search-service")
    public void handleProductEvent(DomainEvent event) {
        switch (event.getEventType()) {
            case "ProductCreated":
            case "ProductUpdated":
                ProductPayload product = deserialize(event.getPayload(), ProductPayload.class);
                searchIndexer.indexProduct(product);
                break;
            case "ProductDeleted":
                searchIndexer.removeProduct(event.getAggregateId());
                break;
        }
    }
}
```

### 🔄 The Saga Pattern: Distributed Transactions Without a Distributed Database

The checkout flow is the defining challenge. A user clicks "Place Order," and the system must:

1. **Validate** the cart contents and prices
2. **Reserve** inventory for each item
3. **Process** payment through Stripe
4. **Create** the order record
5. **Send** a confirmation notification

Each step happens in a different service with its own database. Traditional database transactions (BEGIN/COMMIT/ROLLBACK) do not span multiple databases. If payment succeeds but order creation fails, we have charged the customer without creating an order -- unacceptable.

The **Saga pattern** solves this by treating the distributed transaction as a sequence of local transactions, each with a corresponding **compensating transaction** that undoes its effect if a later step fails.

We use the **Orchestration** variant, where a central **Order Saga Orchestrator** coordinates the steps:

```
┌──────────────────────────────────────────────────────────────────┐
│                    Order Saga Orchestrator                        │
│                                                                  │
│  Step 1: Reserve Inventory                                       │
│     ├── Success → Step 2                                         │
│     └── Failure → Cancel Order (end)                             │
│                                                                  │
│  Step 2: Process Payment                                         │
│     ├── Success → Step 3                                         │
│     └── Failure → Release Inventory → Cancel Order (end)         │
│                                                                  │
│  Step 3: Confirm Order                                           │
│     ├── Success → Step 4                                         │
│     └── Failure → Refund Payment → Release Inventory → Cancel    │
│                                                                  │
│  Step 4: Send Notification (fire-and-forget)                     │
│     ├── Success → Complete                                       │
│     └── Failure → Complete (notification failure is not fatal)   │
└──────────────────────────────────────────────────────────────────┘
```

The implementation:

```java
@Service
public class OrderSagaOrchestrator {

    private final InventoryClient inventoryClient;
    private final PaymentClient paymentClient;
    private final OrderRepository orderRepository;
    private final KafkaTemplate<String, DomainEvent> eventPublisher;

    @Transactional
    public OrderResult executeOrderSaga(OrderRequest request) {
        Order order = createPendingOrder(request);
        String sagaId = order.getOrderNumber();

        try {
            // Step 1: Reserve inventory
            updateOrderStatus(order, "INVENTORY_RESERVING");
            ReservationResult reservation = inventoryClient.reserveStock(
                buildReservationRequest(order)
            );
            if (!reservation.isSuccess()) {
                return failOrder(order, "Insufficient stock for one or more items");
            }
            updateOrderStatus(order, "INVENTORY_RESERVED");

            // Step 2: Process payment
            updateOrderStatus(order, "PAYMENT_PROCESSING");
            PaymentResult payment = paymentClient.processPayment(
                buildPaymentRequest(order)
            );
            if (!payment.isSuccess()) {
                compensateInventory(order);
                return failOrder(order, "Payment failed: " + payment.getErrorMessage());
            }
            order.setPaymentIntentId(payment.getPaymentIntentId());
            updateOrderStatus(order, "CONFIRMED");

            // Step 3: Publish confirmation event (async notification)
            publishEvent("order-events", new OrderConfirmedEvent(order));

            return OrderResult.success(order);

        } catch (Exception e) {
            compensateAll(order);
            return failOrder(order, "Order processing failed. Please try again.");
        }
    }

    private void compensateInventory(Order order) {
        try {
            inventoryClient.releaseReservation(order.getOrderNumber());
        } catch (Exception e) {
            log.error("Failed to release inventory for order {}. Manual intervention required.",
                order.getOrderNumber(), e);
            publishEvent("order-events", new CompensationFailedEvent(order, "INVENTORY_RELEASE", e));
        }
    }

    private void compensateAll(Order order) {
        if (order.getPaymentIntentId() != null) {
            try {
                paymentClient.refund(order.getPaymentIntentId());
            } catch (Exception e) {
                log.error("Failed to refund payment for order {}. Manual intervention required.",
                    order.getOrderNumber(), e);
                publishEvent("order-events", new CompensationFailedEvent(order, "PAYMENT_REFUND", e));
            }
        }
        compensateInventory(order);
    }
}
```

A critical detail: compensation can itself fail. If we charge the customer's credit card but then fail to create the order, and then the refund API also fails (the payment gateway is temporarily down), we have a serious problem. The solution is to log the compensation failure, publish a `CompensationFailedEvent`, and trigger a manual intervention alert. In production, a dead-letter queue and a dedicated reconciliation service handle these edge cases. The key insight is that **sagas do not guarantee atomic behavior -- they guarantee eventual consistency with explicit compensation logic**.

### 📊 Choosing Sync vs. Async: The Decision Matrix

| Scenario | Communication | Why |
|----------|--------------|-----|
| Product page → get product details | Sync (REST) | User is waiting; data must be fresh |
| Product page → get stock status | Sync (REST) | User needs to know if item is available |
| Product page → get reviews summary | Async (cached) | Denormalized data in Product DB; updated via events |
| Add to cart → validate price | Sync (REST) | Must confirm current price before adding |
| Checkout → reserve inventory | Sync (REST) | Must confirm reservation before payment |
| Checkout → process payment | Sync (REST) | Must confirm charge before order confirmation |
| Order confirmed → send email | Async (Kafka) | Notification can be delayed; non-critical |
| Order confirmed → update analytics | Async (Kafka) | Analytics is background processing |
| Review created → update product rating | Async (Kafka) | Rating update can be delayed seconds |
| Product created → update search index | Async (Kafka) | Search index update can be delayed seconds |
| Inventory low → alert seller | Async (Kafka) | Alert is informational; not time-critical |

The pattern: **reads on the user-facing path are synchronous; writes to auxiliary systems are asynchronous**.

---

## 9. 🏗️ Architecture: Following a Request Through the System

The best way to understand the architecture is to trace real user journeys through it. We will follow three paths: browsing a product, adding to cart, and the complete checkout saga.

### 🗺️ The High-Level View

```
┌──────────────────────────────────────────────────────────────────┐
│                         Client Layer                              │
│               (React + Next.js / Mobile App)                      │
└───────────────────────────┬──────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────────┐
│                     CDN (CloudFront)                              │
│             Static assets, product images                        │
└───────────────────────────┬──────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────────┐
│                  Load Balancer (AWS ALB)                          │
│            SSL termination, health checks                        │
└───────────────────────────┬──────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────────┐
│                       API Gateway                                 │
│              (Spring Cloud Gateway + Eureka)                      │
│                                                                  │
│  Auth │ Rate Limit │ Circuit Breaker │ Routing │ Logging         │
└───────┬──────┬──────┬──────┬──────┬──────┬──────┬────────────────┘
        │      │      │      │      │      │      │
        ▼      ▼      ▼      ▼      ▼      ▼      ▼
     ┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐
     │User ││Prod.││Cart ││Order││Inv. ││Pay. ││Srch.│
     │Svc  ││Svc  ││Svc  ││Svc  ││Svc  ││Svc  ││Svc  │
     └──┬──┘└──┬──┘└──┬──┘└──┬──┘└──┬──┘└──┬──┘└──┬──┘
        │      │      │      │      │      │      │
  ┌─────┴──────┴──────┴──────┴──────┴──────┴──────┴─────┐
  │              Apache Kafka (Event Bus)                 │
  └─────┬──────┬──────┬──────────────────────────────────┘
        │      │      │
        ▼      ▼      ▼
  ┌──────┐┌──────┐┌──────┐    ┌──────────┐ ┌──────────┐
  │Review││Notif.││Analy.│    │  Redis    │ │Elastic   │
  │Svc   ││Svc   ││Svc   │    │ (Cache,  │ │search    │
  └──────┘└──────┘└──────┘    │  Sessions,│ │(Search   │
                               │  Carts)  │ │ Index)   │
  Per-service databases:       └──────────┘ └──────────┘
  ┌───────────────────────────────────────────────────┐
  │ User DB │ Product DB │ Order DB │ Inventory DB │  │
  │  (PG)   │   (PG)     │  (PG)    │    (PG)      │  │
  │         │            │          │              │  │
  │ Review DB │ Analytics DB │ Payment DB │           │
  │  (Mongo)  │   (PG)       │   (PG)     │           │
  └───────────────────────────────────────────────────┘
```

### 📖 Journey 1: Viewing a Product Page

A user navigates to `https://shop.example.com/products/nike-air-max-90`. Here is what happens:

**1. Client Request:** The React frontend sends `GET /api/v1/products/nike-air-max-90` to the API Gateway.

**2. Gateway Processing:** The gateway validates the JWT (if present), applies rate limiting, and routes to the Product Service via Eureka.

**3. Product Service -- Cache Check:** The Product Service checks Redis for `product:nike-air-max-90`. On a cache hit (common for popular products), it returns immediately. On a miss, it queries PostgreSQL using the `slug` index, then caches the result.

**4. Product Service -- Enrichment:** The product response needs inventory status and related products. The Product Service makes parallel calls:
   - **Inventory Service:** `GET /api/internal/v1/inventory/check?variantId=67890` -- returns stock status.
   - **Recommendation Service (optional):** `GET /api/internal/v1/recommendations/products/12345` -- returns related product IDs.

These calls happen in parallel using `CompletableFuture`:

```java
public ProductDetailResponse getProductDetail(String slug) {
    Product product = getFromCacheOrDb(slug);

    CompletableFuture<List<InventoryStatus>> stockFuture =
        CompletableFuture.supplyAsync(() ->
            inventoryClient.checkStockBatch(product.getVariantIds()));

    CompletableFuture<List<ProductSummary>> relatedFuture =
        CompletableFuture.supplyAsync(() ->
            recommendationClient.getRelatedProducts(product.getId()))
        .exceptionally(ex -> Collections.emptyList());

    return ProductDetailResponse.builder()
        .product(product)
        .stockStatuses(stockFuture.join())
        .relatedProducts(relatedFuture.join())
        .build();
}
```

Notice that the recommendation call has an `exceptionally` handler returning an empty list. If the Recommendation Service is down, the product page still loads -- it just does not show related products. This is **graceful degradation** in practice.

**5. Reviews data** is already denormalized in the Product Service's database (`average_rating`, `review_count`). The full reviews list is loaded separately by the frontend: `GET /api/v1/reviews/products/12345?page=0&size=10`, which goes directly to the Review Service.

**6. Response Assembly:** The Product Service returns the enriched response. Total time: 50-200ms depending on cache hits.

### 🛒 Journey 2: Adding to Cart

A user clicks "Add to Cart" on a product page.

**1. Client sends:** `POST /api/v1/cart/items { productId: 12345, variantId: 67890, quantity: 2 }`

**2. Cart Service -- Price Validation:** Before adding, the Cart Service calls the Product Service to get the current price. This prevents a stale-price attack where a client submits an artificially low price.

**3. Cart Service -- Stock Check:** The Cart Service calls the Inventory Service to verify the item is in stock. If the item is out of stock, it returns a clear error immediately rather than letting the user discover this at checkout.

**4. Cart Service -- Redis Update:** If validation passes, the Cart Service updates the cart in Redis. This is a read-modify-write operation using Redis transactions (MULTI/EXEC) to prevent race conditions:

```java
public Cart addItem(String userId, CartItemRequest request) {
    ProductInfo product = productClient.getProductVariant(request.getVariantId());
    InventoryStatus stock = inventoryClient.checkStock(request.getVariantId(), request.getQuantity());

    if (!stock.isAvailable()) {
        throw new OutOfStockException(product.getName());
    }

    String cartKey = "cart:" + userId;
    return redisTemplate.execute(new SessionCallback<Cart>() {
        @Override
        public Cart execute(RedisOperations operations) {
            operations.multi();
            Cart cart = getOrCreateCart(cartKey);
            cart.addItem(CartItem.from(product, request.getQuantity()));
            operations.opsForValue().set(cartKey, cart, 30, TimeUnit.DAYS);
            operations.exec();
            return cart;
        }
    });
}
```

**5. Response:** The full cart is returned so the UI can update immediately. Total time: 100-300ms.

### 💳 Journey 3: The Checkout Saga

The most complex flow in the system. A user clicks "Place Order."

```
Timeline:
  T+0ms     Client sends POST /api/v1/orders
  T+5ms     API Gateway routes to Order Service
  T+10ms    Order Service creates PENDING order in its DB
  T+15ms    Saga Step 1: Order Service → Inventory Service (reserve stock)
  T+50ms    Inventory Service reserves stock, returns success
  T+55ms    Saga Step 2: Order Service → Payment Service (charge)
  T+60ms    Payment Service → Stripe API (external call)
  T+1500ms  Stripe confirms charge, Payment Service returns success
  T+1510ms  Order Service updates status to CONFIRMED
  T+1515ms  Order Service publishes OrderConfirmed event to Kafka
  T+1520ms  Response: 202 Accepted with order number
  
  Async (after response):
  T+2000ms  Notification Service consumes event, sends confirmation email
  T+2500ms  Analytics Service consumes event, records sale
  T+3000ms  Inventory Service consumes event, confirms reservation (permanent deduction)
```

The total user-facing latency is ~1.5 seconds, dominated by the Stripe API call. Everything after the 202 response happens asynchronously.

**What happens when things go wrong:**

*Scenario: Payment fails after inventory is reserved*
```
T+50ms    Inventory reserved successfully
T+1500ms  Stripe returns "Insufficient funds"
T+1505ms  Saga compensates: Order Service → Inventory Service (release reservation)
T+1550ms  Inventory released
T+1555ms  Order status → CANCELLED, reason: "Payment declined"
T+1560ms  Response: 200 OK with error details
```

*Scenario: Inventory Service is down*
```
T+15ms    Order Service → Inventory Service (reserve stock)
T+5015ms  Timeout after 5 seconds
T+5016ms  Circuit breaker opens for Inventory Service
T+5020ms  Order status → CANCELLED, reason: "Unable to verify inventory"
T+5025ms  Response: 503 Service Unavailable
```

*Scenario: Order Service crashes mid-saga*
```
T+50ms    Inventory reserved
T+55ms    Order Service process crashes
          ...
          Inventory reservation has expires_at = T + 10 minutes
T+600000ms Reservation expiry job releases the reservation
          No payment was charged (crash happened before payment step)
          System is consistent, though the user sees an error
```

The reservation expiry is the safety net. Even if the saga orchestrator crashes and never runs compensation, the time-limited reservation ensures inventory is eventually released.

---

## 10. ⚡ Caching: The Performance Multiplier

In a microservices architecture, caching is even more critical than in a monolith. Without caching, every product page view triggers 3-5 inter-service network calls, each adding 10-50ms of latency. Caching transforms a 200ms+ page load into a 50ms page load.

### 🏔️ Multi-Level Cache Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      Client / CDN                             │
│                                                              │
│  Browser Cache:   product images, static assets              │
│  CDN Cache:       product images (CloudFront, 1 day TTL)     │
└──────────────────────────┬───────────────────────────────────┘
                           │ Miss
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                    API Gateway                                │
│                                                              │
│  Response Cache:  GET /api/v1/products/popular (30s TTL)     │
│  Useful for:      Endpoints with identical responses for     │
│                   all users (e.g., trending products)        │
└──────────────────────────┬───────────────────────────────────┘
                           │ Miss
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                   Application Service                         │
│                                                              │
│  L1 - In-Memory (Caffeine):                                  │
│    Capacity: ~5,000 entries per service instance             │
│    Latency:  < 1ms (no network hop)                         │
│    TTL:      5 minutes                                       │
│    Use:      Hot product details, category trees             │
│                                                              │
│  L2 - Redis:                                                 │
│    Capacity: ~2M product entries, all active carts            │
│    Latency:  1-5ms (network hop)                             │
│    TTL:      1 hour (products), 30 days (carts)              │
│    Use:      Product details, sessions, carts, rate limits   │
│                                                              │
│  L3 - Database:                                              │
│    Capacity: All data                                        │
│    Latency:  10-50ms                                         │
│    TTL:      None (source of truth)                          │
└──────────────────────────────────────────────────────────────┘
```

### 🎯 What to Cache (and What Not To)

| Data | Cache? | Where | TTL | Why |
|------|--------|-------|-----|-----|
| Product details | Yes | L1 + L2 | 5min / 1hr | Read-heavy, changes infrequently |
| Category tree | Yes | L1 | 1 hour | Almost never changes, queried on every page |
| Search results | Yes | L2 (Redis) | 5 min | Same query = same results for short period |
| Inventory count | No | -- | -- | Must be real-time accurate to prevent overselling |
| Cart contents | Yes | L2 (Redis) | 30 days | Redis IS the primary store for carts |
| User sessions | Yes | L2 (Redis) | 24 hours | Distributed session store |
| Order details | No | -- | -- | Low read frequency, high consistency need |
| Payment data | Never | -- | -- | PCI compliance: never cache card data |

The most important entry in this table is **Inventory: No**. Caching inventory counts would risk showing "In Stock" when an item has just sold out, leading to overselling. The Inventory Service must always query the database (with row-level locking during reservations) for accurate stock counts. This is a case where **consistency trumps performance**.

### 💥 Cache Invalidation Strategies

**Product Cache Invalidation:**

When a seller updates a product (changes price, edits description), the Product Service:
1. Writes to PostgreSQL.
2. Publishes a `ProductUpdated` event to Kafka.
3. Evicts the product from its local L1 cache.
4. Evicts the product from Redis (L2 cache).

Other service instances (running on different servers with their own L1 caches) consume the Kafka event and evict their L1 copies. The delay is 1-5 seconds -- acceptable for product catalog changes.

```java
@CacheEvict(cacheNames = "products", key = "#product.slug")
public Product updateProduct(Product product) {
    Product saved = productRepository.save(product);
    redisTemplate.delete("product:" + product.getSlug());
    eventPublisher.publish(new ProductUpdatedEvent(saved));
    return saved;
}
```

**Cart Cache (Redis is the source):**

For carts, Redis is not a cache -- it is the primary store. There is no "invalidation" because Redis has the authoritative data. The PostgreSQL backup is the fallback, not the source of truth.

**Search Index (Eventual):**

The Search Service's Elasticsearch index is updated asynchronously via Kafka events. When a product is created, updated, or deleted, the corresponding event triggers an index operation. The delay between a product change and its appearance in search results is typically 2-10 seconds.

### 🔥 Cache Warming for Flash Sales

Flash sales create a thundering herd problem: millions of users hit the same product page simultaneously, overwhelming the database if the cache is cold. We pre-warm the cache before a scheduled flash sale:

```java
@Scheduled(cron = "0 55 * * * *") // 5 minutes before every hour
public void warmFlashSaleProducts() {
    List<Long> upcomingFlashSaleProductIds = promotionService.getUpcomingFlashSaleProducts();

    for (Long productId : upcomingFlashSaleProductIds) {
        Product product = productRepository.findById(productId).orElse(null);
        if (product != null) {
            redisTemplate.opsForValue().set(
                "product:" + product.getSlug(),
                product,
                2, TimeUnit.HOURS
            );
            caffeineCache.put(product.getSlug(), product);
        }
    }
    log.info("Pre-warmed cache for {} flash sale products", upcomingFlashSaleProductIds.size());
}
```

---

## 11. 🔍 Search: Making Products Discoverable

Search is the gateway to revenue in e-commerce. If users cannot find products, they cannot buy them. This is why we use Elasticsearch instead of relying on PostgreSQL's built-in full-text search.

### 🤔 Why Elasticsearch Over PostgreSQL Full-Text Search?

PostgreSQL has `tsvector` and `tsquery` for full-text search, and for simple use cases it works. But e-commerce search demands capabilities that PostgreSQL cannot provide efficiently:

1. **Faceted aggregations:** "Show me all shoes, and also tell me how many are Nike (156), how many are Adidas (128), how many are in the $50-$100 range (234)." Elasticsearch computes these aggregations in the same query that returns results. In PostgreSQL, you would need separate GROUP BY queries for each facet.

2. **Fuzzy matching:** A user types "nkie shoes" (misspelling). Elasticsearch's fuzzy matching finds "Nike shoes." PostgreSQL's trigram similarity can do this, but not as efficiently across millions of documents.

3. **Relevance scoring:** Elasticsearch uses BM25 scoring with field-level boosting. A match in the product name is worth more than a match in the description. PostgreSQL's `ts_rank` is more limited.

4. **Autocomplete:** Elasticsearch's `completion` suggester provides millisecond-latency typeahead suggestions. Building this in PostgreSQL requires custom LIKE queries with careful indexing.

5. **Horizontal scaling:** Elasticsearch is designed to shard across nodes. When the product catalog grows from 10 million to 100 million items, we add Elasticsearch nodes. PostgreSQL full-text search does not scale this way.

### 📄 The Elasticsearch Index

```json
{
  "mappings": {
    "properties": {
      "id":           { "type": "long" },
      "name":         { "type": "text", "analyzer": "standard", "fields": { "keyword": { "type": "keyword" } } },
      "description":  { "type": "text", "analyzer": "standard" },
      "brand":        { "type": "keyword" },
      "categoryPath": { "type": "keyword" },
      "categoryName": { "type": "text" },
      "basePrice":    { "type": "float" },
      "currentPrice": { "type": "float" },
      "averageRating": { "type": "float" },
      "reviewCount":  { "type": "integer" },
      "inStock":      { "type": "boolean" },
      "attributes":   { "type": "nested",
        "properties": {
          "name":  { "type": "keyword" },
          "value": { "type": "keyword" }
        }
      },
      "tags":         { "type": "keyword" },
      "createdAt":    { "type": "date" },
      "suggest":      { "type": "completion" }
    }
  }
}
```

Key design decisions in the mapping:
- `name` is mapped as both `text` (for full-text search) and `keyword` (for exact match and sorting). The multi-field mapping avoids choosing between searchability and sortability.
- `categoryPath` is a `keyword` array like `["Clothing", "Footwear", "Shoes"]`, enabling hierarchical filtering.
- `attributes` uses `nested` type because product attributes are key-value pairs that must be queried together (you want size=10 AND color=red, not size=red).
- `suggest` is a `completion` type for autocomplete, using a specialized in-memory data structure (FST) that provides microsecond-latency suggestions.

### 🔍 Search Query Construction

A search for "running shoes" with filters:

```java
public SearchResponse search(SearchRequest request) {
    BoolQueryBuilder query = QueryBuilders.boolQuery();

    // Full-text search with boosting
    if (request.getQuery() != null) {
        query.must(QueryBuilders.multiMatchQuery(request.getQuery())
            .field("name", 3.0f)          // Name matches are 3x more important
            .field("brand", 2.0f)          // Brand matches are 2x
            .field("description", 1.0f)
            .field("tags", 1.5f)
            .fuzziness(Fuzziness.AUTO)     // Handle typos
            .type(MultiMatchQueryBuilder.Type.BEST_FIELDS)
        );
    }

    // Filters (do not affect relevance score)
    if (request.getCategory() != null) {
        query.filter(QueryBuilders.termQuery("categoryPath", request.getCategory()));
    }
    if (request.getBrands() != null) {
        query.filter(QueryBuilders.termsQuery("brand", request.getBrands()));
    }
    if (request.getMinPrice() != null || request.getMaxPrice() != null) {
        RangeQueryBuilder priceRange = QueryBuilders.rangeQuery("currentPrice");
        if (request.getMinPrice() != null) priceRange.gte(request.getMinPrice());
        if (request.getMaxPrice() != null) priceRange.lte(request.getMaxPrice());
        query.filter(priceRange);
    }
    if (request.getMinRating() != null) {
        query.filter(QueryBuilders.rangeQuery("averageRating").gte(request.getMinRating()));
    }

    // Only show in-stock items by default
    query.filter(QueryBuilders.termQuery("inStock", true));

    // Build search with facets
    SearchSourceBuilder sourceBuilder = new SearchSourceBuilder()
        .query(query)
        .from(request.getPage() * request.getSize())
        .size(request.getSize())
        .aggregation(AggregationBuilders.terms("categories").field("categoryPath").size(20))
        .aggregation(AggregationBuilders.terms("brands").field("brand").size(20))
        .aggregation(AggregationBuilders.histogram("price_ranges").field("currentPrice").interval(50))
        .aggregation(AggregationBuilders.avg("avg_price").field("currentPrice"));

    return elasticsearchClient.search(sourceBuilder);
}
```

The distinction between `must` (affects score) and `filter` (does not affect score) is important. The text query uses `must` because we want relevance ranking. The filters use `filter` because they are binary (match or not) and should not influence which matching results appear first. Elasticsearch can also cache `filter` clauses for performance.

### 🔄 Keeping the Search Index in Sync

The Search Service is a consumer of product events from Kafka. It does not own any product data -- it is a read-optimized projection of data from the Product Service and Inventory Service.

```
Product Service → ProductCreated/Updated/Deleted events → Kafka → Search Service → Elasticsearch
Inventory Service → StockUpdated events → Kafka → Search Service → Updates inStock field
Review Service → ReviewCreated events → Kafka → Search Service → Updates averageRating
```

This means the search index is eventually consistent. A newly created product might not appear in search for 2-10 seconds. A product that just went out of stock might still show "In Stock" in search for a few seconds. These delays are acceptable for search -- the definitive stock check happens when the user tries to add the item to their cart.

---

## 12. 📈 Scaling the System

In a microservices architecture, the fundamental advantage is that each service scales independently according to its own bottleneck. The Search Service needs horizontal scaling for query throughput. The Order Service needs minimal scaling but maximum reliability. The Notification Service needs burst capacity for order confirmation emails.

### 🖥️ Service-Level Scaling

| Service | Scaling Strategy | Min Instances | Peak Instances | Bottleneck |
|---------|-----------------|---------------|----------------|------------|
| API Gateway | Horizontal (CPU) | 2 | 10 | Connection handling |
| Product Service | Horizontal (CPU) | 3 | 15 | Cache miss → DB queries |
| Search Service | Horizontal (CPU + memory) | 2 | 10 | Elasticsearch query throughput |
| Cart Service | Horizontal (CPU) | 2 | 8 | Redis operations |
| Order Service | Horizontal (limited) | 2 | 5 | Saga coordination complexity |
| Inventory Service | Vertical (DB locks) | 2 | 4 | Row-level DB locks for reservations |
| Payment Service | Horizontal (limited) | 2 | 4 | External Stripe API latency |
| Review Service | Horizontal (CPU) | 1 | 3 | Low traffic |
| Notification Service | Horizontal (burst) | 1 | 10 | Email sending throughput |
| Analytics Service | Horizontal (Kafka consumers) | 2 | 6 | Kafka partition consumption |

The Inventory Service is notable: it scales *vertically* (bigger database instance) rather than horizontally. This is because inventory reservations require row-level database locks for correctness. Multiple service instances can handle the HTTP traffic, but the database is the serialization point. Adding more application instances does not help if the bottleneck is database lock contention.

### 🗃️ Database Scaling

**Product Service (PostgreSQL):**
Read-heavy workload. A primary-replica setup where the replica handles read queries from the Product Service instances. At 10 million products (~50 GB), a single primary is sufficient. If read traffic grows beyond what one replica handles, add more replicas.

**Order Service (PostgreSQL):**
Write-moderate, read-light. Partitioned by `created_at` (monthly partitions) so that historical orders do not slow down current order queries. Old partitions can be archived.

**Inventory Service (PostgreSQL):**
Write-heavy during checkout. The critical operation is `UPDATE inventory SET reserved = reserved + ? WHERE variant_id = ? AND total_quantity - reserved >= ?`. This uses SELECT FOR UPDATE with row-level locking. The database must be sized for the peak checkout rate (50 concurrent checkouts/second → 50 concurrent row locks).

**Elasticsearch:**
Sharded across nodes. The product index is divided into 5 primary shards with 1 replica each, distributed across 3 nodes. Adding a 4th node triggers automatic shard rebalancing.

```
ES Cluster (3 nodes):
  Node 1: Shard 0 (primary), Shard 3 (replica)
  Node 2: Shard 1 (primary), Shard 4 (replica), Shard 0 (replica)
  Node 3: Shard 2 (primary), Shard 1 (replica)
```

### 🔴 Redis Scaling

Redis serves multiple purposes with different scaling needs:

- **Product cache:** ~10 GB, read-heavy, eventual consistency OK → Redis Cluster with 3 masters + 3 replicas.
- **Cart store:** ~50 MB, read-write balanced, durability needed → Separate Redis instance with AOF persistence and replica for failover.
- **Session store:** ~500 MB, read-heavy → Can share with product cache cluster.
- **Rate limiting:** ~10 MB, write-heavy (counter increments) → Dedicated instance to isolate from cache workload.

Separating Redis instances by purpose prevents a cache eviction storm (when cold products flood the cache) from evicting active carts. Different workloads deserve different configurations.

### 📨 Kafka Scaling

Kafka scales by partitions. Each topic's throughput is bounded by the number of partitions multiplied by the consumer throughput per partition.

```
order-events:      6 partitions  (keyed by orderId for ordering guarantee per order)
product-events:    12 partitions (higher volume, keyed by productId)
inventory-events:  6 partitions  (keyed by variantId)
notification-events: 3 partitions (order does not matter, maximize throughput)
```

Partitioning by entity ID (order ID, product ID) guarantees that all events for the same entity are processed in order by the same consumer. This is critical for the order saga: an `OrderCreated` event must be processed before `OrderConfirmed` for the same order.

### ☸️ Kubernetes Deployment

In production, each service runs as a Kubernetes Deployment with Horizontal Pod Autoscaler (HPA):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-service
  template:
    spec:
      containers:
      - name: product-service
        image: ecommerce/product-service:1.2.0
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1000m"
            memory: "1Gi"
        readinessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 15
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: product-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: product-service
  minReplicas: 3
  maxReplicas: 15
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

The readiness probe ensures Kubernetes only sends traffic to instances that have fully started and connected to their databases. The liveness probe restarts instances that have become unresponsive (e.g., due to a memory leak or deadlock).

---

## 13. 🛡️ Resilience: Designing for Failure

In a monolith, failure is binary: the system is up or down. In microservices, failure is partial and cascading. The Payment Service can be down while the Product Service is healthy. The Review Service can be slow (worse than down, because slow services tie up threads). Designing for partial failure is the single most important operational skill in microservices.

### ⚡ Circuit Breaker Pattern (Resilience4j)

A circuit breaker prevents a failing service from taking down its callers. It works like an electrical circuit breaker: when too many requests to a downstream service fail, the breaker "opens" and short-circuits future requests immediately, returning a fallback response instead of waiting for a timeout.

```
States:
  CLOSED    → Normal operation. Requests pass through. Failures are counted.
  OPEN      → Too many failures. Requests are rejected immediately (fallback).
  HALF_OPEN → After a cooldown period, a few requests are allowed through to test recovery.
```

```java
@CircuitBreaker(name = "inventoryService", fallbackMethod = "inventoryFallback")
@Retry(name = "inventoryService")
@TimeLimiter(name = "inventoryService")
public CompletableFuture<InventoryStatus> checkStock(Long variantId, Integer quantity) {
    return CompletableFuture.supplyAsync(() ->
        inventoryClient.checkStock(variantId, quantity)
    );
}

public CompletableFuture<InventoryStatus> inventoryFallback(Long variantId, Integer quantity, Throwable t) {
    log.warn("Inventory service unavailable. Returning unknown status for variant {}", variantId);
    return CompletableFuture.completedFuture(InventoryStatus.unknown());
}
```

Configuration:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
        slowCallDurationThreshold: 2s
        slowCallRateThreshold: 80
  retry:
    instances:
      inventoryService:
        maxAttempts: 3
        waitDuration: 500ms
        retryExceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
  timelimiter:
    instances:
      inventoryService:
        timeoutDuration: 3s
```

This configuration says: track the last 10 calls. If 50% fail or 80% are slower than 2 seconds, open the circuit for 30 seconds. After 30 seconds, allow 3 test calls through. If they succeed, close the circuit. If they fail, open it again.

### 🏷️ Bulkhead Pattern

A bulkhead isolates failures by limiting the resources allocated to each downstream dependency. Without a bulkhead, a single slow service can consume all threads in the calling service's thread pool, making it unable to handle *any* requests -- even to healthy services.

```java
@Bulkhead(name = "paymentService", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<PaymentResult> processPayment(PaymentRequest request) {
    return CompletableFuture.supplyAsync(() -> paymentClient.charge(request));
}
```

```yaml
resilience4j:
  thread-pool-bulkhead:
    instances:
      paymentService:
        maxThreadPoolSize: 10
        coreThreadPoolSize: 5
        queueCapacity: 20
```

This limits the Payment Service to 10 concurrent threads. If 10 payment requests are in flight and an 11th arrives, it queues (up to 20). If the queue is full, it fails fast. Meanwhile, the other 90 threads in the application pool remain available for product queries, cart operations, and other services.

### 🔄 Retry with Exponential Backoff

Transient failures (network blips, momentary overload) often resolve within seconds. A retry with exponential backoff handles these gracefully:

```
Attempt 1: immediate
Attempt 2: wait 500ms
Attempt 3: wait 1000ms
(give up after 3 attempts)
```

The exponential backoff prevents retry storms: if a service is overloaded, 1000 clients retrying immediately makes it worse. Spreading retries over time gives it a chance to recover.

**Important:** Only retry on transient failures (timeouts, 503s). Never retry on business errors (400 Bad Request, 409 Conflict) -- they will fail the same way every time.

### ☠️ Dead Letter Queues

When a Kafka consumer cannot process a message after multiple retries (deserialization error, unrecoverable business logic failure), the message goes to a Dead Letter Topic (DLT):

```java
@KafkaListener(topics = "order-events", groupId = "notification-service")
@RetryableTopic(
    attempts = "3",
    backoff = @Backoff(delay = 1000, multiplier = 2),
    dltTopicSuffix = ".DLT"
)
public void handleOrderEvent(DomainEvent event) {
    notificationService.processOrderNotification(event);
}
```

Messages in the DLT are reviewed manually or by an automated reconciliation job. They are never lost -- they just need human attention.

### 🏥 Health Checks and Readiness

Each service exposes health endpoints via Spring Boot Actuator:

- `/actuator/health/liveness` -- "Is the process alive?" (Kubernetes restarts the pod if this fails)
- `/actuator/health/readiness` -- "Can this instance handle requests?" (Kubernetes removes it from the load balancer if this fails)

Readiness checks verify database connectivity, Redis connectivity, and Kafka consumer group membership. A service instance that has lost its database connection should not receive traffic -- the readiness probe ensures this.

---

## 14. ⚖️ Trade-offs and Design Decisions

Every design is a collection of trade-offs. Making them explicit helps us understand why the system was built this way and when these decisions should be revisited.

### 🧩 vs 🧱 — Microservices vs. Monolith

We chose microservices because this is a learning project specifically designed to teach microservices patterns. In a real-world greenfield project, we would likely start with a **modular monolith** and extract services only when a specific scalability, team ownership, or technology need arises. Microservices add significant operational complexity (network failures, distributed tracing, data consistency) that is only justified when the benefits outweigh the costs.

The benefits we gain: independent scaling (Search Service scales separately from Order Service), technology heterogeneity (MongoDB for reviews, PostgreSQL for orders), fault isolation (Review Service failure does not affect checkout), and the educational value of experiencing these patterns firsthand.

The costs we accept: network latency on every inter-service call, distributed transaction complexity (the saga pattern), data duplication across services, operational overhead (12 services to monitor, deploy, and debug), and eventual consistency where a monolith would have had immediate consistency.

### 📞 vs 📨 — Synchronous vs. Asynchronous Communication

We chose a hybrid approach: synchronous for the user-facing read path and checkout saga, asynchronous for all auxiliary operations (notifications, analytics, search indexing, rating updates).

The alternative -- fully asynchronous (choreography-based saga) -- would eliminate the orchestrator single point and reduce coupling further. But it would make the checkout flow much harder to debug (events bouncing between 5 services with no central coordinator) and harder to reason about (what state is this order in?). For a learning project, orchestration provides clearer mental models.

### 🐘 vs 🍃 — PostgreSQL Everywhere vs. Polyglot Persistence

We use PostgreSQL for most services and MongoDB only for the Review Service. We could have used PostgreSQL everywhere (reviews fit in a relational model too) or gone more aggressive with polyglot (Cassandra for orders, DynamoDB for carts).

We chose the middle ground: use MongoDB where the document model genuinely fits (reviews are self-contained documents with variable structure), and PostgreSQL everywhere else because its ACID transactions, rich indexing, and SQL analytics capabilities serve most use cases well. Adding more database technologies adds operational burden (more systems to monitor, backup, and patch) without proportional benefit.

### ⚡ vs 🔒 — Eventual Consistency vs. Strong Consistency

We use strong consistency for inventory (row-level locks prevent overselling) and eventual consistency for everything else (product ratings, search index, notifications). The alternative -- strong consistency everywhere -- would require distributed transactions (2PC) across service databases, which is brittle, slow, and operationally nightmarish.

The cost of eventual consistency is that users might briefly see stale data: a product that was just reviewed shows the old rating for a few seconds; a newly listed product does not appear in search for a few seconds. For e-commerce, these delays are invisible to users and vastly preferable to the performance and availability costs of distributed strong consistency.

### 🔄 vs 🏗️ — Orchestration vs. Choreography for the Order Saga

We chose orchestrated saga (a central OrderSagaOrchestrator controls the flow) over choreographed saga (services react to events without central coordination).

**Orchestration advantages:** The flow is visible in one place. Debugging is straightforward -- read the orchestrator's logs. Adding a new step means modifying one service. The order's state machine is explicit.

**Choreography advantages:** No single point of failure. Services are more decoupled. Adding a new reaction to an event does not modify existing services.

For the checkout flow -- where correctness, debuggability, and explicit compensation are paramount -- orchestration is the right choice. For auxiliary flows (new review → update rating → update search index), choreography is natural because these are independent reactions to the same event.

### ☸️ vs 🐳 — Kubernetes vs. Docker Compose

For local development, we use Docker Compose (simple, familiar, low overhead). For production, we target Kubernetes (auto-scaling, rolling deployments, self-healing, service mesh capabilities).

The alternative -- Docker Compose in production -- would be simpler to operate but would lack auto-scaling, health-based routing, and zero-downtime deployments. For a learning project, Kubernetes is worth the complexity because understanding container orchestration is a key skill for microservices practitioners.

---

## 15. 🔮 What Comes Next

This design covers the foundational architecture. Here are the areas that warrant further investment, roughly in priority order.

### 👁️ Monitoring and Observability

In a monolith, a stack trace tells you what went wrong. In microservices, a single request touches 5 services, and the error might originate in any of them. You need three pillars:

**Metrics (Prometheus + Grafana):** Request rate, latency percentiles (p50/p95/p99), error rate, and saturation (CPU, memory, connection pools) for every service. The RED method (Rate, Errors, Duration) applied to every service endpoint.

**Logging (ELK Stack):** Structured JSON logs with a correlation ID that follows a request across all services. When a checkout fails, you search by correlation ID and see the complete story across Order, Inventory, Payment, and Notification services.

**Distributed Tracing (Jaeger):** Visual trace of a request's path through services, showing exactly how long each service call took. When a product page is slow, tracing shows whether the bottleneck is the Product Service, the Inventory Service, or the Recommendation Service.

### 🔐 Security Hardening

- **PCI DSS compliance** for payment data: the Payment Service must never log card numbers, and card data must be tokenized (Stripe handles this).
- **Input validation** at every service boundary, not just the gateway. Defense in depth.
- **Secret management** via Kubernetes Secrets or HashiCorp Vault. No credentials in configuration files.
- **Network policies** in Kubernetes to restrict which services can communicate. The Review Service should not be able to reach the Payment Service.

### 🚀 Deployment Strategy and CI/CD

Each service has its own CI/CD pipeline:
1. Push to feature branch → run unit tests
2. Merge to main → run integration tests → build Docker image → push to registry
3. Deploy to staging (Kubernetes namespace) → run end-to-end tests
4. Promote to production with canary deployment (route 5% of traffic to new version, monitor for errors, gradually increase)

Canary deployments are especially valuable in microservices because they limit the blast radius of a bad deployment to one service and a small percentage of traffic.

### 💰 Cost Estimation

Running this system at target scale (1M DAU):

| Component | Specification | Monthly Cost (est.) |
|-----------|--------------|-------------------|
| Kubernetes cluster | 3 nodes (m5.xlarge) | ~$450 |
| Product Service pods | 3-15 instances | Included in cluster |
| PostgreSQL (RDS) | 4 instances (db.r5.large) | ~$800 |
| MongoDB (Atlas) | 1 replica set (M30) | ~$200 |
| Redis (ElastiCache) | 3 instances (cache.r5.large) | ~$600 |
| Elasticsearch | 3 nodes (r5.large) | ~$500 |
| Kafka (MSK) | 3 brokers (kafka.m5.large) | ~$600 |
| Load Balancer (ALB) | 1 | ~$50 |
| S3 + CloudFront | Images, static assets | ~$200 |
| **Total** | | **~$3,400/month** |

At 10x scale, costs roughly triple (more Kubernetes nodes, larger databases, more cache) to approximately $10,000/month. The economics of microservices benefit from the fact that you only scale the services that need it.

### 🗓️ Implementation Phases

**Phase 1 (Weeks 1-3): Core Foundation**
- User Service (auth, JWT)
- Product Service (CRUD, categories)
- API Gateway (routing, auth filter)
- Service Discovery (Eureka)
- Docker Compose for local development
- At the end: users can register, login, browse products via API

**Phase 2 (Weeks 4-6): Commerce Flow**
- Cart Service (Redis-backed cart operations)
- Inventory Service (stock management, reservations)
- Order Service (saga orchestrator, order lifecycle)
- Payment Service (Stripe integration)
- Kafka for inter-service events
- At the end: complete purchase flow works end-to-end

**Phase 3 (Weeks 7-8): Search & Discovery**
- Search Service (Elasticsearch integration)
- Kafka consumers for index synchronization
- Full-text search, faceted filtering, autocomplete
- At the end: users can search and filter the product catalog

**Phase 4 (Weeks 9-10): Quality & Resilience**
- Review Service (MongoDB, event-driven rating updates)
- Notification Service (email via SendGrid/SES)
- Circuit breakers (Resilience4j on all inter-service calls)
- Health checks, readiness probes
- At the end: system handles partial failures gracefully

**Phase 5 (Weeks 11-12): Production Readiness**
- Kubernetes manifests and Helm charts
- Prometheus + Grafana monitoring
- ELK Stack logging
- Jaeger distributed tracing
- Load testing (k6 or Gatling)
- At the end: system is deployable to Kubernetes with full observability

### 🎯 Success Criteria

| Category | Metric | Target |
|----------|--------|--------|
| Performance | Product page latency (p50) | < 100ms |
| Performance | Product page latency (p95) | < 500ms |
| Performance | Search latency (p95) | < 200ms |
| Performance | Checkout end-to-end (p95) | < 2s |
| Performance | Cache hit rate (products) | > 80% |
| Scalability | Concurrent users | 10,000+ |
| Scalability | Products in catalog | 10M+ |
| Reliability | Service availability | > 99.9% per service |
| Reliability | Order data loss | Zero |
| Reliability | Partial failure handling | Graceful degradation |
| Resilience | Checkout during Review Service outage | Unaffected |
| Resilience | Browse during Notification Service outage | Unaffected |
| Consistency | Inventory accuracy | 100% (no overselling) |
| Consistency | Search index lag | < 10 seconds |

---

## 🧠 Final Thoughts

An e-commerce platform is the definitive microservices learning project because it forces you to confront every major challenge in distributed systems simultaneously. You cannot avoid distributed transactions -- the checkout flow spans multiple services. You cannot avoid eventual consistency -- the search index and product ratings are projections of data owned by other services. You cannot avoid resilience engineering -- services will fail, and users must not notice. You cannot avoid the operational complexity -- twelve services means twelve things to monitor, deploy, and debug.

The most important lessons from this design are:

1. **Decomposition is driven by business domains, not technical layers.** We split by User, Product, Order -- not by Controller, Service, Repository.

2. **Database-per-service is non-negotiable for true independence.** The moment two services share a database, they are coupled at the data layer regardless of how separate their code is.

3. **Synchronous communication creates coupling; asynchronous communication creates independence.** Use sync only when you must have an immediate answer. Use async for everything else.

4. **The Saga pattern is not a replacement for transactions -- it is an acceptance that distributed transactions are impractical.** Sagas trade atomicity for availability and partition tolerance, with explicit compensation logic to handle failures.

5. **Resilience is not an afterthought -- it is a first-class design concern.** Circuit breakers, bulkheads, timeouts, retries, and fallbacks must be part of every inter-service call from day one.

6. **Eventual consistency is not a bug -- it is a deliberate design choice.** The question is never "should we have eventual consistency?" but "where can we tolerate it, and where must we have strong consistency?"

If you understand *why* each service exists, *why* each communication pattern was chosen, and *why* each consistency model was selected -- not just *what* they are -- you understand the fundamentals of designing any microservices system at scale.
