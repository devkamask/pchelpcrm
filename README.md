# Pchelpcrm

Многопользовательская CRM для частных мастеров на Angular и PocketBase. Помогает вести учёт клиентов и заявок.

Это учебный pet-проект, в котором я практикую разработку в связке с ИИ-агентами — от постановки задач до ревью изменений.

## Быстрый старт

Нужны Node.js (`^22.22.3`, `^24.15.0` или `>=26`), pnpm и бинарник [PocketBase](https://pocketbase.io/docs/) 0.40.x в `PATH`.

```bash
pnpm install
cp .env.example .env    # заполнить PB_SUPERUSER_EMAIL и PB_SUPERUSER_PASSWORD
pnpm pb:superuser       # создать суперпользователя PocketBase
pnpm dev
```

`pnpm dev` запускает [приложение](http://localhost:4200/) и [PocketBase](http://127.0.0.1:8090/_/). `Ctrl+C` останавливает оба сервера. По отдельности их можно запустить через `pnpm start` и `pnpm pb:serve`.

## Команды

| Команда                 | Что делает                                      |
| ----------------------- | ----------------------------------------------- |
| `pnpm build`            | Собирает приложение в `dist/`                   |
| `pnpm lint`             | Проверяет код через ESLint                      |
| `pnpm test`             | Запускает unit-тесты                            |
| `pnpm test:api`         | Запускает тесты API PocketBase                  |
| `pnpm test:integration` | Запускает интеграционные тесты                  |
| `pnpm test:lint`        | Проверяет конфигурации и типы тестовых скриптов |
| `pnpm e2e`              | Запускает браузерные тесты                      |
| `pnpm pb:migrate`       | Применяет миграции PocketBase                   |
| `pnpm pb:superuser`     | Создаёт суперпользователя или меняет пароль     |

Перед первым запуском E2E установи Chromium через `pnpm exec playwright install chromium`. Тесты используют отдельный временный PocketBase.

## Production

Запусти PocketBase и SSR-сервер в отдельных терминалах.

```bash
pnpm build
pocketbase serve --dir /path/to/pb_data --migrationsDir pocketbase/pb_migrations --hooksDir pocketbase/pb_hooks --automigrate=false --http 127.0.0.1:8090
PB_DIR=/path/to/pb_data node --env-file=.env scripts/pb-superuser.mjs
PB_URL=http://127.0.0.1:8090 PORT=4000 node dist/pchelpcrm/server/server.mjs
```

[Пример конфигурации Nginx](docs/architecture.md#ожидаемая-конфигурация-nginx-пример-деплой--вне-mvp). Для резервной копии сохрани папку `pb_data`.

## Документация

[Оглавление документации разработчика](docs/README.md).
