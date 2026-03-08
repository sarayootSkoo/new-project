# Backend (NestJS) — พื้นฐานและโครงสร้าง

> เอกสารนี้อธิบายโครงสร้าง Backend ตาม conventions ของ git-central
> Stack: **NestJS 11+ | TypeScript Strict | PostgreSQL | Kafka**

## Quick Start

```bash
# สร้าง project ใหม่
pnpm create nest new-project-api
cd new-project-api
pnpm install

# Run development
pnpm dev
# → http://localhost:3001/health
```

## โครงสร้างโฟลเดอร์ (Folder Structure)

```
new-project-api/
├── CLAUDE.md                    ← AI context (ทุก project ต้องมี)
├── .env.example                 ← ตัวอย่าง env vars (commit ได้)
├── .env                         ← ค่าจริง (ห้าม commit!)
├── package.json
├── pnpm-lock.yaml               ← lock file ต้อง commit
├── tsconfig.json                ← strict: true เสมอ
├── azure-pipelines.yml          ← CI/CD config
├── docs/                        ← เอกสารเฉพาะ project
│   └── BUSINESS_OVERVIEW.md
├── specs/                       ← Implementation specs
│   └── feature-2026-03-title.md
├── src/
│   ├── main.ts                  ← Entry point (bootstrap NestJS app)
│   ├── app.module.ts            ← Root module
│   ├── common/                  ← Shared utilities
│   │   ├── decorators/
│   │   ├── filters/             ← Exception filters
│   │   ├── guards/              ← Auth guards
│   │   ├── interceptors/        ← Response transform, logging
│   │   └── pipes/               ← Validation pipes
│   ├── config/                  ← Configuration module
│   │   └── config.module.ts
│   └── modules/                 ← Feature modules
│       ├── order/               ← ตัวอย่าง module
│       │   ├── order.module.ts
│       │   ├── order.controller.ts
│       │   ├── order.service.ts
│       │   ├── order.repository.ts
│       │   ├── dto/
│       │   │   ├── create-order.dto.ts
│       │   │   └── update-order.dto.ts
│       │   ├── entities/
│       │   │   └── order.entity.ts
│       │   └── interfaces/
│       │       └── order.interface.ts
│       └── health/
│           ├── health.controller.ts
│           └── health.module.ts
└── test/
    ├── app.e2e-spec.ts
    └── jest-e2e.json
```

## สถาปัตยกรรมหลัก (Architecture Pattern)

### Controller → Service → Repository

```
HTTP Request
    ↓
Controller        ← รับ request, validate DTO, return response
    ↓
Service           ← Business logic, orchestration
    ↓
Repository        ← Database queries (TypeORM / Prisma)
    ↓
Database (PostgreSQL)
```

นี่คือ **Layered Architecture** — แต่ละ layer มีหน้าที่ชัดเจน:

| Layer | หน้าที่ | ตัวอย่าง |
|-------|---------|----------|
| **Controller** | รับ/ส่ง HTTP, validation | `@Get()`, `@Post()`, DTO validation |
| **Service** | Business rules, logic | สร้าง order, คำนวณ SLA |
| **Repository** | Data access | SQL queries, ORM operations |

### ตัวอย่างโค้ด

```typescript
// order.controller.ts
@Controller('orders')
export class OrderController {
  constructor(private readonly orderService: OrderService) {}

  @Get(':id')
  async findById(@Param('id') id: string): Promise<ApiResponse<Order>> {
    const order = await this.orderService.findById(id);
    return {
      errorCode: '',
      successful: true,
      data: order,
      requestId: generateRequestId(),
    };
  }

  @Post()
  async create(@Body() dto: CreateOrderDto): Promise<ApiResponse<Order>> {
    const order = await this.orderService.createOrder(dto);
    return {
      errorCode: '',
      successful: true,
      data: order,
      requestId: generateRequestId(),
    };
  }
}
```

```typescript
// order.service.ts
@Injectable()
export class OrderService {
  constructor(private readonly orderRepository: OrderRepository) {}

  async findById(id: string): Promise<Order> {
    const order = await this.orderRepository.findOne({ where: { id } });
    if (!order) {
      throw new ErrorException(ErrorCodes.ERR_ORDER_NOT_FOUND);
    }
    return order;
  }

  async createOrder(dto: CreateOrderDto): Promise<Order> {
    const order = this.orderRepository.create(dto);
    return this.orderRepository.save(order);
  }
}
```

## API Response Format (มาตรฐาน)

ทุก API ต้องตอบกลับในรูปแบบนี้:

```typescript
interface ApiResponse<T> {
  errorCode: string;      // "" = ไม่มี error
  successful: boolean;    // true/false
  data: T;               // ข้อมูลจริง
  requestId: string;     // tracking ID
}
```

## Naming Conventions

| ชนิด | รูปแบบ | ตัวอย่าง |
|------|--------|----------|
| ไฟล์ | `kebab-case.ts` | `order-line.service.ts` |
| Class | `PascalCase` | `OrderLineService` |
| Method | `camelCase` (ขึ้นต้นด้วย verb) | `findById()`, `createOrder()` |
| DTO | `PascalCase` + Dto | `CreateOrderDto` |
| Entity | `PascalCase` + Entity | `OrderEntity` |
| Interface | `PascalCase` (ไม่ใส่ I prefix) | `OrderStatus` |

## Error Handling

```typescript
// ❌ ห้ามทำแบบนี้
throw new Error('Order not found');

// ✅ ใช้ typed error class
throw new ErrorException(ErrorCodes.ERR_ORDER_NOT_FOUND);

// ✅ สำหรับ gRPC
throw new RpcErrorException(ErrorCodes.ERR_ORDER_NOT_FOUND);
```

## Environment Variables

```bash
# .env.example — commit ไฟล์นี้เป็นตัวอย่าง
DATABASE_HOST=
DATABASE_PORT=5432
DATABASE_NAME=
DATABASE_USER=
DATABASE_PASSWORD=
KAFKA_BROKER=
JWT_SECRET=
```

> ⚠️ ห้าม hardcode credentials ในโค้ดเด็ดขาด — ใช้ env vars เสมอ

## Communication Patterns

| Pattern | เทคโนโลยี | ใช้เมื่อ |
|---------|-----------|---------|
| REST | HTTP/JSON | Frontend ↔ Backend |
| gRPC | Protocol Buffers | Backend ↔ Backend (ภายใน) |
| Event-driven | Kafka | Async processing, cross-service |

## Timezone Rule

```typescript
// ❌ ห้ามใช้ local timezone
const now = new Date();

// ✅ เก็บ UTC ใน database, แสดงผลเป็น GMT+7
import { format } from 'date-fns-tz';
const display = format(utcDate, 'yyyy-MM-dd HH:mm:ss', {
  timeZone: 'Asia/Bangkok',
});
```

## SLA Gotcha ⚠️

ฟิลด์ `target_minutes` และ `elapsed_minutes` เก็บค่าเป็น **วินาที** ไม่ใช่นาที!
(ชื่อ field ผิด แต่แก้ไม่ได้เพราะใช้งานอยู่ทั่วระบบ — ดู ADR-002)

## Testing

```bash
# Unit tests
pnpm test

# E2E tests
pnpm test:e2e

# Watch mode
pnpm test:watch
```

## Useful Links

- Architecture: `knowledge/ARCHITECTURE.md`
- Domain terms: `knowledge/DOMAIN.md`
- Conventions: `knowledge/CONVENTIONS.md`
- ADR decisions: `knowledge/decisions/`
