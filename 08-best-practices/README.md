# Best Practices — แนวทางปฏิบัติที่ดีที่สุด

> **"Best practices are not rules, they are starting points for thinking."**

---

## 1. Git Workflow

### Commit Message Convention (Conventional Commits)

```
Format: <type>(<scope>): <description>

Types:
├── feat: feature ใหม่
├── fix: bug fix
├── docs: เปลี่ยน documentation
├── style: formatting, ไม่มี code change
├── refactor: refactoring, ไม่ใช่ feature หรือ fix
├── test: เพิ่มหรือแก้ tests
├── chore: tooling, dependencies, build process
└── perf: performance improvements

ตัวอย่างดี:
feat(auth): add Google OAuth login
fix(api): handle null user in profile endpoint
refactor(payment): extract payment validation logic

ตัวอย่างไม่ดี:
fix stuff
update code
wip
```

### Branch Strategy

```
Git Flow (สำหรับ versioned software):
main ─────────────────────────────────── (production)
         │           │
develop ─┼───────────┼──────────────────── (integration)
         │    │      │
feature/─┘    │      │ (feature branches)
         hotfix/─────┘ (urgent fixes)

GitHub Flow (สำหรับ continuous deployment):
main ─────────────────────────────────── (production)
     │          │           │
feature/──────  feature/──  feature/
(short-lived branches, merge via PR)

Trunk-Based Development (สำหรับ CI/CD mature teams):
main ─────────────────────────────────── (always deployable)
     │    │    │    │
short-lived branches (< 1-2 days)
```

### Pull Request Best Practices

```
PR Size:
├── < 200 lines: อุดมคติ (easy to review)
├── 200-400 lines: acceptable
├── 400-800 lines: ควร split ถ้าทำได้
└── > 800 lines: ต้อง split

PR Lifecycle:
1. Create draft PR ตั้งแต่เริ่มงาน (visibility)
2. Self-review ก่อน mark as ready
3. Request 1-2 reviewers (ไม่มากเกิน)
4. Respond to all comments ก่อน merge
5. Squash merge เพื่อ clean history (ถ้า team agree)
```

---

## 2. Development Environment

### Local Environment Setup

```bash
# ใช้ .env files สำหรับ local config (ไม่ commit!)
cp .env.example .env

# ใช้ Docker สำหรับ dependencies
docker-compose up -d  # Start postgres, redis, etc.

# ใช้ makefile สำหรับ common tasks
make setup    # Initial setup
make test     # Run tests
make lint     # Run linters
make dev      # Start dev server
```

### Makefile Template

```makefile
.PHONY: setup dev test lint build clean

setup:
    cp .env.example .env
    docker-compose up -d
    npm install
    npm run migrate

dev:
    npm run dev

test:
    npm test

test-watch:
    npm test -- --watch

lint:
    npm run lint
    npm run type-check

build:
    npm run build

clean:
    rm -rf node_modules dist
    docker-compose down
```

---

## 3. Observability Setup

### Structured Logging

```python
# ❌ ไม่ดี — ยากต่อการ parse และ search
print(f"User {user_id} logged in at {timestamp}")
print(f"Error processing order: {error}")

# ✅ ดี — Structured JSON logging
import structlog

log = structlog.get_logger()

log.info(
    "user_logged_in",
    user_id=user_id,
    ip_address=request.ip,
    user_agent=request.user_agent
)

log.error(
    "order_processing_failed",
    order_id=order.id,
    user_id=order.user_id,
    error=str(error),
    error_type=type(error).__name__
)
```

### Key Metrics to Track

```
The Four Golden Signals (Google SRE):

1. Latency
   ├── p50, p95, p99 response time
   └── Distinguish: successful vs error requests

2. Traffic
   ├── Requests per second
   └── Active users / connections

3. Errors
   ├── Error rate (%)
   └── Error by type / endpoint

4. Saturation
   ├── CPU, Memory utilization
   └── Queue depth, connection pool usage

Business Metrics (อย่าลืม!):
├── Orders/minute
├── Revenue/hour
├── Active users
└── Feature usage rates
```

### Alerting Best Practices

```
Alert ที่ดี:
├── Actionable: คนที่รับ alert รู้ว่าต้องทำอะไร
├── Accurate: False positive rate ต่ำ
├── Timely: Alert ก่อน user รายงาน
└── Context: มีข้อมูลพอที่จะ investigate

Alert ที่ไม่ดี:
├── Alert ทุกอย่าง → alert fatigue
├── Alert ที่ไม่มี runbook → ไม่รู้จะทำอะไร
└── Alert ที่ false positive บ่อย → ignore alerts

Rule of thumb:
"ถ้า alert ไม่ได้ถูก act on ทุกครั้ง → ต้องปรับ threshold หรือลบทิ้ง"
```

---

## 4. Security Best Practices

### Secrets Management

```bash
# ❌ ไม่ทำ — Hardcode secrets
DATABASE_URL="postgresql://admin:password123@prod.db.com/mydb"

# ❌ ไม่ทำ — Commit .env files
git add .env  # NEVER

# ✅ ทำ — ใช้ secret management service
# AWS Secrets Manager
aws secretsmanager get-secret-value --secret-id my-app/db-password

# HashiCorp Vault
vault kv get secret/my-app/database

# Environment variables (inject at runtime)
DATABASE_URL=${DATABASE_URL}
```

### Dependency Security

```bash
# ตรวจสอบ vulnerabilities สม่ำเสมอ
npm audit
pip-audit
go mod tidy && go list -m all | nancy sleuth

# Update dependencies เป็น routine
npm outdated
pip list --outdated

# Pin versions ใน production
# package.json: "express": "4.18.2" (ไม่ใช่ "^4.18.2")

# ใช้ Dependabot หรือ Renovate
# เพื่อ automated dependency updates
```

---

## 5. On-Call Excellence

### On-Call Preparation

```
ก่อน on-call shift:
├── อ่าน runbooks ของ systems ที่รับผิดชอบ
├── รู้วิธี escalate (ใครติดต่อเมื่อไหร่)
├── Access ถูกต้องทั้งหมด (production access, monitoring)
└── Laptop charged, good internet connection

During on-call:
├── Respond ภายใน SLA (ปกติ 5-15 นาที)
├── Log everything ที่ทำระหว่าง incident
├── Communicate status ทุก 15-30 นาที
└── Focus on mitigation ก่อน root cause
```

### Incident Severity Levels

```
P0 (Critical):
├── Production down completely
├── Data loss/corruption
├── Security breach
└── Response: ทันที, wake up anyone needed

P1 (High):
├── Major feature down
├── Significant user impact
└── Response: ภายใน 15 นาที

P2 (Medium):
├── Minor feature degraded
├── Small % of users affected
└── Response: ภายใน 2 ชั่วโมง (business hours)

P3 (Low):
├── Minor inconvenience
├── Workaround available
└── Response: Next business day

P4 (Enhancement):
└── Nice to fix, no urgency
```

---

## 6. Code Review Culture Checklist

### สำหรับ Reviewer

```
Before Starting:
☐ เข้าใจ context ของ PR (description อ่านแล้ว)
☐ รู้ว่า PR ต้องการ feedback แบบไหน (speed vs thoroughness)

While Reviewing:
☐ อ่าน overall structure ก่อน details
☐ ตรวจ tests ก่อน implementation
☐ Label comments ชัดเจน [blocking/suggestion/nit/question]
☐ ถาม "ทำไม" ถ้าไม่เข้าใจ ไม่ใช่ assume

After Reviewing:
☐ ให้ overall assessment ชัดเจน (Approve/Request Changes)
☐ Response time ตาม team agreement (ปกติ 24h)
```

### สำหรับ Author

```
Before Requesting Review:
☐ Self-review อีกครั้ง (อ่านเหมือนคนอื่น)
☐ Tests ผ่านทั้งหมด
☐ PR description ครบถ้วน
☐ PR size เหมาะสม

After Receiving Feedback:
☐ ตอบทุก comment (แม้แค่ "Done" หรือ "Acknowledged")
☐ อย่า merge จนกว่า blocking comments ได้รับการ address
☐ ถ้า push back → อธิบาย reasoning ไม่ใช่แค่ "ไม่เห็นด้วย"
```

---

## 7. Daily Engineering Habits

### Morning Routine (30-45 min)

```
1. Review work in progress (15 min)
   ├── อ่าน overnight messages/alerts
   ├── Check CI/CD status
   └── Plan the day

2. Code review ที่รอ (15 min)
   └── ตอบ review requests ก่อนเริ่มงาน

3. Plan deep work (5 min)
   └── Block เวลาสำหรับ focused work วันนี้
```

### End of Day (15 min)

```
1. Commit and push work in progress
2. Update task status
3. Write tomorrow's priorities
4. Clear notifications
5. Actually close laptop (disconnect!)
```

### Weekly Habits

```
Monday:
└── Review goals สำหรับ week

Wednesday/Thursday:
└── 1-on-1 meetings

Friday:
├── Weekly retrospective (personal)
│   ├── Accomplished อะไร?
│   ├── Learned อะไร?
│   └── Next week priorities?
└── Update brag document
```

---

## Quick Reference Card

```
เมื่อเจอ bug ใหม่:
1. Reproduce ก่อนทุกครั้ง
2. Read the error message อย่างละเอียด
3. สร้าง hypothesis → test → validate
4. Fix root cause ไม่ใช่ symptom

เมื่อออกแบบ feature ใหม่:
1. Understand requirements ก่อน code
2. Design API/Interface ก่อน implementation
3. Think about failure cases
4. Write tests first (หรือ อย่างน้อยพร้อมกัน)

เมื่อต้อง estimate:
1. Break down เป็น tasks เล็กๆ
2. ใช้ historical data
3. เพิ่ม buffer สำหรับ unknowns
4. Communicate early ถ้า estimate เปลี่ยน

เมื่อทีมไม่เห็นด้วย:
1. ฟังก่อน อย่า defend ทันที
2. ถามว่า "เราเห็นด้วยในอะไรบ้าง?"
3. Focus on data/evidence ไม่ใช่ opinion
4. Set deadline สำหรับ decision
5. Commit เต็มที่หลัง decide
```
