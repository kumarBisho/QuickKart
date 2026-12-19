# QuickKart backend database foundation

This starter contains the initial PostgreSQL/Prisma data model and database design notes.

## Prerequisites

- Node.js LTS
- pnpm
- PostgreSQL

## Initialize Prisma

From `apps/api` after adding the NestJS package manifest:

```bash
pnpm add prisma @prisma/client
pnpm exec prisma format
pnpm exec prisma validate
pnpm exec prisma migrate dev --name init
```

Set `DATABASE_URL` using `.env` based on `.env.example`.

## Next backend implementation steps

1. Create the NestJS API bootstrap and Prisma service.
2. Add authentication and role-based authorization.
3. Implement shop-scoped access guards.
4. Implement products and inventory.
5. Implement transactional checkout and order creation.
6. Implement order state transitions and inventory reservations.
7. Implement invoice and payment records.
