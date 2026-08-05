<p align="center">
  <img src="frontend/public/logo.svg" alt="Synapse AI logo" width="320" />
</p>

<h1 align="center">Synapse AI</h1>

<p align="center">
  <strong>An AI-powered adaptive learning and knowledge intelligence platform.</strong>
</p>

<p align="center">
  Turn any study material into a trusted tutor that teaches with citations, tests you adaptively,
  diagnoses why you're stuck, and prescribes a personalized Smart Learning Path.
</p>

---

## Introduction

Synapse AI helps students and professionals transform raw study material — lecture notes, textbook
PDFs, research papers — into an intelligent knowledge workspace. Upload a document and Synapse AI
extracts its core concepts, builds a knowledge graph of how those concepts relate, answers questions
with evidence-grounded citations, generates adaptive quizzes that respond to your mastery level, and
tracks your progress over time with a prioritized, personalized study plan.

Everything the app tells you is traceable back to a page and passage in your own material — Synapse AI
is built around the idea that a learning copilot should show its work, not just assert answers.

## Problem Statement

Generic AI chatbots answer questions fluently but ungrounded — they hallucinate, they don't know what
you've already mastered, and they can't tell you *why* you keep getting a topic wrong. Meanwhile,
traditional study tools (flashcards, static quizzes, plain note apps) don't adapt to the learner and
don't reason over the specific material a student is actually studying.

Synapse AI closes that gap: every answer is retrieved and cited from the learner's own uploaded
material, every quiz question is validated against that material before it's shown, and every mastery
score and recommendation is derived from real interaction data (quiz accuracy, confidence, and the
questions a learner asks the tutor) — not a generic model of "the average student."

## Features

**Intelligent Document Ingestion** — Upload PDF or text study material; Synapse AI parses it, chunks
it, embeds it, and extracts 8–15 core concepts with summaries and suggested prerequisites.

**Synapse Knowledge Graph** — An interactive concept graph (mind-map and card views) showing how
concepts depend on one another, plus a personal graph that evolves as you learn.

**Grounded AI Tutor (RAG pipeline)** — Ask questions in natural language and get answers retrieved and
cited from your own material, with a grounding-strength indicator (High/Medium/Low) so you know how
reliable each answer is.

**Adaptive Quiz Engine** — Quiz difficulty adjusts to your current mastery per concept; every question
is LLM-validated against its source chunk before being served, and every graded attempt updates your
mastery score.

**Smart Learning Path** — A prioritized, ranked list of what to study next, generated from your
mastery scores, the concept dependency graph, and recurring misconception patterns.

**Insight Analytics Dashboard** — A single view of concept-by-concept mastery, recurring reasoning
errors across quiz attempts, and next-step recommendations.

**Teach the Novice** — Explain a concept to an AI "novice" (Alex) in your own words; Synapse AI
evaluates clarity, prerequisite coverage, and whether it resolves a known misconception.

**Speak Your Model** — Voice/text explanation calibration that analyzes your spoken or typed mental
model of a concept and updates your personal knowledge graph accordingly.

**Multilingual & Simplify Mode** — Every tutor response can be delivered in one of 12 languages, with
an optional "simplify" mode for plain-language explanations.

**Google Sign-In & Privacy Controls** — Google OAuth login plus a one-click "delete all my data" action
per document.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  FRONTEND (React + Tailwind)                  │
│  Upload → Synapse Knowledge Graph → Tutor → Quiz → Dashboard  │
└───────────────────────────┬───────────────────────────────────┘
                             │ REST (JSON)
┌───────────────────────────▼───────────────────────────────────┐
│                    API LAYER (FastAPI)                          │
│  /ingest  /ask  /quiz/generate  /quiz/grade                     │
│  /mastery  /recovery-plan  /concepts/confirm  ...                │
└──────┬──────────────┬──────────────┬──────────────┬────────────┘
       │              │              │              │
┌──────▼─────┐ ┌──────▼──────┐ ┌────▼──────┐ ┌──────▼──────┐
│ Ingestion   │ │ Retrieval +  │ │ Reasoning │ │ Pedagogy    │
│ chunk →     │ │ Reliability  │ │ (Gemini   │ │ mastery,    │
│ embed →     │ │ Scoring      │ │ LLM +     │ │ concept     │
│ concepts    │ │ (FAISS)      │ │ citations)│ │ graph, quiz │
│             │ │              │ │           │ │ validator   │
└─────────────┘ └──────────────┘ └───────────┘ └─────────────┘
                             │
                    ┌────────▼────────┐
                    │     SQLite       │
                    └──────────────────┘
```

**Ingestion** — PyMuPDF parses the uploaded PDF, text is chunked (~300–500 tokens, ~50 token overlap),
each chunk is embedded, and an LLM call extracts core concepts with summaries and suggested
prerequisites from the full document text.

**Retrieval + Reliability Scoring** — Top-k chunks are retrieved via FAISS cosine similarity for a
given question, each chunk is scored for relevance by a lightweight LLM judgment call, low-relevance
chunks are dropped, and the surviving chunks' average score becomes the reported grounding strength.

**Reasoning** — The LLM generates its answer using only the surviving, relevant chunks, with citations
back to chunk IDs and page numbers.

**Pedagogy** — Quiz questions are generated per concept at a difficulty matched to current mastery, a
validator LLM call confirms each question is answerable from its cited chunk, grading updates mastery
scores and logs misconceptions, and the Smart Learning Path engine ranks weak concepts using the
dependency graph plus mastery data.

## Tech Stack

**Backend:** Python, FastAPI, SQLite (WAL mode), FAISS (vector similarity search), PyMuPDF (PDF
parsing), Google Gemini (LLM reasoning, extraction, and embeddings) with Groq as a secondary provider
option, python-dotenv for configuration.

**Frontend:** React 18, Vite, Tailwind CSS (via CDN + custom theme config), Framer Motion (animation),
Mermaid.js (diagram rendering), `@react-oauth/google` (Google Sign-In).

**Infra / Tooling:** REST over JSON between frontend and backend, CORS-enabled FastAPI middleware,
environment-based configuration (`.env` / `.env.example`) for API keys and endpoints.

## Installation

### Prerequisites
- Python 3.10+
- Node.js 18+
- A Google Gemini API key ([get one free](https://aistudio.google.com/apikey)) — see
  `docs/FREE_LLM_SETUP.md` for free-tier setup details.
- (Optional) A Google OAuth 2.0 Web Client ID for Google Sign-In.

### Backend setup
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Create backend/.env with:
#   GEMINI_API_KEY=your_key_here
#   GEMINI_API_KEYS=key1,key2      # optional, for key rotation

python main.py                   # starts on http://localhost:8000
```

### Frontend setup
```bash
cd frontend
npm install
cp .env.example .env             # then set VITE_API_BASE / VITE_GOOGLE_CLIENT_ID as needed
npm run dev                      # starts on http://localhost:5173
```

Open `http://localhost:5173`, sign in, and upload a PDF or text document to get started.

## Folder Structure

```
synapse-ai/
  backend/
    main.py                  # FastAPI app entrypoint, router registration, CORS
    models/
      db.py                  # SQLite schema + connection management
    routers/                 # One router per feature area (ingest, ask, quiz, mastery, recovery, ...)
    services/                # Business logic: chunking, embeddings, LLM prompting, scoring, pedagogy
    requirements.txt
    test_backend.py          # Import/startup smoke test
  frontend/
    public/
      favicon.svg            # Synapse AI mark
      logo.svg                # Full wordmark logo
    src/
      components/            # One component per view/section (Upload, Tutor, Quiz, Dashboard, ...)
      api.js                  # Typed fetch wrappers for every backend endpoint
      ui_translations.js      # Multilingual UI copy
      App.jsx                  # Tab-based view router
      main.jsx
    index.html
    package.json
  docs/                       # Product, architecture, API, and setup documentation
  README.md
```

## API Documentation

Interactive OpenAPI docs are auto-generated by FastAPI and available at `http://localhost:8000/docs`
when the backend is running. Key endpoints:

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/ingest` | Upload a document; returns extracted concepts and a suggested concept graph. |
| `POST` | `/concepts/confirm` | Confirm or edit a concept's prerequisite dependencies. |
| `POST` | `/ask` | Grounded Q&A — returns an answer, citations, and grounding strength. |
| `POST` | `/quiz/generate` | Generate an adaptive quiz for a concept at a given difficulty. |
| `POST` | `/quiz/grade` | Grade a quiz attempt; updates mastery and logs misconceptions. |
| `GET` | `/mastery/{document_id}` | Current mastery score per concept for a document. |
| `GET` | `/recovery-plan/{document_id}` | The prioritized Smart Learning Path for a document. |
| `GET` | `/misconception-patterns/{document_id}` | Recurring reasoning-error patterns across quiz attempts. |
| `GET` | `/personal-graph/{document_id}` | The learner's personal (evolving) concept graph. |
| `POST` | `/teaching/start` \| `/teaching/message` \| `/teaching/evaluate` | Teach the Novice session lifecycle. |
| `POST` | `/speak-your-model/analyze` | Analyze a spoken/typed explanation of a concept. |
| `DELETE` | `/privacy/delete/{document_id}` | Permanently delete all stored data for a document. |

Full request/response schemas are documented in `docs/API_SPEC.md`.

## Screenshots

> Screenshots go here — replace these placeholders with real captures once the app is running locally.

| View | Preview |
|---|---|
| Upload | `docs/screenshots/upload.png` (placeholder) |
| Synapse Knowledge Graph | `docs/screenshots/knowledge-graph.png` (placeholder) |
| Tutor | `docs/screenshots/tutor.png` (placeholder) |
| Dashboard | `docs/screenshots/dashboard.png` (placeholder) |

## Roadmap

- [ ] Persistent user accounts beyond local Google session (multi-device sync)
- [ ] Postgres option for production deployments (currently SQLite by default)
- [ ] Spaced-repetition scheduling layered on top of the Smart Learning Path
- [ ] Export study material (concept graph + mastery report) as PDF
- [ ] Team/classroom mode for instructors to track cohort mastery
- [ ] Additional LLM provider support beyond Gemini/Groq

## Contributing

Contributions are welcome. To propose a change:

1. Fork the repository and create a feature branch.
2. Keep changes scoped — one feature or fix per pull request.
3. Run the backend smoke test (`python backend/test_backend.py`) and `npm run build` in `frontend/`
   before opening a PR.
4. Describe what changed and why in the PR description.

Please open an issue first for larger changes so the approach can be discussed before implementation.

## License

This project is licensed under the MIT License. See `LICENSE` for details.
