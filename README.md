# Todo App

React + TypeScript frontend, Spring Boot REST API, and PostgreSQL persistence. Create, edit, complete, search, filter, and delete tasks.

## Live Application

- **Frontend**: https://actions-adil-frontend.vercel.app
- **Backend**: https://actions-adil-backend.vercel.app
- **Backend Health**: https://actions-adil-backend.vercel.app/actuator/health

## Repository Structure

```text
.github/workflows/
  frontend-cicd.yaml   # Independent CI/CD pipeline for React frontend
  backend-cicd.yaml    # Independent CI/CD pipeline for Spring Boot backend
frontend/              # React, TypeScript, Vite, Dockerfile, vercel.json
backend/               # Spring Boot, Maven wrapper, Flyway, Dockerfile, vercel.json
compose.yaml           # Local multi-container setup (db, backend, frontend)
.env.example           # Example environment variables for local Docker Compose
```

## Requirements

- Node.js 22.12+ and npm.
- JDK 21+ on PATH.
- A running PostgreSQL server and an existing database/user.
- Maven is provided by the backend's Maven wrapper.

## Database

The backend defaults to `localhost:5433`, database `todo_app`, user `todo_app`. Set `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, and `DB_PASSWORD` to use another server. Flyway creates the tables automatically when the backend starts.

The project-local PostgreSQL runtime and saved tasks live in the ignored `.local/` directory. To start that database manually, run from the repository root:

```powershell
& '.\.local\postgres\pgsql\bin\pg_ctl.exe' start -D '.\.local\postgres-data' -l '.\.local\postgres.log' -o '-h localhost -p 5433' -w
```

To stop it:

```powershell
& '.\.local\postgres\pgsql\bin\pg_ctl.exe' stop -D '.\.local\postgres-data' -m fast -w
```

Keep the existing `.env` and `.local/postgres-data` together. The password in `.env` belongs to that database; editing the file does not change the PostgreSQL role password.

## Run the backend

All commands below are run from the **repository root** (the folder that contains `backend/`, `frontend/`, and `compose.yaml`). Open the root folder in your terminal first, wherever you cloned the project.

In one PowerShell terminal:

```powershell
cd backend
$env:DB_HOST = 'localhost'
$env:DB_PORT = '5433'
$env:DB_NAME = 'todo_app'
$env:DB_USERNAME = 'todo_app'
$env:DB_PASSWORD = (Get-Content -LiteralPath '..\.env' | Where-Object { $_ -match '^DB_PASSWORD=' }) -replace '^DB_PASSWORD=', ''
.\mvnw.cmd spring-boot:run
```

The password command reads the root `.env`; Spring Boot does not load that file automatically. If using your own PostgreSQL server, set `DB_PASSWORD` to that user's password instead and adjust the other connection settings.

The API listens on **http://localhost:8080**. Health: **http://localhost:8080/actuator/health**.

## Run the frontend

In another PowerShell terminal, again starting from the repository root:

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev
```

Open **http://localhost:5173**. The browser calls `http://localhost:8080/api/todos` directly. The backend allows requests from `http://localhost:5173` through CORS. Use Ctrl+C in each terminal to stop the frontend and backend.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/todos` | List tasks, newest first |
|