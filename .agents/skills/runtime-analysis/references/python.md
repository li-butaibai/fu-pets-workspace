# Python services

Intent: separate the declared environment (`pyproject.toml` / `requirements*.txt`) from the
environment the app actually needs at start.

## Where to look

- `pyproject.toml` → `[project.scripts]`, `[tool.poetry.scripts]`, `requires-python`, deps.
- `requirements*.txt` / `Pipfile` / `uv.lock` → framework markers (`fastapi`, `flask`, `django`).
- `manage.py` (Django) → `runserver` is dev-only; production is usually `gunicorn`/`uvicorn`.
- `settings.py` / `config.py` / `app/main.py` → host/port, DB URI, `DEBUG`.
- `Dockerfile` / compose → `CMD`/`command`, mapped ports, env keys.

## Deriving the launch entry

| Signal                                  | Start command                                        | Port source                     |
| --------------------------------------- | ---------------------------------------------------- | ------------------------------- |
| `[project.scripts]` entry               | `python -m <module>` or the console script           | env / settings                  |
| FastAPI `app = FastAPI()`               | `uvicorn app.main:app --host 0.0.0.0 --port 8000`    | `--port` or `PORT` env          |
| Flask `app = Flask(__name__)`           | `flask --app app run --port 5000` (dev)              | `--port`                        |
| Django `manage.py`                      | `python manage.py runserver 0.0.0.0:8000` (dev only) | argument                        |
| WSGI/ASGI server in requirements        | `gunicorn`/`uvicorn` with the module path            | `-b`/`--port`                   |

Health check: FastAPI/Flask route (`/health`, `/healthz`) or Django `urls.py`. Say explicitly when
only a readiness probe exists in deployment config and no route in code.

## Common failure modes

- Virtualenv vs system interpreter (record `python --version` and where it came from).
- `python -m` vs the console script resolving different module roots (`src/` layout).
- Migrations (`alembic upgrade head`, `manage.py migrate`) required before first boot.
- `.env` loaded only in dev (`python-dotenv` guarded by `DEBUG`).

## Signals that belong in the runtime contract

- `services[]`: web process, worker (`celery`, `rq`), scheduler — one entry each.
- `ports[]`: bind port and whether it is host-exposed in deployment config.
- `dependencies[]`: DB / broker / cache, each tied to the settings key that needs it.
- `risks[]`: dev-only server, migrations, interpreter mismatch.
