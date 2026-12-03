[English](README.md) | [Українська](README.uk.md) | **Русский**

# Loan Decision Workbench

Full-stack приложение для андеррайтинга кредитных заявок на **Next.js App Router**, **Fastify + tRPC**, **Prisma** и **PostgreSQL**. Реализует двухуровневое согласование заявок (принцип «четырёх глаз») с оптимистичным контролем конкурентности, атомарным журналом аудита и строгим разграничением ролей.

Полный инженерный аудит, разбор граничных случаев и задокументированные компромиссы приведены в [REVIEW.md](REVIEW.md).

## Схема состояний и инварианты

```text
PENDING_REVIEW ──[APPROVE <= €10,000]──────────────▶ APPROVED (финальный)
       │
       ├──[APPROVE > €10,000]──▶ PENDING_CONFIRMATION ──[CONFIRM другим андеррайтером]──▶ APPROVED (финальный)
       │                                │
       │                                └──[REJECT любым андеррайтером]──▶ REJECTED (финальный, сумма очищена)
       └──[REJECT]────────────────────────────────────────────────────────▶ REJECTED (финальный)
```

- **Двустороннее согласование:** одобрение свыше `1 000 000` минорных единиц (€10 000) переводит заявку в `PENDING_CONFIRMATION` с фиксацией `proposedById`. Подтвердить должен другой `UNDERWRITER` (самоподтверждение возвращает `FORBIDDEN`).
- **Оптимистичная конкурентность на уровне БД:** `applyDecision` выполняется в единой транзакции Prisma `$transaction` через условный `updateMany({ where: { id, status: { in: expectedStatuses } } })`. Параллельные решения по одной заявке дают ровно один успех и один `CONFLICT`.
- **Атомарный журнал аудита:** каждый переход записывает строку аудита в той же транзакции; ошибка записи аудита откатывает решение. Оба FK (`actorId`, `proposedById`) имеют `ON DELETE RESTRICT`.
- **Усиление безопасности:** принимать решения может только `UNDERWRITER` (`SUPPORT` отклоняется); dev-авторизация по заголовкам работает по принципу fail-closed; кастомный `errorFormatter` вырезает стектрейсы; PII клиента не попадает в логи.
- **Точный парсинг сумм:** фронтенд переводит суммы в минорные единицы целочисленной арифметикой без погрешностей float и проверяет границы (`1` .. `2 147 483 647`, `<= requestedAmountMinor`).
- **Уведомления после коммита:** `LoanNotifier` вызывается после фиксации транзакции с изоляцией ошибок.

## Стек

- **Монорепозиторий:** TypeScript 5, pnpm workspaces, Turborepo
- **Web:** Next.js App Router, React, tRPC client
- **API:** Fastify, tRPC, Zod
- **Данные:** Prisma, PostgreSQL (плюс Redis в Docker Compose)
- **Тесты и проверки:** Vitest, Testing Library, ESLint, Prettier

## Быстрый старт

Требования: Node.js 24+, pnpm 10+, Docker.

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
- Health: `http://localhost:4000/health`

Проверки качества:

```bash
pnpm test
pnpm lint
pnpm format:check
pnpm build
```
