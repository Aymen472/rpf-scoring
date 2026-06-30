# Sentinel Capture — AI-Driven Proposal Capture System

An AI-driven RFP qualification and proposal capture system built for SPS, aligned to the
brief's full lifecycle: **Ingest → Qualify → Plan → Retrieve → Generate → Review**.

The qualification checklist (`RFP_Checklist.pdf`) is encoded as a static rubric in
`capture/checklist_data.py` — it is the fixed backend scoring source. Each uploaded
RFP is the variable input scored against it.

## What it does

1. **Ingestion** — upload a PDF or DOCX RFP. Text is extracted locally (PyPDF2 / python-docx).
2. **Qualification (Capture Phase)** — Gemini extracts structured sections (scope,
   requirements, evaluation criteria, submission instructions, payment terms, insurance),
   then rates the RFP against every checklist criterion (Financial, Legal, Operations,
   Technical) on a 0–2 scale. Scores are combined into a **weighted overall score (0–100)**
   per category weight, producing a **Go / No-Go** recommendation with an AI-written
   justification. Red flags (e.g. payment terms beyond NET30, insurance above $5M) are
   surfaced as informational notes — they do not auto-override the weighted decision,
   per your spec.
3. **Proposal Planning** — for a "Go", the system generates a proposal outline with
   simulated section ownership (Technical / Legal / Pricing / Capture Lead) and a
   compliance matrix mapping requirements to response sections.
4. **Proposal Generation** — drafts Executive Summary, Technical Approach, Compliance
   Response, and Differentiators sections aligned to SPS's cybersecurity/IAM capabilities
   and NIST CSF 2.0 / ISO/IEC 27001:2022.
5. **Dashboard & History** — every processed RFP is saved (PostgreSQL/SQLite) and can be
   revisited any time. A Compare view lets you select 2+ RFPs and see decisions and
   category scores side by side.

> Note on scope vs. the full brief: this build focuses on the core pipeline (1–5) plus
> a saved dashboard, since that's what you asked to prioritize. The "Knowledge Retrieval
> from past proposals / service catalog" (item 4 in your original brief) and the
> multi-agent orchestration layer are structured as a natural next phase — the data model
> (`ProposalPackage`, `RFPSubmission`) is already shaped to support adding a retrieval
> step before generation, if/when you want that built out.

## Tech stack

- **Backend**: Django 6 (Python)
- **Frontend**: Django templates + Bootstrap grid + a custom design system (`static/css/sentinel.css`)
- **Database**: PostgreSQL (production) or SQLite (default local dev, zero setup)
- **AI**: Google Gemini API (`gemini-2.0-flash`) via the current `google-genai` SDK — free tier

## Setup

```bash
# 1. Create a virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure environment
cp .env.example .env
# Edit .env and paste your Gemini API key (get one free at https://aistudio.google.com/apikey)

# 4. Set up the database (SQLite works out of the box, no extra steps needed)
python manage.py migrate

# 5. (Optional) create an admin login to browse data at /admin/
python manage.py createsuperuser

# 6. Run it
python manage.py runserver
```

Then open **http://127.0.0.1:8000/** — you'll land on the Dashboard. Use "Submit New RFP"
to upload a `.pdf` or `.docx` file.

### Switching to PostgreSQL

Install PostgreSQL locally (or use a hosted instance), create a database, then in `.env` set:

```
DB_ENGINE=postgres
DB_NAME=sentinel_capture
DB_USER=your_user
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
```

Run `python manage.py migrate` again to create tables in Postgres.

## Project structure

```
sentinel_capture/        Django project settings/urls
capture/
  checklist_data.py      Static checklist rubric (from RFP_Checklist.pdf)
  models.py               RFPSubmission, ProposalPackage
  text_extraction.py      PDF/DOCX -> plain text
  gemini_service.py       All Gemini calls (extraction, scoring, justification, proposal gen)
  scoring.py               Weighted score + Go/No-Go logic
  views.py / urls.py       Upload, result, dashboard, compare
  templates/capture/       UI templates
static/css/sentinel.css   Custom design system
```

## Adjusting the checklist or weights

Edit `capture/checklist_data.py`. Category `weight` values must sum to 100. Each
criterion's `text` is what Gemini is asked to judge the RFP against — edit freely if
your checklist changes.

## Adjusting the Go/No-Go threshold

`capture/scoring.py` → `GO_THRESHOLD` (currently 60/100).

## Known limitations (good next steps)

- PDF extraction is text-based only — scanned/image-only PDFs won't extract (you chose
  this tradeoff over OCR for speed/simplicity).
- No authentication yet — anyone with access to the deployed URL can see all RFPs. Add
  Django auth + login_required decorators before deploying somewhere shared.
- The "Knowledge Retrieval" layer (past proposals / service catalog search) isn't built
  yet — proposal generation currently relies on Gemini's own reasoning rather than
  retrieved SPS collateral.
