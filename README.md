# 📦 CodeForge Infrastructure

This repository contains the infrastructure configuration for running the CodeForge backend service along with dependencies (PostgreSQL and Redis) via Docker Compose.

Frontend developers do not need to clone the backend repository or install Node.js.

## ✅ Requirements

Before you start, make sure your machine has the following installed:

- Docker (version 20+)
- Docker Compose (v2+)

### Verification:

```bash
docker --version
docker compose version
```

If the commands work — everything is ready.

## 📁 Project Structure

```
.
├── docker-compose.yml
├── .env.example
├── .env.development   <-- created manually
└── README.md
```

## 🔐 Setting up environment variables

The repository has a `.env.example` file — a template for environment variables.

### 1️⃣ Create `.env.development` file

```bash
cp .env.example .env.development
```

For a full list of variables and descriptions, see [docs/00-environment.md](docs/00-environment.md).

### 2️⃣ Fill in `.env.development`

Example:

```
PORT=3000

REDIS_HOST=redis
REDIS_PORT=6379

POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=codeforge
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

ACCESS_TOKEN_SECRET=change_me_access_token_secret
REFRESH_TOKEN_SECRET=change_me_refresh_token_secret

COOKIE_SECRET=change_me_cookie_secret

ORIGIN=*

# Google OAuth2 (create credentials at https://console.cloud.google.com/)
GOOGLE_CLIENT_ID=123456789012-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-fake_google_client_secret_replace_me
GOOGLE_REDIRECT_URI=http://localhost:3000/api/auth/google/callback

# Resend (https://resend.com/api-keys)
RESEND_API_KEY=re_fake_resend_api_key_replace_me
MAIL_FROM="CodeForge <noreply@example.com>"

# Account restore OTP
OTP_TTL_SECONDS=600
OTP_LENGTH=6
OTP_MAX_REQUESTS=3
OTP_REQUEST_WINDOW_SECONDS=900
OTP_MAX_VERIFY_ATTEMPTS=5
```

### ⚠️ Important

- `POSTGRES_HOST=postgres`
- `REDIS_HOST=redis`

These are service names from `docker-compose.yml`.

- `COOKIE_SECRET`, `ORIGIN` — signed cookies and CORS; `ORIGIN=*` is fine locally; in production use your frontend URL
- `GOOGLE_*` — Google sign-in; replace placeholders with credentials from Google Console; `GOOGLE_REDIRECT_URI` must match the URL registered there
- `RESEND_*` — OTP emails (password reset / account restore); replace `RESEND_API_KEY` with your Resend key; without valid values, send-mail requests return **502**
- `OTP_*` — OTP TTL and rate limits in Redis; defaults from `.env.example` are usually enough

## 🚀 Running the project

From the root of the repository:

```bash
docker compose up -d
```

Docker will automatically:

- Download the backend image
- Start PostgreSQL
- Start Redis
- Start the backend

## 📡 Checking if it works

Open in your browser:

```
http://localhost:3000
```

If the backend is running — the infrastructure has been set up successfully.

## 🛑 Stopping containers

```bash
docker compose down
```

## 🔄 Updating the backend image

If the backend has been updated:

```bash
docker compose pull
docker compose up -d
```

## 🧹 Complete cleanup (if something broke)

```bash
docker compose down -v
docker compose up -d
```

## 🆘 Possible issues

### Ports are busy

If ports 3000, 5432, or 6379 are busy:

Change them in `.env.development`:

```
POSTGRES_PORT=5433
REDIS_PORT=6380
```

## ✅ Result

After running, the frontend can make API requests to:

```
http://localhost:3000
```

If you want to see Swagger API documentation, you can access it at:

```
http://localhost:3000/api-docs
```
