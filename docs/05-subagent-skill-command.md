# 🧩 บทที่ 5: Subagent vs Skill vs Command — ใช้อันไหนเมื่อไหร่

> 3 เครื่องมือนี้สับสนกันบ่อยที่สุด — บทนี้บอกเส้นแบ่งชัดๆ + วิธีเขียนแต่ละอัน

[⬅️ บทก่อน: RPI](04-rpi-workflow.md) · [กลับสารบัญ](../README.md) · [ถัดไป: Advanced Tool Use ➡️](06-advanced-tool-use.md)

---

## 🎯 เส้นแบ่ง (ตารางตัดสินใจ)

```mermaid
flowchart TD
    Q1{ผู้ใช้ต้อง<br/>trigger เอง?} -->|ใช่ /name| CMD["📋 Command"]
    Q1 -->|ไม่ Claude เรียกเอง| Q2{ต้องทำแบบ<br/>autonomous หลายสเต็ป<br/>+ context แยก?}
    Q2 -->|ไม่ ทำ inline ได้| SKILL["🧠 Skill"]
    Q2 -->|ใช่| SUB["🤖 Subagent"]
    style CMD fill:#3B82F6,color:#fff
    style SKILL fill:#00A86B,color:#fff
    style SUB fill:#7C3AED,color:#fff
```

| คำถาม | → ใช้ |
|-------|-------|
| ผู้ใช้ต้องสั่งเอง (`/ชื่อ`) เป็นจุดเริ่ม workflow | **Command** |
| Claude เรียกเองตาม intent · ทำ inline · เป็นความรู้/ขั้นตอนที่ใช้ซ้ำ | **Skill** (เบาสุด เลือกก่อน) |
| งาน autonomous หลายสเต็ป · ต้อง context แยก / tool ต่าง / memory / รัน background | **Subagent** |

> 🔑 **ลำดับเมื่อหลายอันแมตช์ intent เดียวกัน:** Skill (เบาสุด ไม่กิน context) → Subagent (หน้าต่างแยก หนักกว่า) → Command (เฉพาะตอนสั่ง `/`)

---

## 🧠 Skill — โครงสร้าง + Progressive Disclosure

ที่อยู่: `.claude/skills/<ชื่อ>/SKILL.md`

```yaml
---
name: my-skill
description: ใช้เมื่อ... (ฟิลด์นี้คือ "ตัวจุดชนวน" ไม่ใช่แค่สรุป!)
when_to_use: trigger phrases เช่น "เปิดเว็บ", "กรอกฟอร์ม"
allowed-tools: Read, Bash
---

# เนื้อหา skill (โหลดตอนถูกเรียกเท่านั้น)
```

```mermaid
flowchart LR
    A["description<br/>(อยู่ใน context เสมอ)"] -->|Claude เห็น| B{ตรง intent?}
    B -->|ใช่| C["โหลด body เต็ม"]
    C --> D["references/*.md<br/>(โหลดเมื่อต้องใช้)"]
    style A fill:#FEF3C7
    style C fill:#00A86B,color:#fff
```

> 💡 **Progressive disclosure:** body สั้นๆ เก็บแค่ขั้นตอนหลัก → ดันรายละเอียดลึกไปไว้ใน `references/*.md` แล้วโหลดเมื่อต้องใช้ · **`description` คือฟิลด์ที่สำคัญสุด** เขียนเป็นวลีจุดชนวน

---

## 🤖 Subagent — โครงสร้าง + การแบ่งงาน

ที่อยู่: `.claude/agents/<ชื่อ>.md`

```yaml
---
name: backend-engineer
description: ใช้ agent นี้ PROACTIVELY เมื่อ...
tools: Read, Write, Edit, Bash
model: sonnet           # หรือ claude-opus-4-6
permissionMode: acceptEdits
memory: project         # user / project / local
skills: [my-skill]      # preload skill เข้า agent
isolation: worktree     # ทำใน git worktree แยก
---
```

**เมื่อไหร่ควรแยกเป็น subagent:**
- งานย่อยทำขนานกันได้ (parallel)
- อยากให้หน้าต่างหลักสะอาด (context isolation)
- อยาก preload skill เฉพาะทาง + จำกัด tool ต่อ worker (เช่น frontend-engineer vs backend-engineer)

---

## 📋 Command — เขียนสคริปต์สั่งงาน

ที่อยู่: `.claude/commands/<ชื่อ>.md`

```yaml
---
description: deploy ขึ้น production
argument-hint: [environment]
allowed-tools: Bash(git *), Bash(npm run *)
model: sonnet
---

# Phase 1: ตรวจ precondition
# Phase 2: build + test
# Phase 3: deploy
# Critical Rules: NEVER skip tests · always confirm before prod
```

- รับ argument: `$ARGUMENTS`, `$0/$1`, หรือ named ผ่าน `arguments:`
- ฉีด context สดด้วย `` !`คำสั่ง` `` (รันแล้วเอา output ใส่)
- โครงที่ดี: coordinator ที่ spawn research agent → ทำงานขนาน → merge → บังคับเฟส + ปิดท้ายด้วย "Critical Rules"

---

## 🏢 Skills ใน Monorepo (จุดที่ต้องระวัง)

```mermaid
flowchart TB
    R["root/.claude/skills/<br/>✅ โหลดตอนเริ่ม session"] 
    N["packages/x/.claude/skills/<br/>⏳ โหลด on-demand<br/>เมื่อแตะไฟล์ใน packages/x เท่านั้น"]
    style R fill:#00A86B,color:#fff
    style N fill:#F59E0B,color:#fff
```

> ⚠️ Skills **ไม่ ancestor-walk** เหมือน CLAUDE.md! · root โหลดตอนเริ่ม แต่ nested โหลดเฉพาะตอนเข้าไปทำงานในโฟลเดอร์นั้น
> - วาง workflow ที่ใช้ทั่วทั้ง repo ไว้ที่ root
> - skill เฉพาะ package ไว้ในโฟลเดอร์ package + ตั้งชื่อแบบ namespace (`frontend-review`)
> - subagent จะ **preload skill body เต็ม** ตอนเริ่ม (ต่างจาก main session)
> - priority เมื่อชื่อชน: **Enterprise > Personal (`~/.claude`) > Project**

---

## ✅ สรุปบทนี้

```mermaid
flowchart LR
    C["📋 Command<br/>= ปุ่มสั่งงาน (/name)"] 
    S["🧠 Skill<br/>= ความรู้/ขั้นตอน inline"]
    A["🤖 Subagent<br/>= ลูกน้อง autonomous"]
    style C fill:#3B82F6,color:#fff
    style S fill:#00A86B,color:#fff
    style A fill:#7C3AED,color:#fff
```

- **Command** = ผู้ใช้สั่งเอง · **Skill** = Claude เรียกเอง inline (เบาสุด) · **Subagent** = งานหนักแยก context
- Skill: `description` คือตัวจุดชนวน · ใช้ progressive disclosure
- Subagent: แยกเมื่อทำขนาน/อยากแยก context/จำกัด tool
- Monorepo: skill ไม่ ancestor-walk — วาง shared ไว้ root

---

[⬅️ บทก่อน: RPI](04-rpi-workflow.md) · [กลับสารบัญ](../README.md) · [ถัดไป: 🛠️ Advanced Tool Use ➡️](06-advanced-tool-use.md)
