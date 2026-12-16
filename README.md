# ArchVision

ArchVision is a 3D editor for planning software systems. Build a model from components such as web clients, APIs, databases, and queues, connect them in the workspace, and save the design to PostgreSQL. Reopen a project from the dashboard to continue editing.

## Try a design

1. Create a project called **Book checkout** on the dashboard.
2. Add a frontend, a backend, and a database to the workspace.
3. Connect the frontend to the backend, then connect the backend to the database.
4. Save the project, refresh the page, and reopen it. Check that the three components and both connections are still there.

The manual workflow works without an OpenAI key. The project also includes an AI assistant for proposing architectures and giving feedback, plus services for generating starter project files.

## How it works

| Layer | Responsibilities | Main tools |
| --- | --- | --- |
| Frontend | Dashboard, routing, editor state, 3D scene | React, React Router, Zustand, Three.js, React Three Fiber, Tailwind CSS, Vite |
| Backend | Project API, input validation, architecture analysis, generation | FastAPI, Pydantic, NetworkX, OpenAI SDK, Jinja2 |
| Storage | Projects, components, and connections | SQLAlchemy, PostgreSQL 16, Docker Compose |

The browser calls FastAPI on port 8000. At startup, the backend creates missing tables in the configured database. Docker Compose runs PostgreSQL on the local machine and keeps its data in a named volume.

## Local setup on Windows

These PowerShell instructions use Python 3.11, Node.js 24 with npm, Git, and Docker Desktop with Compose. Start Docker Desktop first.

### 1. Clone the repository

```powershell
git clone https://github.com/AidanCListon/ArchVision.git
Set-Location ArchVision
```

Start each section in the repository root, where `docker-compose.yml` and `requirements.txt` live.

### 2. Configure the application

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Edit the existing entries in the root `.env`. These values match the local Compose configuration.

```dotenv
DATABASE_URL=postgresql+psycopg2://postgres:password@127.0.0.1:5432/archvision_ai
CORS_ORIGINS=http://localhost:5173
VITE_API_BASE_URL=http://localhost:8000
OPENAI_API_KEY=
OPENAI_MODEL=
```

The database credentials above are for local development only. Keep `.env` out of Git. To use the AI assistant, set `OPENAI_API_KEY` and `OPENAI_MODEL` to a backend key and a model available to your account. Keep secrets out of variables beginning with `VITE_`, which are visible to the frontend.

### 3. Install dependencies once

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
npm.cmd --prefix frontend ci
```

The commands use the virtual environment directly, so activation is optional.

## Run ArchVision

### Terminal 1 • Database and API

```powershell
docker compose up -d
docker compose exec postgres pg_isready -U postgres -d archvision_ai
```

Wait for `accepting connections`. If PostgreSQL is still starting, repeat the readiness check. Then run the API in the same terminal.

```powershell
Set-Location backend
..\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Terminal 2 • Frontend

```powershell
Set-Location frontend
npm.cmd run dev
```

Open the [dashboard](http://localhost:5173/dashboard). Keep both terminals running while you work.

| Check | Expected result |
| --- | --- |
| [API health](http://localhost:8000/health) | `{"status":"healthy"}` |
| [Database connection](http://localhost:8000/api/database/status) | `{"status":"connected"}` |
| [API documentation](http://localhost:8000/docs) | Interactive FastAPI documentation |

To stop, press **Ctrl+C** in each terminal and run `docker compose stop` from the repository root. For later sessions, repeat just the **Run ArchVision** steps.

## Development checks

Run these from the root after installing dependencies. Use a separate test database for tests that write data.

```powershell
npm.cmd --prefix frontend run build
Push-Location backend
try { ..\.venv\Scripts\python.exe -m pytest } finally { Pop-Location }
```

## Troubleshooting

- **Blank page with a missing API URL error.** Check that `.env` sits beside `docker-compose.yml`, contains `VITE_API_BASE_URL`, and restart Vite.
- **API health succeeds but database status fails.** Check `docker compose ps` and confirm that `DATABASE_URL` matches the credentials in the existing PostgreSQL instance.
- **Saved projects appear to be missing after a folder move.** Check the volume name with `docker volume ls`. The Compose project name `archvisionai-starter` preserves the original volume `archvisionai-starter_archvision_postgres_data`. Avoid deleting the volume while investigating.

## Project history and contributions

[Jordan Burgess, Seyitan, and Aidan Liston originally built ArchVision as a team project](https://github.com/Jordan-Burgess-Personal/3DArchProj). Aidan contributed React Router setup, the shared application layout, responsive navigation, the dashboard, and project management features.

[Aidan Liston](https://github.com/AidanCListon) maintains this independent continuation. Work in this repository includes updating the frontend dependency lockfile, restricting PostgreSQL to localhost, and moving the application to the repository root while preserving existing project data.

## Planned improvements

- Test AI proposals and feedback against a set of example architectures.
- Automate checks for saving and reopening projects.
- Explore importing a codebase to generate an initial architecture model.
