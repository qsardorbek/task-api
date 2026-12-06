# Task API

The backend of a task-management app. It has user accounts with JWT authentication, profiles and images, and CRUD for tasks. The frontend is [task-ui](https://github.com/qsardorbek/task-ui).

## Stack

Python 3.10 · FastAPI · SQLAlchemy (async) · PostgreSQL · Hypercorn · Docker · pre-commit

## API (prefix `/api/v1`)

| Method | Path | Description |
|---|---|---|
| POST | `/user/sign_in/` | Register |
| POST | `/user/login/` | Log in (JWT) |
| GET | `/user/me/` | Current user |
| GET | `/user/{id}` | User by id |
| POST | `/task/add/` | Create a task |
| PUT | `/task/update/{id}/` | Update a task |
| GET | `/task/list/` | List tasks (paginated) |

## Run with Docker

```bash
docker compose up --build
```

The API is on <http://localhost:7000/docs>. Settings use the `TK_` environment prefix (see `docker-compose.yml`). A systemd unit for running Hypercorn on a server is in `fastapi_hypercorn.service`.
