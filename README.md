# Shadow MD Development

> **"Design in Markdown, Implement on Command"**
> พัฒนาทุกอย่างเป็น `.md` ก่อน — transform เป็นโค้ดจริงเมื่อพร้อม

---

## Getting Started — เริ่มใช้ Shadow MD กับ Project ใหม่

### วิธีที่ 1: Copy Template (แนะนำ)

```bash
# 1. Copy template ทั้ง folder
cp -r demo/new-project/ my-awesome-app/

# 2. เข้า folder ใหม่
cd my-awesome-app/

# 3. แก้ CLAUDE.md — เปลี่ยนชื่อ project + stack ที่ใช้จริง
# 4. สั่ง prime เพื่อให้ Claude อ่าน context
# 5. สั่ง init เพื่อเลือก stack
```

### ไฟล์ที่ต้อง Copy (Starter Kit)

```
my-awesome-app/                    ← ชื่อ project ใหม่
├── README.md              ✅ COPY  ← Shadow MD workflow guide (ไฟล์นี้)
├── CLAUDE.md              ✅ COPY  ← AI context → แก้ชื่อ + stack
├── BACKEND.md             ✅ COPY  ← ถ้ามี BE (ลบได้ถ้า skip)
├── FRONTEND.md            ✅ COPY  ← ถ้ามี FE (ลบได้ถ้า skip)
├── shadow/
│   └── summary.md         ✅ COPY  ← Dashboard → reset counters เป็น 0
├── .env.example           🔧 CREATE ← สร้างตอน init ตาม stack
├── .gitignore             🔧 CREATE ← ต้องมี .env ใน ignore list
└── src/                   🔧 CREATE ← สร้างตอน implement
```

### หลัง Copy — ต้องแก้อะไรบ้าง

| ไฟล์ | แก้อะไร | ตัวอย่าง |
|------|---------|----------|
| `CLAUDE.md` | ชื่อ project, stack, port | `# my-awesome-app`, `Backend: Go (Fiber)` |
| `BACKEND.md` | ลบถ้า skip BE, หรือแก้ stack | เปลี่ยนจาก NestJS → FastAPI |
| `FRONTEND.md` | ลบถ้า skip FE, หรือแก้ stack | เปลี่ยนจาก Next.js → SvelteKit |
| `shadow/summary.md` | reset changelog, ใส่ชื่อ project | เคลียร์ changelog เก่า |

### วิธีที่ 2: Init จาก Scratch

```bash
# ถ้าไม่อยากแก้ template — สั่ง Claude ตรง
mkdir my-awesome-app && cd my-awesome-app

# บอก Claude:
"prime"                                        ← อ่าน context
"init my-awesome-app --be go --fe svelte --db pg"  ← สร้างทุกอย่างให้
```

> `init` จะสร้าง: `CLAUDE.md`, `shadow/summary.md`, `.env.example`,
> `BACKEND.md` / `FRONTEND.md` ตาม stack ที่เลือก, `.gitignore`

### วิธีที่ 3: Project ที่ Develop ไปแล้ว (Legacy Onboarding)

> **สำหรับ project ที่มีโค้ดอยู่แล้ว** — ไม่ต้อง copy template, ไม่ต้องเขียนใหม่
> แค่เพิ่ม shadow layer ทับ codebase เดิม แล้ว dev ต่อด้วย workflow ใหม่

#### Step-by-Step: เพิ่ม Shadow MD เข้า Project เก่า

```
cd existing-project/         ← project ที่มีโค้ดอยู่แล้ว

Step 1: Copy เฉพาะ 2 ไฟล์ (ขั้นต่ำ)
  cp demo/new-project/README.md ./SHADOW-GUIDE.md      ← workflow reference
  cp demo/new-project/shadow/summary.md ./shadow/summary.md

Step 2: สร้าง/แก้ CLAUDE.md (ถ้ายังไม่มี)
  → ใส่ชื่อ project, stack จริง, port จริง

Step 3: บอก Claude
  "prime"                    ← อ่าน context
  "init-reverse"             ← scan codebase → สร้าง shadow ย้อนหลัง
```

#### ไฟล์ที่ต้องเพิ่มเข้า Project เก่า

```
existing-project/                      ← โครงสร้างเดิม (ไม่แก้)
├── src/                    ✅ มีอยู่แล้ว  ← โค้ดเดิมไม่ถูกแตะ
├── package.json            ✅ มีอยู่แล้ว
├── .env                    ✅ มีอยู่แล้ว
│
├── CLAUDE.md               🔧 สร้าง/แก้  ← AI context entry point
├── SHADOW-GUIDE.md         📋 COPY       ← workflow reference (optional)
│
└── shadow/                 🆕 สร้างใหม่  ← init-reverse สร้างให้ทั้ง folder
    ├── summary.md          🆕 auto       ← dashboard สรุปสถานะ
    ├── .stack              🆕 auto       ← detect จาก package.json
    └── src/                🆕 auto       ← shadow files (reverse-engineered)
        ├── orders/
        │   ├── create_order.biz.md       ← infer จากโค้ด + comments
        │   ├── create_order.js.md        ← reverse-engineer logic
        │   └── create_order.test.md      ← existing tests + gaps
        └── auth/
            ├── login_user.biz.md
            ├── login_user.js.md
            └── login_user.test.md
```

#### `init-reverse` ทำอะไรบ้าง (Detail)

```
"init-reverse"
  │
  ├─ 1. Detect Stack
  │     อ่าน package.json / go.mod / requirements.txt / Cargo.toml
  │     → สร้าง shadow/.stack (be:typescript:nestjs, fe:next, db:pg)
  │
  ├─ 2. Scan Source Code
  │     อ่าน src/ → จัดกลุ่มเป็น practice (orders, auth, users...)
  │     ├── Controllers/Routes   → จับคู่กับ endpoints
  │     ├── Services/Use-cases   → จับคู่กับ business logic
  │     ├── Entities/Models      → จับคู่กับ DB schema
  │     └── Tests                → จับคู่กับ test coverage
  │
  ├─ 3. Generate Shadow Files (T1)
  │     สำหรับแต่ละ function/module:
  │     ├── .biz.md    ← infer จาก code comments, function names, routes
  │     ├── .js.md     ← สรุป logic flow จากโค้ดจริง (shorthand)
  │     └── .test.md   ← รวม existing tests + แจ้ง missing test cases
  │
  ├─ 4. Scan Existing Issues (Bonus)
  │     ├── 🔒 Security: หา hardcoded secrets, missing auth guards
  │     ├── ⚡ Performance: หา N+1 queries, missing indexes
  │     ├── 📦 Env: เทียบ .env vs .env.example → หา missing vars
  │     └── 🧪 Test: เช็ค coverage gaps
  │
  ├─ 5. Generate Summary
  │     สร้าง shadow/summary.md สรุป:
  │     ├── Quick Stats (จำนวน features, coverage)
  │     ├── Shadow Index (ทุก feature + status)
  │     ├── Action Items (🔴 issues ที่เจอ)
  │     └── Dependency Graph
  │
  └─ Done → พร้อม dev ต่อด้วย shadow workflow
```

#### `init-reverse` Options

```
"init-reverse"                           ← scan ทั้ง project (T1 only)
"init-reverse orders"                    ← scan เฉพาะ practice
"init-reverse --depth t1"                ← default: biz+js+test
"init-reverse --depth full"              ← ครบ 7 files (+ spec,api,db,ui)
"init-reverse --include env"             ← + scan .env → สร้าง .env.example
"init-reverse --include security"        ← + security scan
"init-reverse --include performance"     ← + performance scan
"init-reverse --include all"             ← ครบทุกอย่าง
```

#### ตัวอย่าง Output

```
🔍 Detecting stack...
  package.json → NestJS 11 + TypeScript
  .env         → PostgreSQL (DB_HOST found)
  Stack: be:typescript:nestjs, db:pg:postgresql

🔍 Scanning src/...
  Found: 23 files across 4 practices

📋 Generating shadows (T1)...

  orders/ (8 files → 3 features)
  │ Feature              │ biz │ js  │ test │ Status │ Issues │
  │ create_order         │ ✅  │ ✅  │ ✅   │ 🟢 done│        │
  │ update_order_status  │ ✅  │ ✅  │ ⚠️   │ 🔴 act │ 2 missing test cases │
  │ list_orders          │ ✅  │ ✅  │ ✅   │ 🟢 done│        │

  auth/ (5 files → 2 features)
  │ Feature              │ biz │ js  │ test │ Status │ Issues │
  │ login_user           │ ✅  │ ✅  │ ✅   │ 🟢 done│        │
  │ refresh_token        │ ✅  │ ✅  │ ❌   │ 🔴 act │ no tests found │

  users/ (6 files → 2 features)
  │ Feature              │ biz │ js  │ test │ Status │ Issues │
  │ create_user          │ ✅  │ ✅  │ ✅   │ 🟢 done│        │
  │ update_profile       │ ✅  │ ✅  │ ✅   │ 🟢 done│        │

  utils/ (4 files → 2 features)
  │ Feature              │ biz │ js  │ test │ Status │ Issues │
  │ calculate_sla        │ ✅  │ ✅  │ ⚠️   │ 🔴 act │ SLA gotcha not tested │
  │ format_date          │ ✅  │ ✅  │ ✅   │ 🟢 done│        │

📊 Summary:
  Total: 9 features → 27 shadow files created
  🟢 done: 6 features (existing code + tests OK)
  🔴 action: 3 features (test gaps found)
  Coverage: 67% fully covered

⚠️ Issues Found:
  🔒 Security:
    ⚠️ src/auth/auth.service.ts:42 → JWT_SECRET hardcoded in fallback
    ⚠️ src/orders/order.controller.ts → POST /orders missing rate limit
  ⚡ Performance:
    ⚠️ src/orders/order.service.ts:28 → N+1 query in listOrders
    ⚠️ src/orders/ → missing index on orders.status
  📦 Env:
    ⚠️ .env has REDIS_URL but no .env.example file

🎯 Suggested Next Steps:
  1. "status" → ดู dashboard
  2. "shadow auth/refresh_token --t2 api" → เพิ่ม test + API spec
  3. "chore fix-security" → แก้ security issues
```

#### Legacy Project — Quick Start Flow

```
Step 1  →  cd existing-project/
                          ↓
Step 2  →  สร้าง/แก้ CLAUDE.md (ชื่อ + stack + port)
                          ↓
Step 3  →  "prime" → Claude อ่าน context
                          ↓
Step 4  →  "init-reverse --include all"
           → scan codebase ครั้งเดียว (~3,000-10,000 tk)
           → สร้าง shadow/ ทั้ง folder
           → แจ้ง issues (security, performance, test gaps)
                          ↓
Step 5  →  "status" → ดู dashboard, ตรวจ 🔴 action items
                          ↓
Step 6  →  แก้ 🔴 issues ก่อน:
           "shadow auth/refresh_token"      → เพิ่ม missing tests
           "chore fix-security"             → แก้ hardcoded secrets
                          ↓
Step 7  →  Dev ต่อปกติ:
           "shadow orders/cancel_order"     → feature ใหม่
           "implement orders/cancel_order"  → transform เป็นโค้ด
                          ↓
Step 8  →  "verify" → ตรวจ gaps
           "sync"   → shadow ↔ code ตรงกัน
```

#### สิ่งที่ init-reverse ไม่ทำ (สำคัญ)

| ไม่ทำ | เหตุผล |
|-------|--------|
| ❌ แก้โค้ดเดิม | shadow เป็นแค่ design layer ทับโค้ดเดิม |
| ❌ ลบไฟล์ | ไม่แตะ src/ เลย |
| ❌ เปลี่ยน structure | ไม่ rename, ไม่ refactor |
| ❌ เพิ่ม dependency | ไม่แก้ package.json |
| ❌ แก้ .gitignore | ต้องเพิ่ม `shadow/` เอง (ถ้าไม่ต้องการ track) |

> **หลักการ: init-reverse = read-only scan** — แค่สร้าง shadow/ folder ทับ
> โค้ดเดิมทำงานเหมือนเดิม 100% ไม่มี breaking change

#### เมื่อไหร่ควรใช้ `--depth full`

| สถานการณ์ | Depth | เหตุผล |
|-----------|:-----:|--------|
| อยากลอง shadow ก่อน | `t1` | เบา, ไว, ดู concept |
| จะ onboard คนใหม่ | `full` | ครบ 7 files = documentation สมบูรณ์ |
| จะ refactor ใหญ่ | `full` | ต้องเห็น spec + api + db ก่อนแก้ |
| แค่เช็ค test gaps | `t1` | test.md เพียงพอ |
| จะทำ API documentation | `t1` + `--t2 api` | เพิ่มเฉพาะ api.md |
| จะ migrate database | `t1` + `--t2 db` | เพิ่มเฉพาะ db.md |

#### Token Cost: Legacy vs New

```
Legacy Project (init-reverse):
  scan:    23 files × ~300 tk  = 6,900 tk   ← ครั้งเดียว
  shadow:  9 features × T1     = 2,610 tk   ← ครั้งเดียว
  total:   ~9,510 tk (one-time cost)

After init-reverse (ทุก session):
  prime → อ่าน summary.md    = ~200 tk
  ประหยัดจากไม่ต้องอ่านโค้ด   = ~6,900 tk saved per session
  ROI: คืนทุนใน 2 sessions ✅

New Feature (after onboarding):
  shadow → ~290-610 tk (เหมือน project ใหม่ทุกประการ)
```

### Quick Start Flow

```
Step 1  →  Copy template หรือ init
           ┌─────────────────────────────────┐
           │ cp -r demo/new-project/ myapp/  │
           │     หรือ                         │
           │ "init myapp --be python --db pg"│
           └──────────────┬──────────────────┘
                          ↓
Step 2  →  แก้ CLAUDE.md (ชื่อ + stack)
                          ↓
Step 3  →  "prime" → Claude อ่าน context
                          ↓
Step 4  →  "shadow orders/create_order"
           → สร้าง shadow files แรก (T1: biz+js+test)
                          ↓
Step 5  →  "discussion" → ถามคำถาม ปรับ design
                          ↓
Step 6  →  "implement orders/create_order"
           → transform shadow → production code
                          ↓
Step 7  →  "verify" → ตรวจสอบ gaps
           → "sync" → อัพเดท shadow ↔ code
```

### ไม่ต้อง Copy อะไร (Auto-generated)

| ไฟล์/โฟลเดอร์ | สร้างเมื่อ | โดยคำสั่ง |
|---------------|-----------|----------|
| `shadow/src/{practice}/` | เริ่ม design | `shadow` |
| `shadow/.stack` | เลือก stack | `init` |
| `.env.example` | เลือก stack | `init` |
| `.gitignore` | เริ่ม project | `init` |
| `src/` + production code | สั่ง implement | `implement` |
| `src/migrations/` | implement DB | `implement --include db` |
| `src/seeds/` | implement DB | `implement --include db` |
| `k8s/configmap.yaml` | deploy prep | `chore deploy` |

---

## Init — เริ่มต้น Project

เริ่มต้นด้วยคำสั่ง init เพื่อเลือก stack — **ทุก layer skip ได้**:

```
"init {project-name}"                                     ← interactive เลือกทีละ step
"init {project-name} --be python --fe svelte --db pg"     ← เลือกครบ
"init {project-name} --be python --db sqlite"             ← skip FE (API-only)
"init {project-name} --fe astro"                          ← skip BE + DB (static site)
"init {project-name} --be go --fe skip --db skip"         ← explicit skip
```

Claude จะสร้าง: `shadow/`, `summary.md`, `CLAUDE.md` พร้อม template **เฉพาะ layer ที่เลือก**

### Init Flow

```
init myapp
  │
  ├─ Step 1: Backend?
  │  [1] Python (FastAPI)  🥇 ประหยัด token
  │  [2] TypeScript (NestJS)
  │  [3] Go (Fiber)
  │  [4] Rust (Actix)
  │  [s] Skip — ไม่มี backend
  │
  ├─ Step 2: Frontend?
  │  [1] Astro + React     🥇 ประหยัด token
  │  [2] Nuxt (Vue)
  │  [3] SvelteKit
  │  [4] Next.js (React)
  │  [s] Skip — ไม่มี frontend
  │
  ├─ Step 3: Database?
  │  [1] SQLite             🥇 ประหยัด token
  │  [2] PostgreSQL
  │  [3] MongoDB
  │  [4] Supabase (PG + Auth + RLS)
  │  [s] Skip — ไม่มี database
  │
  └─ Done → สร้าง project structure
```

### Backend — 4 ภาษา

> Benchmark: CRUD Controller เดียวกัน (4 endpoints)

| # | Language | Framework | Ext | ~Tokens | vs TS | Token Rank |
|---|----------|-----------|-----|--------:|------:|:----------:|
| 1 | **Python** | FastAPI | `.py` | 99 | **-13%** | 🥇 ประหยัดสุด |
| 2 | **TypeScript** | NestJS | `.ts` | 114 | baseline | 🥈 |
| 3 | **Go** | Fiber | `.go` | 134 | +18% | 🥉 |
| 4 | **Rust** | Actix | `.rs` | 191 | +68% | 4th |

#### เปรียบเทียบรอบด้าน

| เกณฑ์ | Python (FastAPI) | TypeScript (NestJS) | Go (Fiber) | Rust (Actix) |
|-------|:----------------:|:-------------------:|:----------:|:------------:|
| **Token cost** | 🟢 ต่ำสุด | 🟢 ต่ำ | 🟡 ปานกลาง | 🔴 สูง |
| **Claude fluency** | 🟢 สูงมาก | 🟢 สูงมาก | 🟢 สูง | 🟡 ปานกลาง |
| **Boilerplate** | 🟢 น้อยมาก | 🟡 ปานกลาง | 🟡 ปานกลาง | 🔴 มาก |
| **Type safety** | 🟡 runtime (Pydantic) | 🟢 compile-time | 🟢 compile-time | 🟢 compile-time |
| **Ecosystem** | 🟢 ใหญ่ | 🟢 ใหญ่มาก | 🟡 กำลังโต | 🟡 เฉพาะทาง |
| **Deploy size** | 🟡 ปานกลาง | 🟡 ปานกลาง | 🟢 เล็ก | 🟢 เล็กมาก |
| **Performance** | 🟡 ดี | 🟡 ดี | 🟢 สูงมาก | 🟢 สูงสุด |
| **Shadow MD compat** | 🟢 shorthand ตรง 1:1 | 🟢 ดี | 🟡 verbose | 🔴 boilerplate มาก |

```
Token-per-feature (ยิ่งสั้นยิ่งดี):
  Python    ████████░░░░░░░░░░░░  99 tk  🥇
  TS/NestJS ██████████░░░░░░░░░░  114 tk 🥈
  Go        ████████████░░░░░░░░  134 tk 🥉
  Rust      █████████████████░░░  191 tk
```

#### BE Recommendation

| สถานการณ์ | แนะนำ | เหตุผล |
|-----------|-------|--------|
| ประหยัด token สูงสุด | **Python** | boilerplate น้อย, syntax กระชับ, Claude เก่งมาก |
| git-central standard | **TypeScript** | ตาม convention ปัจจุบัน, type-safe |
| High performance API | **Go** | compile เร็ว, deploy เล็ก, concurrent ดี |
| System-level / safety | **Rust** | memory safe, แต่ token แพงสุด |

---

### Frontend — 4 ภาษา

> Benchmark: Order List Page เดียวกัน (fetch + render + pagination)

| # | Language | Framework | Ext | ~Tokens | vs Next | Token Rank |
|---|----------|-----------|-----|--------:|--------:|:----------:|
| 1 | **Astro** + React islands | Astro | `.astro` | 92 | **-22%** | 🥇 ประหยัดสุด |
| 2 | **TypeScript** | Nuxt (Vue) | `.vue` | 97 | -18% | 🥈 |
| 3 | **TypeScript** | SvelteKit | `.svelte` | 98 | -17% | 🥉 |
| 4 | **TypeScript** | Next.js (React) | `.tsx` | 118 | baseline | 4th |

#### เปรียบเทียบรอบด้าน

| เกณฑ์ | Astro + React | Nuxt (Vue) | SvelteKit | Next.js (React) |
|-------|:------------:|:----------:|:---------:|:---------------:|
| **Token cost** | 🟢 ต่ำสุด | 🟢 ต่ำ | 🟢 ต่ำ | 🟡 ปานกลาง |
| **Claude fluency** | 🟡 ปานกลาง | 🟢 สูง | 🟢 สูง | 🟢 สูงมาก |
| **Boilerplate** | 🟢 น้อยมาก | 🟢 น้อย | 🟢 น้อยมาก | 🟡 ปานกลาง |
| **SPA interactivity** | 🟡 island-based | 🟢 full | 🟢 full | 🟢 full |
| **Ecosystem/UI libs** | 🟡 ใช้ React libs ได้ | 🟢 ใหญ่ | 🟡 กำลังโต | 🟢 ใหญ่มาก |
| **SSR/SSG** | 🟢 SSG default | 🟢 hybrid | 🟢 hybrid | 🟢 hybrid |
| **Learning curve** | 🟢 ง่าย | 🟡 ปานกลาง | 🟢 ง่าย | 🟡 ปานกลาง |
| **Shadow MD compat** | 🟢 template สั้น | 🟢 SFC กระชับ | 🟢 syntax สั้น | 🟡 JSX verbose |

```
Token-per-page (ยิ่งสั้นยิ่งดี):
  Astro     ████████░░░░░░░░░░░░  92 tk  🥇
  Nuxt/Vue  █████████░░░░░░░░░░░  97 tk  🥈
  SvelteKit █████████░░░░░░░░░░░  98 tk  🥉
  Next.js   ██████████░░░░░░░░░░  118 tk
```

#### FE Recommendation

| สถานการณ์ | แนะนำ | เหตุผล |
|-----------|-------|--------|
| ประหยัด token สูงสุด | **Astro** | template สั้น, SSG default, island hydration |
| Content-heavy + interactive | **SvelteKit** | syntax กระชับมาก, reactivity ง่าย |
| Team คุ้นเคย Vue | **Nuxt** | SFC compact, ecosystem ดี |
| git-central standard | **Next.js** | ตาม convention, React ecosystem ใหญ่สุด |

---

### Database — 4 ตัวเลือก

> Benchmark: Order table เดียวกัน (schema + query)

| # | Database | ORM / Client | ~Tokens | vs SQLite | Token Rank |
|---|----------|-------------|--------:|----------:|:----------:|
| 1 | **SQLite** | better-sqlite3 / Drizzle | 90 | baseline | 🥇 ประหยัดสุด |
| 2 | **PostgreSQL** | TypeORM / Prisma / pg | 102 | +13% | 🥈 |
| 3 | **MongoDB** | Mongoose / native driver | 118 | +31% | 🥉 |
| 4 | **Supabase** | supabase-js (PG + Auth) | 128 | +42% | 4th |

#### เปรียบเทียบรอบด้าน

| เกณฑ์ | SQLite | PostgreSQL | MongoDB | Supabase |
|-------|:------:|:----------:|:-------:|:--------:|
| **Token cost** | 🟢 ต่ำสุด | 🟢 ต่ำ | 🟡 ปานกลาง | 🟡 ปานกลาง |
| **Setup** | 🟢 zero config | 🟡 ต้อง Docker | 🟡 ต้อง Docker | 🟢 cloud hosted |
| **Schema def** | 🟢 SQL สั้น | 🟢 SQL standard | 🟡 JSON schema verbose | 🟢 SQL + RLS |
| **Query syntax** | 🟢 SQL กระชับ | 🟢 SQL standard | 🟢 chaining สั้น | 🟡 JS builder verbose |
| **Scalability** | 🔴 single file | 🟢 production-grade | 🟢 horizontal scale | 🟢 managed PG |
| **Auth built-in** | ❌ | ❌ | ❌ | 🟢 auth + RLS |
| **Shadow MD compat** | 🟢 table notation ตรง | 🟢 table notation ตรง | 🟡 nested JSON | 🟡 client API verbose |

```
Token-per-table (ยิ่งสั้นยิ่งดี):
  SQLite     ████████░░░░░░░░░░░░   90 tk  🥇
  PostgreSQL █████████░░░░░░░░░░░  102 tk  🥈
  MongoDB    ██████████░░░░░░░░░░  118 tk  🥉
  Supabase   ███████████░░░░░░░░░  128 tk
```

#### DB Recommendation

| สถานการณ์ | แนะนำ | เหตุผล |
|-----------|-------|--------|
| ประหยัด token สูงสุด / MVP | **SQLite** | zero setup, SQL สั้น, ไม่ต้อง Docker |
| Production / git-central standard | **PostgreSQL** | reliable, SQL standard, TypeORM/Prisma |
| Flexible schema / document store | **MongoDB** | schema-less, horizontal scale |
| Full-stack + Auth ในตัว | **Supabase** | PG + Auth + RLS + Realtime ครบ |

#### DB Shadow Shorthand

```markdown
## DB Schema — shorthand

orders: id(uuid,pk) order_number(str,uniq) status(enum:PENDING|CONFIRMED|PICKING) total(dec) created_at(ts)
order_items: id(uuid,pk) order_id(fk→orders) product(str) qty(int) price(dec)
idx: orders(status), order_items(order_id)

## Queries
- list: SELECT * FROM orders WHERE status=? ORDER BY created_at DESC LIMIT ? OFFSET ?
- get: SELECT * FROM orders WHERE id=?
- create: INSERT INTO orders(...) VALUES(...) RETURNING *
```

> **~80 tokens** อธิบาย schema + index + queries ครบ — Claude แปลงเป็น migration/ORM ของ DB ที่เลือกได้ทันที

---

### Stack Combo — เลือก 3 ชั้นที่ดีที่สุด

| Combo | BE + FE + DB | Total tokens* | ประหยัด vs default | เหมาะกับ |
|:-----:|-------------|:-------------:|:------------------:|----------|
| 🥇 | **Python + Astro + SQLite** | 281 tk | **-39%** | MVP, prototype, POC |
| 🥈 | **Python + Svelte + SQLite** | 287 tk | **-37%** | Interactive app, quick start |
| 🥉 | **Python + Svelte + PG** | 299 tk | **-35%** | Full-stack production-lite |
| 4 | **TS + Svelte + PG** | 314 tk | -32% | Type-safe + compact syntax |
| ⭐ | **TS + Next.js + PG** | 334 tk | baseline | git-central standard |
| 🔒 | **TS + Next.js + Supabase** | 360 tk | +8% | Full-stack + auth built-in |

*\*tokens = controller (4 ep) + page (1 page) + schema + query — ยิ่งน้อยยิ่งดี*

#### Skip Combos — ใช้ได้ไม่ครบ 3 layer

| Combo | Stack | เหมาะกับ |
|-------|-------|----------|
| **BE + DB only** | `--be python --db pg --fe skip` | REST API, microservice, CLI tool |
| **FE only** | `--fe astro --be skip --db skip` | Static site, landing page, docs |
| **FE + DB** | `--fe next --db supabase --be skip` | JAMstack, serverless |
| **BE only** | `--be go --fe skip --db skip` | gRPC service, worker, queue consumer |

### Init Command

| คำสั่ง | ผลลัพธ์ |
|--------|---------|
| `"init myapp"` | interactive: เลือกทีละ step (skip ได้) |
| `"init myapp --be python --fe svelte --db pg"` | ครบ 3 layer |
| `"init myapp --be python --fe astro --db sqlite"` | 🥇 ประหยัด token สุด |
| `"init myapp --be go --fe skip --db pg"` | API-only, ไม่มี frontend |
| `"init myapp --fe next --db supabase --be skip"` | JAMstack, ไม่มี custom backend |
| `"init myapp --fe astro"` | FE only (BE + DB = skip) |

#### Init จะสร้างอะไรบ้าง?

สร้างเฉพาะ layer ที่เลือก — layer ที่ skip จะไม่สร้างไฟล์:

```
{project-name}/
├── CLAUDE.md                    ← auto-gen ตาม stack ที่เลือก
├── README.md                    ← copy จาก template
├── BACKEND.md                   ← (ถ้าเลือก BE) ปรับตามภาษา
├── FRONTEND.md                  ← (ถ้าเลือก FE) ปรับตามภาษา
├── DATABASE.md                  ← (ถ้าเลือก DB) schema patterns + migration guide
├── shadow/
│   ├── summary.md               ← initialized, stack info filled
│   ├── .stack                   ← config: เฉพาะ layer ที่เลือก
│   └── src/                     ← พร้อมเริ่ม design
└── src/                         ← พร้อมรับ implement
```

**ตัวอย่าง init ต่างกัน:**

```
# Full stack
init myapp --be python --fe svelte --db pg
→ สร้าง: BACKEND.md + FRONTEND.md + DATABASE.md + shadow/.stack

# API only (skip FE)
init myapp --be go --db pg
→ สร้าง: BACKEND.md + DATABASE.md + shadow/.stack (ไม่มี FRONTEND.md)

# Static site (skip BE + DB)
init myapp --fe astro
→ สร้าง: FRONTEND.md + shadow/.stack (ไม่มี BACKEND.md, DATABASE.md)
```

`shadow/.stack` เก็บ config สั้นๆ เพื่อให้ Claude รู้ stack ที่ใช้:

```
be:python:fastapi
fe:svelte:sveltekit
db:pg:postgresql
notation:shorthand+table
created:2026-03-08
```

Skip layer จะไม่ปรากฏใน `.stack`:

```
# FE only
fe:astro:astro
notation:shorthand+table
created:2026-03-08
```

---

## ทำไมต้อง Shadow MD?

| ปัญหา | Shadow MD แก้ยังไง |
|-------|-------------------|
| Claude ใช้ token เยอะในการเขียนโค้ดยาว | ออกแบบใน MD สั้นกว่า 3-5x → ประหยัด token |
| แก้โค้ดแล้วลืม context เดิม | Shadow MD เก็บ design intent ถาวร |
| ต้องอ่านไฟล์ใหญ่ทุกรอบ | อ่าน MD สรุปได้เร็วกว่า |
| Refactor แล้วหลุด structure | MD เป็น source of truth ของโครงสร้าง |

## โครงสร้าง

```
new-project/
├── README.md                          ← คุณอยู่ที่นี่
├── .env.example                       ← 📦 env template (commit เสมอ)
├── .env                               ← 🚫 gitignored (ค่าจริง local)
├── shadow/                            ← 🔮 Shadow MD (design layer)
│   ├── summary.md                     ← 📊 Dashboard สรุปสถานะงานทั้งหมด
│   └── src/
│       └── [practice]/                ← จัดกลุ่มตามวัตถุประสงค์
│           ├── create_order.biz.md         ← 📋 T1: business why + AC
│           ├── create_order.spec.md        ← 📐 T2: design decisions
│           ├── create_order.api.md         ← 🔌 T2: API contract
│           ├── create_order.db.md          ← 🗄️ T2: schema + queries
│           ├── create_order.ui.md          ← 🎨 T2: UI states + layout
│           ├── create_order.js.md          ← 🔧 T1: function logic
│           └── create_order.test.md        ← 🧪 T1: unit test cases
│
├── k8s/                               ← ☸ Kubernetes manifests
│   ├── configmap.yaml                 ← non-sensitive config
│   └── secret.yaml                    ← sensitive values (sealed)
│
└── src/                               ← 💎 Production Code (implement layer)
    ├── migrations/                    ← 🗃️ schema changes (UP + DOWN)
    ├── seeds/                         ← 🌱 seed data
    └── [practice]/
        ├── order.js                   ← transformed จาก shadow
        ├── order.test.js              ← transformed จาก .test.md
        └── order.migration.sql        ← transformed จาก .db.md
```

### Shadow SDLC System — ทุก Function มีไฟล์คู่ครบ Lifecycle

```
  SDLC Flow (เขียนตามลำดับ):

  📋 biz.md     ทำไมต้องมี? (WHY)
      ↓
  📐 spec.md    ออกแบบยังไง? (DESIGN)
      ↓
  🔌 api.md     FE↔BE ตกลง contract (CONTRACT)
      ↓  ↘
  🗄️ db.md      🎨 ui.md
  schema+query   UI states+layout
      ↓           ↓
  🔧 js.md      implement (WHAT)
      ↓
  🧪 test.md    พิสูจน์ว่าถูก (PROOF)
```

### 7 Shadow File Types

| # | File | Icon | SDLC Phase | คำถามที่ตอบ | Tier |
|---|------|------|------------|------------|:----:|
| 1 | `.biz.md` | 📋 | Requirements | ทำไมต้องมี? ใครใช้? AC คืออะไร? | **T1** |
| 2 | `.spec.md` | 📐 | Design | ออกแบบยังไง? เลือก approach ไหน? trade-offs? | **T2** |
| 3 | `.api.md` | 🔌 | Contract | FE↔BE ส่งอะไร? request/response format? | **T2** |
| 4 | `.db.md` | 🗄️ | Data | schema อะไร? query อะไร? index อะไร? | **T2** |
| 5 | `.ui.md` | 🎨 | UI/UX | หน้าตาเป็นยังไง? states มีอะไร? interactions? | **T2** |
| 6 | `.js.md` | 🔧 | Implementation | โค้ดทำอะไร? logic flow? | **T1** |
| 7 | `.test.md` | 🧪 | Testing | ทดสอบอะไร? edge cases? AC ครบไหม? | **T1** |

### Tier System — ไม่ต้องสร้างทุกไฟล์ทุกครั้ง

```
┌─────────────────────────────────────────────────────────────┐
│  Tier 1 (T1) — บังคับทุก function                           │
│  📋 .biz.md  +  🔧 .js.md  +  🧪 .test.md                  │
│  ~290 tokens (biz:80 + js:150 + test:60)                    │
├─────────────────────────────────────────────────────────────┤
│  Tier 2 (T2) — เพิ่มตามความจำเป็น                           │
│  📐 .spec.md   → เมื่อ design ซับซ้อน, มี trade-offs        │
│  🔌 .api.md    → เมื่อ FE+BE ทำพร้อมกัน                    │
│  🗄️ .db.md     → เมื่อมี schema/migration                   │
│  🎨 .ui.md     → เมื่อมี FE component                       │
│  ~80 tokens ต่อไฟล์                                          │
└─────────────────────────────────────────────────────────────┘
```

| ประเภทงาน | T1 (บังคับ) | + T2 (แนะนำ) |
|-----------|:-----------:|:-------------:|
| **Utility function** | biz + js + test | — |
| **BE endpoint** | biz + js + test | + spec + api + db |
| **FE page** | biz + js + test | + api + ui |
| **Full-stack feature** | biz + js + test | + spec + api + db + ui (ครบ 7) |
| **DB migration only** | biz + js + test | + db |
| **UI component only** | biz + js + test | + ui |

### Shadow SDLC Token Economy

```
Utility function (T1 only):
  📋 biz ~80 + 🔧 js ~150 + 🧪 test ~60 = 290 tokens

BE endpoint (T1 + spec,api,db):
  T1: 290 + 📐 spec ~80 + 🔌 api ~80 + 🗄️ db ~80 = 530 tokens

Full-stack feature (all 7):
  T1: 290 + T2: 📐80 + 🔌80 + 🗄️80 + 🎨80 = 610 tokens

vs Traditional (อ่านโค้ดจริง):
  BE code ~800 + FE code ~600 + test ~400 + schema ~200 = 2,000 tokens

Shadow SDLC ประหยัด 610 vs 2,000 = -70%
```

### Naming Convention

```
Shadow (SDLC — 7 types):
  shadow/src/{practice}/{action}_{name}.biz.md     ← T1: business
  shadow/src/{practice}/{action}_{name}.spec.md    ← T2: design
  shadow/src/{practice}/{action}_{name}.api.md     ← T2: API contract
  shadow/src/{practice}/{action}_{name}.db.md      ← T2: database
  shadow/src/{practice}/{action}_{name}.ui.md      ← T2: UI/UX
  shadow/src/{practice}/{action}_{name}.js.md      ← T1: function
  shadow/src/{practice}/{action}_{name}.test.md    ← T1: unit test

Production:
  src/{practice}/{name}.js              ← code
  src/{practice}/{name}.test.js         ← test
  src/{practice}/{name}.migration.sql   ← migration (from .db.md)
```

| ส่วน | คำอธิบาย | ตัวอย่าง |
|------|----------|----------|
| `{practice}` | วัตถุประสงค์/กลุ่มงาน | `orders`, `auth`, `utils` |
| `{action}` | สิ่งที่ทำ (verb) | `create`, `validate`, `calculate` |
| `{name}` | ชื่อ resource | `order`, `input`, `sla` |

## Workflow

```
  ┌──────────────────────────────────────────────────────────────┐
  │  Shadow SDLC (design layer)                                  │
  │  📋biz → 📐spec → 🔌api → 🗄️db + 🎨ui → 🔧js → 🧪test    │
  └───────────────────────┬──────────────────────────────────────┘
                          │ สั่ง implement
                          ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Production (implement layer)                                │
  │  src/{name}.js + src/{name}.test.js + migration.sql          │
  └───────────────────────┬──────────────────────────────────────┘
                          │ sync กลับเมื่อแก้บัค/อัพเดท
                          ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Shadow SDLC อัพเดทตาม (ไม่ลบ!)                              │
  └──────────────────────────────────────────────────────────────┘
```

### Phase 1: Business + Design (Shadow SDLC)

เขียน shadow ตามลำดับ SDLC — ใช้ shorthand ประหยัด token:

```
Claude: 📋 biz.md   → ทำไมต้องมี? AC คืออะไร?          (~80 tk)
        📐 spec.md  → design decisions, error strategy  (~70 tk)
        🔌 api.md   → FE↔BE contract                    (~90 tk)
        🗄️ db.md    → schema, queries, indexes           (~100 tk)
        🎨 ui.md    → layout, states, interactions       (~90 tk)
        🔧 js.md    → function logic, deps               (~150 tk)
        🧪 test.md  → test cases, AC mapping             (~60 tk)
        ────────────────────────────────────────────
        Total design: ~640 tokens (full-stack feature)
```

### Phase 2: Implement (Transform)

เมื่อพร้อม สั่ง implement → Claude อ่าน shadow ทั้งชุด → สร้างโค้ดจริง:

```
Claude: อ่าน shadow ทั้ง 7 ไฟล์ (~640 tokens)
        → สร้าง src/orders/order.js          (from js.md + spec.md)
        → สร้าง src/orders/order.test.js     (from test.md)
        → สร้าง src/orders/order.migration.sql (from db.md)
        → Shadow MD ยังอยู่เหมือนเดิม (ไม่ลบ!)
```

### Phase 3: Sync (Update/Bugfix)

เมื่อแก้บัคหรืออัพเดทไฟล์จริง → อัพเดท Shadow MD ที่เกี่ยวข้อง:

```
Claude: แก้บัคใน src/orders/order.js
        → อัพเดท shadow create_order.js.md  (logic changed)
        → เพิ่ม test case ใน create_order.test.md (regression test)
        → อัพเดท create_order.biz.md ถ้า AC เปลี่ยน
        → Shadow ทุกไฟล์ต้อง relate กันเสมอ
```

## Shadow Summary (`shadow/summary.md`)

**ไฟล์ summary.md คือ dashboard กลาง** — Claude อ่านไฟล์เดียวนี้ก็รู้สถานะทั้ง project โดยไม่ต้อง scan ทุกไฟล์

### Status ทั้งหมด

| Status | Icon | ความหมาย | ใช้เมื่อ |
|--------|------|----------|---------|
| `draft` | ⬜ | ร่างแรก ยังไม่ครบ | เพิ่งเริ่มออกแบบ MD, ยังขาด logic/deps |
| `ready` | 🟡 | ออกแบบเสร็จ พร้อม implement | MD สมบูรณ์แล้ว รอคำสั่ง implement |
| `inprogress` | 🔵 | กำลัง implement อยู่ | Claude กำลังแปลง MD → โค้ดจริง |
| `done` | 🟢 | implement เสร็จ + ทดสอบผ่าน | ไฟล์จริงทำงานได้ถูกต้อง |
| `hold` | 🟠 | พักไว้ก่อน | รอ dependency / ต้อง discuss / priority ต่ำ |
| `action` | 🔴 | ต้องทำอะไรบางอย่าง | มีบัค, ต้องแก้, ต้อง sync |

### Lifecycle Flow

```
  ⬜ draft → 🟡 ready → 🔵 inprogress → 🟢 done
                  ↓                         ↓
                🟠 hold                   🔴 action (bugfix/update)
                  ↓                         ↓
                🟡 ready ←─────────────── 🟢 done (after fix)
```

### Summary Rules

1. **Claude ต้องอัพเดท summary.md ทุกครั้ง** ที่สร้าง/แก้ไข/implement shadow MD
2. **อ่าน summary.md ก่อนเสมอ** เมื่อเริ่ม session ใหม่ — ใช้แทน scan ทั้ง folder
3. **Summary คือ single read** — ประหยัด token มากกว่าอ่านทีละไฟล์

### Token Saving จาก Summary

```
ไม่มี summary:
  scan 10 shadow files × ~150 tokens = 1,500 tokens

มี summary:
  อ่าน summary.md 1 ไฟล์ = ~200 tokens (ประหยัด 87%)
```

---

## Shadow MD File Format

### 1. Function Shadow (`.js.md`) — what

```markdown
# {action}_{name}.js

> สรุปสั้นๆ ว่าไฟล์นี้ทำอะไร

## Status: draft | ready | inprogress | done | hold | action

## Exports

| Function | Params | Return | Description |
|----------|--------|--------|-------------|
| `createOrder` | `(dto: CreateOrderDto)` | `Promise<Order>` | สร้าง order ใหม่ |

## Dependencies

- `../utils/validate` → `validateInput()`
- `../../lib/db` → `query()`

## Logic Flow

1. Validate input ด้วย `validateInput(dto)`
2. Generate order ID
3. Insert to database
4. Return created order

## Pseudo Code

​```js
export async function createOrder(dto) {
  // validate
  // generate id
  // insert db
  // return order
}
​```

## Notes

- ต้อง handle duplicate order ID
- SLA คำนวณเป็นวินาที (ไม่ใช่นาที)
```

### 2. Test Shadow (`.test.md`) — proof 🧪

```markdown
# {action}_{name}.test

> Unit test สำหรับ {action}_{name}.js
> คู่กับ: {action}_{name}.js.md

## Status: draft | ready | inprogress | done | hold | action

## Test Target
- file: `{action}_{name}.js.md`
- functions: createOrder

## Cases

| # | Case | Input | Expected | Type |
|---|------|-------|----------|------|
| 1 | สร้าง order สำเร็จ | valid dto | Order object | happy |
| 2 | orderNumber ซ้ำ | dup orderNumber | throw DuplicateError | error |
| 3 | items ว่าง | dto.items=[] | throw ValidationError | error |
| 4 | total ติดลบ | dto.total=-1 | throw ValidationError | edge |
| 5 | orderNumber ยาวเกิน | 500 chars | throw ValidationError | edge |

## Mocks

- `OrderRepository.save()` → return mock Order
- `OrderRepository.findOne()` → return null (ไม่ซ้ำ)
- `OrderRepository.findOne()` → return existing (ซ้ำ, case #2)

## Setup / Teardown

- beforeEach: reset mock repo
- afterEach: —

## Coverage Target
- statements: 90%+
- branches: ทุก if/else ในฟังก์ชัน
```

#### Test Shorthand (ประหยัด token)

```markdown
## Tests — shorthand

createOrder:
  ✅ valid dto → Order created
  ❌ dup orderNumber → DuplicateError
  ❌ items=[] → ValidationError
  ❌ total<0 → ValidationError
  ❌ orderNumber>500chars → ValidationError
  mock: repo.save→Order, repo.findOne→null|existing
```

> **~60 tokens** อธิบาย 5 test cases + mocks — Claude implement เป็น test file เต็มได้ทันที

### 3. Business Shadow (`.biz.md`) — why 📋

```markdown
# {action}_{name}.biz

> Business context สำหรับ {action}_{name}.js
> คู่กับ: {action}_{name}.js.md

## Status: draft | ready | inprogress | done | hold | action

## Business Purpose
ทำไมต้องมี function นี้? ตอบโจทย์อะไรของธุรกิจ?

- ลูกค้าสั่งของผ่าน marketplace → ระบบต้องสร้าง order ในระบบ OMS
- เป็นจุดเริ่มต้นของ order lifecycle: PENDING → CONFIRMED → ...

## User Story
> As a **marketplace adapter**,
> I want to **create an order in OMS**,
> so that **the operations team can process it**.

## Acceptance Criteria

| # | Criteria | Verify |
|---|----------|--------|
| AC1 | Order ต้องมี orderNumber unique | test case #2 |
| AC2 | Order ต้องมีอย่างน้อย 1 item | test case #3 |
| AC3 | Total ต้อง > 0 | test case #4 |
| AC4 | สร้างแล้ว status = PENDING เสมอ | test case #1 |
| AC5 | createdAt ต้องเป็น UTC | check entity default |

## Business Rules

- orderNumber format: `{marketplace}-{date}-{seq}` (e.g., GRAB-20260308-001)
- SLA: ต้อง confirm ภายใน 300 seconds (field ชื่อ target_minutes แต่เป็น seconds!)
- ถ้า orderNumber ซ้ำ → reject ไม่สร้างใหม่ (marketplace อาจส่ง retry)

## Related
- upstream: marketplace adapter → Kafka → consumer → **this function**
- downstream: order → status transition → notification
- docs: `knowledge/DOMAIN.md` → Order terminology
```

#### Business Shorthand (ประหยัด token)

```markdown
## Biz — shorthand

why: marketplace สร้าง order ใน OMS → ops team process
story: adapter → create order → ops can process
rules:
  - orderNumber unique, format: {marketplace}-{date}-{seq}
  - items >= 1, total > 0
  - status ขึ้นต้นด้วย PENDING เสมอ
  - SLA: confirm ใน 300s (ชื่อ field target_minutes แต่เป็น seconds!)
  - dup orderNumber → reject (marketplace retry)
AC→test: AC1→#2, AC2→#3, AC3→#4, AC4→#1
```

> **~80 tokens** — Claude เข้าใจ business context + รู้ว่า AC ไหนทดสอบด้วย test case ไหน

### 4. Design Spec Shadow (`.spec.md`) — design 📐

```markdown
# {action}_{name}.spec

> Design decisions สำหรับ {action}_{name}
> คู่กับ: .biz.md → .js.md

## Status: ready

## Design Decisions

| # | Decision | Chosen | Rejected | Why |
|---|----------|--------|----------|-----|
| D1 | Order ID format | UUID v4 | auto-increment | ไม่ expose sequence |
| D2 | Dup check | DB unique constraint | app-level check | atomicity |
| D3 | Status transition | state machine pattern | if-else chain | maintainable |

## Architecture

service → repo pattern
  OrderController → OrderService → OrderRepository → PostgreSQL
  validate ที่ service layer, ไม่ใช่ controller

## Error Strategy

| Error | Code | HTTP | Handling |
|-------|------|------|----------|
| dup orderNumber | ERR_DUP_ORDER | 409 | return existing order id |
| invalid status transition | ERR_INVALID_TRANSITION | 422 | return current + allowed |
| order not found | ERR_NOT_FOUND | 404 | — |

## Constraints / Assumptions
- Max 1000 orders/min throughput
- orderNumber immutable after creation
- soft delete only (isActive flag)
```

#### Spec Shorthand

```markdown
## Spec — shorthand

decisions:
  D1: UUID v4 (ไม่ expose sequence) over auto-increment
  D2: DB unique constraint (atomicity) over app-level check
  D3: state machine (maintainable) over if-else
arch: controller→service→repo→pg, validate@service
errors: DUP_ORDER:409, INVALID_TRANSITION:422, NOT_FOUND:404
constraints: 1000 orders/min, orderNumber immutable, soft delete
```

> **~70 tokens** — Claude รู้ทันทีว่า design decisions เป็นอะไร ไม่ต้องตัดสินใจเอง

### 5. API Contract Shadow (`.api.md`) — contract 🔌

```markdown
# {action}_{name}.api

> API contract ระหว่าง FE ↔ BE
> คู่กับ: .js.md (BE) + .ui.md (FE)

## Status: ready

## Endpoints

### POST /orders

Request:
| Field | Type | Required | Note |
|-------|------|:--------:|------|
| orderNumber | string | ✅ | unique, format: {marketplace}-{date}-{seq} |
| items | OrderItem[] | ✅ | min 1 |
| items[].productName | string | ✅ | |
| items[].qty | int | ✅ | > 0 |
| items[].price | decimal | ✅ | > 0 |
| totalAmount | decimal | ✅ | > 0 |

Response 201:
| Field | Type | Note |
|-------|------|------|
| data.id | uuid | created order id |
| data.orderNumber | string | echo back |
| data.status | string | always "PENDING" |
| data.createdAt | ISO8601 | UTC |
| successful | boolean | true |
| requestId | string | tracking |

Error 409 (dup):
  { errorCode: "ERR_DUP_ORDER", successful: false, data: { existingId } }

Error 422 (validation):
  { errorCode: "ERR_VALIDATION", successful: false, data: { fields: [...] } }
```

#### API Shorthand

```markdown
## API — shorthand

POST /orders
  req: orderNumber(str,req,uniq) items(OrderItem[],min:1) total(dec,>0)
  res201: {id,orderNumber,status:"PENDING",createdAt} + ApiResponse
  err409: ERR_DUP_ORDER + existingId
  err422: ERR_VALIDATION + fields[]

GET /orders?status={s}&page={n}&limit={n}
  res200: Order[] + pagination{total,page,limit}

GET /orders/:id
  res200: Order
  err404: ERR_NOT_FOUND
```

> **~90 tokens** — FE อ่าน api.md แล้วรู้ทันทีว่า BE ส่งอะไรมา ไม่ต้องเสีย token ไปอ่าน controller จริง

### 6. Database Shadow (`.db.md`) — data 🗄️

```markdown
# {action}_{name}.db

> Schema + queries สำหรับ {action}_{name}
> คู่กับ: .js.md (repo layer) + .spec.md (design)

## Status: ready

## Tables

### orders
| Column | Type | Constraint | Default | Note |
|--------|------|-----------|---------|------|
| id | uuid | PK | gen_random_uuid() | |
| order_number | varchar(50) | UNIQUE, NOT NULL | | format: MKT-DATE-SEQ |
| status | varchar(20) | NOT NULL | 'PENDING' | enum in app |
| total_amount | decimal(12,2) | NOT NULL | | |
| is_active | boolean | NOT NULL | true | soft delete |
| created_at | timestamptz | | NOW() | UTC |
| updated_at | timestamptz | | NOW() | UTC |

### order_items
| Column | Type | Constraint | Default | Note |
|--------|------|-----------|---------|------|
| id | uuid | PK | gen_random_uuid() | |
| order_id | uuid | FK→orders | | CASCADE delete |
| product_name | varchar(200) | NOT NULL | | |
| qty | int | NOT NULL | | > 0 |
| price | decimal(12,2) | NOT NULL | | > 0 |

## Indexes
- orders(status) — filter by status
- orders(created_at DESC) — sort by date
- order_items(order_id) — join

## Key Queries
- list: SELECT * FROM orders WHERE status=$1 AND is_active=true ORDER BY created_at DESC LIMIT $2 OFFSET $3
- get: SELECT o.*, json_agg(oi.*) as items FROM orders o LEFT JOIN order_items oi ON oi.order_id=o.id WHERE o.id=$1 GROUP BY o.id
- create: INSERT INTO orders(...) VALUES(...) RETURNING *
- soft_delete: UPDATE orders SET is_active=false, updated_at=NOW() WHERE id=$1

## Migration Note
- SLA fields: target_minutes / elapsed_minutes เก็บเป็น seconds! (legacy naming)
```

#### DB Shorthand

```markdown
## DB — shorthand

orders: id(uuid,pk) order_number(str50,uniq) status(str20,def:PENDING) total(dec12.2) is_active(bool,def:true) created_at(tstz) updated_at(tstz)
order_items: id(uuid,pk) order_id(fk→orders,cascade) product_name(str200) qty(int,>0) price(dec12.2)
idx: orders(status), orders(created_at DESC), order_items(order_id)
queries: list(status,paginate), get(id+items:json_agg), create(returning*), soft_delete(is_active=false)
```

> **~100 tokens** — Claude สร้าง migration, entity, repository ได้ครบจาก 4 บรรทัด

### 7. UI Shadow (`.ui.md`) — visual 🎨

```markdown
# {action}_{name}.ui

> UI design สำหรับ {action}_{name}
> คู่กับ: .api.md (data source) + .biz.md (requirements)

## Status: ready

## Page: /orders (Order List)

### Layout
```
┌─ Header ─────────────────────────────────────┐
│ [breadcrumb: Home > Orders]    [user-menu ▼] │
├─ Filters ────────────────────────────────────┤
│ [Status ▼] [Date range 📅] [Search 🔍____]  │
├─ Table ──────────────────────────────────────┤
│ □ | Order#     | Status    | Total  | Date   │
│ □ | GRAB-001   | 🟡PENDING | ฿1,200 | 08 Mar │
│ □ | GRAB-002   | 🟢DELIVER | ฿850   | 08 Mar │
│ □ | SHOP-003   | 🔴CANCEL  | ฿2,100 | 07 Mar │
├─ Pagination ─────────────────────────────────┤
│ Showing 1-10 of 156        [< 1 2 3 ... >]  │
└──────────────────────────────────────────────┘
```

### UI States

| State | Condition | Display |
|-------|-----------|---------|
| loading | fetching data | skeleton table (5 rows) |
| empty | orders.length === 0 | "ไม่พบ order" + illustration |
| error | API error | error banner + retry button |
| data | orders loaded | table + pagination |
| filtered | status/date selected | table filtered + "clear filters" link |

### Interactions

| Action | Trigger | Result |
|--------|---------|--------|
| filter by status | select dropdown | re-fetch with ?status= |
| search | type + debounce 300ms | re-fetch with ?search= |
| sort column | click header | toggle ASC/DESC |
| select row | checkbox | enable bulk actions bar |
| click order# | click link | navigate to /orders/:id |

### Components → Mapping to .api.md
- OrderTable: data from `GET /orders` → api.md
- StatusBadge: uses status field from response
- Pagination: uses pagination meta from response
```

#### UI Shorthand

```markdown
## UI — shorthand

page: /orders
layout: Header[breadcrumb,user-menu] + Filters[status:select,date:range,search:input] + Table + Pagination
table-cols: □|orderNumber(link→detail)|status(badge)|total(฿)|date
states: loading(skeleton5), empty(illustration), error(banner+retry), data(table), filtered(+clear)
interactions: filter→refetch, search(debounce300)→refetch, sort(click-header), select(checkbox→bulk), click-order→/orders/:id
components→api: Table←GET/orders, Badge←status, Pagination←meta
```

> **~90 tokens** — Claude เห็น layout, states, interactions ครบ สร้าง components ได้ทันทีโดยไม่ต้องถามกลับ

### Full SDLC Relationship

```
  📋 biz.md (WHY)
    │  AC1: orderNumber unique
    │  AC2: items >= 1
    │
    ├──→ 📐 spec.md (DESIGN)
    │     D1: UUID v4
    │     D2: DB unique constraint
    │
    ├──→ 🔌 api.md (CONTRACT)
    │     POST /orders req/res
    │     Error codes
    │     │
    │     ├──→ 🗄️ db.md (DATA)         ←── schema จาก spec decisions
    │     │     orders table + indexes
    │     │     queries for repo layer
    │     │
    │     └──→ 🎨 ui.md (VISUAL)        ←── data จาก api contract
    │           layout + states
    │           interactions
    │
    ├──→ 🔧 js.md (WHAT)               ←── ใช้ decisions จาก spec
    │     controller → service → repo      ใช้ schema จาก db
    │                                      ใช้ contract จาก api
    │
    └──→ 🧪 test.md (PROOF)            ←── พิสูจน์ AC จาก biz
          AC1 → test #2 (dup)              ใช้ states จาก ui
          AC2 → test #3 (empty items)
```

> **ทุก shadow file เชื่อมกัน — biz.md เป็นต้นทาง, test.md เป็นปลายทาง ทุก AC ต้อง trace ได้ครบ**

## Command Reference

### Quick Reference

| คำสั่ง | Phase | Token Cost |
|--------|:-----:|:----------:|
| `prime` | — | ~200 tk |
| `init` | setup | ~300 tk |
| `init-reverse` | setup | ~500-2000 tk |
| `shadow` | design | ~290-640 tk |
| `discussion` | design | ~100 tk |
| `implement` | build | ~800-3000 tk |
| `chore` | maintain | ~200-500 tk |
| `verify` | QA | ~150 tk |
| `knowledge` | learn | ~100 tk |
| `status` | monitor | ~200 tk |
| `sync` | maintain | ~200-400 tk |

---

### 🟢 `prime` — โหลด Context เข้า Session

**ใช้เมื่อ:** เริ่ม session ใหม่ ต้องการให้ Claude เข้าใจ project ทันที

```
"prime"
"prime orders"          ← prime เฉพาะ practice
```

**Claude จะทำ:**
1. อ่าน `shadow/summary.md` (~200 tk)
2. อ่าน `shadow/.stack` (~15 tk)
3. สรุปสถานะ project ให้

**ทำไมต้องมี:** session ใหม่ Claude ไม่รู้อะไรเลย prime ใช้ ~215 tokens ให้ Claude เข้าใจทั้ง project แทนที่จะอ่านโค้ดทีละไฟล์ (~2,000+ tokens)

---

### 🟢 `init` — สร้าง Project ใหม่

**ใช้เมื่อ:** เริ่ม project จากศูนย์

```
"init {name}"                                        ← interactive
"init {name} --be python --fe svelte --db pg"        ← ระบุครบ
"init {name} --be python --db sqlite"                ← skip FE
"init {name} --fe astro"                             ← skip BE + DB
```

**Claude จะทำ:**
1. สร้าง directory structure
2. สร้าง `CLAUDE.md` ตาม stack
3. สร้าง `BACKEND.md` / `FRONTEND.md` / `DATABASE.md` (เฉพาะที่เลือก)
4. สร้าง `shadow/summary.md` + `shadow/.stack`
5. อัพเดท summary: project initialized

---

### 🔵 `init-reverse` — Scan Codebase ที่มีอยู่แล้ว → สร้าง Shadow

**ใช้เมื่อ:** project develop ไปแล้ว ต้องการสร้าง shadow ย้อนหลังก่อน dev ต่อ

```
"init-reverse"                           ← scan ทั้ง project
"init-reverse orders"                    ← scan เฉพาะ practice
"init-reverse --depth t1"                ← สร้างแค่ T1 (biz+js+test)
"init-reverse --depth full"             ← สร้างครบ 7 files
```

**Claude จะทำ:**
1. Scan `src/` หา files ทั้งหมด
2. สำหรับแต่ละไฟล์/module:
   - อ่านโค้ด → สร้าง `.js.md` (reverse-engineer logic)
   - วิเคราะห์ function → สร้าง `.test.md` (existing tests + missing cases)
   - สรุป business context → สร้าง `.biz.md` (infer from code + comments)
   - (ถ้า --depth full) สร้าง `.spec.md`, `.api.md`, `.db.md`, `.ui.md`
3. สร้าง `shadow/summary.md` สรุปทั้งหมด
4. สร้าง `shadow/.stack` detect จาก package.json / config

**Token Cost:**
```
init-reverse (small project, 5 files):
  อ่าน 5 files × ~300 tk = 1,500 tk
  สร้าง shadow 5 × T1(~290 tk) = 1,450 tk
  Total: ~3,000 tk (ครั้งเดียว)

After init-reverse (ทุก session ถัดไป):
  prime → อ่าน summary ~200 tk (ประหยัด 93%)
```

**ตัวอย่าง output:**
```
🔍 Scanning src/...
  Found: 12 files across 3 practices (orders, auth, utils)

📋 Generating shadows...
  orders/  → create_order (3 endpoints, 2 entities)
            → validate_input (1 util)
  auth/    → login_user (2 endpoints)
            → hash_password (1 util)
  utils/   → format_date (1 util)
            → calculate_sla (1 util)

📊 Summary:
  Created: 18 shadow files (6 features × T1)
  Status: all marked 🟢 done (existing code)
  Missing tests detected: 3 functions → marked 🔴 action
```

---

### 🟡 `shadow` — ออกแบบ Feature ใหม่

**ใช้เมื่อ:** จะสร้าง function/feature ใหม่

```
"shadow {practice}/{action}_{name}"                   ← T1 (biz+js+test)
"shadow {practice}/{action}_{name} --full"            ← ครบ 7 ไฟล์
"shadow {practice}/{action}_{name} --t2 api,db"       ← T1 + เฉพาะ T2 ที่ระบุ
"shadow {practice}/{action}_{name} --t2 ui,api"       ← T1 + ui + api
```

**Claude จะทำ:**
1. สร้าง `.biz.md` ก่อน (ถาม business context ถ้าไม่รู้)
2. สร้าง T2 files ตามที่ระบุ (spec, api, db, ui)
3. สร้าง `.js.md` (logic จาก biz + spec + db)
4. สร้าง `.test.md` (cases จาก biz AC + js logic)
5. อัพเดท `summary.md`

---

### 💬 `discussion` — คุยออกแบบก่อน Shadow

**ใช้เมื่อ:** ยังไม่แน่ใจ design, ต้องการคุยก่อนสร้าง shadow

```
"discussion {topic}"
"discussion ควรใช้ state machine หรือ if-else สำหรับ order status?"
"discussion FE ควร SSR หรือ CSR สำหรับ order list?"
```

**Claude จะทำ:**
1. วิเคราะห์ options + trade-offs
2. เสนอ recommendation พร้อมเหตุผล
3. **ไม่สร้าง/แก้ไฟล์ใดๆ** — คุยอย่างเดียว
4. บันทึกสรุป discussion ไว้ใน `shadow/discussions/` (optional)

**ทำไมต้องมี:** ประหยัด token มาก — คุย 1 รอบ (~100 tk) ดีกว่าสร้าง shadow ผิด แล้วต้องสร้างใหม่ (~600 tk ทิ้ง)

---

### 🔨 `implement` — Transform Shadow → Production Code

**ใช้เมื่อ:** shadow พร้อมแล้ว (status: 🟡 ready) ต้องการสร้างโค้ดจริง

```
"implement {practice}/{name}"                    ← implement 1 feature
"implement {practice}"                           ← implement ทั้ง practice
"implement all"                                  ← implement ทุก ready shadows
"implement {practice}/{name} --test-only"        ← สร้างแค่ test file
"implement {practice}/{name} --db-only"          ← สร้างแค่ migration
```

**Claude จะทำ:**
1. อ่าน shadow ทั้งชุดของ feature นั้น
2. ตรวจ dependencies → implement deps ก่อน (ถ้ายังไม่มี)
3. สร้างไฟล์จริงใน `src/`
4. สร้าง test file ใน `src/`
5. สร้าง migration file (ถ้ามี .db.md)
6. อัพเดท shadow status: 🟡→🔵→🟢
7. อัพเดท `summary.md`

---

### 🔧 `chore` — งานบำรุงรักษา

**ใช้เมื่อ:** แก้บัค, refactor, update dependency, small fix

```
"chore fix {path} {description}"            ← แก้บัค
"chore refactor {path}"                     ← refactor
"chore update-deps {practice}"              ← update dependencies
"chore cleanup {practice}"                  ← ลบ dead code
```

**Claude จะทำ:**
1. อ่าน shadow ของ feature ที่เกี่ยวข้อง (ไม่อ่านโค้ดจริงก่อน)
2. ทำ chore ที่ระบุ
3. **sync shadow ทุกไฟล์ที่เกี่ยวข้อง:**
   - แก้บัค → อัพเดท .js.md + เพิ่ม regression test ใน .test.md
   - refactor → อัพเดท .js.md + .spec.md (ถ้า design เปลี่ยน)
   - update-deps → อัพเดท .js.md deps section
4. อัพเดท `summary.md`

---

### ✅ `verify` — ตรวจสอบ SDLC Completeness

**ใช้เมื่อ:** ก่อน implement หรือ review ว่า shadow ครบถ้วน

```
"verify {practice}/{name}"              ← ตรวจ 1 feature
"verify {practice}"                     ← ตรวจทั้ง practice
"verify all"                            ← ตรวจทั้ง project
```

**Claude จะทำ:**
1. ตรวจ T1 ครบ: biz + js + test มีทุก feature?
2. ตรวจ AC↔Test: ทุก AC ใน biz.md มี test case mapping?
3. ตรวจ T2 consistency:
   - api.md ↔ js.md endpoints ตรงกัน?
   - db.md ↔ js.md entity fields ตรงกัน?
   - ui.md ↔ api.md response fields ตรงกัน?
   - spec.md decisions ↔ js.md implementation สอดคล้อง?
4. รายงาน: ✅ pass / ❌ gaps found

**ตัวอย่าง output:**
```
✅ create_order — SDLC complete
  T1: biz✅ js✅ test✅
  T2: spec✅ api✅ db✅ ui✅
  AC mapping: 5/5 ✅
  API↔UI sync: ✅

❌ validate_input — gaps found
  T1: biz✅ js✅ test❌ (missing edge case: empty string)
  AC mapping: 2/3 ⚠️ (AC3 has no test)
```

---

### 📚 `knowledge` — ค้นหา/เรียนรู้จาก Shadow

**ใช้เมื่อ:** ต้องการเข้าใจ feature ที่มีอยู่โดยไม่อ่านโค้ดจริง

```
"knowledge {query}"
"knowledge order lifecycle ทำงานยังไง?"
"knowledge ตอนนี้มี API อะไรบ้าง?"
"knowledge auth flow เป็นยังไง?"
```

**Claude จะทำ:**
1. อ่าน `summary.md` → หา feature ที่เกี่ยวข้อง
2. อ่าน shadow files ที่เกี่ยวข้อง (biz + api + spec)
3. ตอบคำถามจาก shadow **โดยไม่อ่านโค้ดจริง**

**Token cost:** ~100-300 tk vs อ่านโค้ดจริง ~1,000-3,000 tk

---

### 📊 `status` — ดูสถานะ Project

**ใช้เมื่อ:** ต้องการเห็นภาพรวม

```
"status"                       ← summary ทั้ง project
"status {practice}"            ← เฉพาะ practice
"status --actions"             ← เฉพาะ 🔴 action items
"status --ready"               ← เฉพาะ 🟡 ready (พร้อม implement)
```

**Claude จะทำ:**
1. อ่าน `summary.md` (1 read, ~200 tk)
2. แสดงผลตาม filter

---

### 🔄 `sync` — ซิงค์ Shadow ↔ Production

**ใช้เมื่อ:** โค้ดจริงถูกแก้โดยตรง (ไม่ผ่าน shadow flow) ต้อง sync กลับ

```
"sync {path}"                  ← sync 1 feature
"sync {practice}"              ← sync ทั้ง practice
"sync all"                     ← sync ทั้ง project
"sync --check"                 ← ตรวจว่ามีอะไร out-of-sync (ไม่แก้)
```

**Claude จะทำ:**
1. เปรียบเทียบ shadow ↔ production code
2. อัพเดท shadow ให้ตรงกับโค้ดจริง
3. อัพเดท `summary.md`

---

### 📝 `update-summary` — รีเฟรช Summary

**ใช้เมื่อ:** summary อาจ stale, ต้องการ rebuild

```
"update-summary"
```

**Claude จะทำ:**
1. scan `shadow/src/` ทุกไฟล์
2. อ่าน status ของแต่ละ shadow
3. rebuild `summary.md` ใหม่ทั้งหมด
4. อัพเดท Quick Stats + Progress bar

---

### Workflow Examples — ใช้คำสั่งเชื่อมกันยังไง

#### 🆕 Example 1: สร้าง Feature ใหม่ตั้งแต่ศูนย์

```
1. "prime"                              ← โหลด context (~215 tk)
2. "discussion จะเพิ่ม cancel order     ← คุย design ก่อน (~100 tk)
    ควร refund อัตโนมัติไหม?"
3. "shadow orders/cancel_order --full"  ← ออกแบบครบ 7 files (~640 tk)
4. "verify orders/cancel_order"         ← ตรวจ SDLC ครบ (~150 tk)
5. "implement orders/cancel_order"      ← สร้างโค้ดจริง (~2,000 tk)
6. "status"                             ← เช็คสถานะ (~200 tk)
                                        ────────────────────
                                        Total: ~3,305 tk
```

#### 🔄 Example 2: เข้ามา Dev ต่อจาก Session ก่อน

```
1. "prime"                              ← โหลด context (~215 tk)
2. "status --ready"                     ← ดูว่ามีอะไร ready (~200 tk)
3. "implement orders/cancel_order"      ← implement ที่ ready (~2,000 tk)
                                        ────────────────────
                                        Total: ~2,415 tk
   (ไม่ต้อง re-design, ไม่ต้องอ่านโค้ดเก่า)
```

#### 🐛 Example 3: แก้บัค

```
1. "prime"                              ← โหลด context (~215 tk)
2. "knowledge cancel order ทำงานยังไง?" ← เข้าใจ feature จาก shadow (~150 tk)
3. "chore fix orders/cancel_order       ← แก้บัค + sync shadow (~500 tk)
    refund ไม่ทำงานเมื่อ status=PICKING"
                                        ────────────────────
                                        Total: ~865 tk
   (vs traditional: อ่านโค้ดจริง ~1,500 tk + แก้ ~500 tk = ~2,000 tk)
```

#### 🏗️ Example 4: เข้า Project ที่มีอยู่แล้ว (init-reverse)

```
1. "init-reverse"                       ← scan codebase ครั้งเดียว (~3,000 tk)
2. "status"                             ← ดูภาพรวม (~200 tk)
3. "verify all"                         ← หา gaps (~300 tk)
4. "shadow orders/refund --full"        ← เพิ่ม feature ใหม่ (~640 tk)
                                        ────────────────────
                                        Session 1: ~4,140 tk

Session 2+:
1. "prime"                              ← (~215 tk)
2. "implement orders/refund"            ← (~2,000 tk)
                                        ────────────────────
                                        Session 2: ~2,215 tk (ลด 46%)
```

#### 💬 Example 5: ไม่แน่ใจ Design → คุยก่อน

```
1. "prime"                              ← (~215 tk)
2. "discussion order status ควรเป็น     ← คุยก่อน สร้าง shadow (~100 tk)
    state machine หรือ enum + if-else?"
3. "shadow orders/transition_status     ← ออกแบบตาม discussion (~530 tk)
    --t2 spec,db"
                                        ────────────────────
                                        Total: ~845 tk
   (ถ้าไม่คุยก่อน อาจต้องสร้าง shadow ใหม่ = เสีย ~640 tk ฟรี)
```

#### 🔍 Example 6: ต้องการเข้าใจ Feature โดยไม่ต้องอ่านโค้ด

```
1. "prime"                              ← (~215 tk)
2. "knowledge order lifecycle"          ← อ่าน shadow เท่านั้น (~150 tk)
3. "knowledge API สำหรับ cancel"        ← อ่าน api.md (~90 tk)
                                        ────────────────────
                                        Total: ~455 tk
   (vs อ่านโค้ดจริง: controller + service + entity = ~2,000+ tk)
```

## Command Navigator — แนะนำคำสั่งถัดไป

**หลังจบทุกคำสั่ง Claude จะแนะนำ:**
1. คำสั่งถัดไปที่เหมาะสม (next)
2. ทางเลือกอื่น (alt)
3. tips ประหยัด token

### Navigation Map

```
┌─────────┐     ┌───────────┐     ┌──────────┐     ┌───────────┐
│  prime   │ ──→ │  status   │ ──→ │  shadow  │ ──→ │  verify   │
└─────────┘     └───────────┘     └──────────┘     └───────────┘
                      │                 │                 │
                      ▼                 ▼                 ▼
                ┌───────────┐     ┌───────────┐     ┌───────────┐
                │ knowledge │     │ discussion│     │ implement │
                └───────────┘     └───────────┘     └───────────┘
                                                          │
                                                          ▼
                                                    ┌───────────┐
                                                    │  chore    │
                                                    │  sync     │
                                                    └───────────┘
```

### ทุกคำสั่ง — Output Format

Claude จะแสดงท้ายทุกคำสั่ง:

```
─── ✅ Done ───────────────────────────────────────
[สรุปผลลัพธ์สั้นๆ]

─── 📍 Next ───────────────────────────────────────
→ [คำสั่งที่แนะนำ]          ← [เหตุผล]
⤷ [ทางเลือกอื่น]            ← [เมื่อไหร่ใช้]

─── 💡 Tips ───────────────────────────────────────
[คำแนะนำประหยัด token / best practice]
──────────────────────────────────────────────────
```

### Navigator ต่อคำสั่ง

#### หลัง `prime`

```
─── ✅ Done ───────────────────────────────────────
Project: myapp | Stack: python+svelte+pg
Shadows: 12 total (8 done, 3 ready, 1 action)

─── 📍 Next ───────────────────────────────────────
→ status --ready              ← ดูว่ามีอะไรพร้อม implement
→ status --actions            ← ดูว่ามี bug/sync ที่ต้องแก้
⤷ shadow {name}              ← ถ้าจะเริ่ม feature ใหม่
⤷ knowledge {query}          ← ถ้าต้องการเข้าใจ feature เดิม

─── 💡 Tips ───────────────────────────────────────
prime อ่าน summary เท่านั้น (~215 tk)
ถ้าต้องการ detail ให้ใช้ knowledge แทนอ่านโค้ดจริง
──────────────────────────────────────────────────
```

#### หลัง `init`

```
─── ✅ Done ───────────────────────────────────────
Created: myapp (python + svelte + pg)
Files: CLAUDE.md, README.md, BACKEND.md, FRONTEND.md, DATABASE.md
Shadow: summary.md + .stack initialized

─── 📍 Next ───────────────────────────────────────
→ shadow {practice}/{name} --full    ← เริ่มออกแบบ feature แรก
⤷ discussion {topic}                ← ถ้ายังไม่แน่ใจ design

─── 💡 Tips ───────────────────────────────────────
เริ่ม feature ที่สำคัญที่สุดก่อน (core feature)
ใช้ --full สำหรับ feature แรกเพื่อสร้าง pattern
feature ถัดไปใช้แค่ T1 ได้ถ้า pattern เดิม
──────────────────────────────────────────────────
```

#### หลัง `init-reverse`

```
─── ✅ Done ───────────────────────────────────────
Scanned: 12 files across 3 practices
Created: 36 shadow files (12 features × T1)
Missing tests: 3 functions → marked 🔴 action
Stack detected: typescript + next + postgresql

─── 📍 Next ───────────────────────────────────────
→ status --actions            ← แก้ 🔴 action items ก่อน (missing tests)
→ verify all                  ← ตรวจว่า shadow ครบถ้วน
⤷ shadow {name} --t2 api,db  ← เพิ่ม T2 ให้ feature สำคัญ

─── 💡 Tips ───────────────────────────────────────
init-reverse สร้างแค่ T1 (biz+js+test)
เพิ่ม T2 เฉพาะ feature ที่จะ dev ต่อ (ไม่ต้องทุกตัว)
ถ้ามี missing tests → chore fix เพิ่ม test ก่อน dev ต่อ
──────────────────────────────────────────────────
```

#### หลัง `shadow`

```
─── ✅ Done ───────────────────────────────────────
Created: orders/create_order (7 files, --full)
  📋 biz ✅  📐 spec ✅  🔌 api ✅
  🗄️ db ✅   🎨 ui ✅   🔧 js ✅   🧪 test ✅
Status: 🟡 ready

─── 📍 Next ───────────────────────────────────────
→ verify orders/create_order  ← ตรวจ AC↔test ก่อน implement
→ implement orders/create_order ← implement เลย (ถ้ามั่นใจ)
⤷ shadow orders/{next_feature} ← ออกแบบ feature ถัดไปก่อน (batch design)
⤷ discussion {concern}        ← ถ้ามีข้อสงสัยเรื่อง design

─── 💡 Tips ───────────────────────────────────────
ออกแบบหลาย feature ก่อน แล้ว batch implement ทีเดียว
ประหยัดกว่า design→implement สลับไปมา
ถ้า feature เล็ก ข้าม verify ได้ implement เลย
──────────────────────────────────────────────────
```

#### หลัง `discussion`

```
─── ✅ Done ───────────────────────────────────────
Topic: order status ควรเป็น state machine หรือ if-else?
Decision: state machine (maintainable, testable)
Saved: shadow/discussions/2026-03-08-state-machine.md

─── 📍 Next ───────────────────────────────────────
→ shadow orders/transition_status --t2 spec  ← สร้าง shadow ตาม decision
⤷ discussion {follow-up}     ← ถ้ามีประเด็นต่อ

─── 💡 Tips ───────────────────────────────────────
discussion ไม่สร้าง/แก้ไฟล์ใดๆ (safe, ~100 tk)
ใส่ decision ลง spec.md ตอน shadow เพื่อไม่ลืม
──────────────────────────────────────────────────
```

#### หลัง `implement`

```
─── ✅ Done ───────────────────────────────────────
Implemented: orders/create_order
  src/orders/order.module.ts         ✅
  src/orders/order.controller.ts     ✅
  src/orders/order.service.ts        ✅
  src/orders/order.service.spec.ts   ✅
  src/orders/order.migration.sql     ✅
Shadow status: 🟡 ready → 🟢 done

─── 📍 Next ───────────────────────────────────────
→ implement orders/{next_ready}  ← implement feature ถัดไปที่ ready
→ chore fix {path} {bug}        ← ถ้าเจอ bug ระหว่าง test
⤷ shadow orders/{new_feature}   ← ออกแบบ feature ใหม่
⤷ status                        ← ดูภาพรวม progress

─── 💡 Tips ───────────────────────────────────────
ลอง run test ก่อน: pnpm test
ถ้า test fail → chore fix (จะ sync shadow + เพิ่ม regression test)
ถ้า test pass → ไป feature ถัดไป
──────────────────────────────────────────────────
```

#### หลัง `chore`

```
─── ✅ Done ───────────────────────────────────────
Fixed: orders/create_order — refund ไม่ทำงานเมื่อ status=PICKING
  src/orders/order.service.ts        ✅ updated
  shadow/create_order.js.md          ✅ synced
  shadow/create_order.test.md        ✅ +1 regression test
  shadow/create_order.biz.md         ✅ AC6 added

─── 📍 Next ───────────────────────────────────────
→ verify orders/create_order  ← ตรวจว่า shadow ยัง consistent
⤷ status                     ← ดูภาพรวม
⤷ implement orders/{next}    ← ทำ feature ถัดไป

─── 💡 Tips ───────────────────────────────────────
chore sync shadow อัตโนมัติ — ไม่ต้อง sync แยก
ถ้าแก้บัคเยอะ อาจต้อง discussion ว่าควร refactor ไหม
──────────────────────────────────────────────────
```

#### หลัง `verify`

```
─── ✅ Done ───────────────────────────────────────
Verified: orders/create_order

  T1: biz ✅  js ✅  test ✅
  T2: spec ✅  api ✅  db ✅  ui ✅
  AC mapping: 5/5 ✅
  API↔UI sync: ✅
  DB↔JS sync: ✅
  Result: PASS ✅

─── 📍 Next ───────────────────────────────────────
→ implement orders/create_order   ← พร้อม implement
⤷ shadow orders/{next}           ← ออกแบบ feature ถัดไป

─── 💡 Tips ───────────────────────────────────────
verify pass = shadow สมบูรณ์ implement ได้เลย
ถ้า verify fail จะบอกว่าอะไรขาด → แก้แล้ว verify ใหม่
──────────────────────────────────────────────────

(ถ้า verify fail):

─── ❌ Gaps Found ─────────────────────────────────
  test.md: AC3 (total > 0) ไม่มี test case mapping
  api.md: PATCH /orders/:id/status ไม่มีใน ui.md interactions
  db.md: field "discount" อยู่ใน entity แต่ไม่มีใน api response

─── 📍 Next ───────────────────────────────────────
→ แก้ gaps ข้างบน แล้ว verify อีกครั้ง
  1. เพิ่ม test case สำหรับ AC3 ใน test.md
  2. เพิ่ม status transition interaction ใน ui.md
  3. เพิ่ม discount field ใน api.md response

─── 💡 Tips ───────────────────────────────────────
แก้ shadow ก่อน implement เสมอ — ประหยัดกว่าแก้โค้ดจริง
ถ้า gap เยอะ อาจ discussion ก่อนว่า design ถูกไหม
──────────────────────────────────────────────────
```

#### หลัง `knowledge`

```
─── ✅ Done ───────────────────────────────────────
Query: "order lifecycle ทำงานยังไง?"
Source: create_order.biz.md + transition_status.spec.md
(แสดงคำตอบ)

─── 📍 Next ───────────────────────────────────────
→ knowledge {follow-up}       ← ถามต่อ
⤷ shadow {name}              ← เริ่มออกแบบ feature ที่เกี่ยวข้อง
⤷ chore fix {path}           ← ถ้าเจอปัญหาจากที่อ่าน

─── 💡 Tips ───────────────────────────────────────
knowledge อ่าน shadow เท่านั้น (~150 tk)
ถ้าต้องการ detail ลึกขึ้น ระบุ practice:
  knowledge orders/create_order ← อ่าน shadow เฉพาะ feature
──────────────────────────────────────────────────
```

#### หลัง `status`

```
─── ✅ Done ───────────────────────────────────────
📊 Project: myapp
  Total: 12 features | Done: 8 | Ready: 3 | Action: 1
  [████████████████░░░░] 67% (8/12 done)

  🟡 Ready (3):           🔴 Action (1):
  → orders/refund         → orders/create_order (missing test)
  → auth/reset_password
  → utils/export_csv

─── 📍 Next ───────────────────────────────────────
→ chore fix orders/create_order   ← แก้ 🔴 action ก่อน
→ implement orders/refund         ← implement 🟡 ready ที่สำคัญสุด
⤷ shadow {new_feature}           ← ออกแบบ feature ใหม่

─── 💡 Tips ───────────────────────────────────────
แก้ 🔴 action ก่อน 🟡 implement เสมอ (technical debt)
implement เรียง priority: core features → secondary → nice-to-have
──────────────────────────────────────────────────
```

#### หลัง `sync`

```
─── ✅ Done ───────────────────────────────────────
Synced: orders/create_order
  js.md: +2 lines (new validation logic)
  test.md: +1 case (regression)
  api.md: response field "discount" added
  summary.md: updated

─── 📍 Next ───────────────────────────────────────
→ verify orders/create_order  ← ตรวจว่า sync ถูก
⤷ status                     ← ดูภาพรวม

─── 💡 Tips ───────────────────────────────────────
sync --check ก่อน sync จริง เพื่อดูว่าอะไรจะเปลี่ยน
ถ้า diff เยอะ อาจ code ถูกแก้โดยไม่ผ่าน shadow flow
──────────────────────────────────────────────────
```

### Shadow File Creation Timeline

| คำสั่ง | สร้างใน `shadow/` | สร้างใน `src/` |
|--------|:-----------------:|:--------------:|
| `init` | summary.md + .stack (โครงสร้างเปล่า) | — |
| `shadow {name}` | T1: biz + js + test | — |
| `shadow {name} --t2 api,db` | T1 + api + db | — |
| `shadow {name} --full` | ครบ 7 ไฟล์ | — |
| `shadow {name} --t2 ui` (เพิ่มทีหลัง) | เฉพาะ ui.md (ไม่ซ้ำ T1) | — |
| `implement {name}` | — (แค่เปลี่ยน status) | .js + .test.js + .migration.sql |
| `init-reverse` | T1 ทุก feature ที่ scan ได้ | — |
| `init-reverse --depth full` | ครบ 7 ทุก feature | — |
| `chore fix` | อัพเดท shadow ที่เกี่ยว | แก้ไฟล์จริง |
| `sync` | อัพเดท shadow ให้ตรง | — |

> **กฎ: `shadow/` = design layer (สร้างจาก shadow, init-reverse) | `src/` = production layer (สร้างจาก implement, chore)**

---

## Token Economy

### เลือก Notation ที่ประหยัด Token ที่สุด

Shadow MD ไม่ต้องเขียนเป็นโค้ดจริง — เลือก notation ที่สั้นที่สุดที่ Claude ยังเข้าใจได้

#### Benchmark: อธิบาย OrderService เดียวกัน (3 methods)

| Notation | ~Tokens | Lines | vs TypeScript | แนะนำ |
|----------|--------:|------:|--------------:|:-----:|
| TypeScript (full code) | 231 | 28 | baseline | ❌ |
| JavaScript (full code) | 141 | 22 | -39% | ❌ |
| Python-style pseudo | 77 | 14 | -67% | ⚠️ |
| **Shorthand notation** | **51** | **4** | **-78%** | **✅** |
| **Table notation** | **45** | **4** | **-81%** | **✅** |
| Ultra-compact | 25 | 4 | -89% | ⚠️ |

#### ✅ แนะนำ: Shorthand + Table (ผสมกัน)

**Shorthand** — ใช้สำหรับ logic flow, service methods, component behavior

```
OrderService(repo:OrderRepository):
  findAll(page,limit)->Order[]: repo.find(skip,take)
  findById(id)->Order: repo.findOne(id) ?? throw NotFound
  create(dto:CreateOrderDto)->Order: repo.create(dto).save()
```

**Table** — ใช้สำหรับ entity fields, endpoints, props, columns

```
| Method | Params | Return | Logic |
| findAll | page,limit | Order[] | paginate |
| findById | id | Order | find or throw NotFound |
| create | CreateOrderDto | Order | create+save |
```

#### ⚠️ ทำไมไม่ Ultra-compact?

```
OrderService CRUD Order(repo)
  list: paginate(page,limit)
  get: byId ?? NotFound
  create: dto→save
```

ประหยัด -89% แต่ **เสี่ยงตีความผิด** — Claude อาจเดา params/return type ไม่ตรง ต้องถามกลับ = เสีย token มากกว่า

#### ⚠️ ทำไมไม่ Python-style?

ใช้ได้ แต่ **verbose กว่า shorthand 50%** โดยไม่ได้ข้อมูลเพิ่ม — shorthand สั้นกว่าและ Claude อ่านได้เท่ากัน

#### เลือก Notation ตาม Section

| Section ใน Shadow MD | Notation ที่ดีที่สุด | ทำไม |
|---------------------|---------------------|------|
| **Entity / DTO fields** | Table | เห็น field, type, constraint ชัดสุด |
| **Endpoints / Routes** | Table | method, path, handler เรียงเป็นแถว |
| **Service logic** | Shorthand | เห็น method signature + logic 1 บรรทัด |
| **Component props** | Shorthand | `Button(client): label:str onClick:fn → shadcn/Button` |
| **Data flow** | Arrow chain | `page(server) → fetch /api → Table(client) → Badge` |
| **Dependencies** | Bullet list | `- ../utils → validate()` |
| **Complex logic** | Numbered list | 1. validate 2. check dup 3. save |

### ตัวอย่าง Shadow MD ที่ประหยัดที่สุด

```markdown
# create_order.module.md
> Order CRUD module

## Status: ready

## Entity
| Field | Type | Note |
| id | uuid | pk,auto |
| orderNumber | str | unique |
| status | enum | PENDING|CONFIRMED|PICKING|DELIVERING|DELIVERED |
| total | decimal | |
| createdAt | ts | utc |

## DTO
CreateOrder: orderNumber(str,req) items(OrderItem[],min:1) total(num,>0)
UpdateOrder: partial(CreateOrder)

## Endpoints
| M | Path | Handler | Note |
| GET | /orders | findAll | paginate(page,limit) |
| GET | /orders/:id | findById | 404 if missing |
| POST | /orders | create | validate unique orderNumber |
| PATCH | /orders/:id/status | updateStatus | validate transition |

## Service
OrderService(repo:OrderRepository):
  findAll(page,limit)->Order[]: repo.find(skip,take)
  findById(id)->Order: repo.findOne(id) ?? NotFound
  create(dto)->Order: checkDup(orderNumber) → repo.save
  updateStatus(id,status)->Order: validateTransition → repo.update

## Deps
- TypeOrmModule.forFeature([Order])
- ../common/filters → ErrorFilter
```

> **~350 tokens** อธิบาย module ทั้งหมดที่จะ implement ออกมาเป็น 6 ไฟล์ (~1,400 tokens)
> ประหยัด 75% ในการอ่าน + Claude ไม่ต้องถามกลับ

### Token Economy Summary

```
┌──────────────────────────────────────────────────────┐
│ Shadow MD Notation Token Budget                      │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Full TypeScript    ████████████████████████  231 tk  │
│  Full JavaScript    ██████████████░░░░░░░░░  141 tk  │
│  Python pseudo      ████████░░░░░░░░░░░░░░░   77 tk  │
│  Shorthand    ✅    █████░░░░░░░░░░░░░░░░░░   51 tk  │
│  Table        ✅    ████░░░░░░░░░░░░░░░░░░░   45 tk  │
│  Ultra-compact ⚠️   ███░░░░░░░░░░░░░░░░░░░░   25 tk  │
│                                                      │
│  Sweet spot: Shorthand + Table = -80% vs TypeScript  │
└──────────────────────────────────────────────────────┘
```

### Best Practices สำหรับประหยัด Token

1. **Shadow ก่อนเสมอ** — ไม่เขียนโค้ดตรงถ้ายังไม่มี shadow MD
2. **อ่าน MD ก่อนโค้ด** — เมื่อต้องทำงานกับไฟล์เดิม อ่าน shadow MD ก่อนอ่านไฟล์จริง
3. **Batch implement** — รวม implement หลายไฟล์ในครั้งเดียว ลด context switching
4. **Shorthand + Table เสมอ** — ไม่เขียน full code ใน shadow MD
5. **Status tracking** — mark status เพื่อรู้ว่าไฟล์ไหน implement แล้ว ไม่ต้อง scan ทุกรอบ
6. **Dependencies map** — ระบุใน MD ว่าไฟล์เชื่อมกับอะไร ไม่ต้อง grep หา
7. **อย่า over-describe** — Claude รู้จัก NestJS/Next.js/shadcn อยู่แล้ว บอกแค่ "what" ไม่ต้องบอก "how"
8. **ใช้ภาษาไทยสั้นๆ ใน Note** — `ตรวจ dup` สั้นกว่า `check for duplicate order number`

## FE & BE Token-Efficient Patterns

### Backend (NestJS) — ประหยัด Token

#### 1. Shadow เป็น Module ไม่ใช่ไฟล์เดี่ยว

```
❌ เปลือง: shadow 1 ไฟล์ต่อ 1 ไฟล์จริง
  shadow/src/orders/create_controller.ts.md    → 150 tokens
  shadow/src/orders/create_service.ts.md       → 150 tokens
  shadow/src/orders/create_repository.ts.md    → 150 tokens
  shadow/src/orders/create_dto.ts.md           → 150 tokens
  = 600 tokens (4 reads)

✅ ประหยัด: shadow 1 ไฟล์ต่อ 1 module (รวม controller+service+repo+dto)
  shadow/src/orders/create_order.module.md     → 250 tokens
  = 250 tokens (1 read, ประหยัด 58%)
```

NestJS ทุก module มี pattern เดิม (Controller→Service→Repository) — **รวมเป็น shadow เดียวแล้ว implement ทีเดียวทั้ง module**

#### 2. Module Shadow Format (BE)

```markdown
# create_order.module.md
> Order creation module — full CRUD

## Status: ready

## Module Files → จะ implement เป็น:
- `src/orders/order.module.ts`
- `src/orders/order.controller.ts`
- `src/orders/order.service.ts`
- `src/orders/order.repository.ts`
- `src/orders/dto/create-order.dto.ts`
- `src/orders/entities/order.entity.ts`

## Entity

| Field | Type | Note |
|-------|------|------|
| id | uuid | PK, auto-gen |
| orderNumber | string | unique |
| status | enum | PENDING→CONFIRMED→PICKING→DELIVERING→DELIVERED |
| totalAmount | decimal | |
| createdAt | timestamp | UTC |

## DTO — CreateOrderDto

| Field | Type | Validation |
|-------|------|------------|
| orderNumber | string | required, unique |
| items | OrderItemDto[] | min 1 |
| totalAmount | number | > 0 |

## Endpoints

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | /orders | findAll() | list + pagination |
| GET | /orders/:id | findById(id) | single order |
| POST | /orders | create(dto) | new order |
| PATCH | /orders/:id/status | updateStatus(id, status) | transition |

## Service Logic

- `findAll(query)` → paginate, filter by status
- `findById(id)` → throw ERR_NOT_FOUND if missing
- `create(dto)` → validate unique orderNumber → save
- `updateStatus(id, status)` → validate transition → update

## Dependencies
- `TypeOrmModule.forFeature([OrderEntity])`
- `../common/filters/error.filter`
```

> **ทำไมประหยัด?** Claude อ่าน MD นี้ 1 รอบ (~250 tokens) แล้ว implement ออกมา 6 ไฟล์ทันที ไม่ต้องถามกลับว่า entity มี field อะไร, DTO validate ยังไง

#### 3. ใช้ Shorthand สำหรับ Pattern ซ้ำ

```markdown
## Endpoints — ใช้ CRUD shorthand

CRUD /orders → OrderEntity
- list: filter(status), paginate(page,limit)
- get: by id
- create: CreateOrderDto
- update: UpdateOrderDto (partial)
- delete: soft delete (isActive=false)
```

Claude รู้จัก NestJS CRUD pattern อยู่แล้ว — **บอกแค่ resource + customization** ไม่ต้องเขียนทุก endpoint

#### 4. Entity Shorthand

```markdown
## Entity — shorthand

Order: id(uuid,pk) orderNumber(str,uniq) status(enum:PENDING|CONFIRMED|PICKING|DELIVERING|DELIVERED) total(decimal) createdAt(ts) updatedAt(ts)
OrderItem: id(uuid,pk) orderId(fk→Order) productName(str) qty(int) price(decimal)
```

**1 บรรทัดต่อ entity** — Claude แปลงเป็น TypeORM entity เต็มรูปแบบได้

---

### Frontend (Next.js) — ประหยัด Token

#### 1. Shadow เป็น Page ไม่ใช่ Component เดี่ยว

```
❌ เปลือง: shadow ทุก component แยก
  shadow/src/orders/create_table.tsx.md         → 150 tokens
  shadow/src/orders/create_status-badge.tsx.md  → 150 tokens
  shadow/src/orders/create_filter.tsx.md        → 150 tokens
  shadow/src/orders/create_page.tsx.md          → 150 tokens
  = 600 tokens (4 reads)

✅ ประหยัด: shadow 1 ไฟล์ต่อ 1 page (รวม page + components ในหน้านั้น)
  shadow/src/orders/create_order-page.page.md  → 300 tokens
  = 300 tokens (1 read, ประหยัด 50%)
```

#### 2. Page Shadow Format (FE)

```markdown
# create_order-page.page.md
> Order list page with table, filters, and status badges

## Status: ready

## Page Files → จะ implement เป็น:
- `src/app/orders/page.tsx` (server)
- `src/app/orders/loading.tsx`
- `src/components/features/orders/order-table.tsx` (client)
- `src/components/features/orders/order-status-badge.tsx` (client)
- `src/components/features/orders/order-filters.tsx` (client)

## Data Flow

```
page.tsx (server) → fetch /orders → pass to OrderTable (client)
                                   → OrderStatusBadge (inside table)
OrderFilters (client) → update searchParams → page re-fetch
```

## Components

### OrderTable (client)
- props: `orders: Order[]`
- columns: orderNumber | status(badge) | total | date | actions
- features: sort, select rows
- ui: shadcn Table

### OrderStatusBadge (client)
- props: `status: OrderStatus`
- color map: PENDING=yellow CONFIRMED=blue PICKING=orange DELIVERING=purple DELIVERED=green CANCELLED=red

### OrderFilters (client)
- props: none (reads searchParams)
- filters: status(select) + dateRange(datepicker) + search(input)
- action: push new searchParams → server re-render

## API Calls
- `GET /orders?status={s}&from={d}&to={d}&page={n}` → `ApiResponse<Order[]>`
```

> **ทำไมประหยัด?** 1 shadow อธิบาย data flow ทั้งหน้า — Claude เห็นว่า component ไหนเป็น server/client, props มาจากไหน, ไม่ต้องถามกลับ

#### 3. Component Shorthand

```markdown
## Components — shorthand

OrderTable(client): orders:Order[] → shadcn/Table, cols[orderNumber,status(badge),total,date,actions], sortable
StatusBadge(client): status:string → Badge, colorMap{PENDING:yellow,CONFIRMED:blue,...}
Filters(client): →searchParams, fields[status:select,date:datepicker,search:input]
```

**1 บรรทัดต่อ component** — Claude รู้จัก shadcn/ui อยู่แล้ว แค่บอก component + props + behavior

#### 4. Layout Shorthand

```markdown
## Layout — shorthand

/orders (layout):
  Sidebar[Dashboard,Orders(active),Settings] + Header[breadcrumb,user-menu]
  → children

/(auth) (layout):
  centered-card, no sidebar
  → children
```

**2 บรรทัดอธิบาย layout ได้ทั้งหน้า** — Claude แปลงเป็น layout.tsx + components

---

### Token Comparison: Traditional vs Shadow MD

```
┌─────────────────────────────────────────────────────────────┐
│ Scenario: สร้าง Order CRUD (BE) + Order List Page (FE)      │
├─────────────────────┬────────────────┬──────────────────────┤
│                     │ Traditional    │ Shadow MD            │
├─────────────────────┼────────────────┼──────────────────────┤
│ BE Design           │ —              │ 250 tokens (1 MD)    │
│ BE Implement        │ 3,200 tokens   │ 3,200 tokens         │
│ BE Read (next day)  │ 3,200 tokens   │ 250 tokens (read MD) │
│ FE Design           │ —              │ 300 tokens (1 MD)    │
│ FE Implement        │ 2,400 tokens   │ 2,400 tokens         │
│ FE Read (next day)  │ 2,400 tokens   │ 300 tokens (read MD) │
│ Summary read        │ —              │ 200 tokens           │
├─────────────────────┼────────────────┼──────────────────────┤
│ Session 1 (build)   │ 5,600 tokens   │ 6,400 tokens (+14%) │
│ Session 2+ (resume) │ 5,600 tokens   │ 750 tokens (-87%)   │
│ Session 3+ (resume) │ 5,600 tokens   │ 750 tokens (-87%)   │
├─────────────────────┼────────────────┼──────────────────────┤
│ Total (3 sessions)  │ 16,800 tokens  │ 7,900 tokens (-53%) │
└─────────────────────┴────────────────┴──────────────────────┘
```

> **Session แรกแพงกว่าเล็กน้อย** เพราะต้องเขียน MD + โค้ด — แต่ **ทุก session ถัดไปประหยัด 87%** เพราะอ่าน MD แทนอ่านโค้ด

---

## Rules (กฎเหล็ก)

1. ❌ **ห้ามลบ Shadow MD** — แม้ implement แล้ว ไฟล์ MD ต้องอยู่ถาวร
2. 🔄 **Sync เสมอ** — แก้ไฟล์จริง → อัพเดท shadow MD ให้ตรงกัน
3. 📁 **โครงสร้างต้อง mirror** — `shadow/src/` สะท้อน `src/` เสมอ
4. 📝 **Design first** — ทุก feature ใหม่ต้องเริ่มจาก shadow MD
5. 🏷️ **Status ต้อง update** — เปลี่ยน status ทุกครั้งที่มีการเปลี่ยนแปลง
6. 📊 **Summary ต้อง sync** — ทุกการเปลี่ยนแปลง shadow MD ต้องอัพเดท `shadow/summary.md`
7. 📖 **อ่าน summary ก่อนเริ่มงาน** — session ใหม่ให้อ่าน summary.md ก่อนทุกครั้ง
8. 🧪 **T1 บังคับเสมอ** — สร้าง shadow ต้องมี `.biz.md` + `.js.md` + `.test.md` เป็นอย่างน้อย
9. 🔗 **AC↔Test mapping** — ทุก acceptance criteria ใน `.biz.md` ต้อง map ไปหา test case ใน `.test.md`
10. 📋 **SDLC order** — เขียนตามลำดับ: biz → spec → api → db + ui → js → test
11. 🔌 **API ก่อน UI** — ถ้ามี FE+BE ต้องเขียน `.api.md` ก่อน `.ui.md` เพื่อตกลง contract
12. 🗄️ **DB ก่อน Code** — ถ้ามี schema ต้องเขียน `.db.md` ก่อน `.js.md` เพื่อให้ repo layer ตรง
13. 📦 **env.example บังคับ** — สร้าง `.env.example` ทุก project, ห้าม commit `.env` จริง
14. 🐢 **คิด Performance** — N+1 query, missing index, payload ใหญ่เกิน → ใส่ warning ใน shadow
15. 🔒 **คิด Security** — SQL injection, XSS, auth bypass, secret leak → ใส่ warning ใน shadow

---

## Environment Variables (`.env.example`)

> **กฎ: ทุก project ต้องมี `.env.example`** — commit ไฟล์นี้แทน `.env` เสมอ

### Init สร้าง `.env.example` อัตโนมัติ

```
init myapp --be python --db pg
  └─ สร้าง .env.example ตาม stack ที่เลือก
```

### Template ตาม Stack

```env
# ───── App ─────
APP_NAME=myapp
APP_ENV=development          # development | staging | production
APP_PORT=3001
APP_LOG_LEVEL=info           # debug | info | warn | error

# ───── Database (เมื่อเลือก DB) ─────
DB_HOST=localhost
DB_PORT=5432                 # pg:5432 | mongo:27017 | sqlite:ไม่ใช้
DB_NAME=myapp_dev
DB_USER=postgres
DB_PASSWORD=                 # ⚠️ ห้ามใส่ค่าจริง — ใส่เฉพาะใน .env
DB_SSL=false

# ───── Auth / JWT ─────
JWT_SECRET=                  # ⚠️ generate ด้วย openssl rand -hex 32
JWT_EXPIRES_IN=7d

# ───── External Services ─────
REDIS_URL=redis://localhost:6379
KAFKA_BROKERS=localhost:9092

# ───── Frontend (เมื่อเลือก FE) ─────
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_APP_ENV=development
```

### กฎ Environment

| กฎ | รายละเอียด |
|----|-----------|
| `.env` อยู่ใน `.gitignore` | ห้าม commit ค่าจริงเด็ดขาด |
| `.env.example` commit เสมอ | เป็น template + documentation |
| ค่า sensitive ใส่ comment `⚠️` | บอกวิธี generate ค่า |
| ชื่อ key ใช้ `SCREAMING_SNAKE` | `DB_HOST`, `JWT_SECRET` |
| FE ใช้ prefix `NEXT_PUBLIC_` | Next.js expose เฉพาะที่มี prefix |
| ห้าม hardcode ในโค้ด | ใช้ `process.env.X` หรือ config module |

### Shadow ← → Env

```
shadow/src/orders/create_order.js.md
  ## Dependencies
  env: DB_HOST, DB_PORT, KAFKA_BROKERS    ← บอกว่า function นี้ใช้ env อะไร

.env.example
  DB_HOST=localhost                        ← ต้องมีครบตาม shadow
  KAFKA_BROKERS=localhost:9092
```

> `verify` command จะ cross-check: shadow deps env vs .env.example → แจ้ง warning ถ้าไม่ตรง

---

## ConfigMap (Kubernetes / Deployment)

> **แยก config ออกจากโค้ด** — `.env` สำหรับ local, ConfigMap สำหรับ production

### ConfigMap Strategy

```
Environment          Config Source
───────────          ─────────────
development     →    .env (local file)
staging         →    ConfigMap + Secrets (K8s)
production      →    ConfigMap + Secrets (K8s)
```

### Shadow → ConfigMap mapping

```yaml
# k8s/configmap.yaml — generated from .env.example
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
data:
  APP_ENV: "production"
  APP_PORT: "3001"
  DB_HOST: "db.internal"
  DB_PORT: "5432"
  DB_NAME: "myapp_prod"
---
# k8s/secret.yaml — sensitive values (apply manually / sealed-secrets)
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secrets
type: Opaque
stringData:
  DB_PASSWORD: ""          # ← inject จาก CI/CD vault
  JWT_SECRET: ""           # ← inject จาก CI/CD vault
```

### แยก Config vs Secret

| ประเภท | ตัวอย่าง | K8s Resource |
|--------|----------|:------------:|
| Non-sensitive | `APP_PORT`, `DB_HOST`, `LOG_LEVEL` | **ConfigMap** |
| Sensitive | `DB_PASSWORD`, `JWT_SECRET`, `API_KEY` | **Secret** |
| FE build-time | `NEXT_PUBLIC_*` | **Build args** |

### Shadow `.js.md` บอก config dependency

```markdown
## Dependencies
env: DB_HOST, DB_PORT         ← ConfigMap
secret: DB_PASSWORD           ← Secret
config: MAX_RETRY=3           ← hardcode OK (ไม่ sensitive, ไม่เปลี่ยนตาม env)
```

---

## Migration & Seed

> **Schema เปลี่ยน = migration file** — ห้าม ALTER ตรงใน production

### Migration Workflow

```
shadow/src/orders/create_order.db.md     ← design schema ใน shadow
    │
    │  implement
    ↓
src/migrations/
  ├── 20260308_001_create_orders_table.sql    ← migration file
  ├── 20260308_002_add_status_index.sql
  └── ...

src/seeds/
  ├── 01_users.seed.sql                       ← seed data
  ├── 02_order_statuses.seed.sql
  └── ...
```

### Migration Rules

| กฎ | รายละเอียด |
|----|-----------|
| ชื่อไฟล์: `{date}_{seq}_{description}.sql` | เรียง order ได้, ไม่ชนกัน |
| **ห้าม ALTER migration เก่า** | สร้าง migration ใหม่เสมอ |
| ทุก migration ต้องมี `UP` + `DOWN` | rollback ได้ |
| `shadow .db.md` → migration 1:1 | ทุก schema change ต้องมี shadow |
| Seed แยกจาก migration | seed = test data, migration = schema |
| Production: run migration ผ่าน CI/CD | ห้าม run manual |

### Migration ใน Shadow `.db.md`

```markdown
## Tables
orders: id PK, user_id FK>users, status enum(pending|confirmed|shipped), total decimal, ts

## Migration Note
- migration: create_orders_table
- index: idx_orders_status, idx_orders_user_id
- seed: 3 sample orders (pending, confirmed, shipped)
- rollback: DROP TABLE orders
```

### Seed Categories

| ประเภท | ตัวอย่าง | ใช้ตอน |
|--------|----------|--------|
| **Structure seed** | enum values, statuses, roles | ทุก environment |
| **Dev seed** | sample users, test orders | development + staging |
| **Test seed** | edge case data, boundary values | test suite only |

### `implement` สร้าง migration อัตโนมัติ

```
implement orders/create_order --include db
  ├── src/migrations/20260308_001_create_orders_table.sql  ← UP + DOWN
  ├── src/seeds/01_order_statuses.seed.sql                 ← structure seed
  └── shadow status → 🟢 done
```

---

## Performance Awareness

> **ระวังตั้งแต่ design** — ใส่ performance warning ใน shadow ก่อน implement

### Performance Checklist ใน Shadow

```markdown
## ⚡ Performance Notes         ← เพิ่มใน .js.md หรือ .db.md

| Risk | Impact | Mitigation |
|------|--------|------------|
| N+1 query | ⚠️ high | JOIN หรือ batch load |
| Missing index | ⚠️ high | เพิ่มใน .db.md indexes |
| Large payload | 🟡 medium | pagination + select fields |
| No caching | 🟡 medium | Redis cache 5min TTL |
| Sync heavy task | ⚠️ high | Queue (Kafka/Bull) |
```

### Common Performance Patterns

| Pattern | ❌ Bad | ✅ Good |
|---------|--------|---------|
| **N+1 Query** | `for order: getUser(order.userId)` | `JOIN users` หรือ `WHERE id IN (...)` |
| **Missing Index** | `WHERE status = ?` ไม่มี index | `CREATE INDEX idx_status ON orders(status)` |
| **Unbounded Query** | `SELECT * FROM orders` | `LIMIT 50 OFFSET 0` + pagination |
| **Fat Payload** | return ทุก field + nested | `select` เฉพาะที่ใช้ + DTO |
| **Sync Heavy** | resize image ใน request | push to queue → process async |
| **No Cache** | query DB ทุก request | cache layer (Redis/in-memory) |
| **String Concat** | `sql += " WHERE " + col` | parameterized query / query builder |

### Shadow `.db.md` — Index Warning

```markdown
## Indexes
idx_orders_status ON orders(status)           ← WHERE status = ?
idx_orders_user_created ON orders(user_id, created_at DESC)  ← user's recent orders

## ⚡ Query Plan Notes
- list_orders: expect full table scan ถ้าไม่มี status index → ⚠️ MUST ADD
- get_order_detail: PK lookup → OK
- user_orders: composite index (user_id, created_at) → range scan OK
```

### `verify` ตรวจ Performance

```
verify orders/create_order
  ⚡ Performance:
    ⚠️  list_orders: query ไม่มี LIMIT → เพิ่ม pagination
    ⚠️  db.md: มี 3 queries แต่ index ครอบคลุมแค่ 1 → เพิ่ม index
    ✅  create_order: single INSERT → OK
```

---

## Security Awareness

> **ทุก shadow ต้องคิด security** — ระวังตั้งแต่ design ไม่ใช่รอ audit

### Security Checklist ใน Shadow

```markdown
## 🔒 Security Notes              ← เพิ่มใน .js.md, .api.md, หรือ .db.md

| Threat | OWASP | Mitigation |
|--------|-------|------------|
| SQL Injection | A03 | parameterized query (ORM) |
| XSS | A03 | sanitize output, CSP header |
| Auth bypass | A01 | JWT guard + role check |
| Mass assignment | A04 | DTO whitelist fields |
| Secret in code | A07 | .env + configmap |
| Rate limit | A04 | throttle 100 req/min |
```

### OWASP Top Risks ใน Shadow Context

| # | Risk | Shadow ต้องระวัง | ตรวจใน |
|---|------|-----------------|--------|
| A01 | Broken Access Control | endpoint ต้องมี auth guard + role | `.api.md` |
| A02 | Cryptographic Failures | hash password, encrypt sensitive data | `.js.md` |
| A03 | Injection | SQL param, XSS escape, command injection | `.js.md`, `.db.md` |
| A04 | Insecure Design | rate limit, input validation, DTO whitelist | `.api.md`, `.spec.md` |
| A05 | Security Misconfiguration | CORS, headers, debug mode off | `.api.md` |
| A07 | Auth Failures | JWT expiry, refresh token, brute force | `.js.md` |
| A08 | Data Integrity | verify webhook signatures, CSRF token | `.api.md` |
| A09 | Logging Failures | log auth events, ห้าม log sensitive data | `.js.md` |

### Shadow `.api.md` — Security Section

```markdown
## Endpoints
POST /orders
  auth: JWT required
  roles: [admin, staff]
  rate: 50/min
  body: { userId: int, items: Item[] }
  validate:
    - userId: required int > 0
    - items: required array min=1 max=50
    - items[].qty: required int 1-999
  response: 201 { data: Order }
  errors: 400 validation | 401 unauthorized | 403 forbidden | 429 rate limit
```

### Shadow `.js.md` — Security Annotations

```markdown
## Pseudo Code
fn create_order(dto):
  validate(dto)                    # 🔒 DTO whitelist — ป้องกัน mass assignment
  user = auth.getUser()           # 🔒 JWT verified by guard
  order = repo.create({           # 🔒 ORM parameterized — ป้องกัน SQL injection
    ...dto,
    userId: user.id               # 🔒 ใช้ userId จาก token ไม่ใช่ body
  })
  log.info("order_created", { orderId: order.id })  # 🔒 ห้าม log PII
  return order
```

### `verify` ตรวจ Security

```
verify orders/create_order
  🔒 Security:
    ⚠️  api.md: POST /orders ไม่มี rate limit → เพิ่ม rate: 50/min
    ⚠️  js.md: userId มาจาก body แทน token → ⚠️ auth bypass risk
    ✅  db.md: ใช้ ORM parameterized query → OK
    ✅  api.md: มี auth + roles → OK
```

### `.env.example` — Security Defaults

```env
# 🔒 Security Defaults
CORS_ORIGIN=http://localhost:3000     # ⚠️ production: ใส่ domain จริง
RATE_LIMIT_MAX=100                     # requests per minute
RATE_LIMIT_WINDOW=60000               # 1 minute in ms
HELMET_CSP=true                        # Content-Security-Policy
SESSION_SECURE=false                   # ⚠️ production: true (HTTPS only)
```
