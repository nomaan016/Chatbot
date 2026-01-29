# Career Guidance Web App (Django Backend)

This repository contains the **Django backend** for a career guidance web application.

It is configured to be **deployable** using:
- **Gunicorn** (production server)
- **Whitenoise** (serving static files)
- **Environment variables** for secrets and configuration

---

## 1) Run locally

### Prerequisites
- Python 3.10+ recommended

### Setup
```bash
pip install -r requirements.txt
```

Create a `.env` file (or export env vars) using `.env.example` as a template.

### Migrate + run
```bash
python manage.py migrate
python manage.py runserver
```

Open: `http://127.0.0.1:8000`

---

## 2) Deploy on Render (fastest)

### Option A — using `render.yaml` (recommended)
1. Push this repo to GitHub.
2. In Render, choose **New → Blueprint** and select your repo.
3. Set these environment variables in Render:
   - `SECRET_KEY` (any long random string)
   - `OPENAI_API_KEY` (your OpenAI key)
   - (Optional) `OPENAI_MODEL` (default: `gpt-4o-mini`)

Render will run:
- `pip install -r requirements.txt`
- `python manage.py collectstatic --noinput`
- `python manage.py migrate`
- then start with Gunicorn

### Option B — manual service setup
If you don’t want to use Blueprint:
- **Build command**:
  ```bash
  pip install -r requirements.txt && python manage.py collectstatic --noinput && python manage.py migrate
  ```
- **Start command**:
  ```bash
  gunicorn careerguide.wsgi:application --bind 0.0.0.0:$PORT
  ```

Also set:
- `DEBUG=False`
- `ALLOWED_HOSTS=.onrender.com`
- `CSRF_TRUSTED_ORIGINS=https://<your-app>.onrender.com`

---

## 3) Environment variables

See `.env.example`.

Minimum required in production:
- `SECRET_KEY`
- `OPENAI_API_KEY`

Optional:
- `DATABASE_URL` (if you want Postgres instead of SQLite)
- `OPENAI_MODEL` (default: `gpt-4o-mini`)

---

## 4) Notes

- If you deploy to a different domain, update:
  - `ALLOWED_HOSTS`
  - `CSRF_TRUSTED_ORIGINS`
