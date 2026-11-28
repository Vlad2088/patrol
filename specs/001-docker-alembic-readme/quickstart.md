# Quickstart: Production Deployment Infrastructure

**Date**: 2026-11-28 | **Spec**: [spec.md](../spec.md)

Минимальный путь проверить фичу руками после реализации (и принять её).

## Предпосылки

- Linux-сервер (или локальная машина) с Docker ≥ 24 и Docker Compose v2, git.
- 8 ГБ места, 2 ГБ RAM достаточно.

## Быстрая проверка (5 минут)

```bash
git clone https://github.com/Vlad2088/patrol.git
cd patrol
cp .env.example .env
# Вписать реальные значения:
#   POSTGRES_PASSWORD, JWT_SECRET (длинная случайная строка)
docker compose up -d
docker compose ps        # db, migrate (Exited 0), backend, web — Up/healthy
```

Проверки приёмки:

1. **API жив**: `curl http://localhost:8000/api/v1/config` — JSON с `facility_tz`.
2. **Схема применена**: `docker compose exec db psql -U patrol -c "\dt"` — 10 таблиц + `alembic_version`.
3. **Кабинет**: открыть `http://localhost:8000/` — логин-страница; войти админом (пароль из /root/.patrol_admin_pass на стенде или создан скриптом первого запуска).
4. **Идемпотентность**: `docker compose down && docker compose up -d` — логины/данные на месте (проверить тем же входом).
5. **Миграции no-op**: `docker compose run --rm migrate alembic upgrade head` → «Can't locate revision» нет, изменений 0.

## Обновление версии (симуляция)

```bash
git pull
docker compose up -d --build   # migrate-сервис отработает до старта backend
docker compose logs migrate    # убедиться: applied 0 или новые ревизии
```

## Локальная разработка без Docker (не ломается)

Backend: `uv venv && uv pip install -r backend/requirements.txt`, `.env` с POSTGRES_HOST=localhost, `alembic upgrade head`, `uvicorn app.main:app`.
Web: `npm run dev` (Vite, прокси на API).
Тесты: `pytest backend/app/tests` — по-прежнему SQLite, Docker не нужен.

## Прод-развёртывание

Полная инструкция (HTTPS, бэкапы, восстановление пароля, штамповка существующей базы) — docs/deploy.md (создаётся в этой фиче). Кратко: хостовой nginx терминирует HTTPS → `http://localhost:8000`.
