# GovEye - The Intelligent Eye of Governance

GovEye is a transparency-focused civic governance platform built with Next.js. It helps citizens, contractors, and government officials monitor public infrastructure issues, track complaints, verify project progress, and analyze public sentiment using AI.

## Table of Contents

- Overview
- Core Modules
- Tech Stack
- Project Structure
- User Roles and Access
- Sentiment Analysis API (NVIDIA)
- Complaint Image Classification API
- Local Setup
- Docker Setup
- Environment Variables
- Available Scripts
- Deployment Notes
- Security Notes
- Future Improvements
- License

## Overview

GovEye aims to improve accountability and trust in public service delivery by combining:

- Complaint reporting and tracking
- Contractor and verification workflows
- Public transparency ledger
- AI-based citizen sentiment analysis

The application uses role-based route access and a unified dashboard layout for a clean and structured user experience.

## Core Modules

1. Financial Dashboard

- High-level project/fund visibility dashboard.

2. Report Issue

- Citizen complaint registration interface for infrastructure/public service issues.

3. Track Complaint

- Timeline-based complaint progress tracker.

4. Contractor Dashboard

- Contractor-focused operations and task visibility.

5. Verification Panel

- Verification workflow for authorities/reviewers.

6. Transparency Ledger

- Public audit-style records and fund-tracking presentation.

7. Citizen Sentiment Analysis

- AI-assisted sentiment classification of citizen feedback.
- Provider currently integrated: NVIDIA OpenAI-compatible endpoint.

## Tech Stack

- Framework: Next.js (App Router)
- Language: TypeScript
- UI: React + reusable component library in components/ui
- Styling: Tailwind CSS
- Icons: Lucide React
- State/Context:
  - Auth context for role handling
  - Sidebar context for layout controls
  - Complaint store provider for complaint data flow

## Project Structure

```text
app/
  api/
    sentiment/route.ts          # Sentiment inference backend endpoint
  contractor/page.tsx
  ledger/page.tsx
  login/page.tsx
  page.tsx                      # Financial dashboard page
  report/page.tsx
  sentiment/page.tsx
  track/page.tsx
  verification/page.tsx
components/
  auth-context.tsx              # Role/route control
  citizen-sentiment-analysis.tsx
  complaint-interface.tsx
  complaint-store.tsx
  complaint-tracking.tsx
  contractor-dashboard.tsx
  dashboard-layout.tsx
  financial-dashboard.tsx
  sidebar.tsx
  transparency-ledger.tsx
  verification-panel.tsx
```

## User Roles and Access

Roles currently supported:

- government
- contractor
- citizen

Role-based route access is managed in components/auth-context.tsx. If you add new routes, also update allowed route lists there.

## Sentiment Analysis API (NVIDIA)

The sentiment module calls:

- POST /api/sentiment

Request shape:

```json
{
  "records": [
    { "id": "A1", "text": "Road maintenance improved." },
    { "id": "A2", "text": "Street lights are broken." }
  ]
}
```

Response shape:

```json
{
  "analyses": [
    { "id": "A1", "sentiment": "Positive", "confidence": 80 },
    { "id": "A2", "sentiment": "Negative", "confidence": 95 }
  ]
}
```

Notes:

- Confidence values are normalized to 0-100 in the backend.
- The UI performs automatic analysis on load and supports manual re-run.

## Complaint Image Classification API

The report issue module now calls:

- POST /api/complaints/classify-image

This backend route forwards the uploaded image to your trained model service.

Expected request from browser to GovEye:

- multipart/form-data with field image

GovEye forwards that image to IMAGE_CLASSIFIER_URL, using IMAGE_CLASSIFIER_FIELD_NAME as the outbound field name.

Expected response from your model service can be flexible, but must include a label-like value in one of these keys:

- label
- class
- category
- prediction
- predicted_class
- predictedLabel

Optional confidence keys supported:

- confidence
- score
- probability
- confidence_score
- confidenceScore

If the model service is unavailable, the UI falls back to local classification so complaint submission is not blocked.

### Run your local trained model files

If your files are on disk (for example in Downloads), GovEye can consume them through a local Python API server.

1. Install Python dependencies:

```bash
pip install -r scripts/requirements-image-classifier.txt
```

2. Set model path environment variable (Windows PowerShell example):

```powershell
$env:MODEL_BASE_PATH = "D:\Downloads\models-20260331T100536Z-1-001\models"
```

3. Start local model API:

```bash
uvicorn scripts.local_image_classifier_api:app --host 127.0.0.1 --port 8000
```

4. Ensure GovEye points to that API in `.env.local`:

```env
IMAGE_CLASSIFIER_URL=http://127.0.0.1:8000/predict
IMAGE_CLASSIFIER_FIELD_NAME=image
```

5. Restart `pnpm dev` and open Report Issue page.

Expected response from the local model API:

```json
{
  "predicted_class": "Potholes and RoadCracks",
  "confidence": 0.92
}
```

GovEye automatically normalizes confidence to 0-100 for UI display.

## Local Setup

Prerequisites:

- Node.js 18+
- pnpm
- Git

Steps:

1. Clone the repository.
2. Install dependencies.
3. Configure environment variables.
4. Start the development server.

```bash
git clone https://github.com/Aditya-Raaz/GovEye-The-Intelligent-Eye-of-Governance.git
cd GovEye-The-Intelligent-Eye-of-Governance
pnpm install
```

Create a .env.local file in project root:

```env
NVIDIA_API_KEY=your_nvidia_api_key_here
NVIDIA_SENTIMENT_MODEL=google/gemma-2-2b-it
```

Run locally:

```bash
pnpm dev
```

Open:

- http://localhost:3000
- Sentiment module: http://localhost:3000/sentiment

## Environment Variables

Required:

- NVIDIA_API_KEY
- IMAGE_CLASSIFIER_URL

Optional:

- NVIDIA_SENTIMENT_MODEL (default: google/gemma-2-2b-it)
- IMAGE_CLASSIFIER_FIELD_NAME (default: image)
- IMAGE_CLASSIFIER_API_KEY
- IMAGE_CLASSIFIER_API_KEY_HEADER (default: x-api-key)
- IMAGE_CLASSIFIER_MAX_MB (default: 10)
- AUTH_SECRET (required for production session security)
- AUTH_COOKIE_SECURE (`true` in production HTTPS)
- GOV_EMAIL_DOMAINS (allowed domains for government signup, e.g. gov.in,nic.in)
- GOV_BOOTSTRAP_APPROVED_EMAILS (comma-separated seed accounts auto-approved as government)

Template file:

- .env.example

## Docker Setup

Prerequisites:

- Docker Desktop (or Docker Engine + Compose plugin)

1. Ensure `.env.local` exists in the project root (you can copy from `.env.example`).
2. Build and run full local stack (app + PostgreSQL + Redis).

```bash
docker compose up --build
```

For a fully Docker-based development run (Next.js dev server + DB + Redis + image classifier):

```bash
docker compose --profile dev up --build goveye-dev
```

The image classifier container expects model files from MODEL_BASE_PATH_HOST (see .env.example).

3. Open app:

- http://localhost:3000

Data services:

- PostgreSQL: localhost:5432
- Redis: localhost:6379
- Image classifier API: localhost:8000

Optional DB UI (Adminer):

```bash
docker compose --profile tools up --build adminer
```

- Adminer URL: http://localhost:8080
- System: PostgreSQL
- Server: postgres
- Username: value of `POSTGRES_USER`
- Password: value of `POSTGRES_PASSWORD`
- Database: value of `POSTGRES_DB`

Stop containers:

```bash
docker compose down
```

Run dev container (hot-reload profile):

```bash
docker compose --profile dev up --build goveye-dev
```

Recommended cleanup when service names/profiles change:

```bash
docker compose down --remove-orphans
```

Build production image only:

```bash
docker build -t goveye:latest .
```

Run database migrations (backend schema):

```bash
pnpm db:migrate
```

If you prefer running migration inside the app container:

```bash
pnpm db:migrate:docker
```

## Authentication and Verification

The app now supports real account-based authentication:

- Sign up with your own name, email, and password.
- Log in using email + password.
- Passwords are stored as one-way hashes (not plain text).

Government signup verification flow:

1. User signs up with role `government`.
2. Email domain must match `GOV_EMAIL_DOMAINS`.
3. Account is created as `pending` unless email is listed in `GOV_BOOTSTRAP_APPROVED_EMAILS`.
4. Pending government users cannot log in with government access until approved.
5. Approved government official can approve pending accounts via API:

```bash
curl -X POST http://localhost:3000/api/auth/government/approve \
  -H "Content-Type: application/json" \
  -d '{"email":"officer@gov.in"}'
```

In production, place this approval action behind an internal admin UI and add additional compliance checks (HR/employee directory verification).

Email verification and password reset:

1. New users must verify email before login.
2. Request verification email via `POST /api/auth/verify-email/request`.
3. Confirm verification via `POST /api/auth/verify-email/confirm` with token.
4. Request password reset via `POST /api/auth/password/forgot`.
5. Complete reset via `POST /api/auth/password/reset` with token and new password.

Auth mail delivery configuration:

- `APP_PUBLIC_URL` sets link base URL in verify/reset emails.
- `AUTH_EMAIL_WEBHOOK_URL` can forward email payload to your provider service.
- If webhook is not set, SMTP is used when these are configured: `AUTH_SMTP_HOST`, `AUTH_SMTP_PORT`, `AUTH_SMTP_SECURE`, `AUTH_SMTP_USER`, `AUTH_SMTP_PASS`, `AUTH_SMTP_FROM`.
- `AUTH_DEV_EXPOSE_TOKENS=true` exposes tokens only for local development.

## Available Scripts

```bash
pnpm dev        # Start local dev server
pnpm build      # Build production bundle
pnpm start      # Run production server
pnpm lint       # Run ESLint
pnpm typecheck  # Run TypeScript check
```

## Deployment Notes

For deployment on Vercel or other platforms:

1. Set all required environment variables in the deployment dashboard.
2. Ensure build command is pnpm build.
3. Ensure runtime has network access to the NVIDIA endpoint.

## Security Notes

- Never commit .env.local.
- Rotate API keys immediately if exposed in logs/chat/screenshots.
- Keep provider keys server-side only. Do not expose them to client code.

## Future Improvements

- Add persistent DB for complaints and sentiment history.
- Add sentiment trend charts by date/location/category.
- Add pagination and caching for API inference responses.
- Add observability dashboards and API retry/backoff logic.
- Add unit/integration tests for route handlers and UI workflows.

## License

No license file is currently included. Add a LICENSE file if you want open-source usage terms.
