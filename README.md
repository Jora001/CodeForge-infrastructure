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

ACCESS_TOKEN_SECRET=my_access_secret
REFRESH_TOKEN_SECRET=my_refresh_secret

COOKIE_SECRET=my_cookie_secret

ORIGIN=*

# Google OAuth2
GOOGLE_CLIENT_ID=48354135906-jfp9jfi85mj291f9am8c63d14geusncb.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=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
GOOGLE_REDIRECT_URI=http://localhost:3000/api/auth/google/callback

# Resend
RESEND_API_KEY=re_ceQb8xzC_BZteVkvx7ewLNpihTh52U1hU
MAIL_FROM="CodeForge <onboarding@resend.dev>"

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
- `GOOGLE_*` — Google sign-in; `GOOGLE_REDIRECT_URI` must match the URL registered in Google Console
- `RESEND_*` — OTP emails (password reset / account restore); without these, send-mail requests return **502**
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
