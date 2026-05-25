# 🛠️ บทที่ 6: Advanced Tool Use — ประหยัด token, เรียก tool ฉลาดขึ้น

> เทคนิคขั้นสูงในการจัดการ tool ให้กิน context น้อยลงและแม่นยำขึ้น (ส่วนใหญ่เป็นฟีเจอร์ฝั่ง API/SDK + บางส่วนมีใน CLI แล้ว)

[⬅️ บทก่อน: Subagent/Skill/Command](05-subagent-skill-command.md) · [กลับสารบัญ](../README.md) · [ถัดไป: Daily Tips ➡️](07-daily-tips.md)

---

## 😵 ปัญหา: tool เยอะ = เปลือง token

ทุก tool ที่ประกาศไว้ ต้องส่ง "นิยาม" (schema) เข้า context — ยิ่งมี tool/MCP เยอะ ยิ่งกิน token ก่อนเริ่มงานด้วยซ้ำ

```mermaid
flowchart LR
    A["MCP 20 ตัว<br/>tool 100+ อัน"] -->|นิยามทั้งหมด| B["😱 กิน context<br/>หลายหมื่น token"]
    B --> C["เหลือที่ให้คิดงานน้อยลง"]
    style B fill:#EF4444,color:#fff
```

---

## 1️⃣ Tool Search — โหลด tool เฉพาะที่ต้องใช้

แทนที่จะโหลดนิยาม tool ทั้งหมด → **เก็บ tool ที่ใช้น้อยไว้แบบ "รอเรียก"** (defer) แล้วค้นหาเมื่อต้องใช้จริง

```mermaid
flowchart LR
    A["tool ร้อน 3-5 อัน<br/>(โหลดไว้)"] --> M[🤖]
    D["tool ที่เหลือ<br/>(defer — รอค้นหา)"] -.ค้นเมื่อต้องใช้.-> M
    style A fill:#00A86B,color:#fff
    style D fill:#94A3B8,color:#fff
```

- ประหยัดนิยาม tool ได้ **~85%**
- ใน CLI มี built-in (`MCPSearch` โหมด auto ตั้งแต่ v2.1.7+) · ปรับด้วย `ENABLE_TOOL_SEARCH=auto:N`
- **เคล็ดลับ:** เก็บ tool ที่ใช้บ่อย 3–5 อันโหลดไว้ ที่เหลือ defer

---

## 2️⃣ Programmatic Tool Calling — ให้ Claude เขียนโค้ดเรียก tool

แทนที่จะเรียก tool ทีละครั้งแล้วเอา output ยัดเข้า context ทุกครั้ง → **ให้ Claude เขียน Python ใน sandbox** ที่ orchestrate tool หลายตัว แล้วส่งกลับมาแค่ผลสรุป (stdout)

```mermaid
flowchart TB
    A["งาน: เรียก tool 5 ครั้ง<br/>กรอง + รวมผล"] --> B["Claude เขียน Python<br/>ใน sandbox"]
    B --> C["รัน tool 5 ครั้งใน sandbox"]
    C --> D["ส่งกลับแค่ stdout<br/>(ผลสรุป)"]
    D --> E["💰 ประหยัด context ~37%"]
    style E fill:#00A86B,color:#fff
```

- เหมาะกับงานที่ต้องเรียก tool **3+ ครั้งแบบต่อเนื่อง / batch / filter**
- ปัจจุบันเป็นฟีเจอร์ฝั่ง **SDK** (ยังไม่ใช่ CLI / Bedrock / Vertex)

---

## 3️⃣ Tool Use Examples — ใส่ตัวอย่างให้ tool

เพิ่ม `input_examples` (ตัวอย่าง input จริง 1–5 อัน ที่หลากหลาย) ให้นิยาม tool

```mermaid
flowchart LR
    A["ไม่มีตัวอย่าง<br/>ความแม่น param 72%"] --> B["ใส่ตัวอย่าง 1-5 อัน"]
    B --> C["ความแม่น param 90%"]
    style A fill:#FEE2E2
    style C fill:#00A86B,color:#fff
```

> 📈 ความแม่นยำในการกรอก parameter เพิ่มจาก **72% → 90%**

---

## 4️⃣ Dynamic Filtering (สำหรับ web tools)

กรองผลลัพธ์ก่อนเข้า context — ลด token ได้ **~24%** (ฝั่ง SDK/API)

---

## 🆚 SDK vs CLI — ระบบ prompt ต่างกัน

| | CLI (Claude Code) | Agent SDK |
|---|---|---|
| System prompt | modular ~269 tokens + 110+ เงื่อนไข | minimal (น้อยมาก) |
| โหลด CLAUDE.md | อัตโนมัติ | ต้องตั้งเอง |
| จะให้เหมือน CLI | — | `systemPrompt:{type:"preset",preset:"claude_code"}` + `settingSources:["project"]` |

> ⚠️ **ไม่มี seed parameter** → แม้ temperature 0 ก็ **ไม่การันตีผลซ้ำเดิม** → ออกแบบงานให้รับความแปรปรวนได้

---

## ✅ สรุปบทนี้

| เทคนิค | ประหยัด/ผล | ใช้ที่ไหน |
|--------|-----------|----------|
| **Tool Search** | -85% นิยาม tool | CLI (auto) + SDK |
| **Programmatic Calling** | -37% context | SDK |
| **Tool Use Examples** | param 72%→90% | SDK/API |
| **Dynamic Filtering** | -24% token | SDK/API |

- หลักการรวม: **อย่าโหลดทุกอย่างเข้า context** — โหลดเฉพาะที่ต้องใช้ เก็บที่เหลือไว้ "รอเรียก"
- ใส่ตัวอย่างให้ tool เพิ่มความแม่นยำได้เยอะ

---

[⬅️ บทก่อน: Subagent/Skill/Command](05-subagent-skill-command.md) · [กลับสารบัญ](../README.md) · [ถัดไป: 💡 Daily Tips ➡️](07-daily-tips.md)
