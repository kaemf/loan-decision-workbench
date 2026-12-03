**English** | [Українська](README.uk.md) | [Русский](README.ru.md)

# Loan Decision Workbench

Full-stack loan underwriting application built with **Next.js App Router**, **Fastify + tRPC**, **Prisma**, and **PostgreSQL**. Implements a two-underwriter (four-eyes) manual approval workflow with optimistic concurrency control, atomic audit logging, and strict role-based access boundaries.

See [REVIEW.md](REVIEW.md) for the full architectural audit, edge-case hardening notes, and documented production tradeoffs.

## Workflow & Invariants

```text
PENDING_REVIEW ──[APPROVE <= €10,000]──────────────▶ APPROVED (terminal)
       │
       ├──[APPROVE > €10,000]──▶ PENDING_CONFIRMATION ──[CONFIRM by 2nd underwriter]──▶ APPROVED (terminal)
       │                                │
       │                                └──[REJECT by any underwriter]──▶ REJECTED (terminal, amount cleared)
       └──[REJECT]──────────────────────────────────────────────────────▶ REJECTED (terminal)
```

- **Four-eyes dual control:** approvals above `1,000,000` minor units (€10,000) transition to `PENDING_CONFIRMATION` and record `proposedById`. A second, distinct `UNDERWRITER` must confirm (self-confirmation returns `FORBIDDEN`).
- **Optimistic concurrency at the database layer:** `applyDecision` executes inside a single Prisma `$transaction` using a conditional `updateMany({ where: { id, status: { in: expectedStatuses } } })`. Concurrent decisions on the same application produce exactly one success and one `CONFLICT`.
- **Atomic immutable audit trail:** every state transition inserts an audit record in the same DB transaction as the status update; if the audit write fails, the entire decision rolls back. Both `actorId` and `proposedById` use `ON DELETE RESTRICT` to preserve financial provenance.
- **Role & boundary hardening:** only `UNDERWRITER` sessions can mutate decisions (`SUPPORT` is rejected); dev header authentication (`x-user-id`, `x-user-role`) fails closed; custom tRPC `errorFormatter` strips stack traces; logs omit customer PII (`taxId`, `nationalId`, `phone`, `email`).
- **Exact money parsing:** frontend converts euro amounts via decimal-string integer arithmetic (no IEEE-754 float drift) and validates bounds (`1` to `2,147,483,647` minor units, `<= requestedAmountMinor`).
- **Post-commit notifications:** dispatches `APPROVED`, `APPROVAL_PROPOSED`, or `REJECTED` via `LoanNotifier` after commit with failure isolation (logged without rolling back the persisted decision).

## Stack

- **Monorepo:** TypeScript 5, pnpm workspaces, Turborepo
- **Web:** Next.js App Router, React, tRPC client
- **API:** Fastify, tRPC, Zod validation
- **Data:** Prisma, PostgreSQL (plus Redis provisioned in Docker Compose)
- **Testing & QA:** Vitest, Testing Library, ESLint, Prettier

## Repository Layout

```text
apps/api/          Fastify server, tRPC router, pure state machine, repository, Vitest suite
apps/web/          Next.js App Router UI, status-aware decision form, dev role switcher, UI tests
packages/config/   Shared TypeScript, ESLint, and Prettier config
packages/db/       Prisma schema, expand-only migrations, idempotent seed script
REVIEW.md          Initial audit, adversarial review pass, rollout/rollback & residual risks
```

## Quick Start

Requirements: Node.js 24+, pnpm 10+, Docker.

```bash
corepack enable
cp .env.example .env
pnpm install --frozen-lockfile
docker compose -f docker-compose.dev.yaml up -d postgres redis
pnpm db:generate
pnpm db:migrate
pnpm db:seed
pnpm dev
```

- Web UI: `http://localhost:3000`
- tRPC API: `http://localhost:4000/trpc`
- Health check: `http://localhost:4000/health`

Stop infrastructure without removing data:

```bash
docker compose -f docker-compose.dev.yaml down
```

### Dev Container

Alternatively, open the repository in VS Code with the Dev Containers extension and choose **Reopen in Container** (provisions Node.js, pnpm, PostgreSQL, and Redis automatically), then run `pnpm dev`.

## Quality Checks

```bash
pnpm test
pnpm lint
pnpm format:check
pnpm build
```
