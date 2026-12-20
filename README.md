# CareerBridge UK 🇬🇧

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25432990.svg)](https://doi.org/10.5281/zenodo.25432990)

AI-powered career mentor for graduates, international students and other job seekers in the UK.

Live app: <https://career-bridge-uk.vercel.app>

## Features

- **CV analyser:** score, strengths, gaps, missing UK keywords and an action plan for a target role
- **UK CV generator:** rewrites a CV in UK format without inventing experience, and can build an improved CV from an earlier analysis
- **Job match:** compares a CV with a job description and lists live vacancies from the Adzuna UK job search API
- **Job search:** location-aware Adzuna search with a fallback when a place returns no results
- **Interview preparation:** role-specific questions with STAR answers, plus an AI mock interview with turn-by-turn feedback
- **Body-language practice (experimental):** in-browser MediaPipe face and hand landmarks give simple visibility and expression feedback. The score is a heuristic, not an assessment of interview ability.
- **Accounts and saved results:** registration, login, password reset and per-user saved results

## Tech stack

| Layer | Technology |
|---|---|
| Web client | Next.js 16, React 19 (`frontend/careerbridge-frontend`) |
| API | FastAPI, Pydantic, SQLAlchemy 2 (`backend/app`) |
| AI | OpenAI Chat Completions (default model `gpt-4o-mini`) |
| Vacancies | Adzuna UK job search API |
| Database | SQLite for local development, PostgreSQL in production via `DATABASE_URL` |
| Email and analytics | Zoho Mail HTTPS API or SMTP; PostHog |

An earlier Streamlit client is still in `frontend/app.py`, but the Next.js client is the current one.

## Project structure

```text
backend/
  app/
    main.py          FastAPI entry point and router registration
    config.py        settings read from environment variables
    api/routes/      auth, CV, interview, jobs, results and feedback routes
    services/        CV, interview, job match, job search, AI and email logic
    utils/           CV file parser and password/token helpers
  tests/             unittest modules
  scripts/           Zoho Mail setup helper
frontend/
  careerbridge-frontend/   Next.js client
  app.py                   legacy Streamlit client
docs/                PRD and documentation
```

## Local setup

Docker is not required. Run all commands from the repository root.

### Backend

```bash
python3 -m venv backend/.venv
source backend/.venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Create `backend/.env` with at least:

```text
OPENAI_API_KEY=<your OpenAI key>
ADZUNA_APP_ID=<your Adzuna app ID>
ADZUNA_APP_KEY=<your Adzuna app key>
SECRET_KEY=<a long random string>
```

Optional settings: `OPENAI_MODEL`, `OPENAI_TIMEOUT_SECONDS`, `OPENAI_MAX_OUTPUT_TOKENS`,
`DATABASE_URL`, `FRONTEND_URL`, `APP_ENV`, `POSTHOG_API_KEY` and `POSTHOG_HOST`.
API documentation is served at <http://127.0.0.1:8000/docs>.

### Frontend

```bash
cd frontend/careerbridge-frontend
npm ci
NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8000 npm run dev
```

Open <http://localhost:3000>. The API allows requests from this origin.

### Tests

```bash
python -m unittest backend.tests.test_zoho_mail backend.tests.test_zoho_setup -v
```

## Deployment and email

For deployment, set `DATABASE_URL` to a persistent PostgreSQL database. The
default SQLite database is only suitable for local development; on ephemeral
hosts such as Render, accounts can disappear after a restart or redeploy, which
will make valid-looking logins return `401 Invalid email or password`.

For Zoho Mail on Render Free, use the HTTPS API transport (.com region).
Set these in the backend environment:

```text
ZOHO_CLIENT_ID=<Zoho Self Client ID>
ZOHO_CLIENT_SECRET=<Zoho Self Client secret>
ZOHO_FROM_EMAIL=kings@1st-kings.com
ZOHO_REFRESH_TOKEN=<refresh token from the setup helper>
ZOHO_ACCOUNT_ID=<account ID from the setup helper>
```

Run `python3 backend/scripts/setup_zoho_mail.py` in your local terminal. It prompts
for credentials with hidden input, exchanges a fresh Self Client authorization
code using `ZohoMail.messages.CREATE,ZohoMail.accounts.READ`, and finds the sender's
account ID. It saves the refresh token and account ID in a private temporary file
outside the repository. Copy those values into Render, then delete the file.
Never commit or share tokens or client secrets. The helper does not send emails.

When `ZOHO_CLIENT_ID` is set, both welcome and password reset messages use Zoho
over HTTPS. All five values above are required. Access tokens are cached and
refreshed automatically on expiry. Failed sends are logged without provider
response bodies and are not automatically retried. Deploy the updated backend
after saving the settings; saving environment variables alone does not install
this transport. The sender's display name comes from the Zoho mailbox settings.

Alternatively, SMTP welcome email settings in `backend/.env` (also set these in the deployed backend's environment; Render Free blocks SMTP ports):

```text
DATABASE_URL=postgresql://user:password@host:5432/database
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=your-smtp-user
SMTP_PASSWORD=your-smtp-password
SMTP_FROM_EMAIL=no-reply@example.com
SMTP_FROM_NAME=CareerBridge UK
SMTP_USE_TLS=true
FRONTEND_URL=https://your-frontend-url
```

If neither provider is configured, account registration still succeeds and the confirmation
email is skipped.

After successful registration, the backend sends a welcome email to the registered
email address in a background task. The greeting uses the first word of the
registered full name (for example, "Hi Sarah," for "Sarah Jones"), or "Hi there,"
when no name is supplied. Email delivery failures are logged without blocking
registration. Delivery requires a configured email provider; background tasks do not
automatically retry failed sends.

## Technical report

An engineering report on this project, *CareerBridge UK: An Engineering Report on a
Contextual AI Career Guidance Platform* (Kings Uthana Idogu, 2026), describes the
architecture, prompt construction, job search fallback, security trade-offs and an
offline evaluation at commit `1ab1a42`. It is archived on Zenodo at
<https://doi.org/10.5281/zenodo.25432990>; see [`CITATION.cff`](CITATION.cff) for
citation details.

## Licence

Released under the [MIT License](LICENSE). Copyright (c) 2026 Kings Uthana Idogu, 1 Kings Ltd.
