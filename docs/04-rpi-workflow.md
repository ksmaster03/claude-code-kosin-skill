# 🔄 บทที่ 4: RPI Workflow (Research → Plan → Implement)

> Workflow ระดับมืออาชีพสำหรับ **feature ใหญ่** — แยกเป็น 3 เฟส คั่นด้วย `/compact` ส่งต่องานผ่านไฟล์ ไม่ใช่บทสนทนา

[⬅️ บทก่อน: Hooks](03-hooks.md) · [กลับสารบัญ](../README.md) · [ถัดไป: Subagent/Skill/Command ➡️](05-subagent-skill-command.md)

---

## 🤔 ทำไมต้องแยกเฟส

ปัญหาของการ "คุยยาวๆ ในแชทเดียว": context บวม → โมเดลเข้า dumb zone → คุณภาพตก

**RPI แก้ด้วยการแยกเป็น 3 คำสั่ง แต่ละเฟสจบแล้ว `/compact`** เพื่อรีเซ็ต context และ **ส่งต่องานผ่านไฟล์ artifact** (ไม่ใช่ความจำในแชท)

```mermaid
flowchart LR
    R["1️⃣ Research<br/>(ค้นคว้า)"] -->|/compact| P["2️⃣ Plan<br/>(วางแผน)"]
    P -->|/compact| I["3️⃣ Implement<br/>(ลงมือ)"]
    R -.เขียนไฟล์.-> RF["📄 RESEARCH.md"]
    P -.เขียนไฟล์.-> PF["📄 PLAN.md + pm/ux/eng"]
    I -.อ่าน+อัปเดต.-> IF["📄 IMPLEMENT.md"]
    RF -.อ่าน.-> P
    PF -.อ่าน.-> I
    style R fill:#3B82F6,color:#fff
    style P fill:#7C3AED,color:#fff
    style I fill:#00A86B,color:#fff
```

> 🔑 **หัวใจ:** เฟสถัดไป **อ่านไฟล์ของเฟสก่อน** ไม่ได้พึ่งความจำในแชท → context สะอาดทุกเฟส

---

## 📂 โครงสร้างไฟล์ต่อ 1 feature

```
rpi/{ชื่อ-feature}/
├── REQUEST.md              ← เขียนเองใน Plan mode (โจทย์)
├── research/
│   └── RESEARCH.md         ← ผลค้นคว้า + คำตัดสิน GO/NO-GO
├── plan/
│   ├── pm.md               ← requirements / user stories
│   ├── ux.md               ← flow / edge cases
│   ├── eng.md              ← architecture / API / schema
│   └── PLAN.md             ← แบ่ง 3-5 เฟส แต่ละเฟส test ได้
└── implement/
    └── IMPLEMENT.md        ← log การลงมือทำ
```

---

## 1️⃣ Research — ประตู GO / NO-GO (ยังไม่เขียนโค้ด!)

เฟสนี้ **ไม่ใช่การเขียนโค้ด** แต่คือการตัดสินว่า *"ควรทำไหม / ทำได้ไหม"*

```mermaid
flowchart TB
    A[requirement-parser<br/>แตกโจทย์] --> B[product-manager<br/>มุมธุรกิจ]
    B --> C["🔍 Explore<br/>อ่านโค้ดจริง! (สำคัญสุด)"]
    C --> D[senior-engineer<br/>ความเป็นไปได้ทางเทคนิค]
    D --> E[CTO-advisor<br/>มุมสถาปัตยกรรม]
    E --> F["📊 ผลลัพธ์:<br/>GO / NO-GO / CONDITIONAL / DEFER"]
    style C fill:#F59E0B,color:#fff
    style F fill:#00A86B,color:#fff
```

> 💡 จุดสำคัญ: มีขั้น **Explore อ่านโค้ดจริงก่อน** ตัดสิน feasibility — ไม่เดาจากอากาศ

---

## 2️⃣ Plan — เอกสาร 4 ชุด แยกตามผู้อ่าน

| ไฟล์ | สำหรับ | เนื้อหา |
|------|--------|---------|
| `pm.md` | Product | requirements, user stories |
| `ux.md` | Design | user flow, edge cases |
| `eng.md` | Engineer | architecture, API, DB schema |
| `PLAN.md` | ทุกคน | แบ่ง **3-5 เฟส** แต่ละเฟส **test ได้อิสระ** + เกณฑ์สำเร็จ |

> ✅ การแยกเอกสารตามผู้อ่านทำให้แต่ละมุมชัด ไม่ปนกันมั่ว

---

## 3️⃣ Implement — วนทีละเฟส + มี "ด่านมนุษย์"

```mermaid
flowchart TB
    S[เริ่มเฟส N] --> E["🔍 Explore อ่านโค้ด"]
    E --> C["⌨️ senior-engineer เขียนโค้ด"]
    C --> V["✅ self-validate<br/>(lint / test / build)"]
    V --> R["👀 code-reviewer ตรวจ"]
    R --> G{"🚦 ด่านมนุษย์<br/>PASS / CONDITIONAL / FAIL"}
    G -->|PASS| U["อัปเดต PLAN.md → เฟสถัดไป"]
    G -->|FAIL| C
    U --> S
    style G fill:#F59E0B,color:#fff
    style U fill:#00A86B,color:#fff
```

- อัปเดต status marker ใน PLAN.md: `[~]` กำลังทำ · `[x]` เสร็จ · `[!]` มีปัญหา · `[-]` ข้าม
- **ลองแก้สูงสุด 2 ครั้ง** ถ้ายังพังให้ escalate

> ⚠️ **RPI ใช้กับ feature จริงเท่านั้น** — bug เล็กหรืองาน < 30 นาที แก้ตรงๆ ไม่ต้องผ่าน RPI

---

## 🔀 Cross-Model: ให้คนละโมเดลตรวจกัน

ไอเดียเจ๋ง: **planner กับ critic เป็นคนละโมเดล**

```mermaid
flowchart LR
    A["Claude<br/>(วางแผน)"] --> B["Codex/Gemini<br/>(รีวิว — เติม section<br/>ไม่ลบของเดิม)"]
    B --> C["Claude<br/>(implement)"]
    C --> D["Codex/Gemini<br/>(verify)"]
    style A fill:#7C3AED,color:#fff
    style B fill:#F59E0B,color:#fff
    style C fill:#7C3AED,color:#fff
    style D fill:#F59E0B,color:#fff
```

critic จะ **เพิ่ม** ความเห็น (เช่น "Phase 2.5 / Finding") ไม่เขียนทับของเดิม → ได้มุมมองสองโมเดล

---

## 🚀 วิธีเอา RPI ไปใช้ในโปรเจกต์ตัวเอง

1. วาง 3 commands ใน `.claude/commands/rpi/` และ agents ใน `.claude/agents/` (parser ใช้ sonnet, reviewer/advisor ใช้ opus)
2. สร้างโฟลเดอร์ `rpi/` · แต่ละ feature สร้าง `rpi/{slug}/REQUEST.md` ใน Plan mode
3. รัน `/rpi:research {slug}` → `/compact` → `/rpi:plan {slug}` → `/compact` → `/rpi:implement {slug}`
4. แทนที่ placeholder `[your-linter/test/build]` ด้วยคำสั่งจริงของโปรเจกต์
5. (ออปชัน) เพิ่ม `constitution.md` ให้ทุกเฟส auto-load เพื่อเช็คความสอดคล้อง

---

## ✅ สรุปบทนี้

- RPI = **Research → Plan → Implement** แยกเฟส คั่นด้วย `/compact`
- ส่งต่องาน **ผ่านไฟล์ artifact** ไม่ใช่ความจำในแชท → context สะอาด
- Research = ประตู GO/NO-GO (อ่านโค้ดจริงก่อน) · Plan = 4 เอกสาร · Implement = วนทีละเฟส + ด่านมนุษย์
- ใช้กับ **feature ใหญ่** เท่านั้น · bug เล็กแก้ตรงๆ
- Cross-model: ให้คนละโมเดลวางแผน/ตรวจ

---

[⬅️ บทก่อน: Hooks](03-hooks.md) · [กลับสารบัญ](../README.md) · [ถัดไป: 🧩 Subagent/Skill/Command ➡️](05-subagent-skill-command.md)
