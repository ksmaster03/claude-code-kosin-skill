# 🧠 บทที่ 1: Harness — หัวใจของ Claude Code

> **แนวคิดสำคัญที่สุด** ที่ทำให้เข้าใจว่าทำไม Claude Code ถึงเก่งกว่าการ "แชทกับ AI เฉยๆ"

[⬅️ กลับสารบัญ](../README.md) · [ถัดไป: Settings & Permissions ➡️](02-settings-permissions.md)

---

## 💭 ความเข้าใจผิดที่พบบ่อย

หลายคนคิดว่า *"ฟีเจอร์ของ Claude Code ก็แค่ prompt ดีๆ"* — **ไม่จริงครับ**

คำว่า "prompt" มี 2 ความหมายที่ต่างกันมาก:

```mermaid
flowchart TB
    subgraph A["สิ่งที่คุณพิมพ์ (a)"]
        A1["'แก้ bug หน้า login หน่อย'<br/>~6-60 tokens"]
    end
    subgraph B["สิ่งที่โมเดลเห็นจริง (b)"]
        B1["CLAUDE.md"]
        B2["Rules ที่ lazy-load"]
        B3["System prompt fragments"]
        B4["Tool definitions"]
        B5["Git / Env context"]
        B6["ไฟล์ที่อ่านเข้ามา"]
        B7["ข้อความที่คุณพิมพ์ (a)"]
    end
    A1 -->|harness ประกอบให้| B
    B -.->|"5,000 - 50,000+ tokens"| C[🤖 โมเดลประมวลผล]
    style A fill:#FEF3C7
    style B fill:#DBEAFE
    style C fill:#7C3AED,color:#fff
```

> 🔑 **สูตรสำคัญ:**
> **คุณภาพผลลัพธ์ = f( context ที่ harness ประกอบ (b), โมเดล, loop การตรวจสอบ )**
>
> คุณควบคุมได้แค่เสี้ยวเดียว (ข้อความที่พิมพ์) — ส่วนที่เหลือ **harness** เป็นคนสร้าง

---

## 🏗️ "Harness" คืออะไร

**Harness** = ระบบที่อยู่รอบๆ โมเดล ทำหน้าที่ 3 อย่าง:

| หน้าที่ | ทำอะไร |
|--------|--------|
| 🧱 **Prompt construction** | ประกอบ context ที่โมเดลจะเห็น (รวม CLAUDE.md, rules, tools, ไฟล์) |
| ⚡ **Deterministic execution** | รันสิ่งที่ "ต้องเป๊ะ" เช่น บล็อก tool, format โค้ด, จัดการ permission |
| 🗂️ **Context architecture** | จัดการ context ข้าม session, subagent, การ compact |

สิ่งเหล่านี้ทำงานใน "ชั้น" ที่ตัวโมเดลเองเอื้อมไม่ถึง — นี่คือเหตุผลที่ Claude Code ≠ ChatGPT ในกล่องแชท

---

## 🚫 10 สิ่งที่ "prompt เปล่าๆ" ทำไม่ได้ แต่ harness ทำได้

```mermaid
flowchart LR
    subgraph "❌ Prompt ทำไม่ได้"
        P["พิมพ์สั่งเฉยๆ"]
    end
    subgraph "✅ Harness ทำได้"
        H1["🔒 บล็อก tool ได้จริง<br/>(prompt สั่งห้าม = แค่แนะนำ)"]
        H2["📦 Context isolation<br/>(subagent = context แยก)"]
        H3["📂 Lazy-load rules ตาม paths"]
        H4["🎯 Routing โมเดลต่อ agent"]
        H5["⚡ Parallelism"]
        H6["💾 Persistence ข้าม session"]
        H7["🧩 Modular system prompt"]
        H8["📚 Preload skills"]
        H9["✅ Auto-mode permission classifier"]
        H10["🪝 Hooks ที่บล็อก/แก้ tool call"]
    end
    P -.ทำไม่ได้.-> H1
    style P fill:#FEE2E2
    style H1 fill:#D1FAE5
    style H2 fill:#D1FAE5
```

**ประเด็นสำคัญ:** ถ้าคุณพิมพ์ว่า *"ห้ามลบไฟล์ .env นะ"* — โมเดล **อาจทำตามหรือไม่ก็ได้** (มันเป็นแค่คำแนะนำ)
แต่ถ้าตั้ง **deny rule** ใน settings → harness **บังคับ** ไม่ให้เกิดขึ้นเด็ดขาด

---

## 🎚️ Context คือ "คันโยก" ที่สำคัญที่สุด

เพราะคุณภาพขึ้นกับ context ที่โมเดลเห็น — **การจัดการ context จึงเป็นทักษะอันดับ 1**

```mermaid
flowchart LR
    A["Context น้อย + ตรงประเด็น"] --> B["🟢 Smart Zone<br/>โมเดลฉลาดสุด"]
    C["Context เยอะ + รก"] --> D["🔴 Dumb Zone<br/>โมเดลเริ่มมั่ว / ลืม"]
    style B fill:#00A86B,color:#fff
    style D fill:#EF4444,color:#fff
```

> 📊 **ตัวเลขที่ควรรู้:**
> - "Smart zone" ≈ **100k tokens แรก** — พยายามคุม context ให้ **< 40%**
> - แม้ context window จะ 1M tokens แต่ **คุณภาพเริ่มเสื่อมที่ ~300-400k** → 1M เหมาะกับ "ค้นหา" ไม่ใช่ "เขียนโค้ด"

วิธีคุม context อยู่ในรายละเอียดที่ [บทที่ 7: Daily Tips](07-daily-tips.md)

---

## ✅ สรุปบทนี้

- Claude Code ไม่ใช่แค่ "แชทกับ AI" — มี **harness** ที่ประกอบ context และบังคับกฎต่างๆ
- สิ่งที่โมเดลเห็นจริง (5k–50k tokens) **มากกว่าที่คุณพิมพ์** หลายเท่า
- งานที่ต้อง "เป๊ะ 100%" (บล็อก tool, แยก context, persistence) ต้องใช้ harness — ไม่ใช่ prompt
- **Context = คันโยกหลัก** ของคุณภาพ → คุมให้อยู่ใน smart zone

---

[⬅️ กลับสารบัญ](../README.md) · [ถัดไป: ⚙️ Settings & Permissions ➡️](02-settings-permissions.md)
