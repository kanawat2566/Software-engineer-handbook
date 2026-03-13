# System Design — การออกแบบระบบ

> **"Make it work, make it right, make it fast."** — Kent Beck

---

## 1. Framework สำหรับ System Design

### RADIO Framework

```
R — Requirements clarification
A — API design
D — Data model
I — Infrastructure / High-level design
O — Optimization & trade-offs
```

### ขั้นตอนการออกแบบระบบ

```
1. Clarify Requirements (5-10 นาที)
   ├── Functional: ระบบทำอะไร?
   ├── Non-functional: Scale, latency, availability?
   └── Constraints: Budget, team size, timeline?

2. Estimate Scale (5 นาที)
   ├── Users: DAU, MAU?
   ├── Data: Read/Write ratio, data size?
   └── Traffic: Requests/second?

3. High-level Design (15-20 นาที)
   ├── Core components
   ├── Data flow
   └── API design

4. Deep Dive (15-20 นาที)
   ├── ส่วนที่ซับซ้อนหรือสำคัญที่สุด
   └── Trade-offs และ alternatives

5. Wrap Up (5 นาที)
   ├── Bottlenecks
   ├── Failure points
   └── Future improvements
```

---

## 2. Scalability Patterns

### Horizontal vs Vertical Scaling

```
Vertical Scaling (Scale Up):
├── เพิ่ม CPU, RAM, Disk
├── ง่าย แต่มีขีดจำกัด
└── Single point of failure

Horizontal Scaling (Scale Out):
├── เพิ่ม instance ของ server
├── ซับซ้อนกว่า แต่ไม่มีขีดจำกัดทางทฤษฎี
└── ต้องการ Load Balancer

เมื่อไหร่ใช้อะไร:
├── Vertical: ง่าย, budget จำกัด, state ที่จัดการยาก
└── Horizontal: Scale ไม่มีขีดจำกัด, high availability
```

### Load Balancing Strategies

```
Round Robin:
Request → LB → Server 1
Request → LB → Server 2
Request → LB → Server 3
(วนซ้ำ — ดีเมื่อ servers มี spec เท่ากัน)

Least Connections:
Request → LB → Server ที่มี active connections น้อยที่สุด
(ดีเมื่อ request duration ต่างกัน)

IP Hash:
Request → LB → Server ตาม hash ของ client IP
(ดีเมื่อต้องการ session affinity)

Weighted:
Request → LB → Server ตาม weight ที่กำหนด
(ดีเมื่อ servers มี capacity ต่างกัน)
```

---

## 3. Database Design Patterns

### SQL vs NoSQL การเลือกที่เหมาะสม

```
ใช้ SQL เมื่อ:
├── Data มี structure ชัดเจน
├── ต้องการ ACID transactions
├── Complex queries และ joins
└── ข้อมูลมีความสัมพันธ์ซับซ้อน

ใช้ NoSQL เมื่อ:
├── Schema flexible / เปลี่ยนบ่อย
├── Scale horizontal ขนาดใหญ่
├── Document-based data (JSON)
└── Simple query patterns แต่ data มาก

NoSQL Types:
├── Document (MongoDB): User profiles, catalog
├── Key-Value (Redis): Caching, sessions
├── Column (Cassandra): Time-series, logs
└── Graph (Neo4j): Social networks, recommendations
```

### Database Scaling Patterns

```
Read Replicas:
Primary → Write → Primary DB
Client → Read → Read Replica 1
Client → Read → Read Replica 2
(ดีสำหรับ read-heavy workloads)

Sharding:
User ID 1-1000   → Shard 1
User ID 1001-2000 → Shard 2
User ID 2001-3000 → Shard 3
(ดีสำหรับ write-heavy workloads)

CQRS (Command Query Responsibility Segregation):
Write Path: Command → Command Handler → Write DB
Read Path:  Query → Query Handler → Read DB (optimized for queries)
```

### Indexing Strategy

```sql
-- ❌ Full table scan
SELECT * FROM orders WHERE customer_email = 'user@example.com';

-- ✅ สร้าง index สำหรับ column ที่ query บ่อย
CREATE INDEX idx_orders_customer_email ON orders(customer_email);

-- Composite index (column order สำคัญ!)
-- Query: WHERE user_id = 1 AND status = 'active' ORDER BY created_at
CREATE INDEX idx_orders_composite ON orders(user_id, status, created_at);

-- Partial index (ประหยัด space สำหรับ filtered queries)
CREATE INDEX idx_active_orders ON orders(user_id)
WHERE status = 'active';
```

---

## 4. Caching Strategies

### Cache Patterns

```
Cache-Aside (Lazy Loading):
1. App checks cache
2. Cache miss → query DB
3. Store result in cache
4. Return result

Write-Through:
1. App writes to cache
2. Cache writes to DB synchronously
3. Consistent แต่ latency สูงกว่า

Write-Behind (Write-Back):
1. App writes to cache
2. Cache writes to DB asynchronously
3. Performance ดี แต่ risk data loss

Read-Through:
1. App reads from cache
2. Cache miss → cache loads from DB automatically
3. Cache เป็น single source of truth
```

### Cache Eviction Policies

```
LRU (Least Recently Used):
└── Remove item ที่ไม่ได้ใช้นานที่สุด
    ดีสำหรับ: General purpose

LFU (Least Frequently Used):
└── Remove item ที่ถูก access น้อยที่สุด
    ดีสำหรับ: Data ที่ access pattern ชัดเจน

TTL (Time To Live):
└── Remove item หลัง time period ที่กำหนด
    ดีสำหรับ: Data ที่มี expiration ชัดเจน
```

### Cache Invalidation (The Hard Part)

```
Problems:
├── Stale data — Cache ไม่ sync กับ DB
├── Cache stampede — Cache expires พร้อมกัน → หลาย requests ไป DB พร้อมกัน
└── Cache penetration — Query ข้อมูลที่ไม่มีอยู่ → miss ทุกครั้ง

Solutions:
├── Stale data: Event-driven invalidation, TTL ที่เหมาะสม
├── Cache stampede: Mutex/lock, probabilistic early expiration
└── Cache penetration: Bloom filter, cache null results
```

---

## 5. Message Queues & Event-Driven Architecture

### เมื่อไหร่ใช้ Message Queue

```
ใช้เมื่อ:
├── Decouple services ที่ทำงาน independently
├── Level out traffic spikes
├── Long-running background tasks
├── Retry failed operations
└── Fan-out (1 event → หลาย consumers)

ไม่ใช้เมื่อ:
├── ต้องการ synchronous response ทันที
├── Simple in-process communication
└── ACID transaction ที่ span หลาย operations
```

### Kafka vs RabbitMQ vs SQS

| | Kafka | RabbitMQ | SQS |
|---|-------|----------|-----|
| **Use Case** | Event streaming, log aggregation | Task queues, routing | Serverless, AWS ecosystem |
| **Throughput** | Very High (millions/s) | High | Medium |
| **Ordering** | Per partition | Per queue | Best-effort (FIFO queue: strict) |
| **Retention** | Configurable (days/forever) | Until consumed | 14 days max |
| **Replay** | Yes | No | No |
| **Complexity** | High | Medium | Low |

---

## 6. Microservices vs Monolith

### Monolith First (Martin Fowler's Recommendation)

```
Start with Monolith:
├── Simpler to develop and debug
├── No network overhead
├── Easier transactions
└── Simpler deployment

When to consider Microservices:
├── Clear domain boundaries exist
├── Different scaling requirements per service
├── Different technology requirements
├── Large teams (Conway's Law)
└── Need independent deployment
```

### Microservices Communication Patterns

```
Synchronous (REST/gRPC):
Service A ──HTTP──→ Service B
├── Simple to implement
├── Tight coupling
└── Service B unavailability affects Service A

Asynchronous (Message Queue):
Service A → Queue → Service B
├── Loose coupling
├── Service B unavailability doesn't affect Service A
└── More complex error handling

Event Sourcing:
Service A → Event Store → Service B (subscribe)
├── Complete audit trail
├── Replay events
└── Complex to implement
```

---

## 7. Reliability Engineering

### Availability Targets

```
Availability  | Downtime/Year | Downtime/Month | Downtime/Day
99%           | 3.65 days     | 7.2 hours      | 14.4 minutes
99.9%         | 8.76 hours    | 43.8 minutes   | 1.44 minutes
99.99%        | 52.56 minutes | 4.38 minutes   | 8.66 seconds
99.999%       | 5.26 minutes  | 26.3 seconds   | 0.87 seconds

SLA vs SLO vs SLI:
├── SLI: Metric จริงที่วัดได้ (latency p99 = 120ms)
├── SLO: Target ที่ต้องการ (latency p99 < 200ms)
└── SLA: Contract กับ customer (99.9% availability)
```

### Circuit Breaker Pattern

```
CLOSED (Normal):
Request → Service → Response
Failure count < threshold

OPEN (Service Down):
Request → Circuit Breaker → Error (fast fail)
ไม่ส่ง request ไปที่ service ที่มีปัญหา

HALF-OPEN (Testing):
Request → Circuit Breaker → Service (probe request)
ถ้า success → CLOSED
ถ้า failure → OPEN อีกครั้ง
```

### Chaos Engineering

```
Principles:
1. Define "steady state" behavior
2. Hypothesize it will continue in both control and experimental group
3. Introduce variables that reflect real-world events (server crash, network delay)
4. Try to disprove the hypothesis

Tools:
├── Chaos Monkey (Netflix)
├── Gremlin
└── Chaos Toolkit

Start Small:
└── Production experiment ที่ blast radius จำกัดก่อน
```

---

## 8. System Design Examples

### URL Shortener (tinyurl.com)

```
Requirements:
├── Shorten long URLs
├── Redirect to original URL
├── Analytics (click count)
└── Scale: 100M URLs, 1B redirects/day

Design:
Client → Load Balancer → API Servers → Cache (Redis)
                                     ↓
                               DB (MySQL)

Key Decisions:
├── Base62 encoding สำหรับ short codes
├── Cache-aside สำหรับ redirect lookups
└── Read replicas สำหรับ high read traffic
```

### Twitter Feed

```
Requirements:
├── Post tweets
├── Follow users
├── View home timeline (tweets from followed users)
└── Scale: 500M users, 500M tweets/day

Design:
Approach 1 (Fan-out on read):
Timeline query → JOIN followers + tweets → Return
ง่าย แต่ slow สำหรับ users ที่ follow มาก

Approach 2 (Fan-out on write):
Post tweet → Write to followers' timeline cache
Fast read แต่ expensive สำหรับ celebrities (100M followers)

Hybrid Approach (Twitter's actual approach):
├── Regular users: Fan-out on write
└── Celebrities: Fan-out on read
```
