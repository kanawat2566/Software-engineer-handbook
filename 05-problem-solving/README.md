# Problem Solving — การแก้ปัญหาและตัดสินใจ

> **"The formulation of a problem is often more essential than its solution."** — Albert Einstein

---

## 1. Problem-Solving Framework

### First Principles Thinking

```
แทนที่จะคิดว่า: "เราทำแบบนี้เพราะนั่นคือวิธีที่ทำกันมา"
ถามว่า: "ทำไมถึงต้องทำแบบนี้? Assumptions อะไรที่เราตั้งขึ้น?"

ตัวอย่าง:
Problem: API response ช้า

Wrong approach: "เพิ่ม cache ตรงนี้"

First Principles:
├── ทำไม API ถึงช้า? → Database query ใช้เวลา 2 วินาที
├── ทำไม query ถึงช้า? → ไม่มี index ที่เหมาะสม
├── ทำไมถึงไม่มี index? → ไม่รู้ว่า query นี้จะถูกใช้บ่อย
└── Solution: เพิ่ม index + cache เป็น backup ไม่ใช่ primary fix
```

### 5 Whys Technique

```
Problem: Production database ล่ม

Why 1: เพราะ disk เต็ม
Why 2: เพราะ log files ใหญ่ขึ้นเรื่อยๆ
Why 3: เพราะ error logging ถูก set เป็น DEBUG ใน production
Why 4: เพราะ deploy script ไม่ได้ตั้ง LOG_LEVEL
Why 5: เพราะไม่มี validation ใน deploy process

Root Cause: ขาด deploy checklist ที่ครอบคลุม
Real Fix: เพิ่ม automated config validation ใน CI/CD
```

### Problem Decomposition

```
Large Problem → Sub-problems → Solvable pieces

ตัวอย่าง: "Build real-time collaboration feature"

Level 1 (High-level):
├── Real-time communication
├── Conflict resolution
└── User presence

Level 2 (Technical):
Real-time communication:
├── WebSocket connection management
├── Message broadcasting
└── Reconnection handling

Level 3 (Implementable):
WebSocket connection:
├── Server-side WebSocket handler
├── Client-side WebSocket client
└── Authentication middleware for WebSocket
```

---

## 2. Debugging Complex Systems

### Observability Pillars

```
Logs (What happened):
├── Structured logging (JSON format)
├── Correlation IDs across services
└── Appropriate log levels

Metrics (How much/many):
├── Request rate, error rate, duration
├── Resource utilization (CPU, Memory, Disk)
└── Business metrics (orders/min, revenue)

Traces (How did it happen):
├── Distributed tracing across services
├── Span timing และ attributes
└── Service dependency maps
```

### Debugging Production Issues

```
Incident Response Playbook:

1. DETECT (0-5 min)
   ├── Receive alert หรือ user report
   ├── Assess severity (P1/P2/P3/P4)
   └── Notify stakeholders ตาม severity

2. CONTAIN (5-15 min)
   ├── ลด impact ก่อน (feature flag off, rollback, traffic shift)
   └── ไม่ต้อง fix root cause ตอนนี้

3. INVESTIGATE (15-60 min)
   ├── Timeline: อะไรเปลี่ยนก่อน incident?
   ├── Correlation: metrics เปลี่ยนพร้อมกันไหม?
   └── Hypothesis → Test → Validate

4. RESOLVE
   ├── Fix และ deploy
   ├── Verify metrics กลับสู่ normal
   └── Remove temporary mitigations ที่ไม่จำเป็น

5. POSTMORTEM (within 48-72 hours)
   ├── Timeline ละเอียด
   ├── Root cause analysis
   ├── Impact assessment
   └── Action items ป้องกัน recurrence
```

### Tools สำหรับ Production Debugging

```bash
# ดู system resources
top / htop
iostat -x 1 10  # Disk I/O
netstat -an | grep ESTABLISHED | wc -l  # Active connections

# ดู application logs
kubectl logs -f pod-name --tail=100
journalctl -f -u service-name

# Database
EXPLAIN ANALYZE SELECT ...;  -- PostgreSQL
SHOW PROCESSLIST;  -- MySQL (active queries)

# Network
tcpdump -i eth0 port 80 -n  -- Capture traffic
curl -w "%{time_total}" -o /dev/null http://api/health  -- Measure latency

# Profiling on-the-fly
py-spy top --pid 1234  -- Python profiling without restart
```

---

## 3. Trade-off Analysis

### Trade-off Framework

```
เมื่อต้องเลือก solution ให้ evaluate:

Dimensions:
├── Performance: How fast? At what scale?
├── Reliability: What's the failure mode?
├── Maintainability: How hard to change in future?
├── Security: What are the attack surfaces?
├── Cost: Development time + Infrastructure cost
└── Team: Does the team have the skills?

สร้าง Decision Matrix:
          | Option A | Option B | Option C
----------|----------|----------|----------
Performance|  High   |  Medium  |   High
Complexity |   Low   |   High   |   Medium
Cost       |   Low   |  Medium  |   High
Team Skills|  Good   |  Needs   |   Good
           |         |  Training|

Weight ตาม context ของโปรเจกต์
```

### CAP Theorem ในทางปฏิบัติ

```
Consistency (C): ทุก node เห็นข้อมูลเดียวกัน
Availability (A): ทุก request ได้รับ response
Partition Tolerance (P): ระบบทำงานได้แม้ network แบ่ง

Cannot have all 3 simultaneously → เลือก 2:

CP Systems (Consistency + Partition):
└── ตัวอย่าง: HBase, MongoDB (strong consistency mode)
    Use case: Banking, financial systems

AP Systems (Availability + Partition):
└── ตัวอย่าง: DynamoDB, Cassandra
    Use case: Social media, shopping cart

CA Systems (Consistency + Availability):
└── Traditional RDBMS (MySQL, PostgreSQL)
    Use case: Single datacenter applications

Real-world: ส่วนใหญ่เลือก AP หรือ CP
และ tune ระดับ consistency ตาม use case
```

---

## 4. Estimation & Planning

### Story Point vs Time Estimation

```
Story Points (Relative complexity):
├── ไม่ผูกกับเวลา แต่ผูกกับ complexity relative
├── 1 = งานเล็กที่สุดในทีม
├── Fibonacci: 1, 2, 3, 5, 8, 13, 21
└── > 13 = ควร breakdown ก่อน

Time Estimation (สำหรับ planning):
├── ใช้ historical data (velocity)
├── Include testing, code review, deployment
└── Add buffer สำหรับ unknowns

3-Point Estimation:
Best case (O): ถ้าทุกอย่างราบรื่น
Most likely (M): ปกติทั่วไป
Worst case (P): ถ้ามี complications

Expected = (O + 4M + P) / 6
```

### Breaking Down Large Projects

```
Work Breakdown Structure:
Epic: New Payment System
├── Feature: Payment Gateway Integration
│   ├── Story: Stripe API integration
│   ├── Story: Error handling & retry logic
│   └── Story: Webhook handling
├── Feature: Payment UI
│   ├── Story: Checkout page
│   └── Story: Payment history page
└── Feature: Admin Dashboard
    ├── Story: Transaction monitoring
    └── Story: Refund processing

Rules:
├── แต่ละ Story ต้อง deliverable ใน 1-3 วัน
├── ทุก Story มี clear acceptance criteria
└── Dependencies ถูก identify และ ordered
```

---

## 5. Architecture Decision Making

### When to Use Which Architecture

```
Monolith:
✓ ทีมเล็ก (< 10 engineers)
✓ Domain ยังไม่ชัดเจน
✓ MVP หรือ early stage
✗ Different scaling requirements per component

Microservices:
✓ ทีมใหญ่ multiple teams
✓ Domain boundaries ชัดเจน
✓ Different tech requirements per service
✗ ทีมเล็กหรือ early stage

Serverless:
✓ Unpredictable, spiky traffic
✓ Event-driven processing
✓ Small functions, short duration
✗ Long-running processes, real-time requirements
```

### Strangler Fig Pattern สำหรับ Migration

```
Migrating Legacy System Safely:

Step 1: Route traffic through façade
Old System → Façade → Old System

Step 2: Extract first component
Old System → Façade ──→ New Service (new feature)
                    └──→ Old System (everything else)

Step 3: Migrate piece by piece
Old System → Façade ──→ New Service (more features)
                    └──→ Old System (remaining)

Step 4: Retire old system
→ New System (everything)

ไม่ต้อง big bang rewrite!
```

---

## 6. Risk Management

### Risk Assessment Matrix

```
         │  Low Impact  │  High Impact
─────────┼──────────────┼──────────────
High     │   Mitigate   │   Avoid or
Prob.    │   or Accept  │   Transfer
─────────┼──────────────┼──────────────
Low      │   Accept     │   Mitigate
Prob.    │   or Monitor │   or Accept
```

### Pre-mortem Technique

```
ก่อน launch project ให้ถาม:
"สมมติว่าเราอยู่ใน 6 เดือนข้างหน้า และ project ล้มเหลว
อะไรคือสิ่งที่น่าจะเป็นสาเหตุ?"

ตัวอย่าง answers:
├── "เราไม่ได้ validate requirements กับ users จริงๆ"
├── "Integration กับ third-party API ซับซ้อนกว่าที่คิด"
├── "Performance ไม่ดีพอสำหรับ production load"
└── "ทีม key person ลาออก"

→ แต่ละ risk: มี mitigation plan
```
