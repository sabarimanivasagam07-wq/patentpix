# PATENTPIX AI — AI-Powered Patent Claims Visualizer
ppt link 

https://docs.google.com/presentation/d/1kBh882vXR9S0GAAJ1ZrgrwfD1elxAaxT/edit?usp=sharing&ouid=112283832587895024932&rtpof=true&sd=true
> **Complex Patents. Clear Understanding.**  
> Transform dense patent PDFs and claim specifications into plain-English translations, claim dependency trees, interactive Mermaid.js architecture diagrams, grounded cited Q&A, and executive ReportLab PDF reports.

---

## Architecture Overview

```text
patent/
├── manage.py
├── requirements.txt
├── .env.example
├── pytest.ini
├── patentpix_core/       # Django 5 settings, PyMySQL init, root URL routing
├── common/               # Unified JSON envelope, exception handler, IDOR permissions, validators
├── accounts/             # Registration, session auth, profile, persistent Light/Dark preferences
├── dashboard/            # MySQL aggregation metrics, 30-day activity, Chart.js payloads
├── patents/              # PDF upload, raw text, patent number validation, PyMuPDF extractor
├── analyzer/             # Resilient google-genai client, structured prompts, claim parser, Mermaid validator
├── chatbot/              # BM25 + exact-claim retriever, prompt-injection containment, cited Q&A
├── reports/              # Multi-page ReportLab PDF intelligence report generator
├── templates/            # Landing, Auth, Dashboard, Upload, History, Profile, 3-Pane Explorer
├── static/               # Design tokens (light/dark), modular ES6+ JS (api, theme, explorer, diagrams, chat)
└── tests/                # Automated pytest-django QA & security verification suite
```

---

## Prerequisites

- **Python 3.11+** (3.12 configured in `.venv/`)
- **MySQL 8.x** running on `127.0.0.1:3306` with database `patentpix_db` (`utf8mb4`)
- **Google Gemini API Key** (`GEMINI_API_KEY` from Google AI Studio)

---

## Quick Setup & Running Locally

1. **Configure Environment Variables (`.env`)**
   Copy `.env.example` to `.env` (already pre-populated for local MySQL) and add your `GEMINI_API_KEY`:
   ```env
   DJANGO_SECRET_KEY=your-secret-key
   DJANGO_DEBUG=True
   DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost

   DB_NAME=patentpix_db
   DB_USER=root
   DB_PASSWORD=your_mysql_password
   DB_HOST=127.0.0.1
   DB_PORT=3306

   GEMINI_API_KEY=your_gemini_api_key_here
   GEMINI_MODEL=gemini-2.5-flash
   ```

2. **Start Local MySQL 8.0.45 Server (if using the user-space installation)**
   ```powershell
   & "$env:LOCALAPPDATA\mysql\mysql-8.0.45-winx64\bin\mysqld.exe" --basedir="$env:LOCALAPPDATA\mysql\mysql-8.0.45-winx64" --datadir="$env:LOCALAPPDATA\mysql\data" --port=3306 --bind-address=127.0.0.1 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --console
   ```

3. **Apply Migrations & Start Django**
   ```powershell
   .\.venv\Scripts\python.exe manage.py migrate
   .\.venv\Scripts\python.exe manage.py runserver 127.0.0.1:8000
   ```
   Open `http://127.0.0.1:8000/` in your browser.

---

## Running the Automated Test Suite

```powershell
.\.venv\Scripts\pytest.exe -v
```

---

## Hackathon Demo Script (3-Minute Walkthrough)

1. **Landing Page (`/`):** Showcase the interactive Raw Claim → Plain English → SVG Architecture preview and toggle Light/Dark mode.
2. **Sign Up & Dashboard (`/register/` → `/dashboard/`):** Create an account; highlight the welcoming empty state, then upload a patent.
3. **Multi-Modal Ingestion (`/upload/`):** Drag-and-drop a text-based patent PDF (show magic-byte & scanned/encrypted PDF protection) or paste patent claims.
4. **3-Pane Patent Explorer (`/patents/<id>/`):**
   - Click claims in the left **Claim Dependency Tree** to highlight them in the center pane.
   - Switch between **Original Patent Text**, **Simple Explanation**, and **Side-by-Side Diff** with jargon tooltips.
   - Switch between **Workflow**, **Components**, and **Claim Tree** Mermaid.js diagrams; zoom, pan, and download SVG.
   - Ask a question in **Ask Patent AI** (e.g., *"Explain Claim 1"* or *"What problem does this solve?"*) and click the verified `[Claim]` / `[Page]` citation chips.
5. **Executive PDF Export:** Click **Export PDF Report** to download the multi-page ReportLab PDF intelligence report with the mandatory legal disclaimer on every page.

---

## Mandatory Legal & AI Transparency Notice

> PATENTPIX AI provides automated technical and educational document analysis for informational purposes only. It does not constitute legal advice, patentability opinions, or freedom-to-operate (FTO) clearance. Always consult a registered patent attorney for legal interpretation.
