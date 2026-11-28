# API Contracts: Production Deployment Infrastructure

**Date**: 2026-11-28 | **Spec**: [spec.md](../spec.md)

Фича не меняет REST-контракты `/api/v1` — все эндпоинты и схемы остаются как есть. «Контракты» этой фичи — инфраструктурные интерфейсы: конфигурация, сетевая топология compose, контракт nginx-прокси и контракт миграций.

## 1. Конфигурационный контракт (backend)

Вход: переменные окружения (через `.env` / compose `env_file`), читает `app.config.Settings` (без изменений кода).

| Переменная | Обязательна | Поведение при отсутствии |
|---|---|---|
| POSTGRES_USER | нет | `patrol` |
| POSTGRES_PASSWORD | **да** (прод) | дефолт `patrol` — на проде запрещён: migrate/backend обязаны упасть? Нет: проверка делегирована инструкции + `.env.example` с CHANGE_ME; жёсткий fail-fast ВНЕ scope |
| POSTGRES_DB | нет | `patrol` |
| POSTGRES_HOST | нет | `db` в compose, `localhost` вне |
| JWT_SECRET | **да** (прод) | дефолт CHANGE_ME_IN_ENV — текущее поведение сохраняется |
| FACILITY_TZ / CORS_ORIGINS / grace-настройки | нет | текущие дефолты config.py |

Выход: `database_url` (property) → движок SQLAlchemy + env.py Alembic (единая точка получения URL).

## 2. Сетевой контракт (docker compose)

```text
[host:8000] → web (nginx)
                ├── /            → static dist/ (SPA fallback, index.html no-cache)
                └── /api/*       → http://backend:8100/api/*  (proxy_pass)
backend:8100   → FastAPI + APScheduler
migrate        → alembic upgrade head (one-shot, exit 0)
db:5432        → PostgreSQL (healthcheck pg_isready)
```

- Внутри compose-сети backend обращается к БД по DNS-имени `db`; порт 5432 наружу НЕ публикуется.
- Порт backend 8100 наружу не публикуется (только через web). Опционально: `profiles: debug` для публикации.
- web публикует `:${PATROL_WEB_PORT:-8000}` на хост — точка входа для reverse-proxy/браузера.

nginx-контракт (web/nginx.conf):
- `location /api/ { proxy_pass http://backend:8100; }` + заголовки `X-Real-IP`, `X-Forwarded-For`;
- `location / { try_files $uri /index.html; }`, `index.html` — `Cache-Control: no-cache` (паттерн dev-стенда);
- gzip on для статик.

## 3. Контракт миграций

```text
Вход:  alembic upgrade head        (аргумент контейнера migrate)
       alembic stamp 0001          (разовая штамповка существующей базы)
Выход: exit 0 — успех; схема актуальна
       повторный запуск на актуальной базе — no-op (идемпотентность)
Ошибки: неприменимая ревизия / БД недоступна → exit ≠ 0 → compose не поднимет backend
```

env.py: `config.set_main_option("sqlalchemy.url", get_settings().database_url)`; `target_metadata = Base.metadata` (import из `app.models`). `compare_type=True`, `compare_server_default=True` для честного autogenerate.

## 4. Контракт образов (build)

| Образ | Контекст | Триггер пересборки |
|---|---|---|
| patrol-backend | backend/ | изменение requirements.txt, app/** |
| patrol-web | web/ | изменение src/**, package*.json, nginx.conf |

CI (job docker-build): `docker build backend/ web/` на каждый push/PR в main; пуша в registry нет.

## 5. Контракт операций жизненного цикла

| Операция | Команда | Пост-условие |
|---|---|---|
| up | `docker compose up -d` | web отвечает 200 на `/`, `/api/v1/config` — 200 |
| update | `git pull && docker compose up -d --build` | миграции применены до приёма трафика |
| backup | `docker compose exec -T db pg_dump -U patrol patrol > dump.sql` | файл дампа не пуст |
| restore | `docker compose exec -T db psql -U patrol patrol < dump.sql` | схема+данные на месте |
| stamp | `docker compose run --rm migrate alembic stamp 0001` | alembic_version = head |
