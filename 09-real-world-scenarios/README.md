# Real-World Scenarios — ประสบการณ์จากสนามจริง

> **"In theory, theory and practice are the same. In practice, they are not."** — Yogi Berra

คู่มือนี้รวบรวมสถานการณ์จริงที่ Senior Engineer เจอบ่อย พร้อมตัวอย่างการสื่อสาร
คำถามที่ดี และวิธีมอบหมายงานน้องในทีมอย่างมีประสิทธิภาพ

---

## สารบัญ

- [Scenario 1: ระบบช้า (Performance Degradation)](#scenario-1-ระบบช้า)
- [Scenario 2: Error 500 บ่อย (Frequent Server Errors)](#scenario-2-error-500-บ่อย)
- [Scenario 3: ระบบล่มกะทันหัน (Sudden Outage)](#scenario-3-ระบบล่มกะทันหัน)
- [Scenario 4: Bug ใน Production ที่ซับซ้อน](#scenario-4-bug-ใน-production-ที่ซับซ้อน)
- [Framework: การสั่งงานน้องให้ได้ผลดี](#framework-การสั่งงานน้องให้ได้ผลดี)
- [คำถามที่ดีสำหรับแต่ละสถานการณ์](#คำถามที่ดีสำหรับแต่ละสถานการณ์)

---

## Scenario 1: ระบบช้า

### บริบท

ได้รับแจ้งจาก Product Manager ว่า "หน้า checkout โหลดนานมาก ลูกค้าร้องเรียน"
คุณในฐานะ Senior Engineer ต้องมอบหมายให้น้องในทีมไปสืบสวนและแก้ไข

---

### ขั้นที่ 1: ทำความเข้าใจปัญหาก่อนส่งน้องไป

**ห้ามส่งน้องไปทำงานทันที** — ใช้เวลา 10-15 นาทีตรวจสอบเบื้องต้นก่อน

```
สิ่งที่ต้องรู้ก่อน:
├── ช้าตั้งแต่เมื่อไหร่? (เพิ่งเกิด vs นานแล้ว)
├── ช้าทุกคน หรือบางกลุ่ม? (ทุก region? ทุก browser?)
├── ช้าแค่หน้า checkout หรือหน้าอื่นด้วย?
├── มีอะไร deploy ไปก่อนหน้านี้ไหม?
└── ตัวเลข latency จริงๆ เท่าไหร่? (ช้า = 3 วินาที? 10 วินาที?)
```

**ดู dashboard คร่าวๆ ก่อน:**
```
Grafana/Datadog:
├── API latency p95 ช่วง 24 ชั่วโมงที่ผ่านมา → เพิ่งขึ้นหรือค่อยๆ ขึ้น?
├── Database query time → สูงผิดปกติไหม?
├── CPU/Memory → resource exhaustion หรือเปล่า?
└── Error rate → มี error เพิ่มด้วยหรือเปล่า?
```

---

### ขั้นที่ 2: มอบหมายงานให้น้อง

#### การ Brief ที่ดี (ใช้เวลา 15-20 นาที)

**ตัวอย่างการพูดคุย:**

> "เอ — มีเรื่องอยากให้ช่วยดูหน่อย ลูกค้าแจ้งว่าหน้า checkout โหลดช้า
> ฉันดู dashboard คร่าวๆ แล้ว พบว่า p95 latency ของ `/api/checkout`
> อยู่ที่ประมาณ 4 วินาที จากปกติที่ 400ms ซึ่งขึ้นมาตั้งแต่ประมาณ
> 10 โมงเช้าที่ผ่านมา — ตรงกับช่วงที่เราทำ deploy ครั้งล่าสุดพอดี
>
> อยากให้เอาช่วยสืบสวนว่า root cause คืออะไร
> ไม่ต้องรีบแก้ทันที — อยากได้ข้อมูลก่อนว่าเกิดจากอะไร
> ถ้าหาเจอแล้วมาคุยกันก่อนจะลงมือแก้นะ
>
> ลองเริ่มจากดู slow query log และ application trace ของ endpoint นี้ก่อน
> เจออะไรน่าสนใจก็ ping มาได้เลย ไม่ต้องรอเสร็จ"

**สิ่งสำคัญที่ต้องบอกให้ครบ:**

```
Context (ทำไมสำคัญ):
└── "หน้า checkout กระทบ revenue โดยตรง ถ้าช้า 1 วินาที
     conversion rate ลดประมาณ 7%"

Scope (ขอบเขตงาน):
└── "ตอนนี้อยากได้แค่ diagnosis ก่อน ยังไม่ต้องแก้"

Starting Point (จะเริ่มจากไหน):
└── "ลองดู NewRelic trace ของ /api/checkout ก่อนเลย"

Timeline (เร่งแค่ไหน):
└── "ภายใน 2 ชั่วโมงนะ ถ้ายังหาไม่เจอให้มา sync กัน"

Checkpoint (จุดเช็คอิน):
└── "พอหาเจอ hypothesis แรกให้ ping มาก่อน เราจะได้ช่วย validate"
```

---

### ขั้นที่ 3: คำถามที่ดีในระหว่างการสืบสวน

#### เมื่อน้องมา update ครั้งแรก

น้อง: *"พี่ครับ ผมดูแล้ว query มันช้าครับ"*

**คำถามที่ไม่ดี:**
```
❌ "แล้วแก้ยังไง?"  ← กระโดดข้ามไป solution ทันที
❌ "แน่ใจเหรอ?"    ← ทำให้ขาดความมั่นใจ
❌ "query ไหนล่ะ?"  ← OK แต่ควรถามให้ลึกกว่านี้
```

**คำถามที่ดี:**
```
✅ "query ไหนที่ช้า? ช้าเท่าไหร่ในปกติ vs ตอนนี้?"
   → ให้ quantify ปัญหา

✅ "EXPLAIN ANALYZE ได้อะไรบ้าง? Sequential scan หรือ index scan?"
   → guide ให้ดูข้อมูลที่ถูกต้อง

✅ "query นี้เพิ่งช้า หรือช้ามาตลอด? มีอะไรเปลี่ยนแปลงไหม?"
   → หา root cause แทนที่จะ fix symptom

✅ "ลอง run query นี้โดยตรงใน DB console ได้ผลเท่าไหร่?"
   → isolate ว่าปัญหาอยู่ที่ DB จริงหรือ application layer
```

#### เมื่อน้องหา root cause เจอ

น้อง: *"พี่ครับ เจอแล้ว! ตาราง orders ไม่มี index บน column `user_id` เลย
query มัน scan ทั้งตาราง 10 ล้าน records ครับ"*

**คำถาม Senior ที่ดีต้องถาม:**

```
1. Validate ความเข้าใจ:
   "Index ที่มีอยู่ตอนนี้มีอะไรบ้าง? ดูจาก \d orders ได้เลย"

2. ตรวจสอบ impact:
   "ถ้าเพิ่ม index แล้ว query จะเร็วขึ้นเท่าไหร่? ลอง EXPLAIN ดูก่อน"

3. คิดถึง side effects:
   "การเพิ่ม index จะกระทบ write performance ไหม?
    ตาราง orders มี write rate เท่าไหร่ต่อวัน?"

4. วางแผน execution:
   "เราจะ create index แบบ CONCURRENTLY ไหม?
    เพื่อไม่ให้ lock table ระหว่าง production"

5. คิดถึง root cause จริงๆ:
   "ทำไม index ถึงหายไป? มัน deploy ออกมาได้ยังไง?
    มี migration ที่ drop มันทิ้งไหม?"
```

---

### ขั้นที่ 4: ก่อนลงมือแก้ไข

**Checklist ที่ Senior ต้องผ่านก่อน Approve ให้น้องแก้:**

```
☐ Root cause ชัดเจน 100% แล้ว (ไม่ใช่แค่ guess)
☐ Solution ที่เสนอแก้ root cause จริง ไม่ใช่แค่ symptom
☐ ประเมิน risk ของ fix แล้ว (กระทบอะไรบ้าง?)
☐ มี rollback plan ถ้า fix ทำให้แย่ลง
☐ รู้วิธีวัดว่า fix ได้ผลจริง (metric อะไร?)
☐ Staging ทดสอบแล้ว (ถ้าทำได้)
```

**ตัวอย่างการ Approve:**
> "โอเค ฉัน agree กับ root cause นะ ก่อน deploy จริง
> ลองทำใน staging ก่อนได้เลย แล้วดูว่า EXPLAIN ดีขึ้นไหม
> ถ้าโอเคแล้วค่อยมา sync กัน จะได้ deploy ด้วยกัน
> เผื่อมีอะไรผิดปลาดจะได้ช่วยกัน rollback ได้เร็ว"

---

## Scenario 2: Error 500 บ่อย

### บริบท

Alert แจ้งว่า error rate สูงขึ้น มี 500 errors เยอะ
ต้องมอบหมายน้องไปสืบสวน

---

### ขั้นที่ 1: ประเมิน Severity ก่อน

```
ถามตัวเองก่อนทำอะไร:

Error rate เท่าไหร่?
├── < 0.1%  → Low priority, investigate ในเวลางานปกติ
├── 0.1-1%  → Medium, วันนี้ต้องแก้
├── 1-5%    → High, ต้องแก้ภายใน 2-4 ชั่วโมง
└── > 5%    → Critical, drop everything now

Error กระทบ user flow อะไร?
├── Login/Auth → Critical (user เข้าระบบไม่ได้)
├── Payment   → Critical (revenue กระทบ)
├── Core feature → High
└── Edge case → Low-Medium
```

---

### ขั้นที่ 2: Brief น้องสำหรับ Error 500

**Template การสื่อสารที่ชัดเจน:**

> "มิ้น — ขอให้ไปดู error ที่เกิดขึ้นใน `/api/orders/create` หน่อยนะ
> ตอนนี้ error rate อยู่ที่ 3% ซึ่งสูงกว่าปกติ (ปกติ < 0.1%)
> เริ่มเกิดตั้งแต่ประมาณ 2 ชั่วโมงที่แล้ว
>
> **จุดเริ่มต้น:** ไปดู error logs ใน Datadog
> filter: `service:order-api status:500 @endpoint:/api/orders/create`
> แล้วดูว่า error message หลักๆ คืออะไร
>
> **อยากรู้:**
> 1. Error อะไร? (Timeout? NullPointerException? Database error?)
> 2. เกิดกับ request ลักษณะไหน? (ทุก request หรือบางอย่าง?)
> 3. Stack trace ชี้ไปที่ code ส่วนไหน?
>
> **ไม่ต้องแก้ทันที** — ถ้าหาเจอให้ ping มาก่อน
> ถ้า 30 นาทีแล้วยังไม่เจออะไรให้มา sync กัน"

---

### ขั้นที่ 3: คำถามที่ดีเมื่อน้องมา Report

#### Case A: น้องยังสับสน หาไม่เจอ

น้อง: *"พี่ครับ ผมดู log แล้วมี error เยอะมาก ไม่รู้จะดูอะไรก่อนดีครับ"*

```
แทนที่จะบอกคำตอบทันที → ช่วย structure ความคิด:

"โอเค ลองมาดูด้วยกัน
ก่อนอื่น error ที่เห็น มีกี่ประเภท?
(ให้น้องตอบ — เช่น "มีแบบ NullPointer กับ Timeout ครับ")

โอเค มีอะไรเยอะกว่า?
(เช่น "Timeout ครับ 80% เลย")

งั้น focus ที่ Timeout ก่อน — timeout เกิดตรงไหน?
มันบอกใน stack trace ว่าอะไร timeout?"
```

**หลักการ: ถามให้น้องคิด อย่า give answer ทันที**

#### Case B: น้องเจอ root cause แต่ solution ผิด

น้อง: *"พี่ครับ เจอแล้ว! External API ที่เรียก timeout ครับ
ผมจะเพิ่ม timeout จาก 5 วินาที เป็น 30 วินาทีครับ"*

```
คำถามที่ดีเพื่อ challenge solution:

"เข้าใจแล้ว แต่ก่อน implement ลองคิดดูนะ
ถ้าเพิ่ม timeout เป็น 30 วินาที
แล้ว external API ยังช้าอยู่ ผลที่ตามมาคืออะไร?"
(น้องคิด: "user ต้องรอ 30 วินาทีครับ...")

"แล้ว thread ที่รอ request นี้จะเป็นยังไง?"
(น้องคิด: "จะถูก block นาน 30 วินาที...")

"ถ้า 100 requests พร้อมกัน ทุก thread รอ 30 วินาที จะเป็นยังไง?"
(น้องเริ่มเห็น: "อาจ thread pool หมดครับ...")

"ใช่ แล้วถ้าเราจะ fix ที่ root cause จริงๆ เราควรทำอะไร?
External API ช้า เราควรทำยังไง?"
```

**เป้าหมาย:** ไม่ใช่การ "จับผิด" แต่ช่วยน้องเห็นภาพที่ใหญ่ขึ้น

---

### ขั้นที่ 4: การ Escalate เมื่อน้องหาไม่เจอ

**เมื่อน้องติดอยู่เกิน 30-45 นาที:**

> "โอเค มาดูด้วยกัน บอกฉันว่าตอนนี้คิดอะไรอยู่บ้าง?
> เราลอง approach อะไรไปแล้ว และ rule out อะไรได้บ้าง?"

→ อย่าเข้าไปแก้ให้ทันที ให้น้อง present สิ่งที่ทำไปก่อน
→ ช่วย identify จุดที่ติดขัด แล้ว guide ไปทิศทางถัดไป

---

## Scenario 3: ระบบล่มกะทันหัน

### บริบท (Critical Incident — P0/P1)

Production ล่ม ลูกค้าใช้งานไม่ได้ ทุกคนตื่นตระหนก
Senior Engineer ต้องควบคุมสถานการณ์

---

### Incident Commander Role

```
Senior Engineer คือ Incident Commander:
├── ไม่จำเป็นต้อง fix เอง
├── Coordinate ทีม assign งาน
├── Communicate กับ stakeholders
└── ตัดสินใจเรื่อง trade-offs
```

### การสื่อสารใน Incident

#### กับทีม (Slack/War Room)

**เปิด incident ทันที:**
> "@here — เราเจอ P1 incident: Production API ไม่ตอบสนอง
> ตั้งแต่ 14:32 น.
> ฉันเป็น Incident Commander
>
> **Assignment:**
> - เอ: ดู application logs หา error
> - มิ้น: ดู infrastructure — CPU, Memory, Disk
> - โบ: Check database connections และ query time
>
> Update ทุก 10 นาทีใน thread นี้
> ถ้าเจออะไรสำคัญ ping ทันที"

**Update ทุก 15 นาที (แม้ยังไม่มีคำตอบ):**
> "⏱️ 14:47 — Update
> Status: ยังสืบสวนอยู่
> พบว่า: Database connection pool เต็ม (500/500 connections)
> กำลัง: หาว่าทำไม connections ถึงไม่ถูก release
> ETA: ประเมินอีก 15-30 นาที"

#### กับ Stakeholders (Product/Management)

**อย่าพูดเรื่อง technical detail ที่ไม่จำเป็น:**

```
❌ ไม่ดี:
"Database connection pool exhausted เพราะมี deadlock
ใน transaction ของ order service"

✅ ดี:
"ระบบมีปัญหาตั้งแต่ 14:32 น. ทีมกำลังแก้ไขอยู่
คาดว่าจะกลับมาปกติภายใน 30 นาที
จะ update ทุก 15 นาทีนะครับ"
```

**Template สำหรับ Stakeholder Update:**
```
🔴 Incident Update [14:47]

ปัญหา: [อธิบาย impact ต่อ user ใน 1 ประโยค]
เริ่มเมื่อ: [เวลา]
Status: กำลังแก้ไข / แก้ไขแล้ว / รอยืนยัน
คาด resolved: [เวลา หรือ "กำลังประเมิน"]
กระทบ: [กี่ % ของ users หรือ feature อะไร]

Next update: [เวลา]
```

---

### คำถามที่ดีระหว่าง Incident

```
เมื่อน้องบอกว่าเจอสาเหตุ:
✅ "ยืนยันได้ยังไงว่านั่นคือ root cause?"
✅ "ถ้าแก้แบบนี้ มีโอกาส make things worse ไหม?"
✅ "เราจะ rollback ยังไงถ้าแก้แล้วยิ่งแย่?"
✅ "fix นี้ใช้เวลาเท่าไหร่? มีทางที่เร็วกว่าไหมเพื่อ restore service ก่อน?"

เมื่อทีมเถียงกันว่าจะแก้ยังไง:
✅ "เรามีเวลา 2 นาทีตัดสินใจ ใครมีข้อมูลเพิ่มเติมบ้าง?"
✅ "option A กับ B risk อะไรต่างกัน?"
✅ "โอเค เราไป option A ก่อน ถ้าไม่ได้ใน 10 นาทีเราเปลี่ยน plan"
```

---

## Scenario 4: Bug ใน Production ที่ซับซ้อน

### บริบท

ลูกค้าบางคนแจ้งว่ายอดเงินผิด มีรายงาน 3-4 case
เป็น bug ที่ reproduce ยาก

---

### การมอบหมายงาน Bug Investigation

**ข้อผิดพลาดที่ Senior Engineer มักทำ:**
```
❌ ส่งน้องไปแก้ bug ทันทีโดยไม่ reproduce ก่อน
❌ บอกแค่ "ไปดู bug นี้หน่อย" โดยไม่มี context
❌ คาดหวังให้น้องรู้เองว่าต้องทำอะไร
```

**วิธีที่ดี — Structured Investigation Brief:**

> "เอ — มีเรื่องด่วนอยากให้ช่วยดู
> ลูกค้า 3 ราย report ว่ายอดเงินผิด ตามตั๋วพวกนี้เลย:
> [link ticket 1], [link ticket 2], [link ticket 3]
>
> **Phase 1 — Understand (1 ชั่วโมง):**
> อ่าน tickets ทั้งหมด แล้วหาว่ามี pattern อะไรร่วมกันไหม?
> เช่น เกิดช่วงเวลาเดียวกัน? ลูกค้าประเภทเดียวกัน? ทำ action อะไรก่อน?
>
> **Phase 2 — Reproduce (1-2 ชั่วโมง):**
> ถ้าเจอ pattern แล้ว พยายาม reproduce ใน staging
> ถ้า reproduce ได้ ให้จดขั้นตอนไว้ด้วย
>
> **Phase 3 — Hypothesize (อย่าแก้คนเดียว):**
> พอ reproduce ได้แล้วมาคุยกัน จะได้ช่วยคิด root cause ด้วยกัน
>
> Bug นี้เกี่ยวกับการเงิน อย่าแก้โดยไม่คุยกันก่อนนะ"

---

### คำถามที่ดีสำหรับ Bug Investigation

```
ขั้น Understand:
✅ "cases ที่ report มา มีอะไรเหมือนกันบ้าง?"
✅ "cases ที่ไม่มีปัญหา แตกต่างจาก cases ที่มีปัญหายังไง?"
✅ "bug เกิดทุกครั้งที่ทำ action นี้ หรือบางครั้ง?"

ขั้น Reproduce:
✅ "reproduce ได้แล้วใช่ไหม? ขั้นตอนที่ reproduce ได้มีอะไรบ้าง?"
✅ "ถ้าเปลี่ยน [variable X] ยังเกิดอยู่ไหม?" ← isolate variables
✅ "เกิดเฉพาะบน staging หรือ local ด้วย?"

ขั้น Root Cause:
✅ "ถ้า bug เกิดตรงนี้ logic มันควรทำงานยังไง?"
✅ "ค่าที่ได้กับค่าที่คาดหวัง ต่างกันตรงไหน?"
✅ "มี unit test cover กรณีนี้ไหม? ถ้าเขียน test ก่อนจะช่วยได้ไหม?"

ตรวจสอบก่อนแก้:
✅ "fix ที่เสนอจะทำให้ cases อื่นพังไหม?"
✅ "มีข้อมูลที่ corrupt ไปแล้วต้องทำอะไรกับมันไหม?" ← data fix
✅ "จะรู้ได้ยังไงว่า fix ทำงานถูกต้อง?"
```

---

## Framework: การสั่งงานน้องให้ได้ผลดี

### TASK Framework

```
T — Target (เป้าหมายที่ชัดเจน)
    "อยากรู้ว่า root cause ของ error 500 คืออะไร"
    ไม่ใช่: "ไปดู error 500 หน่อย"

A — Approach (จุดเริ่มต้น)
    "ลองเริ่มจาก error log ใน Datadog filter ด้วย endpoint นี้"
    ไม่ใช่: "ดูเองนะ"

S — Scope (ขอบเขตและสิ่งที่ไม่ควรทำ)
    "อย่าแก้ใน production โดยไม่คุยกันก่อน"
    "Phase นี้แค่ diagnose ก่อน ยังไม่ต้อง fix"

K — Checkpoint (จุดที่ต้องมา sync)
    "พอหาเจอ hypothesis แรกให้มาบอก"
    "ถ้า 1 ชั่วโมงแล้วยังไม่เจออะไรให้มา sync กัน"
```

### ระดับ Autonomy ตาม Seniority ของน้อง

```
Junior Engineer (ต้องการ guidance มาก):
├── บอก approach ชัดเจน (ทำ step 1, 2, 3)
├── Checkpoint บ่อย (ทุก 30-60 นาที)
├── Review ก่อน execute ทุกครั้ง
└── Pair programming ถ้า task ซับซ้อน

Mid-level Engineer (ต้องการ context):
├── บอก goal และ constraints
├── ปล่อยให้วางแผน approach เอง
├── Checkpoint เมื่อเจอ decision point
└── Review solution ก่อน deploy

Senior Engineer (ต้องการ context เท่านั้น):
├── บอก problem และ desired outcome
├── ให้ autonomy เต็มที่ในการ approach
├── Checkpoint เมื่อเสร็จหรือติดปัญหา
└── Trust การตัดสินใจ
```

---

## คำถามที่ดีสำหรับแต่ละสถานการณ์

### คำถาม Diagnostic (หาสาเหตุ)

```
เจาะลึกปัญหา:
✅ "ปัญหานี้เกิดตั้งแต่เมื่อไหร่? มีอะไรเปลี่ยนแปลงก่อนหน้านั้น?"
✅ "เกิดกับทุกคน หรือบางกลุ่มเท่านั้น?"
✅ "เกิดตลอดเวลา หรือเป็นช่วงๆ?"
✅ "ในสภาพแวดล้อมอื่น (staging/dev) เกิดด้วยไหม?"

ตัวเลขและข้อมูล:
✅ "ตอนนี้ค่าจริงเป็นเท่าไหร่? ปกติควรเป็นเท่าไหร่?"
✅ "มี metric หรือ log ที่ยืนยัน hypothesis นี้ได้ไหม?"
✅ "5% ของ requests หรือ 5% ของ users?"
```

### คำถาม Thinking (กระตุ้นความคิด)

```
ขยายมุมมอง:
✅ "ถ้า solution นี้ใช้ไม่ได้ คิดว่าจะลอง approach ไหนต่อ?"
✅ "มีคนอื่นเจอปัญหาแบบนี้ไหม? เขาแก้ยังไง?"
✅ "สิ่งที่ rule out ไปแล้วมีอะไรบ้าง? ทำไม?"

ตรวจสอบ solution:
✅ "solution นี้แก้ที่ root cause หรือแก้ที่ symptom?"
✅ "มี edge case อะไรที่ solution นี้อาจ fail?"
✅ "ถ้า revert solution นี้ ทำได้ง่ายแค่ไหน?"
```

### คำถาม Learning (สร้างการเรียนรู้)

```
หลังแก้ปัญหาเสร็จ:
✅ "เราจะ prevent ปัญหานี้ในอนาคตได้ยังไง?"
✅ "มีอะไรที่ทำให้หาสาเหตุได้เร็วขึ้นไหม? (monitoring, logging)"
✅ "ถ้าย้อนเวลากลับไปได้ จะทำอะไรต่างออกไป?"
✅ "มีเรื่องนี้ที่ควรแชร์ให้ทีมรู้ด้วยไหม?"
```

---

## Anti-Patterns ที่ต้องหลีกเลี่ยง

### เมื่อมอบหมายงาน

```
❌ "ไปดูหน่อย" — ไม่มี context ไม่มี scope
   → ทำให้น้องเสียเวลาดูผิดที่

❌ "ทำให้เสร็จวันนี้นะ" — กดดันโดยไม่รู้ complexity
   → น้องรีบ fix แบบ quick & dirty

❌ "ง่ายมากเลย" — ลด confidence โดยไม่ตั้งใจ
   → ถ้าน้องทำไม่ได้จะรู้สึกแย่มาก

❌ แก้ให้เลยโดยไม่ถาม — น้องไม่ได้เรียนรู้
   → ครั้งหน้าก็ต้องให้แก้อีก
```

### เมื่อ Review งาน

```
❌ "ผิด แก้ใหม่" — ไม่มีคำอธิบาย
   → น้องไม่รู้ว่าจะแก้อะไร

❌ Approve ทุกอย่างโดยไม่ดู — ขี้เกียจ review
   → Bug ผ่านไปถึง production

❌ แก้โดยตรงโดยไม่บอก — น้องไม่รู้ว่าผิดตรงไหน
   → ไม่มีการเรียนรู้
```

---

## สรุป: Senior Engineer Communication Cheatsheet

```
เมื่อมอบหมายงาน:
1. บอก Context (ทำไมสำคัญ?)
2. บอก Goal (อยากได้อะไร?)
3. บอก Starting Point (เริ่มจากไหน?)
4. บอก Constraints (อะไรที่ห้ามทำ?)
5. กำหนด Checkpoint (มา sync เมื่อไหร่?)

เมื่อน้องมา report:
1. ฟังก่อน อย่าตัดบท
2. ถามเพื่อ clarify ไม่ใช่เพื่อ challenge
3. ถามให้น้องคิด ไม่ใช่บอกคำตอบทันที
4. Validate สิ่งที่น้องทำถูก ก่อน correct สิ่งที่ผิด

เมื่อเกิด incident:
1. Assign roles ชัดเจน
2. Update สม่ำเสมอ (แม้ไม่มีข่าวใหม่)
3. แยก channel: technical (ทีม) vs status (stakeholders)
4. Document ทุกอย่างระหว่าง incident
```
