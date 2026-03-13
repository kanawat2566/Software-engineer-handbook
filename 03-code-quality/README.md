# Code Quality — คุณภาพโค้ดและ Engineering Practices

> **"Any fool can write code that a computer can understand. Good programmers write code that humans can understand."** — Martin Fowler

---

## 1. Code Review Excellence

### ทำไม Code Review ถึงสำคัญ

```
Benefits:
├── ค้นพบ bugs ก่อน production
├── Share knowledge ในทีม
├── Maintain code standards
├── Onboard new engineers เร็วขึ้น
└── สร้าง collective code ownership
```

### Code Review Checklist สำหรับ Reviewer

```
Correctness:
☐ Logic ถูกต้องและ handles edge cases
☐ Error handling ครบถ้วน
☐ Security vulnerabilities (injection, auth, data exposure)
☐ Race conditions ใน concurrent code

Design:
☐ Single Responsibility Principle
☐ ไม่มี unnecessary complexity
☐ DRY (Don't Repeat Yourself) — แต่ไม่ over-abstract
☐ Appropriate use of patterns

Maintainability:
☐ ชื่อ variable, function, class สื่อความหมาย
☐ Functions ไม่ยาวเกินไป (< 20-30 lines เป็น guideline)
☐ Comments อธิบาย "ทำไม" ไม่ใช่ "อะไร"
☐ Tests ครอบคลุม happy path และ edge cases

Performance:
☐ ไม่มี N+1 queries
☐ ไม่มี unnecessary loops หรือ allocations
☐ Appropriate data structures
```

### วิธีให้ Feedback ที่ดี

```
❌ ไม่ดี:
"This is wrong. Fix it."
"Bad variable name."
"Why did you do it this way?"

✅ ดี:
"This might cause a race condition when multiple requests hit simultaneously.
 Consider using a mutex or atomic operation here. See [link] for example."

"Consider naming this `userEmailAddress` instead of `ue` to make it
 more readable for future maintainers."

"I notice we're loading all users into memory here. For large datasets,
 we might want to paginate. Is this expected to stay small?"

Formula: [Observation] + [Impact] + [Suggestion]
```

### Nitpicks vs Blocking Issues

```
Label your comments:
├── [blocking] — ต้องแก้ก่อน merge
├── [suggestion] — ดีถ้าแก้ แต่ไม่บังคับ
├── [nit] — เล็กน้อย เช่น formatting
└── [question] — ถามเพื่อเรียนรู้ ไม่ใช่ criticism
```

---

## 2. Testing Strategy

### Testing Pyramid

```
                    ╱╲
                   ╱  ╲
                  ╱ E2E ╲          ← น้อย แต่ครอบคลุม user journey
                 ╱  Tests ╲
                ╱──────────╲
               ╱ Integration ╲     ← ปานกลาง ทดสอบ component interactions
              ╱    Tests      ╲
             ╱────────────────╲
            ╱   Unit Tests      ╲  ← เยอะ รวดเร็ว isolated
           ╱────────────────────╲

Unit Tests:    70-80% ของทั้งหมด
Integration:   15-20%
E2E:           5-10%
```

### Unit Test Best Practices

```python
# ❌ ไม่ดี — ชื่อไม่บอกว่าทดสอบอะไร, test หลายอย่างพร้อมกัน
def test_user():
    user = User("john", "john@example.com")
    assert user.name == "john"
    assert user.email == "john@example.com"
    assert user.is_valid()
    assert user.send_welcome_email()

# ✅ ดี — ชื่อชัดเจน, test ทีละ behavior
def test_user_name_is_stored_correctly():
    user = User(name="john", email="john@example.com")
    assert user.name == "john"

def test_user_is_invalid_when_email_is_missing():
    user = User(name="john", email="")
    assert not user.is_valid()

def test_welcome_email_is_sent_on_user_creation():
    mock_email_service = Mock()
    user = User("john", "john@example.com", email_service=mock_email_service)
    user.send_welcome_email()
    mock_email_service.send.assert_called_once_with(
        to="john@example.com",
        template="welcome"
    )
```

### Test Patterns

```python
# AAA Pattern (Arrange, Act, Assert)
def test_transfer_money_deducts_from_sender():
    # Arrange
    sender = Account(balance=1000)
    receiver = Account(balance=500)

    # Act
    transfer_money(sender, receiver, amount=200)

    # Assert
    assert sender.balance == 800
    assert receiver.balance == 700

# Given-When-Then (BDD Style)
def test_user_cannot_withdraw_more_than_balance():
    # Given: ผู้ใช้มีเงิน 100 บาท
    account = Account(balance=100)

    # When: พยายามถอน 150 บาท
    # Then: ต้องได้รับ InsufficientFundsError
    with pytest.raises(InsufficientFundsError):
        account.withdraw(150)
```

### Integration Test Example

```python
# ทดสอบ API endpoint จริงๆ กับ database จริง (test database)
@pytest.mark.integration
def test_create_order_endpoint(client, db):
    # Setup
    user = create_test_user(db)
    product = create_test_product(db, price=100)

    # Execute
    response = client.post("/api/orders", json={
        "user_id": user.id,
        "product_id": product.id,
        "quantity": 2
    })

    # Verify
    assert response.status_code == 201
    order = db.query(Order).filter_by(user_id=user.id).first()
    assert order.total_price == 200
    assert order.status == "pending"
```

---

## 3. Continuous Integration & Deployment

### CI/CD Pipeline

```yaml
# GitHub Actions Example
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  quality-gates:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Lint
        run: npm run lint

      - name: Type Check
        run: npm run type-check

      - name: Unit Tests
        run: npm test -- --coverage

      - name: Coverage Check
        run: |
          COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "Coverage $COVERAGE% is below 80% threshold"
            exit 1
          fi

      - name: Build
        run: npm run build

  integration-tests:
    needs: quality-gates
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:14
    steps:
      - name: Run Integration Tests
        run: npm run test:integration

  deploy-staging:
    needs: integration-tests
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Staging
        run: ./deploy.sh staging
```

### Deployment Strategies

```
Blue-Green Deployment:
Blue (current) ← Traffic
Green (new) ← Deploy
→ Switch traffic to Green
→ Blue becomes standby
✓ Zero downtime, instant rollback

Canary Deployment:
All users → Current version (90%)
        → New version (10%)
→ Monitor metrics
→ Gradually increase %
✓ Risk reduction, data-driven rollout

Rolling Deployment:
Server 1: Update → Verify
Server 2: Update → Verify
Server 3: Update → Verify
✓ ง่าย แต่ rollback ยากกว่า Blue-Green

Feature Flags:
Deploy code แต่ control via config:
if (featureFlags.isEnabled("new_checkout")):
    show_new_checkout()
else:
    show_old_checkout()
✓ Decouple deploy from release
```

---

## 4. Refactoring Techniques

### เมื่อไหร่ควร Refactor

```
Refactor เมื่อ:
├── Code ยากต่อการเข้าใจ
├── เพิ่ม feature ใหม่ยากเพราะ structure
├── Bug เดิมๆ กลับมาซ้ำ
└── Tests ยากต่อการเขียน

ไม่ควร Refactor เมื่อ:
├── Deadline กระชั้น (schedule refactor ในภายหลัง)
├── Code ที่จะถูกลบเร็วๆ นี้
└── ไม่มี tests cover อยู่ (เขียน tests ก่อน)
```

### Common Refactoring Patterns

```python
# 1. Extract Function
# ❌ ก่อน
def process_order(order):
    # Validate
    if not order.user_id:
        raise ValueError("User required")
    if not order.items:
        raise ValueError("Items required")
    if order.total < 0:
        raise ValueError("Invalid total")

    # Calculate discount
    discount = 0
    if order.total > 1000:
        discount = order.total * 0.1
    elif order.user.is_premium:
        discount = order.total * 0.05

    # Process payment...

# ✅ หลัง
def process_order(order):
    validate_order(order)
    discount = calculate_discount(order)
    process_payment(order, discount)

def validate_order(order):
    if not order.user_id:
        raise ValueError("User required")
    if not order.items:
        raise ValueError("Items required")
    if order.total < 0:
        raise ValueError("Invalid total")

def calculate_discount(order):
    if order.total > 1000:
        return order.total * 0.1
    if order.user.is_premium:
        return order.total * 0.05
    return 0
```

```python
# 2. Replace Conditional with Polymorphism
# ❌ ก่อน
def calculate_shipping(order):
    if order.type == "standard":
        return order.weight * 10
    elif order.type == "express":
        return order.weight * 25
    elif order.type == "overnight":
        return order.weight * 50

# ✅ หลัง
class StandardShipping:
    def calculate(self, order):
        return order.weight * 10

class ExpressShipping:
    def calculate(self, order):
        return order.weight * 25

class OvernightShipping:
    def calculate(self, order):
        return order.weight * 50

# ง่ายต่อการเพิ่ม shipping type ใหม่
```

---

## 5. Technical Debt Management

### Technical Debt Quadrant

```
           RECKLESS          |    PRUDENT
                             |
DELIBERATE  "We don't have   | "We must ship now and deal
            time for design" |  with consequences later"
            ─────────────────────────────────────────
INADVERTENT "What's layering?| "Now we know how we
                             |  should have done it"
```

### วิธีจัดการ Technical Debt

```
1. Identify & Categorize
   ├── Code debt (poor structure, duplication)
   ├── Design debt (wrong abstractions)
   ├── Test debt (missing tests)
   └── Infrastructure debt (outdated dependencies)

2. Quantify Impact
   └── เวลาที่เสียไปเพราะ debt ต่อ sprint/เดือน

3. Prioritize
   ├── High interest debt → แก้ทันที
   ├── Medium → วางแผน refactor sprint
   └── Low → Accept หรือ document

4. Allocate Time
   └── 20% ของ capacity สำหรับ tech debt reduction

5. Track Progress
   └── Tech debt board พร้อม metrics
```

---

## 6. Documentation as Code

### ประเภทของ Documentation

```
1. Code Comments — ทำไม ไม่ใช่ อะไร
2. README — Getting started, setup, usage
3. API Documentation — Endpoints, parameters, examples
4. Architecture Decision Records (ADRs) — บันทึกการตัดสินใจ
5. Runbooks — How to operate the system
6. Postmortems — Lessons learned จาก incidents
```

### Architecture Decision Record (ADR) Template

```markdown
# ADR-001: ใช้ PostgreSQL เป็น Primary Database

## Status
Accepted

## Context
ระบบต้องการ database ที่รองรับ complex queries, ACID transactions,
และ JSON data type สำหรับ flexible schema บางส่วน

## Decision
ใช้ PostgreSQL 14 เป็น primary database

## Rationale
- ACID compliance สำหรับ financial transactions
- JSONB support สำหรับ flexible data
- Strong community และ ecosystem
- ทีมมีประสบการณ์ PostgreSQL อยู่แล้ว
- ต้นทุนต่ำกว่า managed alternatives

## Alternatives Considered
- MySQL: ขาด advanced JSON operations
- MongoDB: ขาด ACID transactions ระดับ multi-document
- DynamoDB: Vendor lock-in, learning curve สูง

## Consequences
- ต้องวางแผน scaling strategy (read replicas, partitioning)
- ทีมต้องมีความรู้ PostgreSQL-specific features
```
