# Communication — การสื่อสารและการทำงานร่วมกัน

> **"The single biggest problem in communication is the illusion that it has taken place."** — George Bernard Shaw

---

## 1. Written Communication

### Pyramid Principle (Barbara Minto)

```
เขียนจาก Most Important → Details
ไม่ใช่จาก Background → Conclusion

❌ Bottom-up (ไม่ดี):
"เราได้ทดสอบระบบใน staging environment พบว่า
latency เฉลี่ยอยู่ที่ 450ms ซึ่งเกิน SLA ที่กำหนด
ไว้ที่ 200ms เนื่องจาก database query ที่ไม่มี index
ดังนั้นเราควรเพิ่ม index เพื่อแก้ปัญหานี้"

✅ Top-down (ดีกว่า):
"เราต้องเพิ่ม database index เพื่อให้ latency
ผ่าน SLA 200ms
เหตุผล: ตอนนี้ latency = 450ms เกิน SLA 2 เท่า
Root cause: Query ที่สำคัญไม่มี index
Solution: เพิ่ม composite index (ใช้เวลา 2 ชั่วโมง)"
```

### Slack/Message Communication

```
❌ ไม่ดี:
"Hi"
[รอ reply]
"มีเวลาไหม"
[รอ reply]
"อยากถามเรื่อง deployment"

✅ ดี:
"Hi @john — อยากถามเกี่ยวกับ deployment process สำหรับ feature X
ที่วางแผนจะ deploy วันพรุ่งนี้
คำถาม: ต้องทำ database migration ก่อนหรือหลัง code deploy?
ไม่ urgent — ตอบได้ภายในวันนี้พอ ขอบคุณ!"
```

### เขียน Technical Proposal ที่ดี

```markdown
## [Title] — [One-line summary]

### Problem
อธิบาย problem ที่กำลังแก้ใน 2-3 ประโยค
ทำไมถึงสำคัญ? Impact คืออะไร?

### Proposed Solution
อธิบาย solution หลักอย่างกระชับ

### How It Works
รายละเอียดทางเทคนิค พร้อม diagram ถ้าจำเป็น

### Alternatives Considered
1. Alternative A: ทำไมไม่เลือก?
2. Alternative B: ทำไมไม่เลือก?

### Trade-offs
ข้อดี / ข้อเสีย ของ approach ที่เลือก

### Implementation Plan
- Phase 1: [...]
- Phase 2: [...]

### Success Metrics
วัดอะไรเพื่อรู้ว่า successful?

### Open Questions
- Question ที่ยังไม่มีคำตอบ
```

---

## 2. Technical Presentation

### Structuring a Tech Talk

```
Hook (2 min):
└── เริ่มด้วย problem หรือ story ที่ interesting
    อย่าเริ่มด้วย "วันนี้จะพูดเรื่อง..."

Context (3-5 min):
└── ทำไมเรื่องนี้ถึงสำคัญสำหรับ audience

Core Content (15-20 min):
└── Main points 3-5 ข้อ
    แต่ละข้อมี: concept → example → so what?

Demo/Examples (5-10 min):
└── Show don't tell
    Live demo > screenshots > code

Takeaways (2-3 min):
└── 3 สิ่งที่อยากให้จำ

Q&A (5-10 min):
└── "มีคำถามอะไรไหม?" ไม่ใช่ "Questions?"
```

### Presentation Tips

```
Slides:
├── 1 idea per slide
├── Visuals > text walls
├── Code snippets: ใหญ่พอที่อ่านได้จากหลังห้อง
└── Contrast สูง (อย่าใช้สีอ่อนบนพื้นขาว)

Delivery:
├── พูดช้ากว่าที่คิดว่า comfortable
├── Pause หลัง key points
├── Eye contact กับ audience
└── "ผิดปกติ" หมายความว่า practice ไม่พอ
```

---

## 3. Working with Non-Technical Stakeholders

### Translating Technical to Business

```
❌ Technical speak:
"เราต้องการ refactor the monolithic architecture
เป็น microservices เพื่อ reduce coupling
และ improve scalability"

✅ Business speak:
"ตอนนี้ระบบของเราเหมือนบ้านที่ทุกห้องใช้ไฟร่วมกัน
ถ้าห้องหนึ่งมีปัญหาไฟฟ้า ทุกห้องดับ
เราจะแก้ให้แต่ละส่วนทำงานอิสระ
ผลที่ได้: เวลา deploy ลดจาก 4 ชั่วโมง เป็น 15 นาที
และถ้ามีปัญหา จะกระทบแค่บางส่วน ไม่ใช่ทั้งระบบ"
```

### Saying "No" Effectively

```
❌ ไม่ดี:
"ทำไม่ได้"
"มันยากเกินไป"

✅ ดี:
"ถ้าจะทำ [Request] ใน [Timeline] ที่ต้องการ
เราจะต้อง deprioritize [Other Work]
ผลที่ตามมาคือ [Impact]

ทางเลือก:
1. ทำ [Request] แต่เลื่อน [Other Work] 2 สัปดาห์
2. ทำ simplified version ของ [Request] ตาม timeline
3. รอ [Request] จนกว่าจะเสร็จ [Other Work]

คุณต้องการ option ไหน?"
```

### Status Updates ที่ดี

```
Template สำหรับ Project Update:

📊 Status: On track / At risk / Off track

✅ Done this week:
- [accomplishment 1]
- [accomplishment 2]

🔄 Next week:
- [planned work 1]
- [planned work 2]

⚠️ Risks / Blockers:
- [blocker]: [impact] — [what we need]

📅 Key dates:
- [milestone]: [date]
```

---

## 4. Code Review Communication

### Being a Good Reviewee

```
ก่อน request review:
├── Self-review อีกครั้ง
├── ใส่ description ที่ชัดเจน (ทำอะไร, ทำไม, วิธี test)
├── ชี้ areas ที่ต้องการ feedback เป็นพิเศษ
└── PR ไม่ใหญ่เกินไป (< 400 lines เป็น guideline)

รับ feedback:
├── ขอบคุณทุก feedback (แม้ไม่เห็นด้วย)
├── ถ้าไม่เห็นด้วย → อธิบาย reasoning ชัดเจน
├── ถ้าไม่เข้าใจ → ถาม clarification
└── "nit" comments → fix ถ้าง่าย, ไม่ต้อง block PR
```

### PR Description Template

```markdown
## What
[อธิบายสิ่งที่เปลี่ยนแปลงใน 1-2 ประโยค]

## Why
[อธิบาย business/technical reason]

## How
[อธิบาย approach ที่ใช้ถ้าไม่ obvious]

## Testing
- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing (อธิบาย steps)

## Screenshots/Recordings
[ถ้า UI changes]

## Related Issues
Closes #123
```

---

## 5. Async vs Sync Communication

### เมื่อใช้อะไร

```
Synchronous (meeting/call):
✓ Complex discussions ที่ back-and-forth เยอะ
✓ Sensitive topics (performance, conflict)
✓ Brainstorming ที่ต้องการ real-time ideation
✓ Crisis/incident response

Asynchronous (message/document):
✓ Status updates
✓ Decision ที่ไม่ urgent
✓ Reference information
✓ Cross-timezone communication
✓ Complex explanations ที่ต้องการเวลาอ่าน

Default to Async เพื่อ respect "maker's schedule"
```

### การสื่อสารข้าม Time Zone

```
Best Practices:
├── ระบุ timezone เสมอเมื่อบอกเวลา (3pm BKK / 9am CET)
├── Record meetings สำหรับคนที่อยู่คนละ timezone
├── Decisions ผ่าน document ที่ทุกคนอ่านได้
└── "Overlap hours" สำหรับ sync work เท่านั้น

Working Agreement:
├── Response time expectation (e.g., ตอบ Slack ภายใน 4h)
├── Urgent communication channel (เช่น call/SMS)
└── Do Not Disturb hours ที่ชัดเจน
```

---

## 6. Conflict Resolution

### Technical Disagreements

```
Framework:
1. แยก "ฉันชอบ X" ออกจาก "X ดีกว่าเพราะ..."
2. ขอ data/evidence ไม่ใช่ opinion
3. ถามว่า "อะไรจะช่วยให้คุณเปลี่ยนใจได้?"
4. Set decision deadline ชัดเจน
5. Disagree and Commit เมื่อตัดสินใจแล้ว

Anti-patterns:
├── HiPPO Effect (Highest Paid Person's Opinion wins)
├── Argument by authority ("ฉันทำมา 10 ปี")
└── Bikeshedding (เถียงเรื่องเล็กน้อยโดยไม่มี impact)
```

### Interpersonal Conflicts

```
เมื่อมี conflict กับเพื่อนร่วมทีม:

1. ตั้งสติ — อย่า react ทันที
2. Curious ไม่ใช่ defensive — "Help me understand..."
3. 1-on-1 conversation ไม่ใช่ Slack/email
4. Focus on behavior ไม่ใช่ personality
5. ถ้าแก้เองไม่ได้ → involve manager

"I feel [emotion] when [behavior] because [impact].
I'd prefer [alternative behavior]."
```
