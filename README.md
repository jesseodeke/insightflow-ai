# InsightFlow AI — Django + FastAPI (Render deployment)

This repository contains two services:
- Django dashboard: public website.
- FastAPI analytics API: CSV analysis endpoints.

## Deploy online with Render

1. Create a GitHub account if you don't already have one.
2. Create a new GitHub repository named `insightflow-ai`.
3. Extract this ZIP and upload all files and folders to the repository root.
4. Open https://dashboard.render.com/ and sign in with GitHub.
5. Choose **New → Blueprint** and select your `insightflow-ai` repository.
6. Render reads `render.yaml` and provisions the API, Django dashboard, and PostgreSQL database.
7. When deployment finishes, open the `insightflow-dashboard` service URL. The API health endpoint is `/health`.

The dashboard's public address will be shown in the Render service page. The API is configured at `https://insightflow-api.onrender.com`; if Render assigns a different hostname, update `FASTAPI_URL` in the Django service's Environment settings to the actual API URL and redeploy.

## Important notes

- The included Render blueprint uses free service plans where available. Free web services can sleep when idle and take time to wake up. Check Render's current plan and database limits before relying on it for production.
- For a continuously available production app, select paid always-on web services and a suitable persistent PostgreSQL plan.
- Uploaded CSV files are processed in memory and are not retained as user datasets. Persistent dataset history, user accounts, and access controls still need to be implemented before a multi-user production launch.
- Change secrets only through Render environment variables. Never commit production secrets.
- If you use a custom domain, add it in Render and include it in `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS`.

## Run locally

```bash
pip install -r requirements.txt
uvicorn analytics_api.main:app --reload --port 8001
```

In a second terminal:

```bash
python manage.py migrate
python manage.py runserver 8000
```

Open http://127.0.0.1:8000.
