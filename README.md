# Lulu Booking (Hakaton)

Next.js приложение для бронирований + админк + crm и тд. ORM — Prisma.

## Требования

- Node.js: **18+** (рекомендуется LTS)
- npm: **9+**
- (Опционально) Docker — если хотите использовать Postgres вместо SQLite

## Запуск проекта (рекомендуемый) — SQLite

По умолчанию проект настроен на SQLite (см. `prisma/schema.prisma`). База хранится в файле, **отдельно поднимать БД не нужно**.

0) Удалите лишний мусор
```bash
rm -rf node_modules package-lock.json
```

1) Установите все зависимсоти
```bash
npm install
```

2) Создать файл окружения:
```bash
cp .env.example .env
```

3. Запуск Бд Prisma
```bash
npm run prisma:studio
```

4) Запустить проект:
```bash
npm run dev
```
Откройте: http://localhost:3000

## Скрипты

- `npm run dev` — dev сервер Next.js
- `npm run build` / `npm run start` — production сборка/запуск
- `npm run lint` — линтер
- `npm run prisma:generate` — сгенерировать Prisma Client
- `npm run prisma:migrate` — миграции (dev)
- `npm run prisma:seed` — сидинг тестовых данных
- `npm run prisma:studio` — Prisma Studio

## Стек / технологии

- **Next.js 14 (App Router)** — страницы в `app/`, API в `app/api/**/route.ts`
- **React 18**
- **TypeScript**
- **Prisma ORM** + **SQLite** (по умолчанию)
- UI:
  - **Tailwind CSS** (+ `tailwindcss-animate`)
  - **Radix UI** компоненты
  - **lucide-react** (иконки)
- Формы и валидация:
  - **react-hook-form**
  - **zod** (+ `@hookform/resolvers`)
- Данные на клиенте:
  - **@tanstack/react-query**

Интеграции:
- **PayKeeper** — создание платежа, проверка статуса, webhook
- **AmoCRM** — создание контакта/сделки, смена статуса
- Email:
  - **SendGrid** (через `@sendgrid/mail`) или
  - **SMTP** (через `nodemailer`)

## Архитектура (в двух словах)

- Frontend и backend живут в одном Next.js приложении.
- Backend реализован через **Route Handlers** (`app/api/...`).
- Доступ к БД — через Prisma Client (`lib/prisma.ts`).
- Валидация данных форм/запросов — через Zod (`lib/validations.ts`).
- Админка защищена cookie-сессией (`admin_session`) + `middleware.ts`.

## Структура проекта

- `app/` — страницы (App Router)
  - `app/booking/*` — публичное бронирование
  - `app/payment/*` — страницы оплаты/проверок
  - `app/admin/*` — админка (слоты, бронирования, тарифы)
  - `app/api/*` — API (Next route handlers)
- `components/` — UI и компоненты бронирования
- `lib/` — интеграции и утилиты:
  - `lib/prisma.ts` — Prisma client singleton
  - `lib/paykeeper.ts` — PayKeeper клиент
  - `lib/amocrm.ts` — AmoCRM клиент
  - `lib/email.ts` — email (SendGrid/SMTP)
  - `lib/auth.ts` — админ-сессия (cookie)
  - `lib/validations.ts` — Zod-схемы
- `prisma/` — схема, миграции, сид

## API (основные ручки)

Публичные:
- `GET /api/slots` — список слотов
- `GET /api/slots/:id` — слот по id
- `GET /api/tariffs` — тарифы
- `POST /api/bookings` — создать бронирование
- `GET /api/bookings` — список/поиск бронирований (если используется)
- `GET /api/bookings/:id` — бронирование по id

Оплата (PayKeeper):
- `POST /api/payments/create` — создать ссылку на оплату по `bookingId`
- `POST /api/payments/check` — проверить статус оплаты
- `POST /api/payments/webhook` — webhook от PayKeeper

Интеграции/сервисные:
- `GET /api/amocrm/status` — статус интеграции AmoCRM (health)
- `GET /api/email/status` — статус email (health)
- `POST /api/email/test` — тестовое письмо (если настроен провайдер)

Админ:
- `POST /api/admin/login` — логин
- `POST /api/admin/logout` — логаут
- `POST /api/admin/slots` — создание/управление слотами
- `GET/DELETE /api/admin/slots/:id` — просмотр/удаление слота

