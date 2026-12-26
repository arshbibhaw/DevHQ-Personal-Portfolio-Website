### 1. System Overview

**Nyaya Saathi** is an AI-assisted legal navigation platform that turns a citizen's plain-language description of a legal problem into a structured, verified action plan backed by authoritative Indian legal sources.

**Core Design Principle:** `Problem → Context → Evidence → Legal Information → Sources → Action Plan → Human Assistance`

- **Grounded RAG:** Every legal claim is grounded in retrieved source chunks from the knowledge base. If authoritative material is insufficient, the system explicitly states so rather than fabricating statutes.
- **Evidence-First Input:** Uploaded PDFs, screenshots, and document photos are parsed via OCR (`PyMuPDF` / `pytesseract`) to extract dates, parties, amounts, and relevant facts.
- **Typed JSON Output:** Returns semantic action steps, cited sources, and extracted entities rendered as a structured workspace rather than an unstructured chat transcript.

### 2. What It Does

1. **Classifies** the issue into the relevant Indian legal domain (cyber crime, consumer protection, tenancy, labour law, RTI, motor accident claims, etc.).
2. **Asks targeted follow-up questions** through a four-step Guided Intake Wizard.
3. **Parses uploaded evidence** via OCR and surfaces extracted details for user review.
4. **Retrieves grounded legal information** with mandatory source citations.
5. **Generates a personalized action plan** with step-by-step semantic statuses (`completed`, `current`, `waiting`).
6. **Drafts supporting documents** (complaint letters, notices, formal filings) pre-filled with extracted evidence.
7. **Escalates when needed** to the National Cyber Crime Reporting Portal, eCourts Services, NALSA, and qualified advocates.

### 3. Technical Architecture

| Layer | Technology |
| --- | --- |
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui |
| Backend API | FastAPI, Python, Pydantic |
| Database | PostgreSQL + pgvector, SQLAlchemy, Alembic |
| AI Orchestration | LangChain / LlamaIndex |
| LLM & Embeddings | GPT-4o / Gemini 1.5 (configurable), `text-embedding-3-large` |
| Document Processing | PyMuPDF (native PDFs), `pytesseract` (scanned/image PDFs) |
| Infrastructure | Docker, `docker-compose`, GitHub Actions CI/CD |

### 4. Security & Privacy

- **TLS & Access-Controlled Storage:** Evidence files have no public URLs and are served only via short-lived signed links tied to authenticated sessions.
- **Ownership & Masking:** Every case-level API call verifies ownership; sensitive IDs, bank numbers, and OTPs are masked at the logging layer.
- **DPDP Compliance:** Built in alignment with India's Digital Personal Data Protection Act, 2023; case data is never used to train foundation models.

### 5. Repository Structure

```text
nyaya-saathi/
├── frontend/                   # Next.js App Router, shadcn/ui, hooks, store
├── backend/app/
│   ├── api/v1/                 # Auth, cases, evidence, and action-plan handlers
│   ├── db/ & models/           # SQLAlchemy ORM & pgvector setup
│   ├── schemas/                # Pydantic validation schemas
│   └── ai/                     # RAG retrieval, OCR pipeline, versioned prompts
└── infrastructure/docker/      # Dockerfiles & orchestration
```
