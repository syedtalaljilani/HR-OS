# HR OS: an AI-native recruitment system

<p align="center">
  <img src="HROS Banner.png" alt="HR OS, an AI-native recruitment workflow" width="100%">
</p>

> A hiring platform where a local, private AI stack handles the busywork. It
> reads every CV, screens candidates against your job requirements, runs the
> email conversation, sends reminders and invites your talent pool. People make
> every final decision.

It is built with FastAPI and PostgreSQL on the backend, Next.js and TypeScript
on the frontend, and Qwen3 models running locally through Ollama. There are no
cloud AI calls, and no candidate data leaves your machine.

---

## Highlights

- AI CV reading with OCR: PDFs with a native text layer are parsed instantly.
  Scanned or image-only PDFs are OCR'd on the device with `deepseek-ocr`, page
  by page, and then structured into a profile.
- LangGraph screening pipeline: a 7-node graph scores each CV against the job
  requirements. The nodes cover requirement extraction, evidence verification,
  matching, uncertainty detection, recommendation and validation. Ambiguous
  results can trigger an optional second-pass model.
- Self-running reply agent: it watches your inbox over IMAP, logs candidate
  replies in the dashboard chat, and drafts and sends each reply exactly once
  per message. It sends reminders the day before interviews, re-invites
  candidates who miss one, and cancels the rest of the pipeline once someone is
  selected.
- Human-in-the-loop interviews: candidates can request a remote interview or
  propose a specific new date and time by email. The system parses the message
  (natural-language date and time, timezone-aware), and HR accepts or declines
  from the dashboard. Decisions are never automatic.
- Talent pool automation: when a job is published, matching saved candidates
  automatically get an email with a 14-day invite link.
- Public careers site: a job board, an invite-gated application form, status
  tracking by token and a public interview reschedule page.
- HR console: KPIs, ranked candidate shortlists, a screening queue with
  retries, a chat inbox, an audit log, soft delete and recovery, and user
  management.

---

## Architecture

```
                          ┌────────────────────────────────────────────┐
                          │                 PostgreSQL 16               │
                          │         + pgvector (embeddings)            │
                          └──────────────────▲─────────────────────────┘
                                             │ SQLAlchemy 2 / Alembic
┌───────────────────┐      ┌──────────────────┴──────────────────────────┐
│  Public (site)    │      │               FastAPI backend               │
│  /apply /track    │─────▶│  api/routes · services · schemas           │
│  /reschedule      │ JWT  │                                            │
│  job board        │      │  ┌──────────────┐  ┌────────────────────┐   │
└───────────────────┘      │  │Reply agent   │  │Screening queue     │   │
                           │  │(background   │  │worker (in-process) │   │
┌───────────────────┐      │  │ loop + IMAP)  │  └────────────────────┘   │
│  HR console       │◀────▶│  │· chat sync   │  ┌────────────────────┐   │
│  dashboard/chat   │      │  │· auto-reply  │  │CV extraction       │   │
│  screening queue  │      │  │· reminders   │  │· fast path (text)  │   │
│  talent pool      │      │  │· reschedule  │  │· deepseek-ocr      │   │
│  settings/audit   │      │  └──────────────┘  │· profile cache     │   │
└───────────────────┘      │                     └────────────────────┘   │
                           └──────────────────▲──────────────────────────┘
                                              │ localhost only
                                    ┌─────────┴──────────┐
                                    │   Ollama (11434)    │
                                    │ qwen3:latest (8B)   │
                                    │ qwen3:1.7b email    │
                                    │ deepseek-ocr        │
                                    │ all-minilm (embed)  │
                                    └─────────────────────┘
```

## Tech stack

| Area               | Technology                                                          |
| ------------------ | ------------------------------------------------------------------- |
| Frontend           | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind 4        |
| Backend            | FastAPI · SQLAlchemy 2 · Alembic · pydantic-settings · psycopg      |
| Document parsing   | PyMuPDF (text layer + page rendering) · python-docx                 |
| AI pipeline        | Ollama · Qwen3-8B (screening/parsing) · Qwen3-1.7B (email)          |
| OCR                | `deepseek-ocr`, sequential, DPI-limited, warm on startup            |
| Orchestration      | LangGraph (screening / email / job-assistant graphs)                |
| Database           | PostgreSQL 16 + pgvector                                            |
| Email              | SMTP (Gmail app password) + IMAP (inbound reply agent)              |
| Auth               | JWT · RBAC (ADMIN / HR / INTERVIEWER)                               |
| Tests              | pytest (38 tests) covering extraction, OCR helpers, slot parser, AI client |

## Repository layout

```
HR OS
├── apps/
│   ├── backend/               FastAPI API + services + migrations
│   │   ├── alembic/versions/  Database migrations (16+)
│   │   ├── app/api/routes/    REST + public + auth endpoints
│   │   ├── app/services/      extraction · screening · reply agent ·
│   │   │                      interview · email · talent pool · … 
│   │   ├── app/db/            session, models, .env / .env.example
│   │   ├── app/scripts/       seed_users, …
│   │   └── tests/             pytest suite (runs offline, mocked AI)
│   └── frontend/              Next.js app
│       └── app/               (site) public pages · (app)/dashboard · _lib
├── ai/                        LangGraph prototypes (graphs · nodes · prompts)
├── docker/                    PostgreSQL + pgvector compose file
└── docs/                      architecture, API routes, planning notes
```

## Quick start

### 1. Database

```bash
cp .env.example .env   # edit: DB password, SMTP/IMAP, JWT secret, etc.
docker compose -f docker/docker-compose.yml --env-file .env up -d
```

This starts Postgres with pgvector on port `5432` (user `hr`, password `1234`,
db `hr_recruitment`).

### 2. Ollama models

```bash
ollama serve
ollama pull qwen3:latest     # 8B — screening + general + profile parsing
ollama pull qwen3:1.7b       # email drafting
ollama pull deepseek-ocr     # scanned-CV OCR
ollama pull all-minilm       # embeddings (talent pool matching)
```

### 3. Backend

```bash
cd apps/backend
python -m venv .venv
# Windows: .venv\Scripts\activate   | Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env           # already done above — everything lives at the repo root
alembic upgrade head                 # apply migrations
python -m app.scripts.seed_users     # admin@hros.com / admin12345

uvicorn app.main:app --reload --port 8000
```

The reply-agent scheduler and the screening-queue worker start automatically
inside the FastAPI process, so you don't need separate worker commands.

### 4. Frontend

```bash
cd apps/frontend
npm install
npm run dev                         # http://localhost:3001
```

### 5. Log in

Open http://localhost:3001 and sign in with the seeded account
(`admin@hros.com` / `admin12345`). Langfuse runs at http://localhost:3000.

## How the AI pipeline works

CV extraction reads each file once, using the first path that applies:

| Path    | When                                   | How                                                        |
| ------- | -------------------------------------- | ---------------------------------------------------------- |
| Fast    | PDF/DOCX/TXT with a native text layer  | direct extraction with no AI call, so it takes milliseconds |
| OCR     | scanned / image-only PDFs              | pages rendered (max 5, DPI 150) and OCR'd one at a time with `deepseek-ocr`, then marker-cleaned   |
| Cache   | same file re-uploaded (SHA-256)        | stored profile returned instantly                          |

Results are validated, and unmatched information or missing fields go to HR
instead of being silently guessed.

Screening runs a LangGraph of 7 sequential nodes: requirements, evidence
verification, matching, uncertainty, recommendation and validation. It returns
a score (0-100), per-requirement evidence (`MATCH`/`PARTIAL`/`MISSING`/
`UNCLEAR`) and an automatic shortlist or rejection, with configurable
thresholds of 40 and 20. Ambiguous runs may trigger a bounded legacy fallback,
so every CV gets a result even while Ollama is cold.

The reply agent reads candidate emails over IMAP (last 30 days, filtered to
known candidates and recent outbound subjects) and stores them in the dashboard
chat. It answers each message at most once, reminds candidates before
interviews, and re-invites them after a missed one (15 min grace). It also
parses candidate-proposed new interview slots (`NEW_SLOT`) and remote-interview
requests. These need HR approval from the dashboard and are never auto-accepted.

## Environment variables

There is one file for the whole project: `.env` at the repository root (see
`.env.example`). It feeds the Postgres/Langfuse stack through `docker-compose`,
the FastAPI backend through `apps/backend/app/core/config.py`, and
`NEXT_PUBLIC_API_URL` to the frontend. The key ones:

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | SQLAlchemy Postgres URL |
| `JWT_SECRET` | long random secret, change it in production |
| `OLLAMA_URL` / `OLLAMA_MODEL` | AI runtime + screening/general model |
| `EMAIL_MODEL` | tiny model for email drafting (`qwen3:1.7b`) |
| `OLLAMA_OCR_MODEL` / `OCR_MAX_PAGES` / `OCR_DPI` | scanned-CV OCR settings |
| `PUBLIC_BASE_URL` | origin used in candidate-facing links |
| `SMTP_*` / `IMAP_*` | Gmail sending + inbound mailbox (app password) |
| `REPLY_AGENT_*` | reply loop interval, missed-interview grace |
| `AUTO_EVALUATE_ON_APPLY` / `AUTO_REJECT_*` | auto-screening routing |
| `TALENT_POOL_INVITES_ON_PUBLISH` / `TALENT_POOL_INVITE_DAYS` | pool automation |
| `COMPANY_NAME` / `HR_NAME` / `COMPANY_LOCATION` | email identity (also in Settings UI) |
| `NEXT_PUBLIC_API_URL` | frontend → backend base URL (Next.js reads it from `.env` at build time) |

## Email setup (Gmail)

1. Enable 2FA on the Gmail account, then create an app password
   (Google Account → Security → App passwords).
2. Enable IMAP in Gmail settings (Forwarding and POP/IMAP → Enable IMAP).
3. Set `SMTP_USER`, `SMTP_PASSWORD`, `IMAP_USER` and `IMAP_PASSWORD` to that
   account and app password, then set `EMAIL_ENABLED=true` and
   `IMAP_ENABLED=true`.

The agent only looks at recent mail (last 30 days) addressed to `IMAP_USER`
and filters by known candidates and recent outbound subjects, so personal mail
is ignored.

## Candidate flows

| URL | Purpose |
| --- | --- |
| `/` | Public job listings |
| `/jobs/[id]` | Job detail |
| `/apply/[token]` | Invite-gated application form (CV upload + consent) |
| `/track` | Application status by tracking token |
| `/reschedule/[token]` | Reschedule / request a remote interview |

When HR schedules an interview, the invite email carries a reschedule link.
Candidates can pick a new slot themselves, or request a remote meeting or a new
date and time. Everything appears in the dashboard chat, where HR accepts or
declines with one click.

## Health and docs

- `GET /health`: API status
- `GET /health/db`: database connectivity
- `GET /docs`: interactive Swagger API documentation

## Testing

```bash
cd apps/backend
python -m pytest            # 38 tests, ~1s, fully offline (AI is mocked)
```

The tests cover CV text extraction and the OCR fallback, profile parsing
fallbacks, cache behaviour, OCR marker cleanup, slot-parser cases for intent,
date and time (Karachi to UTC), and the AI client payloads.

Lint and typecheck:

```bash
# frontend
cd apps/frontend
npm run lint
npx tsc --noEmit -p tsconfig.json
# backend
python -c "import app.main"
```

## Troubleshooting

- DB connection refused: run `docker compose up -d`, wait a few seconds, then `alembic upgrade head`.
- Ollama errors or empty AI output: confirm `ollama serve` is up and every model in `.env` appears in `ollama list`.
- Emails not sending: use an app password (not the normal password), with 2FA on and `EMAIL_ENABLED=true`.
- No inbound messages in chat: IMAP must be enabled, `IMAP_FOLDER=INBOX`, and replies must be within the last 30 days.
- Scanned CVs return nothing: `deepseek-ocr` must be pulled, and OCR is limited to `OCR_MAX_PAGES` pages.
- Candidate links mention localhost: set `PUBLIC_BASE_URL` to the real public origin.
