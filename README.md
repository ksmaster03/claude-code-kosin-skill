<div align="center">

# 🤖 Claude Code — คู่มือฉบับภาษาไทย

### รวมความรู้ + Best Practices การใช้ Claude Code แบบมืออาชีพ

*เรียบเรียงเป็นภาษาไทย อ่านเข้าใจง่าย พร้อมแผนภาพประกอบ*

![Claude Code](https://img.shields.io/badge/Claude_Code-คู่มือไทย-7C3AED?style=for-the-badge)
![Level](https://img.shields.io/badge/ระดับ-เริ่มต้น→ขั้นสูง-00A86B?style=for-the-badge)
![Lang](https://img.shields.io/badge/ภาษา-ไทย🇹🇭-EF4444?style=for-the-badge)

</div>

---

## 📌 คู่มือนี้คืออะไร

รวบรวม **แก่นความรู้และเทคนิคการใช้ Claude Code** (CLI ของ Anthropic สำหรับงาน software engineering) ที่กลั่นมาจาก best practices ของทีมผู้สร้าง (Boris Cherny), community และเอกสารทางการ — เรียบเรียงใหม่เป็นภาษาไทยให้อ่านเข้าใจง่าย พร้อมแผนภาพ Mermaid และตารางสรุป

> 🎯 **เป้าหมาย:** อ่านจบแล้วใช้ Claude Code ได้คุ้มค่าจริง — ไม่ใช่แค่ "พิมพ์สั่งแล้วรอ" แต่เข้าใจว่าเบื้องหลังทำงานยังไง ควรตั้งค่ายังไง และมี workflow แบบมืออาชีพยังไง

---

## 🗺️ ภาพรวมทั้งหมด

```mermaid
mindmap
  root((Claude<br/>Code))
    🧠 Harness
      สิ่งที่โมเดลเห็น ≠ ที่เราพิมพ์
      Context = คันโยกหลัก
    ⚙️ Settings & Permissions
      ลำดับ Override
      deny ชนะเสมอ
      Power keys
    🪝 Hooks
      27 events
      Dispatcher pattern
    🔄 RPI Workflow
      Research
      Plan
      Implement
    🧩 Subagent vs Skill vs Command
      เส้นแบ่งการใช้งาน
    🛠️ Advanced Tool Use
      Tool Search
      Programmatic Calling
    💡 Daily Tips
      Context management
      Verification
      Parallelism
```

---

## 📚 สารบัญ

| # | บท | เนื้อหา | ระดับ |
|---|-----|---------|:-----:|
| 1 | [🧠 Harness — หัวใจของ Claude Code](docs/01-harness.md) | ทำไม "prompt เปล่าๆ" ไม่พอ · โมเดลเห็นอะไรจริงๆ | ⭐ พื้นฐาน |
| 2 | [⚙️ Settings & Permissions](docs/02-settings-permissions.md) | ตั้งค่า · ลำดับ override · ระบบสิทธิ์ · power keys | ⭐⭐ |
| 3 | [🪝 Hooks — อัตโนมัติทุกจังหวะ](docs/03-hooks.md) | 27 events · บล็อก/แก้ tool · dispatcher pattern | ⭐⭐⭐ |
| 4 | [🔄 RPI Workflow](docs/04-rpi-workflow.md) | Research → Plan → Implement สำหรับ feature ใหญ่ | ⭐⭐⭐ |
| 5 | [🧩 Subagent vs Skill vs Command](docs/05-subagent-skill-command.md) | ใช้อันไหนเมื่อไหร่ + วิธีเขียน | ⭐⭐ |
| 6 | [🛠️ Advanced Tool Use](docs/06-advanced-tool-use.md) | ประหยัด token · เรียก tool ฉลาดขึ้น | ⭐⭐⭐ |
| 7 | [💡 Tips การใช้งานประจำวัน](docs/07-daily-tips.md) | 30 เทคนิคจาก Boris/Thariq/Karpathy | ⭐ ทุกคนควรอ่าน |

---

## 🚀 เริ่มอ่านจากไหนดี?

```mermaid
flowchart LR
    A[เพิ่งเริ่มใช้?] -->|ใช่| B[อ่านบท 1 + บท 7]
    A -->|ใช้เป็นแล้ว| C[อ่านบท 2 + บท 4]
    B --> D[แล้วค่อยไปบท 2, 5]
    C --> E[ขั้นสูง: บท 3, 6]
    style B fill:#00A86B,color:#fff
    style C fill:#7C3AED,color:#fff
    style E fill:#EF4444,color:#fff
```

- 🆕 **มือใหม่** → เริ่ม [บท 1 (Harness)](docs/01-harness.md) เพื่อเข้าใจภาพรวม แล้วไป [บท 7 (Tips)](docs/07-daily-tips.md) เอาไปใช้ได้เลย
- 💼 **ใช้เป็นแล้ว อยากโปรขึ้น** → [บท 2 (Settings)](docs/02-settings-permissions.md) + [บท 4 (RPI)](docs/04-rpi-workflow.md)
- 🔧 **อยากทำ automation** → [บท 3 (Hooks)](docs/03-hooks.md) + [บท 6 (Tool Use)](docs/06-advanced-tool-use.md)

---

## ⭐ TL;DR — 7 ข้อที่ต้องจำ

1. **Context คือคันโยก** — สิ่งที่โมเดลเห็นจริงคือ 5k–50k tokens ไม่ใช่แค่ที่เราพิมพ์ คุมให้ดี
2. **งานใหม่ = session ใหม่** (`/clear`) · พลาดให้ rewind (Esc Esc) อย่ามัวแก้
3. **วางแผนก่อนโค้ด** — ใช้ Plan mode กับงานยาก ~80%
4. **ให้ Claude มีทางเช็คงานตัวเอง** (test/browser) → คุณภาพเพิ่ม 2–3 เท่า
5. **deny ชนะเสมอ** ในระบบ permission · ใส่ deny กันความลับ (`.env`)
6. **ทำซ้ำ >1 ครั้ง/วัน → ทำเป็น Skill**
7. **CLAUDE.md เล็กเข้าไว้** · แก้ผิดทุกครั้งบอกให้มันอัปเดต CLAUDE.md

---

<div align="center">

### 📖 ที่มาของความรู้

เรียบเรียงและแปลเป็นไทยจากการศึกษา best practices ของ Claude Code
(ทีม Anthropic — Boris Cherny, community contributors) และเอกสารทางการ

อ้างอิงหลัก: [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) · [Anthropic Docs](https://docs.claude.com/en/docs/claude-code)

*จัดทำโดย Kosin · เรียบเรียงด้วย Claude Code*

</div>
