# DeepNova — AI Code Intelligence Suite

An interactive code-analysis workspace for exploring complexity, basic risk signals, code changes, and AI-assisted suggestions.

[![Next.js](https://img.shields.io/badge/Next.js-14.1.0-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?logo=react)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python)](https://www.python.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript)](https://www.typescriptlang.org/)

## Project overview

DeepNova is a full-stack code-intelligence prototype. Users can paste code into a browser dashboard and request an analysis, compare two versions, ask an AI assistant about a snippet, or generate a suggested autofix. The dashboard also includes browser-side OCR for code in images and optional voice input.

The project brings several lightweight developer checks and AI-assisted workflows into one interface. It is suitable for demonstrations, learning, and early exploration of code quality—not as a replacement for a compiler, security scanner, or production code-review system.

## Key features

- **Code analysis:** Detects or accepts a language, validates Python syntax (or applies basic structural checks to other languages), and returns complexity, maintainability, security-signal, and risk fields.
- **Complexity and risk estimates:** Uses lightweight code heuristics, including Python AST inspection for some complexity estimates. When configured, Gemini can refine Python algorithm and complexity analysis. Results are indicative, not formal proofs.
- **Version comparison:** Compares two snippets with basic line membership checks and returns heuristic metrics for both versions. It is not a full ordered diff algorithm.
- **AI chat and autofix:** Sends questions and code context to the configured Gemini service. Autofix is a suggested code result; it is not applied to a local file.
- **Image-to-text code input:** Runs Tesseract.js OCR in the browser and places recognized text in the editor. OCR output may need manual correction.
- **Voice chat:** Uses the browser's Web Speech API when available, then submits the recognized question through the chat endpoint.
- **Fallback without AI credentials:** Backend routes can use a stub AI client when `GEMINI_API_KEY` is not configured; AI features then return stubbed or template-based results.

## Technology stack

| Area | Technologies used |
| --- | --- |
| Frontend | Next.js 14.1, React 18.2, TypeScript 5 |
| UI and styling | Tailwind CSS 3.4, PostCSS, CSS |
| Browser capabilities | Tesseract.js 7 (OCR), Web Speech API (voice input, browser-dependent) |
| Backend API | Python 3.10+, FastAPI, Uvicorn |
| Validation and configuration | Pydantic, pydantic-settings, Python `ast` |
| AI integration | Google Generative AI Python SDK (`google-generativeai`), using Gemini |
| Database | None; the application does not currently persist data |
| Package managers | `pip` and `npm` |

`httpx` is listed in the backend requirements but is not directly used by the current application source. OpenAI-related settings are declared in configuration but are not used by the current AI client.

## System architecture

The frontend calls the local FastAPI service directly. There is no separate application server between the browser and API, and no database layer.

```mermaid
flowchart LR
    User[User] --> Browser[Next.js / React dashboard]
    Browser -->|HTTP JSON requests| API[FastAPI on localhost:8000]
    Browser -->|OCR in browser| OCR[Tesseract.js]
    Browser -->|Speech recognition, if supported| Speech[Web Speech API]
    API --> Analysis[Validation and heuristic analysis]
    API --> AIClient[AI client]
    AIClient -->|GEMINI_API_KEY configured| Gemini[Google Gemini]
    AIClient -->|otherwise| Stub[Stub AI client]
    API -->|JSON responses| Browser
    Speech -->|recognized prompt via chat| API
```

The API currently permits browser requests from `http://localhost:3000`. The frontend API client uses the fixed base URL `http://localhost:8000`.

## Project structure

```text
DeepNova/
├── backend/
│   ├── app/
│   │   ├── api/             # FastAPI route handlers
│   │   ├── core/            # Environment-backed settings
│   │   ├── models/          # Pydantic request and response schemas
│   │   ├── services/        # Analysis, comparison, validation, and AI workflows
│   │   ├── utils/           # Gemini/stub AI client
│   │   └── main.py          # FastAPI app, CORS, health route, router registration
│   └── requirements.txt
├── frontend/
│   ├── app/                 # Next.js App Router page and global styles
│   ├── components/          # Editor, upload, comparison, chat, and metric UI
│   ├── lib/                 # API client and example code
│   ├── package.json
│   └── package-lock.json
├── .gitignore
└── README.md
```

## Application workflow

1. The user enters or pastes a snippet in the dashboard, or uploads an image for browser-side OCR.
2. The user starts analysis. The frontend sends the snippet to `POST /code/analyze`.
3. The backend determines the effective language, validates the snippet, and may request an AI syntax correction if validation fails. If the corrected result is still invalid, it returns a structured syntax error.
4. For valid code, the backend calculates heuristic complexity, maintainability, and risk values, runs simple security-pattern checks, and requests an AI summary. Python analysis may also request Gemini refinement.
5. The frontend displays the returned metrics and summary. The user can separately submit two snippets to compare, request an autofix suggestion, or chat with code context.
6. When a Gemini key is configured, relevant AI requests are sent to Google Gemini. Without it, the backend uses its stub client. OCR and speech recognition are performed by browser-side capabilities.

The backend does not save submitted code or analysis results to a database. When Gemini is enabled, prompts and code snippets included in AI requests are sent to that external service.

## Installation and setup

### Prerequisites

- Python 3.10 or later
- Node.js 18.17 or later and npm
- A Gemini API key only if you want live Gemini-backed responses; the backend also runs with its stub client

### 1. Get the project

```bash
git clone https://github.com/saikumarpoleboina/DeepNova.git
cd DeepNova
```

If you are working from a downloaded source archive, open a terminal in the directory containing `backend/` and `frontend/` instead.

### 2. Install and start the backend

From the project root:

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies and run the API from the `backend/` directory:

```bash
python -m pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API is available at `http://localhost:8000`; interactive OpenAPI documentation is at `http://localhost:8000/docs`.

### 3. Configure the backend environment (optional)

Create `backend/.env` if you want to configure Gemini. See [Environment variables](#environment-variables). No database setup or migration is required.

### 4. Install and start the frontend

In a second terminal, from the project root:

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:3000`. The frontend expects the backend at `http://localhost:8000`; these addresses are currently fixed in the frontend and backend CORS configuration.

## Environment variables

The backend reads settings from environment variables and a `.env` file in its working directory. Start Uvicorn from `backend/` for the `backend/.env` file to be picked up.

| Variable | Default | Required | Current use |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | unset | No | Enables Gemini-backed chat, AI summaries, autofix, syntax correction, and Python complexity refinement. Without it, the stub AI client is selected. |
| `GEMINI_MODEL` | `gemini-1.5-flash` | No | Gemini model name used by the client. |
| `ENV` | `local` | No | Returned by `GET /health`. |
| `AI_BASE_URL` | empty | No | Declared setting; not currently consumed by the AI client. |
| `AI_API_KEY` | unset | No | Declared setting; not currently consumed by the AI client. |
| `OPENAI_API_KEY` | unset | No | Declared setting; OpenAI is not currently used by the AI client. |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | No | Declared setting; not currently consumed by the AI client. |
| `OPENAI_MODEL` | `gpt-4o-mini` | No | Declared setting; not currently consumed by the AI client. |

Example `backend/.env` (replace the placeholder with your own key; do not commit it):

```dotenv
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-1.5-flash
ENV=local
```

No frontend environment variables are currently read by the application.

## API documentation

All routes below are served by the FastAPI application at `http://localhost:8000`. Request and response bodies use JSON unless noted otherwise.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Health check; returns status and configured environment name. |
| `POST` | `/code/analyze` | Validates and analyzes a code snippet. |
| `POST` | `/compare` | Returns a basic line comparison and analysis metrics for two code versions. |
| `POST` | `/chat` | Sends chat messages and optional code context to the AI client; returns prior messages plus the assistant response. |
| `POST` | `/autofix` | Requests an AI-generated code revision with a change summary. |
| `POST` | `/extract-code` | Accepts an image upload, but currently returns placeholder text; the frontend's OCR does not call this route. |

### Health check

```bash
curl http://localhost:8000/health
```

Example response:

```json
{
  "status": "ok",
  "environment": "local"
}
```

### Analyze code

```bash
curl -X POST http://localhost:8000/code/analyze \
  -H "Content-Type: application/json" \
  -d "{\"code\":\"def add(a, b):\\n    return a + b\",\"language\":\"python\"}"
```

The response schema includes `big_o`, `cyclomatic_complexity`, `maintainability`, `security_summary`, `ai_summary`, `risk_level`, and `risk_score`. It can also include detected-language metadata, correction status, Python refinement fields, or `error` and `message` on validation failure. Heuristic outputs can vary with code and AI configuration.

### Compare code

```json
{
  "original_code": "def add(a, b):\n    return a + b",
  "modified_code": "def add(a, b):\n    result = a + b\n    return result",
  "language": "python"
}
```

Send this body to `POST /compare`. The response contains a `diff` object (`added`, `removed`, and `changed` arrays), a basic diff `risk_score` and `summary`, and `metrics_comparison` when both analyses succeed. The current line comparison is intentionally simple; the `changed` array is not populated by the implementation.

### Chat with code

```json
{
  "messages": [
    { "role": "user", "content": "What does this function do?" }
  ],
  "context_snippet": "def add(a, b):\n    return a + b"
}
```

`POST /chat` responds with a `messages` array containing the supplied messages followed by an assistant message.

### Autofix

```json
{
  "code": "def add(a,b):\n return a+b"
}
```

`POST /autofix` returns `fixed_code`, `diff_summary`, and `changes`. The returned code is a proposal; this endpoint does not modify project files.

### Extract-code upload

`POST /extract-code` expects multipart form data with a file field named `image`. The current backend responds with a placeholder noting that extraction is performed by the frontend. The active image-to-text UI uses Tesseract.js in the browser instead.

There is no `/structure/analyze` backend route in the current implementation.

## Screenshots

Screenshots are not included yet. Add genuine captures of the running application in `docs/screenshots/` and update these placeholders:

<!-- Replace these placeholders with captured images; do not commit mock screenshots. -->
- **Dashboard and analysis:** `docs/screenshots/dashboard.png`
- **Code comparison:** `docs/screenshots/comparison.png`
- **AI chat or autofix:** `docs/screenshots/ai-workflow.png`

## Future improvements

The following are proposed improvements, not implemented features:

- Replace heuristic complexity and risk estimates with language-aware analysis and clearly qualified findings.
- Use a proper diff algorithm and populate changed-line information in comparisons.
- Implement or remove the frontend's unused `/structure/analyze` client helper and define a supported structure-analysis API.
- Make the backend URL configurable and support environment-specific CORS settings.
- Add automated backend and frontend tests, including API validation, error cases, and analysis examples.
- Add persistent project/session history only if a storage requirement is defined; the current app has no database.
- Improve upload handling and present OCR confidence/correction workflows for image-derived code.

## Contribution

Contributions are welcome:

1. Fork the repository and create a focused feature or fix branch.
2. Keep changes scoped, document behavior changes, and avoid committing `.env` files or credentials.
3. Run the backend and frontend locally and verify the affected workflow.
4. Open a pull request describing the change, how it was tested, and any known limitations.

## Author

**Poleboina Sai Kumar**  
**Vasavi College of Engineering**  
[GitHub profile](https://github.com/saikumarpoleboina)
