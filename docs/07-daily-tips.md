# 💡 บทที่ 7: Tips การใช้งานประจำวัน (30 เทคนิค)

> เทคนิคจาก **Boris Cherny** (ผู้สร้าง Claude Code), **Thariq**, **Karpathy**, **Matt Pocock**, **Dex** — กลั่นเฉพาะที่คุ้มสุด

[⬅️ บทก่อน: Advanced Tool Use](06-advanced-tool-use.md) · [กลับสารบัญ](../README.md)

---

## 🎚️ Context Management — เรื่องสำคัญที่สุด

```mermaid
flowchart TB
    A["งานใหม่"] --> B["/clear<br/>(รีเซ็ตให้สะอาด)"]
    C["พลาด/หลงทาง"] --> D["Esc Esc (rewind)<br/>ทิ้ง attempt เก็บไฟล์ที่อ่าน"]
    E["context เริ่มเยอะ"] --> F["/compact หินต์<br/>ก่อน auto-compact"]
    style B fill:#00A86B,color:#fff
    style D fill:#7C3AED,color:#fff
    style F fill:#3B82F6,color:#fff
```

1. **งานใหม่ = session ใหม่** — `/clear` รีเซ็ตกลับ smart zone
2. **Rewind (Esc Esc) ดีกว่าแก้** — ทิ้ง attempt ที่พลาด เก็บไฟล์ที่อ่านไว้ แล้ว prompt ใหม่ด้วยสิ่งที่เรียนรู้
3. **คุม context < 40%** (smart zone ≈ 100k token แรก) · context rot เริ่มที่ ~300-400k แม้ window 1M
4. **`/compact <หินต์>` เชิงรุก** — บอกทิศทางที่กำลังจะไป ก่อน auto-compact จะเด้ง (auto-compact เด้งตอนโมเดลโง่สุด อาจตัดสิ่งที่ต้องใช้ทิ้ง)
5. **`/clear` + เขียน brief เอง** สำหรับงานต่อที่สำคัญมาก (ที่เจอข้อมูลชิ้นเดียวจาก 100k)
6. **โยนงานสำรวจ (อ่าน log/code เยอะๆ) ให้ subagent** — มี context แยก ไม่มาปนหน้าหลัก
7. **ถามตัวเองเสมอ:** "ต้องการ output ดิบของ tool นี้อีกไหม หรือเอาแค่ข้อสรุป?"
8. **เก็บการตัดสินใจเป็นไฟล์ markdown** — resume ได้โดยไม่ต้องเชื่อ compact

---

## 📐 Planning — วางแผนก่อนโค้ด

9. **เริ่ม ~80% ของงานยากใน Plan mode** (shift+tab ×2) — ทุ่มแรงกับแผน แล้ว Claude จะทำจบในทีเดียว
10. **ให้ Claude ตัวที่ 2 รีวิวแผนของตัวแรก** เสมือน "staff engineer"
11. **อย่าเขียน spec ก้อนเดียวยักษ์** — จัด session "ซักไซ้/สัมภาษณ์" จนได้ "design concept" ร่วมกับโมเดลก่อนเขียนโค้ด
12. **ซอยแผนเป็น prompt เล็กๆ** (คำถาม → ค้นคว้า → ออกแบบ → outline → plan) — โมเดลทำตามได้ดีแค่ ~150-200 คำสั่ง ระวัง budget
13. **บังคับ vertical slice (tracer bullet)** ไม่ใช่ horizontal layer — อย่าให้ทำ DB ครบ→API ครบ เพราะจะไม่มี feedback จนจบ
14. **ซ่อน ticket จาก context ตอน research** — เอาข้อเท็จจริง ไม่ใช่ความเห็น · "อย่า outsource การคิด"

---

## ✅ Verification — เพดานของคุณภาพ

```mermaid
flowchart LR
    A["Claude เขียนโค้ด"] --> B["มีทางเช็คเองไหม?"]
    B -->|มี test/browser| C["✅ คุณภาพ x2-3"]
    B -->|ไม่มี| D["❌ คุณภาพตัน"]
    style C fill:#00A86B,color:#fff
    style D fill:#EF4444,color:#fff
```

15. **กฎอันดับ 1: ให้ Claude มีทางเช็คงานตัวเอง** → คุณภาพเพิ่ม 2-3 เท่า (ใช้ Playwright/Chrome ให้มัน"เห็น" output หน้าเว็บจริง)
16. **ลงทุนทำ verification skill ให้ดีสัก 1 สัปดาห์** — feedback loop แย่ = เพดานคุณภาพต่ำ
17. **ใช้ TDD (red-green-refactor)** — โมเดล instrument ก่อนเขียน โกง test ไม่ได้
18. **รัน review ใน context ใหม่เสมอ** — review ใน dumb zone = reviewer โง่
19. **อ่านโค้ด ไม่ใช่อ่าน plan 1000 บรรทัด** — review เอกสาร design/outline สั้นๆ แทน · ห้าม slop บนโค้ด production

---

## 🧵 Parallelism — หลาย Claude พร้อมกัน

```mermaid
flowchart TB
    M["git worktree"] --> A["Claude 1<br/>(feature A)"]
    M --> B["Claude 2<br/>(feature B)"]
    M --> C["Claude 3<br/>(วิเคราะห์ log)"]
    style A fill:#7C3AED,color:#fff
    style B fill:#7C3AED,color:#fff
    style C fill:#3B82F6,color:#fff
```

20. **รัน 3-5 Claude ขนานกันด้วย git worktree** (`claude -w`) — unlock productivity ที่ใหญ่สุด
21. **มี worktree แยกไว้ดู log/analysis** โดยเฉพาะ ไม่ให้ปนกับ session เขียนโค้ด
22. **ปรับจำนวน subagent ตามความยาก** — bug ยากใช้ 3/5/10 research agent ขนาน (อันนึงอ่าน log อันนึง trace code)

---

## 📝 CLAUDE.md & Skills

23. **CLAUDE.md เล็กเข้าไว้** (ของ Boris ~2 บรรทัด) — ถ้าบวมให้ลบแล้วเพิ่มกลับเท่าที่จำเป็น แต่ละรุ่นโมเดลต้องการคำสั่งน้อยลง
24. **แก้ผิดทุกครั้ง → "อัปเดต CLAUDE.md กันพลาดซ้ำ"** · แชร์ CLAUDE.md ทีมผ่าน git · tag `@claude` บน PR ให้เติมกฎ
25. **ทำซ้ำ >1 ครั้ง/วัน → ทำเป็น skill/command** · skill คือ "โฟลเดอร์" (script + ref + gotchas) · `description` คือ trigger ไม่ใช่สรุป
26. **ทำ section "Gotchas"** + ให้ script (ไม่ใช่ boilerplate) + อย่า railroad (ให้เป้าหมาย+ข้อจำกัด ไม่ใช่สั่งทีละสเต็ป)

---

## 🤖 Model & Automation

27. **ใช้ Opus + effort/thinking สูงกับทุกงาน** — steer น้อยลง = เร็วขึ้นโดยรวม
28. **pre-allow permission ที่ปลอดภัยใน settings.json ทีม** (อย่าใช้ `--dangerously-skip-permissions`) + เพิ่ม PostToolUse format hook + Stop "keep-going" hook
29. **`/loop` + skills สำหรับงาน AFK** (babysit PR, rebase) · ใช้ voice input — พูดเร็วกว่าพิมพ์ 3 เท่า prompt รวยขึ้น
30. **คุณภาพตกรายวันมัก = serving variance ±8-14%** (ไม่ใช่โดน nerf) → `/compact` หรือเริ่มใหม่คือทางแก้ที่ตรงจุดสุด

---

## 🎯 5 ธีมที่ทุกคนพูดตรงกัน

```mermaid
mindmap
  root((Best<br/>Practice))
    🎚️ Context คือคันโยก
      งานเล็ก session สั้น
      rewind > correct
    📐 วางแผนก่อนโค้ด
      grill/interview
      vertical slice
    ✅ Verification
      feedback loop = เพดาน
    🧭 อยู่ใน loop เป็นเจ้าของโค้ด
      outsource งาน ไม่ outsource ความเข้าใจ
    🪶 Scaffold บางๆ
      CLAUDE.md เล็ก
      เพิ่มเท่าที่จำเป็น
```

1. **Context คือคันโยก** — งานเล็ก, session สด, rewind, subagent ดูดเสียงรบกวน
2. **วางแผน/ปรับให้ตรงกันก่อนโค้ด** — front-load วิจารณญาณมนุษย์
3. **Verification ห้ามขาด** — feedback loop ตั้งเพดานคุณภาพ
4. **อยู่ใน loop เป็นเจ้าของโค้ด** — "outsource งาน อย่า outsource ความเข้าใจ"
5. **เดิมพันที่โมเดล scaffold บางๆ** — CLAUDE.md/rules คือไม้ค้ำชั่วคราว รุ่นใหม่ต้องการน้อยลง

---

[⬅️ บทก่อน: Advanced Tool Use](06-advanced-tool-use.md) · [กลับสารบัญ](../README.md)

---

<div align="center">

🎉 **จบคู่มือแล้ว!** กลับไป[หน้าสารบัญ](../README.md) เพื่อทบทวน

</div>
