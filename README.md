# Books API

FastAPI service for user registration, login and book records. The routes are under `routes/`, database operations under `repositories/` and SQLAlchemy mappings under `schemas/`.

## Local development

Use Python 3.12 and PostgreSQL. Copy `.env.example` to a local `.env` file. Set `DATABASE_HOST`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD` and a strong, unique `JWT_SECRET_KEY`. Use a disposable database because the application creates tables on startup.

```sh
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m uvicorn main:app --reload
```

Open [the root endpoint](http://127.0.0.1:8000/) to check the server. Register through `POST /auth/register`, then sign in with `POST /auth/login`. Send the token as the value of the `Authorization` header when requesting `GET /books/`. The middleware expects the raw token.

The pinned files cover the service's runtime imports. Run a database-backed login and book creation test before deploying a dependency update.
