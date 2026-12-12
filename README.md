# Triage — Incident Log Analyzer for On-Call Engineers

Paste or upload logs; get grouped errors, a compact digest for Gemini, ranked root causes with cited evidence,
a causality map, an incident replay and a PDF report. Design: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Run locally (Python 3.11+, Node 20.19+ or 22.12+)

Backend:
```bash
cd backend
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                  # Windows: copy .env.example .env
# edit .env and set GEMINI_API_KEY
uvicorn app.main:app --reload --port 8000
```
Frontend (second terminal):
```bash
cd frontend
npm install
npm run dev            # http://localhost:5173
```

## Gemini
- The key is read only by the backend, from `GEMINI_API_KEY`. It is never sent to the browser.
- SDK: official `google-genai`. Model: `GEMINI_MODEL` (default `gemini-3.8-flash`).
- Requests use a JSON schema, a timeout and up to 3 attempts on 429/5xx. Token usage is shown under Token compression.
- If `.env` still says `your_api_key_here`, Gemini rejects it. Leave `GEMINI_API_KEY=` empty for demo mode.
- If a call fails, preprocessing is saved and the incident page offers **Retry**.

**Demo mode** (no key) uses fixed signature rules, not AI, and says so on every result.

## Test
```bash
cd backend && pip install -r requirements-dev.txt && pytest -q
cd frontend && npm run build
```
The Gemini tests replace the network, so they do not prove your key or model access works.
To check that: start the backend with your key, analyze a sample, and confirm there is no "AI analysis failed" banner.

## Measuring X% and Y of Z
1. Set your key, restart, open **Benchmark Lab**, press **Run All Benchmark Tests**.
2. Report: "reduced input tokens by X% and identified the root cause in Y of 6 planted incidents".

How it is scored, so you can defend it:
- **Correct**: the top-ranked cause title matches keyword rules for the failure mechanism.
- **Trigger also identified**: stricter; the cause or its explanation names what set it off.
- Keyword grading can be wrong either way. Read each diagnosis before quoting the score.
- Six synthetic scenarios is a small test. The logs are repetitive, so real logs will likely compress less.
- Token reduction compares log content only; the fixed prompt adds a few hundred tokens.

Offline reference (demo mode, estimated tokens): 97.3% reduction. Its 6/6 is **not** an AI result.

## Deploy
**Backend on Render:** push to GitHub, New → Blueprint (uses `render.yaml`), set `GEMINI_API_KEY` and
`CORS_ORIGINS=https://<your-app>.vercel.app` (no trailing slash).

**Frontend on Vercel:** import the repo, root directory `frontend`, set `VITE_API_URL=https://<your-api>.onrender.com`, deploy.
Redeploy after changing that variable.

**Before sharing the URL:**
- There is **no login**. Anyone with the address can read and delete history and use your Gemini quota.
  Use sample data only, or add authentication first.
- Render's free filesystem is temporary: SQLite history is lost on restart or redeploy. Use a paid disk
  (point `DATABASE_URL` at it) or an external database for persistence.
- Free services sleep when idle; open the site a minute before your demo.

## Security notes
Secrets are redacted by pattern before storage or any external call; pattern matching can miss things.
With `EXACT_TOKEN_COUNT=true`, the full redacted log goes to Gemini's token counter; set `false` to send only the digest.
Logs are treated as untrusted text and are never executed.

## Limits
5 MB and 50,000 lines per input. Timestamps without a time zone are read as UTC.
The log format selector is informational: the parser detects the format of each line.

## Demo script (3 minutes)
New analysis → Database timeout sample → Analyze → Token compression → Causality Map (click the top node)
→ Incident Replay → Export PDF → Benchmark Lab.
