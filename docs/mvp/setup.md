# Local setup

From the repository root, copy the example environment file and set `JWT_SECRET_KEY` to a random value of at least 32 characters. Generate one with `python3 -c "import secrets; print(secrets.token_urlsafe(48))"`. Then start the stack:

```sh
cp .env.example .env
# Edit .env and fill JWT_SECRET_KEY before continuing.
docker compose up --build -d
docker compose ps
curl http://localhost:8000/health
```

The backend waits for PostgreSQL, applies Alembic migrations, and then starts FastAPI. The health request should return `{"status":"ok"}`. The Vite starter is at <http://localhost:5173>. `docker compose logs backend` shows migration or startup errors; `docker compose logs db` shows database errors.

Inspect the database and migration version:

```sh
docker compose exec db psql -U booking -d booking -c '\dt'
docker compose exec backend alembic current
```

For local Python development, create a virtual environment under `backend/`, install `backend/requirements.txt`, and run `uvicorn app.main:app --reload` from `backend/`. Run migrations there with `alembic upgrade head`. The local `DATABASE_URL` uses `localhost:5433`; inside Compose, the backend uses the service hostname `db` and port `5432`.

The schema and scheduling assumption are in [schema.md](schema.md). The current backend routes are listed at <http://localhost:8000/docs>.
