# Technical Excellence — ความเชี่ยวชาญทางเทคนิค

> **"An expert is a person who has made all the mistakes which can be made in a very narrow field."** — Niels Bohr

---

## 1. Deep Work และการสร้าง Technical Depth

### T-Shaped Skills Model

```
       ←————————————————————— Breadth ——————————————————————→
       ┌──────────────────────────────────────────────────────┐ ↑
       │ Frontend │ Backend │ DevOps │ Security │ Data │ ML   │ │
       └──────────────────────────────────────────────────────┘ │
                      ↓                                         B
              ┌───────────┐                                     r
              │           │                                     e
              │  Your     │                                     a
              │  Deep     │                                     d
              │  Expertise│                                     t
              │           │                                     h
              └───────────┘                                     ↓
```

**เป้าหมาย**: เชี่ยวชาญลึก 1-2 ด้าน และรู้พอสมควรในด้านอื่นๆ

---

## 2. Foundations ที่ต้องแกร่ง

### Computer Science Fundamentals

#### Data Structures & Algorithms
```
Must Know (ใช้บ่อย):
├── Arrays & Strings
├── Hash Maps / Hash Sets
├── Trees (Binary, BST, Tries)
├── Graphs (BFS, DFS)
├── Heaps / Priority Queues
└── Dynamic Programming (basic)

Time Complexity Analysis:
├── O(1)   — Hash lookup, array index
├── O(log n) — Binary search, balanced BST
├── O(n)   — Linear scan
├── O(n log n) — Efficient sorting
└── O(n²)  — Nested loops (avoid when possible)
```

#### System Fundamentals
- **Operating Systems**: Process vs Thread, Memory Management, File I/O
- **Networking**: TCP/IP, HTTP/HTTPS, DNS, Load Balancing
- **Databases**: ACID, Indexing, Query Optimization, Transactions
- **Concurrency**: Race conditions, Deadlocks, Lock-free patterns

---

## 3. Programming Mastery

### Clean Code Principles

```python
# ❌ ไม่ดี — ชื่อไม่สื่อความหมาย, logic ซับซ้อน
def calc(d, t, r):
    return d * (1 + r) ** t

# ✅ ดี — ชัดเจน, อ่านเข้าใจได้ทันที
def calculate_compound_interest(
    principal: float,
    years: int,
    annual_rate: float
) -> float:
    """คำนวณดอกเบี้ยทบต้น"""
    return principal * (1 + annual_rate) ** years
```

### SOLID Principles ในทางปฏิบัติ

| Principle | ความหมาย | ตัวอย่างปัญหาที่แก้ได้ |
|-----------|-----------|----------------------|
| **S** - Single Responsibility | ทำหน้าที่เดียว | Class ที่ใหญ่เกินไป |
| **O** - Open/Closed | เปิดต่อ extension, ปิดต่อ modification | Switch statement ยาว |
| **L** - Liskov Substitution | Subclass ใช้แทน Parent ได้ | Inheritance ที่ผิดพลาด |
| **I** - Interface Segregation | Interface เล็กและเฉพาะเจาะจง | Interface ที่ใหญ่เกินไป |
| **D** - Dependency Inversion | Depend on abstractions | Hard-coded dependencies |

### Design Patterns ที่ Senior Engineers ใช้บ่อย

```
Creational:
├── Factory / Abstract Factory — สร้าง object โดยไม่ระบุ class
├── Builder — สร้าง object ที่ซับซ้อนทีละขั้นตอน
└── Singleton — Instance เดียวใน application

Structural:
├── Adapter — ทำให้ interfaces ที่ไม่เข้ากันทำงานร่วมกันได้
├── Decorator — เพิ่ม behavior โดยไม่แก้ class เดิม
└── Facade — ซ่อน complexity ด้วย interface ที่เรียบง่าย

Behavioral:
├── Observer — Event-driven communication
├── Strategy — เปลี่ยน algorithm ได้ runtime
└── Command — Encapsulate request เป็น object
```

---

## 4. Performance Engineering

### Profiling ก่อน Optimizing เสมอ

```bash
# Python profiling
python -m cProfile -o profile.stats my_script.py
python -m pstats profile.stats

# Go profiling
go tool pprof http://localhost:6060/debug/pprof/cpu

# Node.js profiling
node --prof app.js
node --prof-process isolate-*.log
```

### Performance Checklist

```
Database:
☐ N+1 queries ถูก eliminate แล้ว
☐ Index ถูกใช้อย่างถูกต้อง (ดู EXPLAIN ANALYZE)
☐ Query ที่ช้าถูก optimize แล้ว
☐ Connection pooling ถูก configure

Application:
☐ Caching strategy ชัดเจน (what, when, how long)
☐ ไม่มี unnecessary computation ใน hot path
☐ Memory allocations ถูก minimize
☐ Async/concurrent processing ใช้อย่างเหมาะสม

Network:
☐ Payload size ถูก minimize (compression, pagination)
☐ CDN ใช้สำหรับ static assets
☐ HTTP/2 หรือ HTTP/3 สำหรับ multiplexing
```

---

## 5. Security Mindset

### OWASP Top 10 ที่ต้องรู้

```
1. Injection (SQL, Command, LDAP)
   → ใช้ parameterized queries, input validation

2. Broken Authentication
   → Proper session management, MFA, secure token storage

3. Sensitive Data Exposure
   → Encryption at rest/transit, no secrets in code

4. XML External Entities (XXE)
   → Disable XXE processing, input validation

5. Broken Access Control
   → Principle of least privilege, proper authorization checks

6. Security Misconfiguration
   → Hardened configs, remove defaults, regular audits

7. XSS (Cross-Site Scripting)
   → Output encoding, CSP headers, sanitization

8. Insecure Deserialization
   → Validate serialized data, avoid native deserialization

9. Using Components with Known Vulnerabilities
   → Keep dependencies updated, monitor CVEs

10. Insufficient Logging & Monitoring
    → Log security events, alerting on anomalies
```

### Security Code Review Checklist

```python
# ❌ SQL Injection vulnerability
query = f"SELECT * FROM users WHERE username = '{username}'"

# ✅ Parameterized query
query = "SELECT * FROM users WHERE username = %s"
cursor.execute(query, (username,))

# ❌ Secrets ใน code
API_KEY = "sk-1234567890abcdef"

# ✅ Environment variables
API_KEY = os.environ.get("API_KEY")

# ❌ ไม่ validate input
def transfer_money(amount, to_account):
    db.execute(f"UPDATE accounts SET balance = balance - {amount}")

# ✅ Validate และ sanitize
def transfer_money(amount: float, to_account: str):
    if amount <= 0:
        raise ValueError("Amount must be positive")
    if not is_valid_account(to_account):
        raise ValueError("Invalid account")
    # ... proceed with validated data
```

---

## 6. Debugging & Troubleshooting

### Systematic Debugging Process

```
1. Reproduce
   └── สร้าง minimal reproduction case ก่อนทุกครั้ง

2. Understand
   └── อ่าน error message อย่างละเอียด, อย่าเดา

3. Hypothesis
   └── สร้าง hypothesis ว่า root cause คืออะไร

4. Test Hypothesis
   └── เพิ่ม logging/breakpoints เพื่อยืนยัน

5. Fix
   └── แก้ root cause ไม่ใช่ symptom

6. Verify
   └── ตรวจสอบว่าแก้ได้จริงและไม่ทำให้อะไรพัง

7. Document
   └── จดบันทึก root cause และ fix ไว้เพื่ออนาคต
```

### Debugging Tools ที่ต้องชำนาญ

```
General:
├── Debugger (breakpoints, watch, step-through)
├── Logging (structured logging, log levels)
└── Stack traces (อ่านได้และเข้าใจ)

Performance:
├── Profilers (CPU, Memory)
├── APM tools (Datadog, New Relic, Jaeger)
└── Database query analyzers

Distributed Systems:
├── Distributed tracing (OpenTelemetry)
├── Log aggregation (ELK Stack, Grafana Loki)
└── Metrics dashboards (Prometheus + Grafana)
```

---

## 7. Technology Radar ส่วนตัว

สร้าง Technology Radar ของตัวเองเพื่อ track learning:

```
ADOPT (ใช้แล้ว แนะนำ):
├── [เทคโนโลยีที่คุณ confident และแนะนำให้ทีม]

TRIAL (กำลังลองใช้):
├── [เทคโนโลยีที่กำลัง experiment]

ASSESS (กำลังศึกษา):
├── [เทคโนโลยีที่น่าสนใจ ยังไม่ลองใช้]

HOLD (หลีกเลี่ยง):
└── [เทคโนโลยีที่มีปัญหาหรือล้าสมัย]
```

---

## Learning Resources

### การเรียนรู้อย่างมีประสิทธิภาพ

1. **Learn by Building**: ทำ side project จริงๆ
2. **Read Source Code**: อ่าน source code ของ library ที่ใช้
3. **Teach Others**: การสอนช่วยให้เข้าใจลึกขึ้น
4. **Review and Reflect**: ทบทวน code ที่เขียนเมื่อ 6 เดือนก่อน
5. **Stay Curious**: ถามว่า "ทำไม" และ "อย่างไร" เสมอ

### แหล่งเรียนรู้ที่แนะนำ

- **Books**: Clean Code, Designing Data-Intensive Applications, The Pragmatic Programmer
- **Blogs**: Martin Fowler, Joel Spolsky, Dan Luu
- **Papers**: "How to Read a Paper", ACM Digital Library
- **Communities**: Local meetups, conferences, open source contributions
