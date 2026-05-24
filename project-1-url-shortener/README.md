# 🔗 URL Shortener System Design

A comprehensive system design project for building a scalable URL shortening service like bit.ly or tinyurl.com. This project covers distributed system concepts, caching strategies, ID generation algorithms, and high-throughput architecture patterns.

## 📚 Documentation

| Topic | Description | Document |
|-------|-------------|----------|
| 🏗️ **System Design** | Comprehensive engineering narrative covering architecture, scaling, trade-offs, and implementation details | [DESIGN.md](DESIGN.md) |
| 🔢 **What is Base62?** | Understanding Base62 encoding and why it's perfect for URL shorteners | [WHAT_IS_BASE_62.md](WHAT_IS_BASE_62.md) |
| ❄️ **Why 64-bit IDs?** | Engineering rationale behind 64-bit Snowflake IDs and the sweet spot analysis | [WHY_64_BIT_IDS.md](WHY_64_BIT_IDS.md) |

## 🎯 Project Overview

This URL shortener system is designed to handle:

- 📊 **100 million daily active users**
- 🔗 **1 billion URLs stored**
- ⚡ **35,000 redirects/second at peak**
- 🎯 **< 50ms redirect latency (p95)**
- 🏗️ **Horizontally scalable architecture**

## 🛠️ Key Technologies

- **Backend**: Java 17+ with Spring Boot
- **Database**: PostgreSQL (primary) + Redis (cache)
- **Message Queue**: Apache Kafka for analytics
- **ID Generation**: Snowflake algorithm + Base62 encoding
- **Frontend**: React with TypeScript
- **Infrastructure**: Docker, Kubernetes, AWS/GCP

## 🔑 Core System Design Concepts

### ID Generation Strategy
- **Snowflake Algorithm**: Distributed 64-bit ID generation
- **Base62 Encoding**: URL-safe short codes (a-z, A-Z, 0-9)
- **Guaranteed Uniqueness**: No collision checking required

### Caching Architecture
- **L1**: In-memory (Caffeine) - 1,000 URLs, < 1ms
- **L2**: Redis - 2M URLs, 1-5ms
- **L3**: PostgreSQL - All URLs, 10-50ms

### Analytics Pipeline
- **Async Processing**: Kafka for non-blocking analytics
- **Batch Enrichment**: GeoIP, user-agent parsing
- **Time-series Partitioning**: Monthly PostgreSQL partitions

## 📈 Implementation Phases

| Phase | Duration | Focus | Key Deliverables |
|-------|----------|-------|------------------|
| **🟩 Phase 1** | Week 1 | Core Functionality | URL shortening, redirect, basic API, DB setup |
| **🟨 Phase 2** | Week 2 | Advanced Features | Custom aliases, auth, expiration, Redis cache, rate limiting |
| **🟧 Phase 3** | Week 3 | Analytics & Scale | Click tracking, dashboard, Kafka, optimization, load testing |

## 🎓 Learning Objectives

After completing this project, you'll understand:

- ✅ Distributed ID generation (Snowflake algorithm)
- ✅ Multi-level caching strategies
- ✅ Read-heavy system optimization
- ✅ Asynchronous event processing
- ✅ Database partitioning and indexing
- ✅ Horizontal scaling patterns
- ✅ Rate limiting and security
- ✅ System design trade-offs

---

**Happy Learning! 🚀** This project covers nearly every major concept in distributed systems design through the lens of a deceptively simple product.