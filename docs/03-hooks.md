# 🪝 บทที่ 3: Hooks — ทำให้ Claude Code อัตโนมัติทุกจังหวะ

> Hooks = สคริปต์ที่ harness เรียกอัตโนมัติในจังหวะต่างๆ ของ session — ใช้ format โค้ด, บล็อก tool, แจ้งเตือน, บังคับให้ "ทำต่อ" ฯลฯ

[⬅️ บทก่อน: Settings](02-settings-permissions.md) · [กลับสารบัญ](../README.md) · [ถัดไป: RPI Workflow ➡️](04-rpi-workflow.md)

---

## 🎯 Hook คืออะไร

ต่างจาก prompt ตรงที่ hook **ทำงานแบบ deterministic** (เป๊ะทุกครั้ง ไม่ขึ้นกับอารมณ์โมเดล) — เพราะมันคือโค้ดที่ harness รันให้

```mermaid
flowchart LR
    U[ผู้ใช้พิมพ์] --> E1[UserPromptSubmit]
    E1 --> M[🤖 โมเดลคิด]
    M --> E2[PreToolUse]
    E2 -->|allow| TOOL[รัน Tool]
    E2 -->|deny| BLOCK[❌ บล็อก]
    TOOL --> E3[PostToolUse]
    E3 --> M
    M --> E4[Stop]
    E4 -->|decision: block| M
    E4 -->|ปล่อย| DONE[✅ จบ]
    style E1 fill:#DBEAFE
    style E2 fill:#FEF3C7
    style E3 fill:#FEF3C7
    style E4 fill:#FCE7F3
    style BLOCK fill:#EF4444,color:#fff
```

มีทั้งหมด **27 events** — ที่ใช้บ่อยและทรงพลังที่สุดมีไม่กี่ตัว

---

## 🔥 Events สำคัญที่ควรรู้

| Event | ใช้ทำอะไร | ความสามารถพิเศษ |
|-------|----------|----------------|
| **PreToolUse** | ก่อนรัน tool | บล็อก/อนุญาต ผ่าน `permissionDecision: allow\|deny\|ask` |
| **PostToolUse** | หลังรัน tool | auto-format โค้ดที่เพิ่งแก้, รัน linter |
| **Stop** / **SubagentStop** | เมื่อโมเดลจะหยุด | `decision: block` = "ยังไม่จบนะ ทำต่อ" |
| **UserPromptSubmit** | ก่อนส่ง prompt | แก้ไข/เติม context ให้ prompt อัตโนมัติ |
| **SessionStart** / **PreCompact** | เริ่ม session / ก่อน compact | โหลด context, สำรองข้อมูล |

### ตัวอย่างประโยชน์จริง

```mermaid
flowchart TB
    A["✍️ Claude แก้ไฟล์ .ts"] --> B[PostToolUse hook]
    B --> C["รัน prettier + eslint --fix อัตโนมัติ"]
    C --> D["โค้ดสวยทุกครั้ง ไม่ต้องสั่ง"]
    style D fill:#00A86B,color:#fff
```

---

## 🧰 Hook มี 4 แบบ (handler types)

| แบบ | ทำงานยังไง |
|-----|-----------|
| **command** | รันคำสั่ง shell · รับ JSON ทาง stdin · ตอบด้วย exit code |
| **prompt** | ถาม LLM ตอบ yes/no |
| **agent** | เรียก subagent มาตรวจสอบแบบ multi-turn |
| **http** | ยิง POST ไป endpoint |

ออปชันเสริม: `async` (ไม่บล็อก), `once` (รันครั้งเดียว), `if: "Bash(git *)"` (รันเฉพาะเงื่อนไข)

---

## ⭐ Pattern เด็ด: "Dispatcher เดียว + config แยก"

แทนที่จะแก้ `settings.json` ทุกครั้งที่อยากเปลี่ยน hook → **ชี้ทุก event ไปที่สคริปต์เดียว** แล้วคุมพฤติกรรมผ่าน config file:

```mermaid
flowchart TB
    S["settings.json<br/>(ชี้ทุก event → hooks.py)"] --> H["📜 hooks.py<br/>(dispatcher เดียว)"]
    CFG["hooks-config.json<br/>(commit ลง git — ค่าทีม)"] --> H
    LOCAL["hooks-config.local.json<br/>(ไม่ commit — override ส่วนตัว)"] --> H
    H --> ACT["เปิด/ปิดแต่ละ hook<br/>ตาม config"]
    style H fill:#7C3AED,color:#fff
    style CFG fill:#00A86B,color:#fff
```

**ข้อดี:**
- เปลี่ยนพฤติกรรม hook = แก้ JSON config ไม่ต้องยุ่ง settings.json
- ทีมแชร์ config ผ่าน git · แต่ละคน override ได้ด้วย `.local.json`
- มี kill switch: `disableAllHooks`

> ⚠️ **Gotcha:** ถ้า hook อยู่ใน frontmatter ของ agent → event `Stop` จะมาเป็น `SubagentStop` แทน · และ hook ที่เหมือนกันข้าม scope จะรันครั้งเดียว (dedupe)

---

## 💡 ไอเดียใช้ hook ที่คุ้มสุด

1. **PostToolUse → auto-format** ทุกครั้งที่แก้โค้ด (prettier/eslint/gofmt)
2. **Stop → "keep going"** บังคับให้ทำงานต่อจนเสร็จจริง ไม่หยุดกลางคัน
3. **PreToolUse → deny** บล็อกคำสั่งอันตราย (เสริมจาก permission)
4. **Notification/Stop → เสียงแจ้งเตือน** (เล่นไฟล์ .mp3 เมื่องานเสร็จ — เหมาะเวลารันยาวๆ แล้วไปทำอย่างอื่น)

---

## ✅ สรุปบทนี้

- Hook = โค้ดที่ harness รันอัตโนมัติ → **deterministic** (เป๊ะกว่าการสั่งด้วย prompt)
- มี 27 events · ที่ใช้บ่อย: PreToolUse, PostToolUse, Stop, UserPromptSubmit
- 4 handler: command / prompt / agent / http
- **Pattern แนะนำ:** dispatcher เดียว + `hooks-config.json` (commit) + `.local.json` (ส่วนตัว)
- ใช้ทำ auto-format, keep-going, บล็อกคำสั่งอันตราย, แจ้งเตือนเสียง

---

[⬅️ บทก่อน: Settings](02-settings-permissions.md) · [กลับสารบัญ](../README.md) · [ถัดไป: 🔄 RPI Workflow ➡️](04-rpi-workflow.md)
