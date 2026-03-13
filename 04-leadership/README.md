# Leadership & Mentoring — ภาวะผู้นำและการพัฒนาทีม

> **"The best way to become a great engineer is to help other engineers become great."**

---

## 1. Technical Leadership Without Management Title

### Informal Leadership

```
Ways to Lead Without Title:
├── Be the go-to person for specific technical area
├── Drive technical decisions through data and reasoning
├── Build consensus before forcing decisions
├── Make others successful (not just yourself)
└── Take ownership of outcomes, not just tasks
```

### Staff Engineer Archetypes (Will Larson)

```
Tech Lead:
└── นำทีม 1-2 teams, focus on execution
    "ทำให้ทีมทำงานได้อย่างมีประสิทธิภาพ"

Architect:
└── กำหนด technical direction ข้าม teams
    "ออกแบบ systems ที่ถูกต้องสำหรับ organization"

Solver:
└── แก้ปัญหาที่ยากที่สุดที่ทีมอื่นทำไม่ได้
    "ดำดิ่งลึกในปัญหาที่ซับซ้อน"

Right Hand:
└── Extend ความสามารถของ Engineering Manager/CTO
    "ให้ technical perspective ใน high-level decisions"
```

---

## 2. Mentoring Effectively

### Mentoring vs Coaching

```
Mentoring (Share Experience):
├── "นี่คือสิ่งที่ฉันทำในสถานการณ์แบบนี้..."
├── ให้ advice และ direction
└── Share knowledge และ network

Coaching (Ask Questions):
├── "คุณคิดว่าอะไรที่ทำให้ปัญหานี้เกิดขึ้น?"
├── ช่วยให้ค้นพบคำตอบด้วยตัวเอง
└── Build thinking skills ไม่ใช่แค่ give answers

Senior Engineer ต้องทำทั้ง 2 อย่าง
ขึ้นอยู่กับสถานการณ์และ maturity ของ mentee
```

### Mentoring Framework: GROW

```
G — Goal: อยากพัฒนาทักษะอะไร?
    "คุณต้องการ outcome อะไรจาก session นี้?"

R — Reality: ตอนนี้อยู่ที่ไหน?
    "เล่าให้ฟังหน่อยว่าตอนนี้ state of things เป็นยังไง?"

O — Options: มีทางเลือกอะไรบ้าง?
    "ถ้าไม่มีข้อจำกัดใดๆ คุณจะทำอะไร?"

W — Way Forward: จะทำอะไรต่อไป?
    "step แรกที่จะทำใน 1 สัปดาห์คืออะไร?"
```

### การ Onboard Engineer ใหม่

```
Week 1 — Orient
├── Setup environment และ access
├── อ่าน codebase overview และ architecture docs
├── Shadow existing engineer ใน code review และ meetings
└── First task: small bug fix หรือ documentation

Week 2-4 — Contribute
├── First feature (simple) ภายใต้ supervision
├── Pair programming sessions
├── Code review (ทั้ง reviewer และ reviewee)
└── 1-on-1 with mentor 2x/week

Month 2-3 — Independence
├── Own feature end-to-end
├── Code review โดยอิสระ
├── Participate in technical discussions
└── Start mentoring newer engineers

Signs of Good Onboarding:
☐ รู้ว่าจะถามใครเมื่อไหรติดปัญหา
☐ สามารถ navigate codebase ได้
☐ เข้าใจ deployment process
☐ มี first contribution merged ใน week 1
```

---

## 3. Technical Decision Making

### Decision Making Frameworks

#### RACI Matrix

```
R — Responsible: คนที่ทำงาน
A — Accountable: คนที่ต้องรับผิดชอบผลลัพธ์ (มีได้คนเดียว)
C — Consulted: คนที่ต้องถามความเห็นก่อนตัดสินใจ
I — Informed: คนที่ต้องรับรู้หลังตัดสินใจ

ตัวอย่าง: เลือก database ใหม่
R: Lead Engineer
A: Engineering Manager
C: Senior Engineers, Security Team, DBA
I: Product Manager, Other Engineering Teams
```

#### RFC (Request for Comments) Process

```markdown
# RFC-042: Migration to GraphQL

## Summary
เสนอให้ migrate จาก REST API เป็น GraphQL
สำหรับ client-facing APIs

## Motivation
- Over-fetching/under-fetching ปัญหา
- Multiple round trips สำหรับ complex UIs
- Type safety ไม่ดีพอ

## Proposal
[รายละเอียด technical approach]

## Alternatives Considered
[ทำไมไม่เลือกทางอื่น]

## Open Questions
- How do we handle real-time subscriptions?
- Migration strategy สำหรับ existing clients?

## Implementation Plan
Phase 1: [...]
Phase 2: [...]

## Review Period: 2 weeks
```

### เมื่อ Disagree กับ Technical Decision

```
Disagree and Commit:
1. แสดงความเห็นชัดเจน พร้อมเหตุผล
2. รับฟัง perspective ของคนอื่น
3. ถ้า decision ถูกตัดสินแล้ว → Commit อย่างเต็มที่
4. Document ความเห็นที่ต่างไว้ในกรณีที่ต้องทบทวนภายหลัง

Escalate เมื่อ:
├── Decision จะสร้าง technical debt ใหญ่
├── Security หรือ compliance risk
└── ขัดต่อ engineering principles ของทีม

ไม่ escalate เมื่อ:
├── แค่ preference ส่วนตัว
└── ความแตกต่างเล็กน้อยที่ไม่มี impact จริง
```

---

## 4. Running Effective Technical Meetings

### Pre-Meeting

```
ทุก meeting ต้องมี:
☐ Clear purpose/objective
☐ Agenda ส่งล่วงหน้า
☐ Right people invited (ไม่มากเกิน)
☐ Pre-read materials ถ้ามี
☐ Time box ชัดเจน
```

### During Meeting

```
Design Review (1 ชั่วโมง):
├── 0-5 min: Context setting
├── 5-20 min: Present proposal
├── 20-40 min: Q&A และ discussion
├── 40-55 min: Decision / next steps
└── 55-60 min: Recap action items

Incident Post-mortem (1 ชั่วโมง):
├── Timeline ของ incident
├── Root cause analysis (5 Whys)
├── Impact assessment
├── What went well
├── What went wrong
└── Action items พร้อม owner

Blameless Culture:
"ระบบและ process มีปัญหา ไม่ใช่คน"
Focus: How did this happen? ไม่ใช่ Who did this?
```

### Post-Meeting

```
ส่งภายใน 24 ชั่วโมง:
├── Summary ของ decisions
├── Action items (ใคร, อะไร, เมื่อไหร่)
└── Open questions ที่ยังไม่ได้ตอบ
```

---

## 5. Engineering Culture

### Psychological Safety

```
Amy Edmondson's Research:
"ทีมที่มี psychological safety สูงทำผลงานได้ดีกว่า
แม้ในทีมที่มีความสามารถน้อยกว่า"

สร้าง Psychological Safety:
├── ตอบ "ไม่รู้" ได้โดยไม่กลัว
├── ถามคำถาม "โง่ๆ" ได้
├── พูดถึง mistakes โดยไม่กลัวถูกตำหนิ
└── ไม่เห็นด้วยกับ senior ได้

Senior Engineer's Role:
├── Model vulnerability ("ฉันไม่รู้เรื่องนี้ มาหาคำตอบด้วยกัน")
├── Celebrate learning จาก mistakes
└── ตอบรับ questions ด้วยความยินดี
```

### Knowledge Sharing Practices

```
Tech Talks (2 สัปดาห์/ครั้ง):
└── 20-30 นาที สิ่งที่เรียนรู้มา / technology ใหม่

Architecture Reviews:
└── Review significant changes ก่อน implement

Pair Programming:
└── Regular pairing sessions (ไม่ใช่แค่เมื่อติดปัญหา)

Documentation Culture:
└── "If it's not documented, it doesn't exist"

Book Club:
└── Technical book ทุก 1-2 เดือน

Postmortems:
└── Share learnings จาก production issues อย่าง blameless
```

---

## 6. Giving and Receiving Feedback

### SBI Model สำหรับ Feedback

```
S — Situation: บริบทที่เกิดขึ้น
B — Behavior: สิ่งที่ observe เห็น (specific, objective)
I — Impact: ผลกระทบที่เกิดขึ้น

ตัวอย่าง:
"ใน sprint review เมื่อวานนี้ (Situation),
ฉันสังเกตว่าคุณ interrupt เพื่อนร่วมทีมหลายครั้ง
ขณะที่เขากำลัง present (Behavior),
ซึ่งทำให้เขาดูหมดความมั่นใจและ skip บางส่วน
ที่สำคัญไป (Impact)"
```

### Receiving Feedback

```
STOP — Listen without defending
CLARIFY — ถามเพื่อความเข้าใจ ไม่ใช่เถียง
ACKNOWLEDGE — ขอบคุณและรับรู้
ACT — ตัดสินใจว่าจะทำอะไรกับ feedback นี้

"ขอบคุณสำหรับ feedback นี้ ฉันจะลองคิดดู
และอาจจะมาคุยต่อในสัปดาห์หน้า"
```

---

## 7. Performance Management

### 1-on-1 Meetings ที่มีประสิทธิภาพ

```
Weekly 1-on-1 (30 นาที):
├── Status updates สั้นๆ (ไม่ใช่ focus หลัก)
├── Blockers และ สิ่งที่ต้องการความช่วยเหลือ
├── Career development conversations
└── Open ended: "มีอะไรที่อยากพูดถึงไหม?"

Questions ที่ดีสำหรับ 1-on-1:
├── "อะไรที่ทำให้คุณ energized ที่สุดตอนนี้?"
├── "อะไรที่ทำให้คุณ frustrated หรือ blocked?"
├── "ถ้าคุณเปลี่ยนอะไรได้ 1 อย่างในทีม จะเปลี่ยนอะไร?"
└── "คุณกำลังเรียนรู้อะไรอยู่?"
```

### Promotion Criteria

```
Junior → Mid:
├── ทำงาน feature เดี่ยวได้โดยไม่ต้องการ help ตลอด
└── Code quality ผ่าน review ได้โดยไม่ต้องแก้มาก

Mid → Senior:
├── Lead feature ขนาดกลาง end-to-end
├── Mentor junior engineers ได้
├── Contribute to architectural decisions
└── Proactive: ระบุปัญหาก่อนถูกบอก

Senior → Staff:
├── Lead projects ข้าม teams
├── Define technical strategy
├── Impact ระดับ organization
└── Be the person others seek for hard problems
```
