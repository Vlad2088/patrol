# Tasks: Production Deployment Infrastructure (docker-compose, Alembic, README)

**Input**: Design documents from `/specs/001-docker-alembic-readme/`

**Prerequisites**: plan.md ✅, spec.md ✅, research.md ✅, data-model.md ✅, contracts/infrastructure.md ✅

**Tests**: Спека требует сохранения 13 зелёных тестов (FR-010) и добавляет CI-проверки; тесты включены как задачи проверки, TDD не применяется (инфраструктурная фича — проверяется исполнением контрактов, не unit-тестами).

**Organization**: Задачи сгруппированы по user stories (spec.md): US1 docker-стек, US2 Alembic, US3 документация.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to

## Path Conventions (по plan.md)

- Backend: `backend/` (без src/-вложенности, как в репо)
- Web: `web/`
- Инфраструктура: корень репо + `.github/workflows/`
- Спека-артефакты: `specs/001-docker-alembic-readme/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Каркас, нужный всем stories

- [x] T001 Структура по plan.md — директории создаются задачами ниже (спека/план уже в git)
- [x] T002 [P] `.env.example` в корне: POSTGRES_*, JWT_SECRET, FACILITY_TZ, CORS_ORIGINS, PATROL_WEB_PORT — значения CHANGE_ME для секретов (контракт §1 contracts/infrastructure.md)
- [x] T003 [P] Проверить .gitignore: `.env` уже исключён; добавить `.env.local` (защита FR-009)

**Checkpoint**: шаблон конфигурации готов

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Alembic-каркас — US2 и часть US1 (сервис migrate) зависят от него

- [x] T004 Инициализация Alembic в `backend/`: `alembic init migrations`; `alembic.ini` — БЕЗ зашитого sqlalchemy.url; `migrations/env.py`: URL из `app.config.get_settings().database_url`, `target_metadata = Base.metadata` (import `app.models`), `compare_type=True`, `compare_server_default=True` (research.md D-3)
- [x] T005 Baseline-миграция `0001_baseline.py`: `alembic revision --autogenerate` на пустой PG → ручная сверка с pg_dump-схемой dev-стенда → добавить CHECK `array_length(weekdays,1)>=1` (имя ck_schedule_weekdays_nonempty) — автогенерация его не видит (research.md D-2/R-2). Проверить наличие всех unique из data-model.md §1
- [x] T006 Проверка baseline-инварианта: эфемерная PG (`docker run --rm postgres:16-alpine` или pg на стенде) → `alembic upgrade head` → `alembic check` = «No new upgrade operations»; сверка таблиц = 10 + alembic_version
- [x] T007 Убедиться, что код запуска приложения не зовёт create_all (уже так — main.py чист; тестовый create_all в backend/app/tests/test_patrol_engine.py:40 остаётся, добавить комментарий «in-memory test fixture, не путь запуска») — FR-004/SC-003
- [x] T008 Прогнать существующие тесты: `pytest backend/app/tests` — 13/13 зелёные после инициализации Alembic (FR-010)

**Checkpoint**: миграции управляемы; можно строить docker-стек и документацию

---

## Phase 3: User Story 1 — Docker-стек одной командой (Priority: P1) 🎯 MVP

**Goal**: `git clone → .env → docker compose up -d` = живой стек db+backend+web

**Independent Test**: quickstart.md §«Быстрая проверка» (п.1, 2, 4)

### Implementation for User Story 1

- [x] T009 [P] [US1] `backend/Dockerfile`: multi-stage — stage 1 `ghcr.io/astral-sh/uv:python3.12-bookworm` (`uv pip install --system -r requirements.txt`), stage 2 `python:3.12-slim-bookworm` (копия пакетов + app/), CMD `uvicorn app.main:app --host 0.0.0.0 --port 8100` (research.md D-4)
- [x] T010 [P] [US1] `web/Dockerfile`: multi-stage — stage 1 `node:22-alpine` (`npm ci && npm run build`), stage 2 `nginx:1.27-alpine` + `web/nginx.conf` (root dist/, `/api/` → `http://backend:8100`, SPA fallback try_files, index.html no-cache, X-Real-IP/X-Forwarded-For) — контракт §2 contracts/infrastructure.md
- [x] T011 [US1] `docker-compose.yml` в корне: сервисы db (postgres:16-alpine, healthcheck pg_isready, volume pgdata, env из .env), migrate (образ backend, command `alembic upgrade head`, restart "no", workdir /app… зависит от T009), backend (depends_on: db healthy + migrate completed_successfully; env POSTGRES_HOST=db; порт наружу НЕ публикуется), web (depends_on: backend; `${PATROL_WEB_PORT:-8000}:80`); опциональный caddy-сервис закомментирован (research.md D-1, D-5)
- [x] T012 [US1] Локальная приёмка стека: `docker compose up -d` на рабочей машине/VM → проверки quickstart.md п.1–4: /api/v1/config 200, `\dt` 10 таблиц + alembic_version, кабинет отвечает, down/up без потери данных (SC-001, SC-005)
- [x] T013 [US1] `.dockerignore` для backend/ ( `.venv, __pycache__, .env, tests?` — тесты не нужны в образе) и web/ (`node_modules, dist`); подтвердить: сборка не тащит лишнего (FR-011)

**Checkpoint**: US1 функционален и тестируем независимо — полный MVP фичи

---

## Phase 4: User Story 2 — Схема через Alembic (Priority: P2)

**Goal**: миграции — единственный способ изменения схемы; существующие базы мигрируются без потерь

**Independent Test**: quickstart.md п.5 (no-op миграции) + сценарий штамповки

### Implementation for User Story 2

- [x] T014 [US2] Проверка штамповки существующей базы: на копии dev-базы (или тестовой PG с данными) — `alembic stamp 0001` → `alembic upgrade head` = no-op → данные на месте (FR-005, spec US2 сценарий 2)
- [x] T015 [US2] Документировать девелоперский цикл миграций в README: правка models → `alembic revision --autogenerate -m "..."` → сверка diff → pytest → upgrade (FR-004 процессная часть)
- [x] T016 [US2] CI-джоба миграций: в существующий backend-workflow (или docker-build.yml) добавить шаг — сервис PG + `alembic upgrade head` + `alembic check` на эфемерной базе (гейт FR-004 в CI)

**Checkpoint**: US1 и US2 работают независимо

---

## Phase 5: User Story 3 — Документация (Priority: P3)

**Goal**: README + deploy.md — сторонний человек поднимает и обновляет систему

**Independent Test**: «человек со стороны» находит в README ответы на 5 вопросов (SC-006); оператор разворачивает по deploy.md

### Implementation for User Story 3

- [x] T017 [P] [US3] `README.md` в корне: что это (QR-контроль обходов), стек, быстрый старт docker (3 команды) И локально (uv/pytest/npm), таблица переменных из .env.example, структура репо, ссылки docs/tz.md + deploy.md + Инструкция_оператор_и_охранник.txt, CI-бейджи (FR-007)
- [x] T018 [P] [US3] `docs/deploy.md`: прод с нуля (сервер, DNS patrol.smartkam.ru, docker, .env, up), HTTPS через хостовой nginx (server block → localhost:8000, certbot), бэкапы pg_dump cron + восстановление, обновление версии (git pull + up -d --build + логи migrate), штамповка существующей базы (T014 сценарий), сброс пароля админа через API (конституция V — не SQL!), раздел «legacy: деплой без docker» (текущий стенд) (FR-008, FR-012)
- [x] T019 [US3] CI: `.github/workflows/docker-build.yml` — build образов backend/web на push/PR в main, без push в registry (FR-011, SC-004; совмещается с T016 при желании)

**Checkpoint**: все stories независимо функциональны

---

## Phase 6: Polish & Cross-Cutting

- [x] T020 Полный прогон quickstart.md (все 5 проверок) на чистой среде — финальная приёмка фичи
- [x] T021 `grep -rn "create_all" backend/app` — единственное вхождение = тестовый fixture с комментарием (SC-003)
- [x] T022 Проверка: `docker compose down && up -d` не теряет данные; `compose run --rm migrate` no-op (SC-005)
- [x] T023 Апдейт спеки: checklist requirements.md — все пункты ✓, статус spec.md → Approved; коммит + пуш

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1**: сразу, T002/T003 параллельно
- **Phase 2**: после Phase 1; **блокирует** US1 (T011 migrate-сервис) и US2
- **Phase 3 (US1)**: после T004–T005 (образ и compose); T009/T010 параллельны
- **Phase 4 (US2)**: после Phase 2; T016 зависит от T009 (образ в CI)
- **Phase 5 (US3)**: T017/T018 параллельны в любой момент после Phase 2 (но пишутся по факту реализации — чтобы описывать реальность); T019 после T009/T010
- **Phase 6**: после всех

### Within Each User Story

- Dockerfiles → compose → приёмка
- Alembic init → baseline → инварианты → штамповка
- README/deploy.md — последними в story, по реализованному

### Sequential execution (один исполнитель — агент)

T002+T003 → T004 → T005 → T006 → T007+T008 → T009 → T010 → T011 → T013 → T012 (приёмка US1) → T014 → T015 → T016 → T017+T018 → T019 → T020–T023

---

## Implementation Strategy

Один исполнитель (агент), поэтому — **Incremental Delivery**:

1. Phase 1–2 (foundation) → стоп-отчёт юзеру: «миграции готовы, baseline проверен»
2. US1 (MVP): docker-стек → стоп-отчёт с проверками quickstart — юзер может сам прогнать
3. US2: штамповка + CI → стоп-отчёт
4. US3: README + deploy.md → финальная приёмка Phase 6 → converge-отчёт

Каждый чекпоинт = коммит. Прод-стенд не трогается до явного решения юзера (out of scope spec).

---

## Notes

- Тесты НЕ пишутся первыми (инфраструктура): вместо TDD — контрактные проверки исполнения (T006, T012, T014, T020)
- `docker compose run --rm migrate alembic stamp 0001` — команда штамповки из deploy-инструкции (не выполняется в этой фиче на проде)
- Uvicorn в контейнере без --reload; debug-режим — через env, не через флаги команды
- Аптайм dev-стенда 155.212.140.81 не зависит от этой фичи (переключение — отдельное решение)

---

## Phase 7: Convergence

**Date**: 2026-11-28 | **Findings**: 1 (HIGH), 1 (MEDIUM), 1 (LOW) — см. converge-отчёт в чате сессии.

- [ ] T024 Реализовать bootstrap первого dispatcher-пользователя при пустой базе (CLI-скрипт или сервис `create-admin` по образу выполненного вручную прогона: login/password через env, argon2, роль DISPATCHER) и обновить README §«Быстрый старт» + deploy.md §2: убрать формулировку «пароль создаётся при инициализации» (сейчас механизм отсутствует, вход в чистый стэк невозможен без ручного SQL-вставки) (FR-001 частично, US1/AC3 блокер)
- [ ] T025 Отметить checkboxes T001–T023 в tasks.md (уже сделано converge-проходом) и убедиться, что README §«Быстрый старт» не обещает CI-бейджи (в тексте таблицей упомянуты, бейджей в markdown нет) — либо добавить бейджи, либо убрать обещание (partial, FR-007)
- [ ] T026 [P] Рассмотреть генерацию `uv.lock` / pin requirements.txt для воспроизводимых билдов (research.md R-5 known limitation) (LOW, polish)
