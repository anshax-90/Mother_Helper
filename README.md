# Mother Helper Backend

Production-ready Flask backend for Mother Helper, a private assistant system for mothers.

## Stack

- Flask
- Flask-SQLAlchemy
- Flask-JWT-Extended
- Flask-CORS
- SQLite

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python run.py
```

The API starts at `http://localhost:5000`.

## Default Admin

The app creates one admin automatically on first startup:

- Email: `admin@motherhelper.local`
- Password: `AdminPass123!`

For production, set these environment variables before first startup:

```powershell
$env:SECRET_KEY="your-secret"
$env:JWT_SECRET_KEY="your-jwt-secret"
$env:DEFAULT_ADMIN_EMAIL="owner@example.com"
$env:DEFAULT_ADMIN_PASSWORD="a-strong-password"
python run.py
```

## Auth

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/admin-login`
- `POST /admin-login`
- `GET /api/auth/me`

Send JWTs as:

```http
Authorization: Bearer <access_token>
```

## User APIs

- `GET|PUT /api/users/profile`
- `POST|GET /api/users/reports`
- `GET|POST /api/children`
- `GET|PUT|DELETE /api/children/<id>`
- `GET|POST /api/tasks`
- `PUT|DELETE /api/tasks/<id>`
- `GET|POST /api/meals`
- `PUT|DELETE /api/meals/<id>`
- `GET|POST /api/health-records`
- `PUT|DELETE /api/health-records/<id>`
- `GET|POST /api/pregnancy`
- `PUT|DELETE /api/pregnancy/<id>`
- `GET|POST /api/periods`
- `PUT|DELETE /api/periods/<id>`
- `GET|POST /api/breastfeeding`
- `DELETE /api/breastfeeding/<id>`

## Admin APIs

Admin routes expose only basic user data, aggregate statistics, and report workflow metadata. They do not expose health records, pregnancy records, personal notes, meals, children details, or other private user content.

- `GET /api/admin/users`
- `PATCH /api/admin/users/<id>/status`
- `DELETE /api/admin/users/<id>`
- `GET /api/admin/stats`
- `GET /api/admin/reports`
- `PATCH /api/admin/reports/<id>/resolve`

## Pagination

List routes support:

```text
?page=1&per_page=20
```

`per_page` is capped at 100.
