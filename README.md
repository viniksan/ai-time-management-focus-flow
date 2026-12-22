# FocusFlow — AI Time Management

FocusFlow is a personalized task and productivity dashboard with a Next.js frontend and a FastAPI backend. It includes account registration and login, user-isolated tasks and schedules, productivity analytics, an in-app notification center, and integration with the project's pretrained productivity model.

## Requirements

- Node.js 20+
- Python 3.12

## Run locally

Install frontend dependencies:

```powershell
npm install
```

Install backend dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Start the API in one terminal:

```powershell
python -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

Start the web app in a second terminal:

```powershell
npm run dev
```

Open http://localhost:3000. The API documentation is available at http://127.0.0.1:8000/docs.

## Configuration

The app uses SQLite by default and creates `time_management.db` in the project directory. Keep local database files and environment files private; they are excluded by `.gitignore`.

Copy `.env.example` to `.env.local` to configure the API URL and a strong `JWT_SECRET_KEY`. In-app notifications work out of the box.

## Deploy

Deploy the Next.js frontend to Vercel and the FastAPI backend to a Python host such as Render. This repository sets the Vercel framework preset to Next.js in `vercel.json`; the API needs a persistent database and its own public URL.

1. Deploy the FastAPI service on Render with build command `pip install -r requirements.txt` and start command `uvicorn backend.main:app --host 0.0.0.0 --port $PORT`.
2. Attach a managed PostgreSQL database to the API. Set `DATABASE_URL` to its connection URL, `JWT_SECRET_KEY` to a long random value, and `CORS_ORIGINS` to your Vercel site origin (for example, `https://your-site.vercel.app`).
3. In Vercel, import `https://github.com/viniksan/ai-time-management-focus-flow` with the project root as the Root Directory. Vercel should use the Next.js framework preset and the `npm run build` script.
4. Set the Vercel environment variable `NEXT_PUBLIC_API_URL` to the public FastAPI URL (for example, `https://your-api.onrender.com`), without a trailing slash. Add it to Production and Preview if you use preview deployments.
5. Deploy the Vercel project, then open the site and confirm the login screen can reach the API. The API health check is available at `<your-api-url>/health`.

SQLite is suitable for local development only. Use PostgreSQL for a deployed backend so user data persists across service restarts.

## Productivity model

The API loads `ml/models/productivity_model.joblib` when present. Its training source and dataset are under `ml/`.

## Validation

Run backend tests:

```powershell
python -m pytest -q
```

Build the frontend:

```powershell
npm run build
```
