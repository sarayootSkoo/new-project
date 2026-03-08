# BUILD — Shadow MD Setup & Aliases

> วิธีติดตั้ง global aliases สำหรับ Shadow MD workflow
> ใช้กับ Claude Code CLI (`claude`) + `--dangerously-skip-permissions`

## Prerequisites

```bash
# ตรวจสอบ Claude Code CLI
claude --version          # ต้องได้ 2.x+

# ตรวจสอบ shell
echo $SHELL               # /bin/zsh หรือ /bin/bash
```

---

## Global Aliases

### ติดตั้ง (zsh)

เพิ่มบรรทัดนี้ใน `~/.zshrc`:

```bash
# Shadow MD — Claude Code aliases
alias shadow-init='claude --dangerously-skip-permissions -p "prime แล้ว init"'
alias shadow-init-reverse='claude --dangerously-skip-permissions -p "prime แล้ว init-reverse --include all"'
```

### ติดตั้ง (bash)

เพิ่มบรรทัดนี้ใน `~/.bashrc` หรือ `~/.bash_profile`:

```bash
# Shadow MD — Claude Code aliases
alias shadow-init='claude --dangerously-skip-permissions -p "prime แล้ว init"'
alias shadow-init-reverse='claude --dangerously-skip-permissions -p "prime แล้ว init-reverse --include all"'
```

### Apply ทันที

```bash
source ~/.zshrc            # zsh
# หรือ
source ~/.bashrc           # bash
```

---

## Alias Reference

| Alias | คำสั่งที่รัน | ใช้เมื่อ |
|-------|-------------|---------|
| `shadow-init` | `claude --dangerously-skip-permissions -p "prime แล้ว init"` | เริ่ม project ใหม่ — เลือก stack แล้วสร้าง shadow structure |
| `shadow-init-reverse` | `claude --dangerously-skip-permissions -p "prime แล้ว init-reverse --include all"` | project เก่า — scan codebase สร้าง shadow ย้อนหลัง |

---

## Usage

### Project ใหม่ — `shadow-init`

```bash
# 1. สร้าง folder project ใหม่
mkdir my-awesome-app && cd my-awesome-app

# 2. (optional) copy template
cp -r path/to/demo/new-project/{README.md,CLAUDE.md,BACKEND.md,FRONTEND.md} .
mkdir -p shadow && cp path/to/demo/new-project/shadow/summary.md shadow/

# 3. รัน alias
shadow-init

# Claude จะ:
#   - อ่าน CLAUDE.md + README.md (prime)
#   - ถาม stack: BE/FE/DB
#   - สร้าง shadow/, .env.example, .gitignore
#   - สร้าง summary.md dashboard
```

### Project เก่า — `shadow-init-reverse`

```bash
# 1. เข้า project ที่มีโค้ดอยู่แล้ว
cd existing-project/

# 2. (optional) สร้าง CLAUDE.md ถ้ายังไม่มี
# ใส่ชื่อ project, stack, port

# 3. รัน alias
shadow-init-reverse

# Claude จะ:
#   - อ่าน CLAUDE.md + context (prime)
#   - scan src/ → detect stack
#   - สร้าง shadow/ files (T1: biz+js+test)
#   - scan security, performance, env issues
#   - สร้าง summary.md สรุปทั้งหมด
```

---

## Customization

### เพิ่ม options ให้ alias

```bash
# init เฉพาะ BE + DB (skip FE)
alias shadow-init-api='claude --dangerously-skip-permissions -p "prime แล้ว init --fe skip"'

# init-reverse เฉพาะ T1 (เร็วกว่า)
alias shadow-init-reverse-light='claude --dangerously-skip-permissions -p "prime แล้ว init-reverse --depth t1"'

# init-reverse ครบ 7 files
alias shadow-init-reverse-full='claude --dangerously-skip-permissions -p "prime แล้ว init-reverse --depth full --include all"'

# shadow feature ใหม่
alias shadow-new='claude --dangerously-skip-permissions -p "prime แล้ว shadow"'

# implement
alias shadow-implement='claude --dangerously-skip-permissions -p "prime แล้ว implement"'

# verify + sync
alias shadow-verify='claude --dangerously-skip-permissions -p "prime แล้ว verify แล้ว sync"'
```

### Full Kit (all aliases)

```bash
# Shadow MD — Claude Code aliases (Full Kit)
alias shadow-init='claude --dangerously-skip-permissions -p "prime แล้ว init"'
alias shadow-init-reverse='claude --dangerously-skip-permissions -p "prime แล้ว init-reverse --include all"'
alias shadow-init-api='claude --dangerously-skip-permissions -p "prime แล้ว init --fe skip"'
alias shadow-init-reverse-light='claude --dangerously-skip-permissions -p "prime แล้ว init-reverse --depth t1"'
alias shadow-init-reverse-full='claude --dangerously-skip-permissions -p "prime แล้ว init-reverse --depth full --include all"'
alias shadow-new='claude --dangerously-skip-permissions -p "prime แล้ว shadow"'
alias shadow-implement='claude --dangerously-skip-permissions -p "prime แล้ว implement"'
alias shadow-verify='claude --dangerously-skip-permissions -p "prime แล้ว verify แล้ว sync"'
alias shadow-status='claude --dangerously-skip-permissions -p "prime แล้ว status"'
```

---

## ⚠️ Security Note

`--dangerously-skip-permissions` ข้ามการถาม permission ทั้งหมด:
- Claude สามารถ **อ่าน/เขียน/ลบ** ไฟล์ได้โดยไม่ถาม
- Claude สามารถ **รัน shell commands** ได้โดยไม่ถาม
- เหมาะสำหรับ **trusted workflows** ที่รู้ว่า Claude จะทำอะไร

| ปลอดภัย | ไม่แนะนำ |
|---------|---------|
| project ส่วนตัว, dev local | production server |
| project ที่อยู่ใน git (rollback ได้) | folder ที่มี credentials/secrets |
| trusted shadow workflow | untrusted prompts |

> **แนะนำ:** ใช้ aliases ใน project directory ที่อยู่ใน git เสมอ
> ถ้าพลาดสามารถ `git checkout .` ได้

---

## Troubleshooting

| ปัญหา | วิธีแก้ |
|-------|--------|
| `command not found: claude` | `npm install -g @anthropic-ai/claude-code` |
| `command not found: shadow-init` | `source ~/.zshrc` หลังเพิ่ม alias |
| Claude ไม่เจอ CLAUDE.md | ตรวจว่า `cd` เข้า project folder ก่อนรัน alias |
| Claude ถาม permission ทั้งที่ใช้ alias | ตรวจว่า alias มี `--dangerously-skip-permissions` |
| init-reverse scan ไม่เจอไฟล์ | ตรวจว่า `src/` มีอยู่จริง, ไม่ใช่ empty folder |
