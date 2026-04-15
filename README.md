# HOS Trip Planner

Full-stack **Hours of Service** trip planner for property-carrying drivers (70-hour / 8-day cycle). Django REST API + React (Vite) UI with routing, map, turn-by-turn instructions, and canvas-drawn daily log sheets.

## Repository layout

- `hos-backend` — Django + DRF (`/api/trips/plan`)
- `hos-frontend` — React + Leaflet + react-router-dom

## Backend

```bash
cd hos-backend
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

API base: `http://127.0.0.1:8000/api/trips/plan` (POST).

Optional regression script (with server running):

```bash
python scripts/regression_api_tests.py
```

## Frontend

```bash
cd hos-frontend
npm install
npm run dev
```

Point the UI at your API (default is often `http://127.0.0.1:8000` — set in the frontend env or axios base URL if you add one).

## CORS

Backend uses `django-cors-headers` with permissive settings for local development. Tighten `CORS_ALLOWED_ORIGINS` before production.

## License

Use and modify as needed for your assessment or project.
