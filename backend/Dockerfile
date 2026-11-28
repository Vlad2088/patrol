# syntax=docker/dockerfile:1
# Patrol backend: multi-stage (deps via uv → slim runtime)

FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim AS deps
WORKDIR /install
COPY requirements.txt .
# --compile-bytecode: быстрый старт; в слой — только site-packages
RUN uv pip install --system --no-cache --compile-bytecode -r requirements.txt

FROM python:3.12-slim-bookworm AS runtime
WORKDIR /app
# deps из stage 1
COPY --from=deps /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY --from=deps /usr/local/bin /usr/local/bin
# код приложения (без тестов/вenv/.env — см. .dockerignore)
COPY app/ ./app/
COPY alembic.ini ./
COPY migrations/ ./migrations/
# непривилегированный пользователь
RUN useradd --system --no-create-home patrol && chown -R patrol /app
USER patrol
EXPOSE 8100
# API + APScheduler в одном процессе (как на текущем стенде)
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8100"]
