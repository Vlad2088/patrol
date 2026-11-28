# Развёртывание patrol на прод

Инструкция для чистого Linux-сервера (x86_64). Docker Compose v2 обязателен.

## 1. Подготовка сервера

```bash
# Docker + compose (Ubuntu/Debian, официальный способ):
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER   # перелогиниться
docker compose version          # v2.x — ок
```

## 2. Развёртывание

```bash
git clone https://github.com/Vlad2088/patrol.git /opt/patrol
cd /opt/patrol
cp .env.example .env
```

Заполнить `.env`:
- `POSTGRES_PASSWORD` — сильный пароль (openssl rand -hex 16);
- `JWT_SECRET` — openssl rand -hex 32;
- `PATROL_WEB_PORT=8000` (или свободный порт);
- `FACILITY_TZ` — пояс объектов (по умолчанию Asia/Kamchatka).

```bash
docker compose up -d
docker compose ps     # db healthy, migrate Exited(0), backend/web Up
curl http://localhost:8000/api/v1/config
```

Первый вход в кабинет `http://<server>:PATROL_WEB_PORT/` — создать/использовать
админа через bootstrap (см. раздел «Восстановление доступа»).

## 3. HTTPS (хостовой nginx + certbot)

DNS: A-запись `patrol.smartkam.ru` → IP сервера. Затем на хосте:

```bash
sudo apt install nginx certbot python3-certbot-nginx
sudo tee /etc/nginx/sites-available/patrol <<'EOF'
server {
    listen 80;
    server_name patrol.smartkam.ru;
    location / {
        proxy_pass http://127.0.0.1:8000;   # PATROL_WEB_PORT
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF
sudo ln -s /etc/nginx/sites-available/patrol /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d patrol.smartkam.ru     # сертификат + автопродление
```

После этого кабинет доступен по `https://patrol.smartkam.ru`. Порт 8000 можно
закрыть фаерволом (ufw allow 80,443; deny 8000).

Альтернатива без хостового nginx: раскомментировать сервис caddy в
docker-compose.yml (Let's Encrypt автоматом).

## 4. Бэкапы

Cron на хосте (каждую ночь, `/etc/cron.d/patrol-backup`):

```
30 3 * * * root cd /opt/patrol && docker compose exec -T db pg_dump -U patrol patrol | gzip > /var/backups/patrol/patrol-$(date +\%Y\%m\%d).sql.gz && find /var/backups/patrol -mtime +14 -delete
```

Проверка бэкапа (раз в месяц, на тестовой машине):

```bash
docker run -d --name restore-test -e POSTGRES_USER=patrol -e POSTGRES_PASSWORD=patrol -e POSTGRES_DB=patrol postgres:16-alpine
gunzip -c patrol-YYYYMMDD.sql.gz | docker exec -i restore-test psql -U patrol patrol
docker exec restore-test psql -U patrol -c "select count(*) from patrols;"
docker rm -f restore-test
```

Восстановление на прод (обрушивающее: текущие данные затираются):

```bash
cd /opt/patrol
docker compose down
docker volume rm patrol_pgdata
docker compose up -d db
sleep 10
gunzip -c patrol-YYYYMMDD.sql.gz | docker compose exec -T db psql -U patrol patrol
docker compose up -d
```

## 5. Обновление версии

```bash
cd /opt/patrol
docker compose up -d --build
```

Порядок гарантирован compose: миграции (сервис migrate) применяются ДО старта
нового backend. Проверка:

```bash
docker compose logs migrate   # применённые ревизии
curl http://localhost:8000/api/v1/config
```

Откат кода: `git checkout <tag> && docker compose up -d --build`
(откат миграций `alembic downgrade` — только если ревизия это поддерживает).

## 6. Существующая база без Alembic (миграция dev-стенда)

Для базы, созданной до этапа 6 (create_all + SQL этапа 3) — штамповка без
изменения данных:

```bash
docker compose run --rm migrate alembic stamp 0001
docker compose run --rm migrate alembic upgrade head   # no-op — база уже на head
```

Перед штамповкой убедиться, что схема базы соответствует baseline
(сверка `pg_dump --schema-only` с ожиданиями). После — все изменения схемы
только через новые ревизии Alembic.

## 7. Восстановление доступа админа

Пароль админа хранится только как argon2-хэш. Сброс — ТОЛЬКО через API
(попадает в audit_logs; прямой SQL к users запрещён):

```bash
# 1) зайти вторым администратором (если есть) и:
curl -X PATCH http://localhost:8000/api/v1/guards/{id} \
  -H "Authorization: Bearer <admin_token>" -H "Content-Type: application/json" \
  -d '{"password": "new_password"}'
```

Если админ один и пароль утерян — создать временного админа:
запустить одноразовый контейнер с Python против той же БД и создать
users-запись с argon2-хэшем (скрипт по запросу), затем сменить пароль через
API и удалить временного. Подробности: docs/tz.md, раздел «Аудит».

## 8. Legacy: деплой без docker (текущий dev-стенд 155.212.140.81)

Работает до перехода стенда на docker:
- API: `uvicorn app.main:app --host 0.0.0.0 --port 8100` (nohup), лог /tmp/patrol-uvicorn.log
- Кабинет: nginx root /var/www/patrol, /api/ → :8100
- Обновление: `git pull` (перед ним чистить `__pycache__`) → `cd web && npm run build && cp -r dist/* /var/www/patrol/`
- Не использовать для новых развёртываний; перевести на docker (см. §1–2).

## 9. Мониторинг (минимум)

- `docker compose ps` — статусы контейнеров
- `docker compose logs backend --tail 100` — ошибки приложения
- `docker compose exec db psql -U patrol -c "select count(*) from violations where detected_at > now() - interval '1 day'"` — поток данных жив
