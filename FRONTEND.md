# Frontend (Next.js) — พื้นฐานและโครงสร้าง

> เอกสารนี้อธิบายโครงสร้าง Frontend ตาม conventions ของ git-central
> Stack: **Next.js 16+ (App Router) | TypeScript Strict | Tailwind CSS | shadcn/ui**

## Quick Start

```bash
# สร้าง project ใหม่
pnpm create next-app new-project-webapp --typescript --tailwind --app --src-dir
cd new-project-webapp
pnpm install

# Run development
pnpm dev
# → http://localhost:3000
```

## โครงสร้างโฟลเดอร์ (Folder Structure)

```
new-project-webapp/
├── CLAUDE.md                    ← AI context (ทุก project ต้องมี)
├── .env.example                 ← ตัวอย่าง env vars (commit ได้)
├── .env.local                   ← ค่าจริง (ห้าม commit!)
├── package.json
├── pnpm-lock.yaml               ← lock file ต้อง commit
├── tsconfig.json                ← strict: true เสมอ
├── tailwind.config.ts
├── next.config.ts
├── azure-pipelines.yml          ← CI/CD config
├── components.json              ← shadcn/ui config
├── public/                      ← Static assets
│   └── images/
├── src/
│   ├── app/                     ← App Router (routes)
│   │   ├── layout.tsx           ← Root layout
│   │   ├── page.tsx             ← Home page (/)
│   │   ├── globals.css          ← Global styles + Tailwind
│   │   ├── (auth)/              ← Route group: auth pages
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── dashboard/           ← Dashboard route
│   │   │   ├── page.tsx
│   │   │   ├── loading.tsx      ← Loading UI
│   │   │   └── error.tsx        ← Error boundary
│   │   ├── orders/              ← Orders feature
│   │   │   ├── page.tsx         ← /orders (list)
│   │   │   ├── [id]/
│   │   │   │   └── page.tsx     ← /orders/:id (detail)
│   │   │   └── layout.tsx
│   │   └── api/                 ← API routes (Route Handlers)
│   │       └── health/
│   │           └── route.ts
│   ├── components/              ← Reusable components
│   │   ├── ui/                  ← shadcn/ui components
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── table.tsx
│   │   │   └── dialog.tsx
│   │   ├── layout/              ← Layout components
│   │   │   ├── sidebar.tsx
│   │   │   ├── header.tsx
│   │   │   └── breadcrumb.tsx
│   │   └── features/            ← Feature-specific components
│   │       └── orders/
│   │           ├── order-table.tsx
│   │           ├── order-detail-card.tsx
│   │           └── order-status-badge.tsx
│   ├── lib/                     ← Utilities & configurations
│   │   ├── utils.ts             ← Helper functions (cn, formatDate)
│   │   ├── api-client.ts        ← API fetching layer
│   │   └── constants.ts         ← App constants
│   ├── hooks/                   ← Custom React hooks
│   │   ├── use-orders.ts
│   │   └── use-debounce.ts
│   ├── types/                   ← TypeScript type definitions
│   │   ├── order.ts
│   │   └── api.ts
│   └── stores/                  ← State management (if needed)
│       └── order-store.ts
└── test/
    └── setup.ts
```

## App Router — หลักการสำคัญ

### Server Components vs Client Components

```
┌─────────────────────────────────────────────────────┐
│  Server Components (default)                        │
│  ✅ fetch data, access backend directly             │
│  ✅ ลด JavaScript ที่ส่งไป client                    │
│  ❌ ใช้ useState, useEffect, onClick ไม่ได้         │
├─────────────────────────────────────────────────────┤
│  Client Components ("use client")                   │
│  ✅ ใช้ hooks, event handlers ได้                   │
│  ✅ interactive UI (forms, modals, dropdowns)        │
│  ❌ ไม่ควร fetch data โดยตรง                        │
└─────────────────────────────────────────────────────┘
```

### กฎเลือก Server vs Client

| ต้องการ | ใช้ |
|---------|-----|
| Fetch data จาก API | **Server Component** |
| แสดงข้อมูล static | **Server Component** |
| Form, modal, dropdown | **Client Component** (`"use client"`) |
| useState, useEffect | **Client Component** |
| onClick, onChange | **Client Component** |

### ตัวอย่างโค้ด — Server Component (default)

```tsx
// src/app/orders/page.tsx — Server Component
import { OrderTable } from '@/components/features/orders/order-table';
import { fetchOrders } from '@/lib/api-client';

export default async function OrdersPage() {
  const response = await fetchOrders();

  return (
    <div className="container mx-auto py-6">
      <h1 className="text-2xl font-bold mb-4">Orders</h1>
      <OrderTable orders={response.data} />
    </div>
  );
}
```

### ตัวอย่างโค้ด — Client Component

```tsx
// src/components/features/orders/order-status-badge.tsx
'use client';

import { useState } from 'react';
import { Badge } from '@/components/ui/badge';

interface OrderStatusBadgeProps {
  status: string;
}

export function OrderStatusBadge({ status }: OrderStatusBadgeProps) {
  const colorMap: Record<string, string> = {
    PENDING: 'bg-yellow-500',
    CONFIRMED: 'bg-blue-500',
    PICKING: 'bg-orange-500',
    DELIVERING: 'bg-purple-500',
    DELIVERED: 'bg-green-500',
    CANCELLED: 'bg-red-500',
  };

  return (
    <Badge className={colorMap[status] ?? 'bg-gray-500'}>
      {status}
    </Badge>
  );
}
```

## API Client Pattern

```typescript
// src/lib/api-client.ts
const API_BASE = process.env.NEXT_PUBLIC_API_URL ?? 'http://localhost:3001';

interface ApiResponse<T> {
  errorCode: string;
  successful: boolean;
  data: T;
  requestId: string;
}

export async function apiFetch<T>(
  endpoint: string,
  options?: RequestInit,
): Promise<ApiResponse<T>> {
  const res = await fetch(`${API_BASE}${endpoint}`, {
    headers: { 'Content-Type': 'application/json' },
    ...options,
  });

  if (!res.ok) {
    throw new Error(`API Error: ${res.status}`);
  }

  return res.json();
}

// Usage
export function fetchOrders() {
  return apiFetch<Order[]>('/orders');
}

export function fetchOrderById(id: string) {
  return apiFetch<Order>(`/orders/${id}`);
}
```

## Routing Patterns

| ไฟล์ | Route | คำอธิบาย |
|------|-------|----------|
| `app/page.tsx` | `/` | Home page |
| `app/orders/page.tsx` | `/orders` | Order list |
| `app/orders/[id]/page.tsx` | `/orders/123` | Order detail (dynamic) |
| `app/(auth)/login/page.tsx` | `/login` | Login (grouped layout) |
| `app/api/health/route.ts` | `GET /api/health` | API Route Handler |

### Special Files

| ไฟล์ | หน้าที่ |
|------|---------|
| `layout.tsx` | Layout ที่ wrap หน้าย่อย (persistent UI) |
| `page.tsx` | หน้าจริงของ route |
| `loading.tsx` | Loading UI (Suspense boundary) |
| `error.tsx` | Error boundary สำหรับ route |
| `not-found.tsx` | 404 page |

## Component Naming & Exports

```typescript
// ✅ Named export (ตาม convention)
export function OrderTable({ orders }: OrderTableProps) { ... }

// ❌ ห้ามใช้ default export สำหรับ components
export default function OrderTable() { ... }

// ⚠️ ยกเว้น page.tsx, layout.tsx — Next.js บังคับใช้ default export
export default async function OrdersPage() { ... }
```

## Styling — Tailwind + shadcn/ui

### shadcn/ui Setup

```bash
# เพิ่ม component จาก shadcn/ui
pnpm dlx shadcn@latest add button
pnpm dlx shadcn@latest add table
pnpm dlx shadcn@latest add dialog
```

### Utility: `cn()` helper

```typescript
// src/lib/utils.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### ตัวอย่างการใช้

```tsx
import { cn } from '@/lib/utils';
import { Button } from '@/components/ui/button';

export function ActionButton({ variant, className }: Props) {
  return (
    <Button
      className={cn(
        'rounded-lg px-4 py-2',
        variant === 'danger' && 'bg-red-500 hover:bg-red-600',
        className,
      )}
    >
      Action
    </Button>
  );
}
```

## Environment Variables

```bash
# .env.example
NEXT_PUBLIC_API_URL=             # Backend API URL (public, exposed to browser)
NEXT_PUBLIC_APP_NAME=            # App display name

# Server-only (ห้ามใส่ NEXT_PUBLIC_ prefix)
API_SECRET_KEY=                  # Secret key สำหรับ server-side only
DATABASE_URL=                    # Direct DB access (if needed)
```

> **สำคัญ:** ตัวแปรที่ขึ้นต้นด้วย `NEXT_PUBLIC_` จะถูกส่งไป browser — ห้ามใส่ secret!

## Timezone Display

```typescript
// แสดงเวลาเป็น GMT+7 เสมอ
import { format } from 'date-fns-tz';

export function formatThaiDate(date: Date | string): string {
  return format(new Date(date), 'dd/MM/yyyy HH:mm', {
    timeZone: 'Asia/Bangkok',
  });
}
```

## Port Convention

| Project Type | Port | ตัวอย่าง |
|-------------|------|----------|
| Frontend (Next.js) | `:3000` | oms-webapp |
| Backend (NestJS) | `:3001–3099` | oms-order |
| Dev tools | `:4000+` | VitePress, dashboards |

## Testing

```bash
# Run tests
pnpm test

# Watch mode
pnpm test:watch

# Type checking
pnpm tsc --noEmit
```

## Useful Links

- Architecture: `knowledge/ARCHITECTURE.md`
- Domain terms: `knowledge/DOMAIN.md`
- Conventions: `knowledge/CONVENTIONS.md`
- Backend docs: `demo/new-project/BACKEND.md`
