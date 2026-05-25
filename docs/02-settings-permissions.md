# ⚙️ บทที่ 2: Settings & Permissions

> วิธีตั้งค่า Claude Code · ลำดับความสำคัญของ settings · ระบบสิทธิ์ (permission) · และ "power keys" ที่มือโปรใช้

[⬅️ บทก่อน: Harness](01-harness.md) · [กลับสารบัญ](../README.md) · [ถัดไป: Hooks ➡️](03-hooks.md)

---

## 📁 ไฟล์ settings มีกี่ระดับ

Claude Code อ่านค่าจากหลายไฟล์ แล้วรวมกันตาม **ลำดับความสำคัญ** (อันบนทับอันล่าง):

```mermaid
flowchart TB
    M["🏢 Managed (องค์กร/MDM)<br/>ชนะทุกอย่าง แม้แต่ CLI"] --> C["💻 CLI arguments<br/>(--setting ...)"]
    C --> PL[".claude/settings.local.json<br/>(ส่วนตัว ในโปรเจกต์ — ไม่ commit)"]
    PL --> P[".claude/settings.json<br/>(ทีม ในโปรเจกต์ — commit)"]
    P --> UL["~/.claude/settings.local.json<br/>(ส่วนตัว global)"]
    UL --> U["~/.claude/settings.json<br/>(global)"]
    style M fill:#7C3AED,color:#fff
    style P fill:#00A86B,color:#fff
    style U fill:#94A3B8,color:#fff
```

> ⚠️ **จุดที่คนเข้าใจผิดบ่อย:**
> - Array อย่าง `permissions.allow` / `deny` **ถูกนำมา "ต่อกัน + ตัดซ้ำ" จากทุกระดับ** ไม่ใช่ทับกัน
> - **`deny` ชนะเสมอ** ไม่ว่าจะอยู่ระดับไหน
> - **Managed settings ชนะแม้แต่ CLI argument** → องค์กรล็อกได้จริง

---

## 🔐 ระบบ Permission ทำงานยังไง

เวลา Claude จะรัน tool (เช่น Bash) harness จะเช็คกฎตามลำดับ:

```mermaid
flowchart LR
    T["Claude ขอรัน:<br/>Bash(git push)"] --> D{ตรง deny?}
    D -->|ใช่| X[❌ ปฏิเสธทันที]
    D -->|ไม่| A{ตรง ask?}
    A -->|ใช่| Q[❓ ถามผู้ใช้]
    A -->|ไม่| AL{ตรง allow?}
    AL -->|ใช่| Y[✅ รันเลย]
    AL -->|ไม่| Q
    style X fill:#EF4444,color:#fff
    style Y fill:#00A86B,color:#fff
    style Q fill:#F59E0B,color:#fff
```

**ลำดับ: `deny` → `ask` → `allow`** (เจอตัวแรกที่ match ใช้ตัวนั้น)

### ⚠️ กับดักของ pattern matching (ต้องระวัง!)

| Pattern | ผล |
|---------|-----|
| `Bash(ls *)` (มีเว้นวรรค) | ✅ match `ls -la` · ❌ **ไม่** match `lsof` |
| `Bash(ls*)` (ไม่เว้นวรรค) | match ทั้ง `ls` และ `lsof` |
| `Bash(git *)` | ❌ **ไม่** อนุญาต `git status && rm -rf /` — **compound command ถูกแยกตรวจทีละตัว** rm ต้อง match แยก |

> 💡 `timeout`, `nice`, `nohup` ถูกตัดออกก่อน match · ส่วน `find -exec` / `watch` **จะถามเสมอ**

### 📂 Prefix ของ path

| เขียน | หมายถึง |
|-------|---------|
| `//path` | root ของ filesystem |
| `~/path` | home directory |
| `/path` | root ของโปรเจกต์ |
| `./path` หรือไม่มี prefix | cwd ปัจจุบัน |

---

## 🎛️ โหมด Permission

```mermaid
flowchart TB
    D["default<br/>ถามทุก action ที่ไม่ allow"] 
    AE["acceptEdits<br/>auto edit + mkdir/mv/cp"]
    PM["plan<br/>read-only · ทับ allow rule ของ Edit ด้วย"]
    AU["auto ⭐<br/>classifier อนุมัติ read/edit อัตโนมัติ<br/>safety-check ที่เหลือ"]
    style AU fill:#00A86B,color:#fff
    style PM fill:#7C3AED,color:#fff
```

> ✅ **แนะนำ:** ใช้โหมด **`auto`** หรือ **`/sandbox`** แทน `--dangerously-skip-permissions` เสมอ — ปลอดภัยกว่ามาก

---

## 🔑 Power Keys ที่มือโปรใช้

ใส่ใน `settings.json`:

```jsonc
{
  // ปิด "Co-Authored-By: Claude" ในทุก commit แบบเด็ดขาด
  // (ดีกว่าไปขอใน CLAUDE.md ซึ่งโมเดลอาจลืม)
  "attribution": { "commit": "" },

  // ใส่ env var ตรงๆ ไม่ต้องเขียน wrapper script
  "env": {
    "MAX_THINKING_TOKENS": "...",
    "CLAUDE_CODE_SUBAGENT_MODEL": "..."
  },

  // กันความลับหลุดเข้า context — สำคัญมากสำหรับ prod!
  "permissions": {
    "deny": [
      "Read(.env)",
      "Read(./**/*.pem)",
      "Bash(curl *)"
    ],
    "allow": [
      "Bash(git status)",
      "Bash(npm run test*)"
    ]
  }
}
```

สำหรับ **monorepo**: `worktree.sparsePaths` / `worktree.symlinkDirectories` ช่วยเรื่อง disk + เวลา startup

---

## 🌐 Global vs Project — อะไรอยู่ที่ไหน

| อยู่ได้เฉพาะ Global (`~/.claude/`) | อยู่ในโปรเจกต์ได้ (`.claude/`) |
|----------------------------------|------------------------------|
| Tasks, Teams, Auto-memory | Permission rules (ทีม) |
| Credentials / OAuth | Project hooks |
| Keybindings | Project MCP servers |
| User MCP servers | CLAUDE.md |

> 🏢 **องค์กร:** ใช้ Managed settings + `allowManagedPermissionRulesOnly` เพื่อ "ล็อก" policy ไม่ให้แต่ละ repo มาปลดล็อกเองได้

---

## ✅ สรุปบทนี้

- ลำดับ override: **Managed > CLI > project.local > project > user.local > user**
- **`deny` ชนะเสมอ** · array รวมกันทุก scope
- ระวัง pattern matching: เว้นวรรคสำคัญ · compound command แยกตรวจ
- ใช้โหมด `auto`/`/sandbox` แทน `--dangerously-skip-permissions`
- ตั้ง **deny กันความลับ** (`.env`, `*.pem`) เป็นอันดับแรกสำหรับโปรเจกต์ prod

---

[⬅️ บทก่อน: Harness](01-harness.md) · [กลับสารบัญ](../README.md) · [ถัดไป: 🪝 Hooks ➡️](03-hooks.md)
