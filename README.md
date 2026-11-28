# Patrol — QR-контроль обходов охраны

Система контроля обходов охраны: **Объект → Маршрут → Точки** (QR-наклейки).
Android-приложение охранника (офлайн + синхронизация), веб-кабинет диспетчера,
автофиксация нарушений (пропуск обхода / непройденные точки), отчёты, аудит.

## Стек

| Компонент | Технологии |
|---|---|
| Backend | Python 3.12, FastAPI, SQLAlchemy 2, PostgreSQL 16, APScheduler, JWT (argon2) |
| Web-кабинет | React 18 + TypeScript + Vite, TanStack Query |
| Android | Kotlin + Compose + Room + CameraX + ML Kit |
| Инфраструктура | Docker Compose (db → migrate → backend → web), Alembic-миграции |
| CI | GitHub Actions: тесты + миграции + docker-build, android-apk |

## Быстрый старт (Docker)

```bash
git clone https://github.com/Vlad2088/patrol.git
cd patrol
cp .env.example .env          # заполнить POSTGRES_PASSWORD и JWT_SECRET
docker compose up -d
```

После старта:
- веб-кабинет: `http://localhost:8000`
- API: `http://localhost:8000/api/v1` (docs: `/api/docs`)
- первый вход админом: логин `admin`, пароль создаётся при инициализации
  (на проде см. docs/deploy.md — восстановление доступа)

Проверки: `docker compose ps` — db (healthy), migrate (Exited 0), backend, web (Up).

## Переменные окружения

См. `.env.example`. Основные:

| Переменная | Назначение | По умолчанию |
|---|---|---|
| POSTGRES_PASSWORD | пароль БД | обязателен |
| JWT_SECRET | подпись токенов (openssl rand -hex 32) | обязателен |
| POSTGRES_USER / POSTGRES_DB | БД | patrol / patrol |
| PATROL_WEB_PORT | порт кабинета на хосте | 8000 |
| FACILITY_TZ | пояс объектов (отображение времени) | Asia/Kamchatka |
| CORS_ORIGINS | origins для dev-режима (npm run dev) | localhost:5173 |

## Локальная разработка без Docker

Backend (нужен PostgreSQL, например `docker run -d -p 5432:5432 -e POSTGRES_USER=patrol -e POSTGRES_PASSWORD=patrol -e POSTGRES_DB=patrol postgres:16-alpine`):

```bash
cd backend
uv venv && uv pip install -r requirements.txt   # или pip
cp ../.env.example .env                          # POSTGRES_HOST=localhost
alembic upgrade head                             # схема — ТОЛЬКО миграциями
uvicorn app.main:app --reload --port 8100
```

Web:

```bash
cd web
npm ci
npm run dev        # Vite :5173, CORS на backend (см. CORS_ORIGINS)
```

Тесты (SQLite in-memory, PostgreSQL не нужен):

```bash
cd backend
python -m pytest app/tests -q
```

## Схема БД и миграции (Alembic)

Схема управляется **только** миграциями — `create_all` в коде нет (in-memory
fixture в тестах не в счёт). Девелоперский цикл:

```bash
cd backend
# 1) правка моделей в app/models/__init__.py
alembic revision --autogenerate -m "describe change"
# 2) СВЕРИТЬ сгенерированный файл в migrations/versions/:
#    autogenerate не видит PG-only вещи (напр. array_length-констрейнты) — добавить руками
# 3) применить и проверить
alembic upgrade head
alembic check                # "No new upgrade operations detected" = ок
python -m pytest app/tests -q
```

Существующая база без Alembic (dev-стенд): `alembic stamp 0001` — штамповка без
изменения данных (подробнее — docs/deploy.md).

## Структура репозитория

```text
backend/            FastAPI: app/ (models, routers, services, core), migrations/ (Alembic)
web/                React-кабинет (src/), nginx.conf, Dockerfile
android/            Kotlin-приложение (Compose, Room, офлайн-синк)
docs/               tz.md (ТЗ), deploy.md (прод-развёртывание), инструкции
specs/              SDD-артефакты (spec-kit): спеки, планы, задачи
docker-compose.yml  полный стек: db → migrate → backend → web
```

## Документация

- [docs/tz.md](docs/tz.md) — техническое задание
- [docs/deploy.md](docs/deploy.md) — прод-развёртывание, HTTPS, бэкапы, обновление
- [docs/Инструкция_оператор_и_охранник.txt](docs/Инструкция_оператор_и_охранник.txt)
- Android: сборка APK через CI (Actions → android-apk → артефакт)

## Дополнительно

- Время везде отображается в поясе объекта (`FACILITY_TZ`), не устройства/браузера.
- Все админ-операции — через API (попадают в audit_logs); прямой SQL к users запрещён.
- Идемпотентность: материализация обходов, автофиксация нарушений, sync-запросы —
  безопасны при повторах (unique-констрейнты).
