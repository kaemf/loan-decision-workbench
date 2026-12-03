[English](README.md) | **Українська** | [Русский](README.ru.md)

# Loan Decision Workbench

Full-stack застосунок для андеррайтингу кредитних заявок на **Next.js App Router**, **Fastify + tRPC**, **Prisma** та **PostgreSQL**. Реалізує дворівневе погодження заявок (принцип «чотирьох очей») з оптимістичним контролем конкурентності, атомарним журналом аудиту та жорстким розмежуванням ролей.

Повний інженерний аудит, розбір крайніх випадків і задокументовані компроміси наведені у [REVIEW.md](REVIEW.md).

## Схема станів та інваріанти

```text
PENDING_REVIEW ──[APPROVE <= €10,000]──────────────▶ APPROVED (фінальний)
       │
       ├──[APPROVE > €10,000]──▶ PENDING_CONFIRMATION ──[CONFIRM іншим андеррайтером]──▶ APPROVED (фінальний)
       │                                │
       │                                └──[REJECT будь-яким андеррайтером]──▶ REJECTED (фінальний, сума очищена)
       └──[REJECT]───────────────────────────────────────────────────────────▶ REJECTED (фінальний)
```

- **Двостороннє погодження:** схвалення понад `1 000 000` мінорних одиниць (€10 000) переводить заявку в `PENDING_CONFIRMATION` із фіксацією `proposedById`. Підтвердити має інший `UNDERWRITER` (самопідтвердження повертає `FORBIDDEN`).
- **Оптимістична конкурентність на рівні БД:** `applyDecision` виконується в єдиній транзакції Prisma `$transaction` через умовний `updateMany({ where: { id, status: { in: expectedStatuses } } })`. Паралельні рішення щодо однієї заявки дають рівно один успіх і один `CONFLICT`.
- **Атомарний журнал аудиту:** кожен перехід записує рядок аудиту в тій самій транзакції; помилка запису аудиту відкочує рішення. Обидва FK (`actorId`, `proposedById`) мають `ON DELETE RESTRICT`.
- **Посилення безпеки:** приймати рішення може лише `UNDERWRITER` (`SUPPORT` відхиляється); dev-авторизація по заголовках працює за принципом fail-closed; кастомний `errorFormatter` вирізає стектрейси; PII клієнта не потрапляє в логи.
- **Точний парсинг сум:** фронтенд переводить суми в мінорні одиниці цілочисельною арифметикою без похибок float і перевіряє межі (`1` .. `2 147 483 647`, `<= requestedAmountMinor`).
- **Сповіщення після коміту:** `LoanNotifier` викликається після фіксації транзакції з ізоляцією помилок.

## Стек

- **Монорепозиторій:** TypeScript 5, pnpm workspaces, Turborepo
- **Web:** Next.js App Router, React, tRPC client
- **API:** Fastify, tRPC, Zod
- **Дані:** Prisma, PostgreSQL (плюс Redis у Docker Compose)
- **Тести та перевірки:** Vitest, Testing Library, ESLint, Prettier

## Швидкий старт

Вимоги: Node.js 24+, pnpm 10+, Docker.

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

Перевірки якості:

```bash
pnpm test
pnpm lint
pnpm format:check
pnpm build
```
