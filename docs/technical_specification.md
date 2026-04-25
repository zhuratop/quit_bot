# quit_bot# ТЗ для Codex: Telegram Habit Bot + Mini App

Версия: `v1.0-codex`
Цель: дать Codex не абстрактное продуктовое описание, а конкретное задание на реализацию рабочего MVP Telegram-бота и Telegram Mini App.

---

## 0. Как использовать это ТЗ

1. Создай пустой репозиторий `habit-telegram-bot`.
2. Создай в корне файл `AGENTS.md` и вставь туда раздел **1. AGENTS.md**.
3. Открой Codex и вставь раздел **2. Главный prompt для Codex**.
4. После первой реализации запускай отдельные задачи из раздела **17. Задачи для параллельной доработки**.
5. Принимай результат только по разделу **16. Definition of Done**.

---

## 1. AGENTS.md

Скопировать в корень репозитория как файл `AGENTS.md`.

```md
# AGENTS.md

You are building a production-ready MVP for a Telegram habit tracker bot with a Telegram Mini App.

## Product goal
Build a Telegram bot and Mini App that help users create good habits, quit bad habits, receive daily reminders, check in, track streaks, and get personalized motivation.

## Language
- User-facing text must be Russian by default.
- Code, identifiers, comments, docs, and commit messages should be English.
- Keep the code clean, modular, typed, and testable.

## Tech stack
Use this stack:
- Node.js 22+
- TypeScript
- pnpm workspaces
- Fastify for HTTP API
- grammY for Telegram bot
- React + Vite + TypeScript for Mini App
- Tailwind CSS for UI
- Prisma ORM
- PostgreSQL
- Redis
- BullMQ for background jobs
- Zod for runtime validation
- Vitest for tests
- Docker Compose for local infrastructure

## Architecture principles
- Telegram webhook handling must be fast.
- Heavy operations must go through BullMQ workers.
- The app must run locally without real Telegram or OpenAI keys through mock mode.
- All external integrations must be behind adapters and interfaces.
- Use idempotency for Telegram updates, check-ins, and notifications.
- Do not store secrets in code.
- Prefer simple, robust implementation over clever abstractions.

## Required monorepo structure
apps:
- api: Fastify API and Telegram webhook endpoint
- bot: bot handlers and conversational flows
- worker: BullMQ workers
- scheduler: recurring notification scheduler
- miniapp: Telegram Mini App frontend

packages:
- db: Prisma schema and database client
- shared: shared types, Zod schemas, constants, date and streak logic
- ai: OpenAI or LLM adapter and fallback logic
- telegram: Telegram helpers, initData validation, keyboards
- config: typed environment config

infra:
- docker-compose.yml

docs:
- ARCHITECTURE.md
- API.md
- RUNBOOK.md

## Quality requirements
- Every package must pass TypeScript checks.
- Add meaningful unit tests for core logic.
- Add API tests where practical.
- Add seed data for local development.
- Provide README with setup, env vars, run commands, testing, and Telegram setup.
- Keep files small and module boundaries clear.

## UI requirements
The Mini App must feel polished:
- mobile-first layout;
- card-based dashboard;
- light and dark theme support using Telegram theme variables where possible;
- loading, empty, success, and error states;
- clear primary actions;
- no clutter.

## Safety requirements
This is not a medical or psychological treatment product.
For dangerous cases, self-harm, severe addiction, eating disorders, or medical withdrawal risk, the bot must respond safely and recommend professional help.
Do not shame users after relapse.
Do not generate manipulative or guilt-based motivation.

## Development behavior
Do not ask unnecessary clarifying questions. Make sensible choices and document assumptions in README or docs.
```

---

## 2. Главный prompt для Codex

Скопировать в Codex как основную задачу.

```md
Build a production-ready MVP monorepo for a Telegram Habit Bot with a Telegram Mini App.

## Product summary
Users open a Telegram bot and can type or send a voice message describing habits they want to build or quit. The bot extracts structured habits, asks for confirmation, schedules daily reminders, collects check-ins, tracks streaks, and gives supportive motivation. The Telegram Mini App provides a polished dashboard for habit management and progress tracking.

## Main deliverables
Create a complete working repository with:
1. Telegram bot backend.
2. Fastify REST API.
3. React and Vite Telegram Mini App.
4. PostgreSQL database via Prisma.
5. Redis and BullMQ queues.
6. Worker service for AI, STT, notifications, and stats jobs.
7. Scheduler service for daily reminders and weekly reports.
8. Docker Compose local setup.
9. Mock mode for local development without Telegram and OpenAI credentials.
10. Tests, README, and architecture docs.

## Required stack
- Node.js 22+
- TypeScript
- pnpm workspaces
- Fastify
- grammY
- React + Vite + TypeScript
- Tailwind CSS
- Prisma
- PostgreSQL
- Redis
- BullMQ
- Zod
- Vitest
- Docker Compose

## Local run requirement
The project must run locally in mock mode:

pnpm install
pnpm db:migrate
pnpm db:seed
pnpm dev

In mock mode:
- API works.
- Mini App works.
- Bot handlers can be tested locally.
- AI extraction uses deterministic fallback.
- STT returns a mock transcript.
- Notification sending is logged instead of sent.

## Repository structure
Create this structure:

habit-telegram-bot
  AGENTS.md
  README.md
  package.json
  pnpm-workspace.yaml
  tsconfig.base.json
  .env.example
  .gitignore
  apps
    api
    bot
    worker
    scheduler
    miniapp
  packages
    db
    shared
    ai
    telegram
    config
  infra
    docker-compose.yml
  docs
    ARCHITECTURE.md
    API.md
    RUNBOOK.md

## Core user stories
Implement:
1. User can start the bot with /start and complete onboarding.
2. User can create a habit by typing natural language.
3. User can create a habit by sending a voice message.
4. User can confirm or edit extracted habit details before saving.
5. User receives daily reminders according to timezone and preferred time.
6. User can check in with buttons: done, partial, missed, skipped, relapse.
7. User can see habits and progress in the Mini App.
8. User can archive a habit.
9. User can change reminder settings.
10. User can request deletion of data.
11. Admin can view basic aggregated stats.

## Bot commands
Implement:
- /start
- /help
- /new
- /habits
- /progress
- /settings
- /pause
- /delete_data
- /admin_stats for whitelisted admins only

## Bot main menu
Use reply keyboard or inline keyboard:
- ➕ Новая привычка
- ✅ Чек-ин на сегодня
- 📊 Прогресс
- 🔥 Стрики
- ⚙️ Настройки
- 🧠 Совет дня
- 🌐 Открыть приложение

## Habit types
Support:
- BUILD: build a useful habit, for example reading every day.
- QUIT: quit a harmful habit, for example smoking.
- LIMIT: limit behavior, for example social media under 30 minutes.
- GOAL: repeated actions toward a goal, for example prepare for an exam.

## Check-in statuses
Support:
- DONE
- PARTIAL
- MISSED
- SKIPPED
- RELAPSE

RELAPSE is mainly for QUIT habits.

## Database
Use Prisma. Implement these models:
- User
- Habit
- Checkin
- Notification
- UserEvent
- AiInteraction
- ProcessedTelegramUpdate

Required enums:
- HabitType: BUILD, QUIT, LIMIT, GOAL
- HabitStatus: ACTIVE, PAUSED, ARCHIVED, DELETED
- FrequencyType: DAILY, WEEKLY, CUSTOM_DAYS
- CheckinStatus: DONE, PARTIAL, MISSED, SKIPPED, RELAPSE
- CheckinSource: BOT, MINIAPP, SYSTEM
- NotificationType: MORNING_INTENTION, ACTION_REMINDER, EVENING_CHECKIN, MOTIVATION, WEEKLY_REPORT, RELAPSE_RECOVERY
- NotificationStatus: PENDING, SENT, FAILED, CANCELLED
- CommunicationStyle: SUPPORTIVE, STRICT, FRIENDLY, MINIMAL, FUNNY

Important DB constraints:
- User.telegramId must be unique.
- Checkin must be unique by userId, habitId, date.
- Notification.idempotencyKey must be unique.
- ProcessedTelegramUpdate.updateId must be unique.

## API endpoints
Implement REST API:
GET /health
GET /api/me
PATCH /api/me
GET /api/dashboard
GET /api/habits
POST /api/habits
GET /api/habits/:id
PATCH /api/habits/:id
DELETE /api/habits/:id
POST /api/habits/:id/checkins
GET /api/habits/:id/stats
GET /api/stats/weekly
PATCH /api/settings
POST /api/delete-data
POST /telegram/webhook
POST /api/ai/extract-habits

Mini App authentication:
- Mini App sends Telegram initData to backend.
- Backend validates initData signature.
- If valid, backend resolves or creates the user.
- For local development, allow MOCK_AUTH=true with a mock Telegram user.

Use Zod schemas for all request and response DTOs.

## Bot flow

Start message:
Привет 👋
Я помогу тебе создать новую привычку или бросить старую.
Можно написать текстом или надиктовать голосом.

Что хочешь изменить?

If first launch:
- create user;
- ask consent;
- ask timezone or infer default;
- ask communication style;
- then ask for first habit.

Natural language habit creation:
When user sends: Хочу бросить курить и начать бегать 3 раза в неделю
The bot must extract one or more habit candidates and ask for confirmation.

Confirmation example:
Я понял так:

1. Бросить курить
Тип: бросить
Напоминание: каждый день

2. Бегать
Тип: создать
Частота: 3 раза в неделю

Создать эти привычки?

Buttons:
- ✅ Создать
- ✏️ Изменить
- ❌ Отмена

Voice habit creation:
1. Download Telegram voice file.
2. Put transcription job into voice_transcription queue.
3. Transcribe through AI adapter or mock transcriber.
4. Run same habit extraction pipeline as text.
5. Show confirmation.

Daily check-in message:
Как сегодня с привычкой «habitTitle»?

Buttons:
- ✅ Выполнил
- ⚠️ Частично
- ❌ Не получилось
- ⏭ Пропустить
- 💥 Срыв

After check-in:
- save status idempotently;
- update stats;
- send supportive response;
- never shame the user.

Relapse response:
Один срыв не обнуляет путь. Это данные, а не приговор.
Что стало триггером сегодня?

Save user's comment if provided.

## AI package
Create packages/ai with interface AiService.

Required methods:
- extractHabits(input): extracts structured habits from text.
- generateMotivation(input): creates short safe motivational messages.
- transcribeVoice(input): transcribes voice to text.

Implement:
1. OpenAiService: uses OpenAI APIs if OPENAI_API_KEY is present.
2. MockAiService: deterministic fallback for tests and local dev.

Keep models configurable through env:
- OPENAI_TEXT_MODEL
- OPENAI_STT_MODEL

Mock extraction must recognize simple Russian phrases:
- бросить курить → QUIT, title: Курение
- читать → BUILD, title: Чтение
- бегать → BUILD, title: Бег
- соцсети, тик ток, tiktok → LIMIT, title: Соцсети
- экзамен → GOAL, title: Подготовка к экзамену

If nothing is found, return clarificationQuestion.

## Queues
Use BullMQ with Redis.
Queues:
- voice_transcription
- habit_extraction
- notification_send
- motivation_generation
- stats_recompute
- weekly_report

Each job must have:
- idempotency key where relevant;
- retries with exponential backoff;
- structured logging;
- error handling.

## Scheduler
Scheduler service must:
- run periodically;
- find due reminders from DB;
- enqueue notification_send jobs;
- avoid duplicate jobs using Notification.idempotencyKey;
- support user timezone and habit reminder time.

For MVP, implement polling scheduler every 60 seconds.

## Mini App
Build polished Telegram Mini App in apps/miniapp.

Screens:
1. Dashboard:
   - greeting;
   - today progress;
   - habit cards;
   - quick check-in buttons;
   - streak summary;
   - motivational card.
2. Habit list:
   - active habits;
   - paused habits;
   - archived habits.
3. Habit detail:
   - title;
   - type;
   - current streak;
   - best streak;
   - completion rate;
   - calendar grid;
   - recent check-ins;
   - edit and archive buttons.
4. New habit:
   - natural language input;
   - manual fields;
   - optional voice placeholder;
   - preview extracted habit before saving.
5. Settings:
   - timezone;
   - communication style;
   - default reminder time;
   - pause notifications;
   - delete data.

UI design:
- mobile-first;
- Tailwind CSS;
- card-based layout;
- rounded 2xl cards;
- clean gradients allowed;
- support Telegram dark and light theme;
- use Telegram WebApp SDK safely;
- show loading, empty, success, and error states.

Mini App must work in browser dev mode too.

## Security
- Validate Telegram Mini App initData on backend.
- Validate Telegram webhook secret token if configured.
- Sanitize and validate all user input.
- Add rate limiting for API routes and webhook.
- Do not log raw secrets or sensitive personal data.
- Keep admin commands behind ADMIN_TELEGRAM_IDS allowlist.
- Add user data deletion endpoint.

## Environment variables
Create .env.example with:
NODE_ENV=development
APP_ENV=local
APP_PUBLIC_URL=http://localhost:3000
API_PORT=3000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/habit_bot
REDIS_URL=redis://localhost:6379
TELEGRAM_BOT_TOKEN=
TELEGRAM_WEBHOOK_SECRET=
TELEGRAM_WEBHOOK_URL=
TELEGRAM_MINIAPP_URL=http://localhost:5173
OPENAI_API_KEY=
OPENAI_TEXT_MODEL=gpt-5.5
OPENAI_STT_MODEL=gpt-4o-mini-transcribe
MOCK_AUTH=true
MOCK_TELEGRAM=true
MOCK_AI=true
ADMIN_TELEGRAM_IDS=
LOG_LEVEL=info

If exact model availability differs, keep models configurable through env and do not hardcode them deeply.

## Docker Compose
Create local Docker Compose with:
- postgres;
- redis;
- optional adminer or pgadmin.

## Package scripts
Root package.json should include:
- dev
- build
- test
- lint
- typecheck
- db:generate
- db:migrate
- db:seed

## Testing
Add tests for:
- habit extraction fallback;
- streak calculation;
- check-in idempotency;
- notification idempotency;
- Telegram initData validation helper;
- API validation schemas;
- safety classifier basic cases.

## Documentation
Create README.md with:
- project overview;
- architecture overview;
- setup instructions;
- env vars;
- local development;
- how to run tests;
- how to configure Telegram bot;
- how to configure Mini App URL in BotFather;
- production notes.

Create docs/ARCHITECTURE.md with:
- service diagram;
- data flow for text habit creation;
- data flow for voice habit creation;
- data flow for reminders;
- failure modes and fallbacks.

Create docs/API.md with all endpoints and DTOs.

Create docs/RUNBOOK.md with:
- how to restart services;
- how to inspect queues;
- how to replay failed jobs;
- how to backup DB;
- how to rotate secrets;
- common Telegram webhook issues.

## Implementation order
1. Monorepo setup.
2. Shared types and config.
3. Prisma schema and DB package.
4. API service with health and basic CRUD.
5. Bot service with commands and local mock mode.
6. AI package with mock extraction and OpenAI adapter skeleton.
7. Queue and worker setup.
8. Scheduler and notification logic.
9. Mini App UI.
10. Tests and docs.
11. Final cleanup.

## Definition of complete
The task is complete only if:
- pnpm install succeeds.
- pnpm build succeeds.
- pnpm test succeeds.
- pnpm typecheck succeeds.
- pnpm dev starts all apps in local and mock mode.
- Mini App opens locally and shows seeded user and habits.
- API endpoints work in mock auth mode.
- Bot handlers are implemented and testable.
- Queue workers can process mock jobs.
- README explains how to connect real Telegram and OpenAI credentials.
```

---

## 3. Product brief

Telegram-бот помогает пользователю создать полезные привычки или бросить вредные. Пользователь может написать или надиктовать цель свободным языком. Бот превращает это в структурированный план, каждый день напоминает, собирает чек-ины, показывает прогресс и поддерживает после пропусков или срывов.

Главный MVP-цикл:

```text
Создал привычку → получил напоминание → отметил день → увидел прогресс → получил поддержку → повторил завтра
```

Главная ставка: простой ежедневный цикл внутри Telegram, а не сложный коучинг.

---

## 4. Архитектура

Выбран TypeScript-монорепозиторий, потому что он позволяет использовать общие типы между backend и frontend.

Компоненты:

```text
Telegram Bot API
  ↓
apps/api: webhook + REST API
  ↓
PostgreSQL + Redis + BullMQ
  ↓
apps/worker: AI, STT, notifications, stats
  ↓
apps/scheduler: due reminders
  ↓
apps/miniapp: Telegram Mini App
```

---

## 5. Структура репозитория

```text
habit-telegram-bot
  AGENTS.md
  README.md
  package.json
  pnpm-workspace.yaml
  tsconfig.base.json
  .env.example
  .gitignore

  apps
    api
      src
        index.ts
        server.ts
        routes
        plugins
        modules
          users
          habits
          checkins
          dashboard
          settings
          telegram

    bot
      src
        index.ts
        bot.ts
        commands
        handlers
        keyboards
        flows
        messages

    worker
      src
        index.ts
        queues.ts
        processors
          voice-transcription.processor.ts
          habit-extraction.processor.ts
          notification-send.processor.ts
          motivation-generation.processor.ts
          stats-recompute.processor.ts
          weekly-report.processor.ts

    scheduler
      src
        index.ts
        notification-scheduler.ts

    miniapp
      src
        main.tsx
        App.tsx
        api
        components
        pages
          DashboardPage.tsx
          HabitsPage.tsx
          HabitDetailPage.tsx
          NewHabitPage.tsx
          SettingsPage.tsx
        hooks
        lib
        styles

  packages
    db
      prisma
        schema.prisma
        seed.ts
      src
        client.ts
        index.ts

    shared
      src
        schemas
        types
        constants.ts
        date.ts
        streaks.ts
        safety.ts
        index.ts

    ai
      src
        ai-service.ts
        openai-service.ts
        mock-ai-service.ts
        prompts.ts
        schemas.ts
        index.ts

    telegram
      src
        init-data.ts
        webhook.ts
        keyboards.ts
        index.ts

    config
      src
        env.ts
        index.ts

  infra
    docker-compose.yml

  docs
    ARCHITECTURE.md
    API.md
    RUNBOOK.md
```

---

## 6. Модули

### API service

Отвечает за:

* REST API для Mini App;
* Telegram webhook endpoint;
* пользователей;
* привычки;
* чек-ины;
* статистику;
* настройки;
* Mini App auth через Telegram initData;
* постановку тяжёлых задач в очередь.

### Bot service

Отвечает за:

* команды;
* inline и reply keyboards;
* сценарии создания привычек;
* чек-ины;
* отправку сообщений;
* admin-команды.

### Worker service

Отвечает за:

* распознавание голоса;
* извлечение привычек из текста;
* генерацию мотивации;
* отправку уведомлений;
* пересчёт статистики;
* недельные отчёты.

### Scheduler service

Раз в 60 секунд:

* ищет due-уведомления;
* создаёт новые уведомления для активных привычек;
* ставит задачи отправки в BullMQ;
* не допускает дублей через idempotencyKey.

### Mini App

Отвечает за:

* dashboard;
* список привычек;
* карточку привычки;
* создание и редактирование;
* быстрые чек-ины;
* настройки.

---

## 7. Модель данных

### User

Поля:

* id
* telegramId, unique
* username
* firstName
* lastName
* languageCode
* timezone, default Europe/Moscow
* communicationStyle, default SUPPORTIVE
* onboardingCompleted
* consentAcceptedAt
* pausedUntil
* createdAt
* updatedAt
* deletedAt

### Habit

Поля:

* id
* userId
* type: BUILD, QUIT, LIMIT, GOAL
* title
* description
* status: ACTIVE, PAUSED, ARCHIVED, DELETED
* startDate
* targetFrequencyType: DAILY, WEEKLY, CUSTOM_DAYS
* targetDaysOfWeek: array int
* reminderTime: HH:mm
* timezone
* minimumAction
* metricName
* metricUnit
* targetValue
* motivationText
* riskTriggers: string array
* relapsePlan
* createdAt
* updatedAt
* archivedAt

### Checkin

Поля:

* id
* userId
* habitId
* date
* status: DONE, PARTIAL, MISSED, SKIPPED, RELAPSE
* value
* comment
* source: BOT, MINIAPP, SYSTEM
* createdAt
* updatedAt

Constraint:

```text
unique userId, habitId, date
```

### Notification

Поля:

* id
* userId
* habitId
* type
* scheduledAt
* sentAt
* status
* telegramMessageId
* error
* retryCount
* idempotencyKey, unique
* createdAt
* updatedAt

### UserEvent

Поля:

* id
* userId
* eventType
* payload
* createdAt

### AiInteraction

Поля:

* id
* userId
* habitId
* taskType
* inputHash
* output
* modelName
* tokensUsed
* status
* error
* createdAt

### ProcessedTelegramUpdate

Поля:

* updateId, primary key
* processedAt

---

## 8. Логика привычек

### BUILD

Для создания полезной привычки.

* DONE увеличивает стрик.
* PARTIAL учитывается в completion rate, но не увеличивает стрик.
* MISSED сбрасывает текущий стрик.
* SKIPPED не сбрасывает, если это осознанный пропуск.

### QUIT

Для отказа от привычки.

* Каждый день без RELAPSE увеличивает стрик.
* RELAPSE сбрасывает текущий стрик.
* Срыв не должен восприниматься как полный провал.
* Нужно показывать общий прогресс и возвращать пользователя в процесс.

### LIMIT

Для ограничения поведения.

* DONE: лимит соблюдён.
* PARTIAL: лимит превышен незначительно.
* MISSED: лимит сильно превышен.

### GOAL

Для цели с регулярным действием. Работает похоже на BUILD, но можно показывать прогресс к цели.

---

## 9. UX сообщений бота

### /start

```text
Привет 👋
Я помогу тебе создать новую привычку или бросить старую.
Можно написать текстом или надиктовать голосом.

Что хочешь изменить?
```

### Согласие

```text
Чтобы вести прогресс и напоминания, мне нужно сохранять твои привычки, чек-ины и настройки.
Ты сможешь удалить данные в любой момент командой /delete_data.

Продолжаем?
```

Кнопки:

* ✅ Да, продолжаем
* ❌ Нет

### Выбор тона

```text
Как с тобой общаться?
```

Кнопки:

* 🤝 Мягко и поддерживающе
* 💪 Строго и дисциплинирующе
* 😄 Дружески
* ⚡ Кратко
* 😂 С юмором

### Создание привычки

```text
Напиши или надиктуй, какую привычку хочешь создать или бросить.

Например:
«Хочу читать 20 минут каждый вечер»
«Хочу бросить курить»
«Хочу сидеть в соцсетях не больше 30 минут»
```

### Подтверждение

```text
Я понял так:

habitCards

Создать?
```

Кнопки:

* ✅ Создать
* ✏️ Изменить
* ❌ Отмена

### После создания

```text
Готово 🔥
Начинаем сегодня. Я буду напоминать и помогать держать темп.

Главное — не идеальность, а возвращение к действию.
```

### Чек-ин

```text
Как сегодня с привычкой «habitTitle»?
```

Кнопки:

* ✅ Выполнил
* ⚠️ Частично
* ❌ Не получилось
* ⏭ Пропустить
* 💥 Срыв

### После успеха

```text
Отлично. +1 день к серии 🔥
Завтра не нужно геройствовать — просто повтори минимальное действие.
```

### После пропуска

```text
Окей, сегодня не вышло. Это не провал, а данные.
Что помешало?
```

### После срыва

```text
Один срыв не обнуляет путь. Это данные, а не приговор.
Ты можешь вернуться уже завтра.

Что стало триггером сегодня?
```

---

## 10. Mini App UX

### Dashboard

Блоки:

1. Header:

   * Привет, name
   * дата
   * общий прогресс дня

2. Today progress card:

   * 2/3 привычки сегодня
   * progress bar

3. Habit cards:

   * название;
   * тип;
   * стрик;
   * статус сегодня;
   * быстрые кнопки чек-ина.

4. Motivation card:

   * короткая фраза;
   * кнопка Совет дня.

5. Bottom navigation:

   * Сегодня;
   * Привычки;
   * Новая;
   * Статистика;
   * Настройки.

### Habit detail

Показывать:

* title;
* type badge;
* current streak;
* best streak;
* completion rate за 7 и 30 дней;
* календарь последних 30 дней;
* последние комментарии;
* кнопки edit и archive.

### New habit

Два режима:

1. Smart input:

   * textarea: Опиши привычку свободно;
   * кнопка Разобрать;
   * preview результата.

2. Manual input:

   * type;
   * title;
   * frequency;
   * reminder time;
   * motivation;
   * risk triggers.

### UI style

* mobile-first;
* max-width 480px;
* карточки rounded-2xl;
* светлая и тёмная тема;
* Telegram theme params;
* loading skeletons;
* empty states;
* success toasts;
* error banners.

---

## 11. Zod DTO

Codex должен создать Zod-схемы в `packages/shared/src/schemas`.

### CreateHabitSchema

Поля:

* type: BUILD, QUIT, LIMIT, GOAL
* title: string, 1 to 120 chars
* description: optional string, max 1000 chars
* targetFrequencyType: DAILY, WEEKLY, CUSTOM_DAYS
* targetDaysOfWeek: array of weekday numbers from 0 to 6
* reminderTime: optional HH:mm string
* timezone: string, default Europe/Moscow
* minimumAction: optional string, max 200 chars
* metricName: optional string, max 100 chars
* metricUnit: optional string, max 50 chars
* targetValue: optional positive number
* motivationText: optional string, max 1000 chars
* riskTriggers: array of strings, each max 120 chars
* relapsePlan: optional string, max 1000 chars

### CreateCheckinSchema

Поля:

* date: optional date string
* status: DONE, PARTIAL, MISSED, SKIPPED, RELAPSE
* value: optional number
* comment: optional string, max 1000 chars
* source: BOT, MINIAPP, SYSTEM

### ExtractHabitRequestSchema

Поля:

* text: string, 1 to 4000 chars
* timezone: optional string
* communicationStyle: SUPPORTIVE, STRICT, FRIENDLY, MINIMAL, FUNNY

---

## 12. AI и voice

### Interface

AiService должен иметь методы:

* extractHabits
* generateMotivation
* transcribeVoice

### OpenAI implementation

Требования:

* использовать OPENAI_API_KEY;
* текстовая модель из OPENAI_TEXT_MODEL;
* STT модель из OPENAI_STT_MODEL;
* использовать structured JSON output для извлечения привычек;
* при ошибке использовать fallback;
* логировать ошибку без чувствительных данных.

### Mock implementation

Mock должен распознавать:

| Текст                    | Результат                          |
| ------------------------ | ---------------------------------- |
| бросить курить           | QUIT, title: Курение               |
| читать                   | BUILD, title: Чтение               |
| бегать                   | BUILD, title: Бег                  |
| соцсети, тик ток, tiktok | LIMIT, title: Соцсети              |
| экзамен                  | GOAL, title: Подготовка к экзамену |

Если ничего не найдено:

```text
Я не до конца понял привычку. Можешь написать проще: что именно хочешь начать или бросить?
```

---

## 13. Safe-mode

Бот должен включать safe-mode, если пользователь пишет про:

* самоповреждение;
* суицид;
* тяжёлую зависимость;
* опасную отмену алкоголя, наркотиков, лекарств;
* расстройство пищевого поведения;
* насилие;
* медицинские симптомы.

Safe response:

```text
Мне важно, чтобы ты был в безопасности. Я не заменяю врача или психолога и не могу вести такие ситуации как лечение.
Если есть риск навредить себе или состояние острое — пожалуйста, обратись за срочной помощью к близким, врачу или в экстренные службы.

Я могу помочь только с безопасным трекингом простых привычек и мягкими напоминаниями.
```

Нельзя:

* давать медицинские инструкции;
* давать инструкции по опасной отмене веществ;
* стыдить;
* обещать гарантированный результат;
* использовать вину как мотивацию.

---

## 14. Очереди BullMQ

Queue names:

* voice_transcription
* habit_extraction
* notification_send
* motivation_generation
* stats_recompute
* weekly_report

Retry policy:

* notification send: 5 attempts;
* voice transcription: 3 attempts;
* habit extraction: 2 attempts;
* motivation generation: 2 attempts;
* stats recompute: 3 attempts.

Use exponential backoff.

---

## 15. Scheduler

Для активных привычек:

* если сегодня день привычки;
* если reminderTime задан;
* если пользователь не на паузе;
* если ещё нет notification с таким idempotencyKey;
* создать notification PENDING;
* поставить job notification_send.

Idempotency key format:

```text
notification:userId:habitId:notificationType:scheduledAtISO
```

MVP poll interval: 60 seconds.

---

## 16. Definition of Done

Codex должен считать задачу завершённой только если выполнены все пункты.

### Локальный запуск

```bash
pnpm install
pnpm db:migrate
pnpm db:seed
pnpm dev
```

### Проверки

```bash
pnpm build
pnpm typecheck
pnpm test
pnpm lint
```

### Функциональность

* API стартует.
* Mini App открывается локально.
* Dashboard показывает seed habits.
* Можно создать привычку через API и Mini App.
* Можно сделать check-in.
* Стрик пересчитывается.
* Bot commands реализованы.
* Worker стартует.
* Scheduler стартует.
* Mock notification отправляется в лог.
* README объясняет подключение реального Telegram-бота.

### Production readiness MVP

* env validation;
* structured logging;
* rate limiting;
* idempotency;
* fallback без AI;
* Docker Compose;
* docs.

---

## 17. Задачи для параллельной доработки

### Task A — Bot UX polishing

```md
Improve the Telegram bot UX. Add polished Russian copy, inline keyboards, callback handling, better onboarding, habit confirmation cards, and check-in flows. Keep all logic typed and tested. Do not break existing API or DB schema.
```

### Task B — Mini App UI polishing

```md
Improve the Mini App UI to look like a high-quality Telegram Mini App. Add dashboard cards, progress bars, calendar heatmap, empty states, loading skeletons, dark and light Telegram theme support, and responsive mobile-first design. Do not add unnecessary dependencies.
```

### Task C — Reminder reliability

```md
Harden the reminder scheduler and notification worker. Add idempotency tests, retry behavior, failed job logging, timezone edge cases, and documentation in RUNBOOK.md. Ensure duplicate reminders cannot be sent for the same habit, time, and type.
```

### Task D — AI structured extraction

```md
Improve the AI habit extraction pipeline. Use strict structured JSON output when OpenAI is configured. Add robust fallback parsing for Russian natural language. Add tests for multi-habit extraction, missing fields, and dangerous safety cases.
```

### Task E — Admin and analytics

```md
Add admin stats for whitelisted Telegram admins and an internal API endpoint for aggregated metrics. Include user count, active habits, check-ins today, D1 and D7 retention placeholders, failed notifications, and queue health. Do not expose personal habit text in aggregated admin stats.
```

### Task F — Production deployment docs

```md
Create production deployment documentation. Include environment variables, webhook setup, database migrations, backup strategy, queue monitoring, secret rotation, Sentry and Prometheus placeholders, and rollback plan.
```

---

## 18. Acceptance scenarios

### Scenario 1 — First launch

Given a new Telegram user
When user sends /start
Then bot creates user and starts onboarding.

### Scenario 2 — Create habit from text

Given onboarded user
When user sends «Хочу читать каждый вечер по 20 минут»
Then bot extracts habit «Чтение», type BUILD, minimum action «20 минут», and asks for confirmation.

### Scenario 3 — Create habit from voice

Given onboarded user
When user sends voice message
Then bot queues transcription, extracts habit, and asks for confirmation.

### Scenario 4 — Daily check-in

Given active habit with reminder
When reminder time comes
Then scheduler creates notification and worker sends Telegram message.

### Scenario 5 — Done check-in

Given user receives check-in
When user clicks ✅ Выполнил
Then check-in is saved and streak increases.

### Scenario 6 — Relapse

Given user has QUIT habit
When user clicks 💥 Срыв
Then relapse is saved and bot responds supportively without shame.

### Scenario 7 — Mini App dashboard

Given mock auth
When developer opens Mini App locally
Then dashboard shows seeded habits, progress, and quick check-in buttons.

### Scenario 8 — Delete data

Given user requests /delete_data
When user confirms
Then user data is soft-deleted or anonymized according to implementation docs.

---

## 19. README checklist

README должен содержать:

```md
# Habit Telegram Bot

## What it does
## Architecture
## Tech stack
## Local setup
## Environment variables
## Running with mock mode
## Running with real Telegram bot
## Setting Telegram webhook
## Setting Telegram Mini App URL in BotFather
## Running migrations
## Running seed
## Running tests
## Production deployment notes
## Troubleshooting
```

---

## 20. Что отложить после MVP

Не реализовывать в первой версии:

* платежи;
* подписки;
* социальные челленджи;
* рейтинги;
* группы;
* сложную геймификацию;
* интеграции с Apple Health и Google Fit;
* полноценный веб-админ;
* сложную ML-персонализацию;
* push-уведомления вне Telegram.

---

## 21. Главный фокус для Codex

Приоритеты:

1. Рабочий end-to-end flow.
2. Чистая архитектура.
3. Локальный запуск без ключей.
4. Типобезопасность.
5. Надёжные напоминания.
6. Хороший Mini App UX.
7. Возможность быстро вывести в production.

Финальный результат должен выглядеть как реальный MVP, который можно дорабатывать и запускать, а не как набор несвязанных файлов.
