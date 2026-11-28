# Implementation Plan: Production Deployment Infrastructure (docker-compose, Alembic, README)

**Branch**: `001-docker-alembic-readme` | **Date**: 2026-11-28 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-docker-alembic-readme/spec.md`

## Summary

Этап 6 проекта patrol: перевод деплоя с ручного (uvicorn nohup, npm build, cp dist) на декларативный Docker Compose стек (db → migrate → backend → web), замена `create_all` на управляемые Alembic-миграции (baseline 0001 + штамповка существующих баз), и полная документация (README + docs/deploy.md). Спека требует 12 FR; технический подход выведен в research.md (решения D-1…D-7), контракты — в contracts/infrastructure.md.

## Technical Context

**Language/Version**: Python 3.12 (backend), TypeScript 5 / React 18 (web), Node 22 (build)

**Primary Dependencies**: FastAPI 0.115, SQLAlchemy 2.0, Alembic 1.14 (уже в requirements.txt — зависимость объявлена, но не инициализирована), uv, Docker Compose v2, nginx 1.27

**Storage**: PostgreSQL 16 (официальный образ, volume pgdata)

**Testing**: pytest (SQLite in-memory, 13 тестов) + новая CI-джоба docker-build; контракт миграций проверяется ручным прогоном quickstart.md

**Target Platform**: Linux x86_64 сервер с Docker; разработка на Windows — без изменений

**Project Type**: web-service (API + SPA-кабинет) + мобильный клиент (вне scope фичи)

**Performance Goals**: не задаются — инфраструктурная фича; скрытый SLO: `docker compose up -d` до живого API ≤ 2 мин (SC-001: ≤ 30 мин с клоном)

**Constraints**: один инстанс backend; секреты только через .env; схема меняется только через Alembic (конституция V)

**Scale/Scope**: 3 Dockerfile/compose-сервиса + 1 one-shot, 1 baseline-миграция, README, deploy.md, .env.example, 1 CI-джоба

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Принцип | Статус | Комментарий |
|---|---|---|
| I. API-First | ✅ | Контракты /api/v1 не меняются; web остаётся тонким прокси/статикой |
| II. Офлайн-устойчивость | ✅ N/A | Android не затрагивается |
| III. Идемпотентность (NON-NEGOTIABLE) | ✅ | migrate = no-op на актуальной базе; down/up сохраняет volume; повторный up — без дублей (design: D-1) |
| IV. Таймзоны | ✅ | Контейнеры работают в UTC; facility_tz передаётся конфигом, рендер не меняется |
| V. Тесты + админ через API | ✅ | Тесты остаются SQLite+create_all (in-memory — легитимно); админ-операции не затронуты; unique/PG-констрейнты переезжают в миграции |

Нарушений нет. Complexity Tracking не требуется.

## Project Structure

### Documentation (this feature)

```text
specs/001-docker-alembic-readme/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output — решения D-1…D-7
├── data-model.md        # Phase 1 output — схема + инфраструктурные сущности
├── quickstart.md        # Phase 1 output — приёмка за 5 минут
├── contracts/
│   └── infrastructure.md # Phase 1 — конфиг/сеть/миграции контракты
└── tasks.md             # Phase 2 output (/speckit-tasks — следующий шаг)
```

### Source Code (repository root)

```text
patrol/
├── docker-compose.yml        # НОВОЕ: db, migrate, backend, web (+ опц. закомм. caddy)
├── .env.example              # НОВОЕ: шаблон секретов/настроек
├── README.md                 # НОВОЕ: обзор, стек, быстрый старт, env, структура
├── backend/
│   ├── Dockerfile            # НОВОЕ: multi-stage uv → python:3.12-slim
│   ├── alembic.ini           # НОВОЕ
│   ├── migrations/           # НОВОЕ: env.py (app.config), versions/0001_baseline.py
│   └── app/                  # БЕЗ ИЗМЕНЕНИЙ (main.py уже не зовёт create_all — проверено)
├── web/
│   ├── Dockerfile            # НОВОЕ: multi-stage node:22 → nginx:1.27
│   ├── nginx.conf            # НОВОЕ: static + /api → backend:8100 + SPA fallback
│   └── src/                  # БЕЗ ИЗМЕНЕНИЙ
├── docs/
│   ├── deploy.md             # НОВОЕ: прод с нуля, HTTPS, бэкапы, обновление, stamp
│   └── tz.md                 # существует
└── .github/workflows/        # + docker-build.yml (НОВОЕ), android.yml/backend — существуют
```

**Structure Decision**: существующая раскладка backend/web/docs сохраняется (mobile+API, вариант 3 шаблона); все новые файлы — инфраструктурные, в корне и внутри backend/web.

## Complexity Tracking

> Не заполняется: нарушений Constitution Check нет.

---

## Phases (заполнено по research.md; реализация — в tasks.md)

### Phase 0: Outline & Research — ✅ завершено
См. research.md. Все NEEDS CLARIFICATION закрыты (D-1: one-shot migrate-сервис вместо autorun; D-2: baseline 0001 + stamp; D-5: хостовой nginx для HTTPS).

### Phase 1: Design — ✅ завершено
- data-model.md — неизменность бизнес-схемы, контракт Alembic, сервисы/переменные compose.
- contracts/infrastructure.md — конфигурация, сеть, nginx, контракт миграций, операции ЖЦ.
- quickstart.md — сценарий приёмки.
- Constitution Check re-evaluated post-design: нарушений нет (см. таблицу выше).

### Phase 2: Tasks & Implementation — следующий шаг (`/speckit-tasks`)
Ожидаемые пакеты работ: (1) Alembic init + baseline + CI-проверка миграций, (2) Dockerfiles + compose, (3) .env.example + валидация, (4) README, (5) docs/deploy.md, (6) CI docker-build, (7) приёмка по quickstart.md.
