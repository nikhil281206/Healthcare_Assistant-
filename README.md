# Smart Health Assistant (non-diagnostic)

Smart Health Assistant provides symptom awareness, general precautions, and guidance on when to seek professional care. It is explicitly non-diagnostic and intended for informational use only.

Getting started (Windows)

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r backend/requirements.txt
```

3. (Optional) create `backend/.env` from `backend/.env.example` and add `OPENAI_API_KEY` if you have one.

4. Run the app from the project root:

```powershell
python -m backend.app
```

The frontend is served by Flask; open http://localhost:8000/ to use the UI.

API

- POST `/ask` with JSON `{ "query": "..." }`. Returns a JSON object with fields like `condition`, `summary`, `symptoms`, `precautions`, and `when_to_seek_care` plus a `disclaimer`.

Project layout

- `backend/` — Flask API, LLM integration, safety filter, configuration
- `frontend/` — static UI (HTML/CSS/JS); served by Flask static files
- `data/` — `faq.json`, `symptoms.json` basic mappings and sources
- `docs/` — project docs and design notes

Security & disclaimer

- This project is non-diagnostic. The `backend/safety_filter.py` blocks requests explicitly asking for diagnosis or prescriptions.
- Do NOT commit real API keys to git. Use `backend/.env` and `.gitignore` to keep secrets out of source control.

If you want, I can help run the server locally or wire the frontend to a deployed backend.
