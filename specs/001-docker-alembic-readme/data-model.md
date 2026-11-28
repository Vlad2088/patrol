# Data Model: Production Deployment Infrastructure

**Date**: 2026-11-28 | **Spec**: [spec.md](../spec.md)

Фича не добавляет бизнес-сущностей — она фиксирует управление существующей схемой. Документ описывает: (а) целевое состояние управления схемой, (б) новые инфраструктурные «сущности».

## 1. Существующая схема (не меняется в этой фиче)

10 таблиц: `users, objects, routes, checkpoints, patrol_schedules, shifts, patrols, scan_events, violations, audit_logs` (backend/app/models/__init__.py, 302 строки).

Ключевые unique-констрейнты (должны попасть в baseline-миграцию 1:1):
| Таблица | Констрейнт | Имя |
|---|---|---|
| checkpoints | (route_id, order_num) | uq_checkpoint_route_order |
| checkpoints | (code) | uq_checkpoint_code |
| patrols | (schedule_id, patrol_date) | uq_patrol_schedule_date |
| scan_events | (client_uuid) | uq_scan_client_uuid |
| violations | (patrol_id, kind) | uq_violation_patrol_kind |
| patrol_schedules | CHECK (array_length(weekdays,1) >= 1) | ck_schedule_weekdays_nonempty — PG-only, в models отсутствует, добавляется в миграцию вручную |

Типы: JSONB/ARRAY у models через `with_variant` (SQLite-тесты / PG-прод) — в миграции генерируются PG-варианты, автогенерация учитывает `postgresql`-dialect.

## 2. Целевое управление схемой: Alembic

```text
backend/
├── alembic.ini              # минимальный; sqlalchemy.url НЕ зашит — задаётся в env.py
└── migrations/
    ├── env.py               # из app.config import get_settings → database_url; target_metadata = Base.metadata
    ├── script.py.mako
    └── versions/
        └── 0001_baseline.py # полная схема (autogenerate + array_length-констрейнт вручную)
```

- Именование ревизий: `NNN_описание` (0001_baseline) — человекочитаемая история.
- `alembic upgrade head` — единственный способ изменить схему на любом окружении.
- Существующие базы (dev-стенд): `alembic stamp 0001` (штамповка, данные не трогаются).
- Новый девелоперский цикл: правка models → `alembic revision --autogenerate -m "..."` → сверка diff (autogenerate пропускает то, что не видит) → тесты → upgrade.

Инвариант целостности (testable): `alembic upgrade head` на пустой PG-базе производит схему, эквивалентную `Base.metadata` + array_length-констрейнт; `alembic check` после — «No new upgrade operations detected».

## 3. Инфраструктурные сущности (новые)

### 3.1 Сервисы docker-compose

| Сервис | Образ | Роль | Ключевое |
|---|---|---|---|
| db | postgres:16-alpine | СУБД | healthcheck pg_isready; volume pgdata; пароль из .env |
| migrate | = backend-образ, one-shot | применяет `alembic upgrade head` | restart: "no"; выход 0 = успех |
| backend | backend-образ | API + APScheduler | depends_on: migrate(service_completed_successfully), db(service_healthy); порт 8100 (внутр.) |
| web | web-образ (nginx) | статика + /api-прокси | depends_on: backend; порт публикуется на хост (8000) для reverse-proxy |

Поток зависимостей: `db (healthy) → migrate (exit 0) → backend (started) → web (routes /api → backend:8100)`.

### 3.2 Переменные окружения (.env.example — источник истины)

| Переменная | Назначение | Дефолт в .env.example |
|---|---|---|
| POSTGRES_USER / POSTGRES_PASSWORD / POSTGRES_DB | БД | patrol / CHANGE_ME / patrol |
| POSTGRES_HOST | хост БД для backend | db (имя сервиса в compose) |
| JWT_SECRET | подпись токенов | CHANGE_ME (обязателен, проверка при старте) |
| FACILITY_TZ | пояс объектов | Asia/Kamchatka |
| CORS_ORIGINS | разрешённые origins web | http://localhost:5173 |
| PATROL_WEB_PORT | порт web на хосте | 8000 |

Маппинг в config.py уже существует (POSTGRES_* → postgres_*) — код приложения не меняется.

### 3.3 Команды жизненного цикла (контракты операций)

| Операция | Команда | Гарантия |
|---|---|---|
| Первый запуск | `docker compose up -d` | db→migrate→backend→web; API жив |
| Обновление версии | `git pull && docker compose up -d --build` | миграции до старта API (через migrate-сервис) |
| Стоп/старт | `docker compose down / up -d` | данные в volume сохраняются |
| Бэкап | `docker compose exec -T db pg_dump ... > backup.sql` (cron) | согласованный дамп |
| Штамповка существующей базы | `docker compose run --rm migrate alembic stamp 0001` | разовая, для dev-стенда |

## 4. Связи с конституцией

- Идемпотентность (III): migrate-контейнер можно запускать сколько угодно раз — `upgrade head` на актуальной базе = no-op; `down/up` не теряет данные (volume).
- API-first (I): архитектура контейнеров не меняет контракты `/api/v1`; web просто проксирует.
- Тесты (V): тесты остаются на SQLite + create_all (in-memory); миграции проверяются отдельно (CI-джоб проверяет `upgrade head` на эфемерной PG).
