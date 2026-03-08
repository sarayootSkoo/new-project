# Shadow Summary

> อ่านไฟล์นี้ก่อนเริ่มงานทุกครั้ง — dashboard สรุปสถานะทั้ง project
> อัพเดทไฟล์นี้ทุกครั้งที่สร้าง/แก้ไข/implement shadow MD

**Last updated:** 2026-03-08 22:00 (GMT+7)

## Quick Stats

| Metric | Count |
|--------|-------|
| Total shadows | 0 |
| ⬜ Draft | 0 |
| 🟡 Ready | 0 |
| 🔵 In Progress | 0 |
| 🟢 Done | 0 |
| 🟠 Hold | 0 |
| 🔴 Action | 0 |

## Progress

```
[░░░░░░░░░░░░░░░░░░░░] 0% (0/0 done)
```

## Stack

> ยังไม่ได้ init — ใช้คำสั่ง `init {name} --be {lang} --fe {lang}` เพื่อเลือก stack

| Layer | ตัวเลือก (เรียงตาม token ประหยัดสุด) | Skip |
|-------|--------------------------------------|:----:|
| **BE** | python(FastAPI) 🥇, ts(NestJS) 🥈, go(Fiber) 🥉, rust(Actix) | ✅ |
| **FE** | astro 🥇, vue(Nuxt) 🥈, svelte(SvelteKit) 🥉, next(React) | ✅ |
| **DB** | sqlite 🥇, pg(PostgreSQL) 🥈, mongo(MongoDB) 🥉, supabase | ✅ |

## Project Foundation

| File | Status | Description |
|------|--------|-------------|
| `README.md` | 🟢 done | Shadow MD workflow + init guide + token economy |
| `CLAUDE.md` | 🟢 done | AI context entry point |
| `BACKEND.md` | 🟢 done | NestJS structure + conventions reference |
| `FRONTEND.md` | 🟢 done | Next.js App Router structure reference |
| `BUILD.md` | 🟢 done | Global aliases setup + customization guide |
| `shadow/summary.md` | 🟢 done | This file — dashboard |

## Shadow Index

<!-- เพิ่มแต่ละ shadow file ที่นี่ เรียงตาม practice -->
<!-- ยังไม่มี shadow files — พร้อมเริ่ม design แล้ว -->

<!-- Shadow SDLC: แต่ละ function มีได้ถึง 7 ไฟล์
     T1 (บังคับ): .biz.md + .js.md + .test.md
     T2 (ตามจำเป็น): .spec.md + .api.md + .db.md + .ui.md

ตัวอย่าง:
### `orders/`

| # | Feature | T1 biz/js/test | T2 spec | T2 api | T2 db | T2 ui | Status | Prod |
|---|---------|:-:|:-:|:-:|:-:|:-:|--------|------|
| 1 | create_order | ✅/✅/✅ | ✅ | ✅ | ✅ | ✅ | 🟢 done | src/orders/order.js |
| 2 | validate_input | ✅/✅/✅ | — | — | — | — | 🟡 ready | — |
-->

## Dependency Graph

```
(ยังไม่มี shadow files — จะอัพเดทเมื่อสร้าง shadow แรก)
```

## Action Items

| Shadow File | Action Required | Priority |
|-------------|-----------------|----------|
| — | ไม่มี — project พร้อมเริ่ม design | — |

## Changelog

| Date | Shadow File | Change | By |
|------|-------------|--------|-----|
| 2026-03-08 | — | project initialized: README, CLAUDE, BACKEND, FRONTEND docs created | Claude |
| 2026-03-08 | `summary.md` | shadow summary dashboard created | Claude |
| 2026-03-08 | `README.md` | added init command + 4 BE/FE language comparison tables | Claude |
| 2026-03-08 | `README.md` | added DB 4 options + skip support + stack combo 3 layers | Claude |
| 2026-03-08 | `README.md` | added triplet system: .js.md + .test.md + .biz.md always paired | Claude |
| 2026-03-08 | `README.md` | expanded to full SDLC 7 files: +spec +api +db +ui with tier system | Claude |
| 2026-03-08 | `README.md` | added 11 commands: prime,init,init-reverse,shadow,discussion,implement,chore,verify,knowledge,status,sync | Claude |
| 2026-03-08 | `README.md` | added Command Navigator: next-step suggestions + tips after every command, navigation map, file creation timeline | Claude |
| 2026-03-08 | `README.md` | added env.example (template + rules), ConfigMap (K8s config/secret split), Migration & Seed (workflow + rules), Performance awareness (N+1, index, cache), Security awareness (OWASP, annotations, verify checks) | Claude |
| 2026-03-08 | `README.md` | added Getting Started: 3 methods (copy template, init from scratch, init-reverse), starter kit file list, quick start flow 7 steps | Claude |
| 2026-03-08 | `README.md` | expanded Legacy Onboarding: full init-reverse detail (5 phases, options, example output), legacy quick start flow 8 steps, token ROI calc, depth guide, safety guarantees | Claude |
| 2026-03-08 | `BUILD.md` | created: global aliases (shadow-init, shadow-init-reverse), full kit 9 aliases, zsh/bash setup, security note, troubleshooting | Claude |
