# MockHire

**AI-powered resume verification and real-time voice interview platform that cross-checks candidate skill claims against GitHub repositories before conducting targeted Gemini Live technical interviews.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-mockhire.me-blue?style=for-the-badge)](https://www.mockhire.me/)
[![GitHub Repository](https://img.shields.io/badge/GitHub-AyushBhardwaj--AdRuntime%2FAi__Interview-181717?style=for-the-badge&logo=github)](https://github.com/AyushBhardwaj-AdRuntime/Ai_Interview)

> **Main Technologies:** React 19, TypeScript, Vite, Tailwind CSS v4, Shadcn UI, React Query, React Router v7, Clerk, Node.js, Express 5, MongoDB, Mongoose, WebSockets (`ws`), Google Gemini Live API (`@google/genai`), Groq LLM (`groq-sdk`), GitHub REST API, Multer, `pdf-parse`, `mammoth`, `express-rate-limit`.

---

## 1. MockHire Summary

MockHire is a full-stack technical assessment and interview platform built to evaluate software engineering candidates with verifiable evidence rather than keyword matching alone. It combines deterministic static/API analysis (GitHub repository inspection, evidence classification, gap analysis, and readiness scoring) with LLM-driven parsing, repository selection, real-time bidirectional voice interviewing via the Google Gemini Live API, and structured post-interview evaluation.

---

## 2. Live Demo & Repository

- **Live Application:** [https://www.mockhire.me/](https://www.mockhire.me/)
- **GitHub Repository:** [https://github.com/AyushBhardwaj-AdRuntime/Ai_Interview](https://github.com/AyushBhardwaj-AdRuntime/Ai_Interview)

---

## 3. Screenshots & Demo

> *Note: No screenshot or demo GIF assets are currently committed in the repository. You can explore the live flow directly at [https://www.mockhire.me/](https://www.mockhire.me/).*

---

## 4. Problem

Traditional resume screening and generic mock interview tools suffer from two major gaps:
1. **Unverified Resume Claims:** Keyword-stuffed resumes make it difficult to tell whether a candidate has actually built with a claimed technology or merely listed it.
2. **Generic Interview Questions:** Standard mock interviews ask static or broad questions without accounting for the specific job description, the candidate's real code history, or where their skill gaps lie.

---

## 5. Solution

MockHire runs a stage-based assessment pipeline before the interview begins:
1. Parses the candidate's **resume** (PDF/DOCX) and the **job description** into structured skill and requirement profiles.
2. Discovers and selectively inspects the candidate's **GitHub repositories** (languages, dependencies, `package.json`/`requirements.txt`, README, and notable configuration files).
3. Deterministically classifies every claimed skill (`SUPPORTED`, `PARTIALLY`, `CLAIMED`, `UNVERIFIED`, `CONTRADICTED`) and computes **skill gaps** against the job requirements.
4. Injects the resulting `verificationContext` into a **real-time Gemini Live voice interview** over WebSockets, targeting unverified claims and critical gaps with up to 3 focused verification questions.
5. Evaluates the recorded Q&A transcript and generates structured **Candidate** and **Hiring** readiness reports persisted in MongoDB.

---

## 6. Key Features

In the current codebase, MockHire:
- **Parses resumes and job descriptions:** Extracts text from uploaded `.pdf` (`pdf-parse`) and `.docx` (`mammoth`) files and structures candidate profiles and job requirements via Groq (`openai/gpt-oss-20b`).
- **Extracts required and preferred skills:** Separates `requiredSkills`, `preferredSkills`, `technicalSkills`, `responsibilities`, and `keywords` in `Server/src/services/jobParser.js`.
- **Discovers candidate GitHub repositories:** Fetches up to 30 recently updated public repositories per profile via the GitHub REST API (`discoverRepositories`).
- **Selects repositories for deeper inspection:** Uses a constrained LLM tool-calling loop in the `INVESTIGATE` stage (`MAX_REPO_INSPECTIONS = 4`, skipping forks) to pick the most relevant repositories.
- **Inspects languages, dependencies, README files, and important files:** Inspects language byte counts, `package.json` dependencies/devDependencies, `requirements.txt`, the first 1,500 characters of the README, and notable files (`inspectRepository`).
- **Classifies evidence for claimed skills:** Deterministically classifies resume claims in `Server/src/services/evidenceEngine.js` using normalized skill aliases and repository matchers.
- **Identifies unsupported or weak claims:** Cross-references job requirements against classified evidence in `Server/src/services/gapAnalysis.js` to surface `matchedSkills`, `skillGaps`, `criticalGaps`, and `unverifiedClaims`.
- **Creates targeted interview questions:** Builds `verificationContext` (`targetClaims`, `criticalGaps`, `verifiedStrengths`, `suggestedProbe`) and injects it into the Gemini Live system instruction.
- **Uses Gemini Live for real-time voice interviews:** Streams 16 kHz PCM audio bidirectionally between the browser (`AudioWorklet`) and Gemini Live (`gemini-3.1-flash-live-preview`) over WebSockets (`/ws`).
- **Stores interview questions, answers, and transcripts:** Tracks turn ownership in `InterviewState` and persists each Q&A turn in MongoDB (`Interview.interview.questions[]`).
- **Generates technical scores and readiness reports:** Computes a deterministic 4-dimension `readinessScore` (`skillCoverage`, `evidenceStrength`, `interviewScore`, `criticalCoverage`) and generates `candidateReport` and `hiringReport` JSON outputs.
- **Provides a guest-accessible ATS Score Checker:** Allows unauthenticated users (via an HTTP-only `anonymousId` cookie) to check resume-to-JD match scores, matching/missing keywords, and critical red flags.

---

## 7. End-to-End Workflow

1. **Setup & Upload (`/assessment/setup`):** Authenticated user uploads a resume (PDF/DOCX, or reuses their saved resume), provides a job description (text or file), and optionally enters a GitHub profile URL.
2. **Pre-Interview Agent Run (`POST /api/v1/agent/assess`):**
   - `PREREQUISITES`: Parses resume, parses JD, and discovers up to 30 GitHub repositories.
   - `INVESTIGATE`: Groq LLM selects up to 4 non-forked repositories to inspect; deterministic engines classify evidence and analyze gaps.
   - `PREPARE_INTERVIEW`: Builds `verificationContext`, creates a linked `Interview` document, and transitions the assessment to `awaiting_interview`.
3. **Live Voice Interview (`/interview/:id`):** Browser connects to `ws://<host>/ws?id=<interviewId>&assessmentId=<assessmentId>`, streams 16 kHz PCM microphone audio, and receives Gemini Live audio + transcriptions. After 3 verification questions (`MAX_VERIFICATION_QUESTIONS = 3`), the server sends `interview_auto_complete` and notifies the orchestrator.
4. **Post-Interview Evaluation & Report (`/assessment/:id/result`):**
   - `EVALUATE_AND_REPORT`: Loads the persisted Q&A transcript, runs one batch LLM evaluation call (`evaluateInterview`), calculates the deterministic `readinessScore`, generates `candidateReport` and `hiringReport`, and marks the assessment `completed`.

---

## 8. Architecture

```mermaid
flowchart TD
    FE["Frontend (React 19 + TypeScript + Vite)"]
    API["Express REST API (/api/v1)"]
    ORCH["Agent Orchestrator (Stage Machine)"]
    PARSE["Resume / JD Parsing (pdf-parse, mammoth, Groq LLM)"]
    GH["GitHub Discovery & Inspection (GitHub REST API)"]
    EV["Evidence Classification (Deterministic)"]
    GAP["Gap Analysis (Deterministic)"]
    PREP["Interview Creation & Verification Context"]
    WS["Gemini Live WebSocket (/ws)"]
    DB[("MongoDB (Assessment, Interview, Resume, AtsResult, User)")]
    RPT["Evaluation & Readiness Report (Groq LLM + readinessScore.js)"]

    FE -->|HTTP + Clerk JWT| API
    API -->|Start / Resume| ORCH
    ORCH --> PARSE
    ORCH --> GH
    GH --> EV
    PARSE --> EV
    EV --> GAP
    GAP --> PREP
    PREP -->|Save verificationContext & Interview| DB
    FE <-->|16kHz PCM Audio + Transcripts| WS
    WS <-->|Load context & save Q&A| DB
    WS -->|Trigger completion| API
    ORCH --> RPT
    RPT -->|Persist reports & score| DB
    FE -->|Poll status & fetch reports| API
```

### Deterministic vs. LLM Responsibilities

| Component | Mode | Responsibility |
|---|---|---|
| `PREREQUISITES` stage flow | **Deterministic** | Always runs resume parsing, JD parsing, and GitHub discovery in order without LLM routing. |
| `parseResume`, `parseJob`, `analyzeATS` | **LLM (Groq `openai/gpt-oss-20b`)** | Extracts structured JSON from unstructured resume and JD text. |
| `INVESTIGATE` repo selection | **LLM (Groq `openai/gpt-oss-20b`)** | Tool-calling loop (`inspect_github_repo` / `finish_investigation`, capped at 4 repos). |
| `evidenceEngine.js` | **Deterministic** | Classifies claims (`SUPPORTED`, `PARTIALLY`, `CLAIMED`, `UNVERIFIED`, `CONTRADICTED`) from GitHub facts. |
| `gapAnalysis.js` | **Deterministic** | Computes `matchedSkills`, `skillGaps`, `criticalGaps`, and `unverifiedClaims`. |
| `_buildVerificationContext()` | **Deterministic** | Selects top 5 target claims, critical gaps, and verified strengths for the interview prompt. |
| `GeminiLive` (`interviewSocket.js`) | **LLM (`gemini-3.1-flash-live-preview`)** | Conducts real-time bidirectional voice interview over WebSockets. |
| `MAX_VERIFICATION_QUESTIONS` | **Deterministic** | Ends verification interviews automatically after 3 Q&A turns. |
| `evaluateInterview` & `generateReports` | **LLM (Groq `openai/gpt-oss-20b`)** | Batch-evaluates Q&A transcript and formats `candidateReport` / `hiringReport`. |
| `readinessScore.js` | **Deterministic** | Calculates the 0-100 score (`0.35` skill coverage + `0.30` evidence strength + `0.25` interview + `0.10` critical coverage). |

### System Flows & Responsibilities

- **Frontend Responsibilities:** Clerk authentication (`ClerkProvider`, `ProtectedRoute`), resume/JD upload forms, polling assessment progress every 3 seconds (`useAssessmentStatus`), capturing/downsampling microphone audio to 16 kHz PCM via `AudioWorklet` (`MediaHandler`), playing Gemini audio responses, and rendering ATS/Interview/Assessment reports.
- **Backend Responsibilities:** Express 5 REST API (`/api/v1/ats`, `/api/v1/agent`, `/api/v1`), Clerk JWT verification, anonymous cookie sessions for ATS, rate limiting, Multer file uploads, stage-based agent orchestration, and WebSocket bridging to Gemini Live.
- **Database Responsibilities (MongoDB + Mongoose):** Persists `User` (anonymous session IDs), `Resume` (1 per `userId` enforced via unique index), `AtsResult`, `Interview` (including `verificationContext`, `questions[]`, and `result`), and `Assessment` (lifecycle status, `evidenceClaims`, `agentState` checkpoints, `readinessScore`, and final reports).
- **Authentication Flow:** Frontend `apiClient` attaches a Clerk session JWT (`Authorization: Bearer <token>`) to API requests. Protected routes use `requireAuth()` (`@clerk/express`) to enforce `req.auth.userId`.
- **Resume Parsing Flow:** Multer writes uploaded `.pdf`/`.docx` files to `uploads/`; `extractResumeText()` extracts raw text and deletes the temp file via `fs.unlink`; `parseResume()` structures the text via Groq; `normalizeCandidateProfile()` normalizes the schema before upserting into `Resume`.
- **GitHub Investigation Flow:** `discoverRepositories()` fetches up to 30 repos sorted by `updated`. During `INVESTIGATE`, the LLM calls `inspect_github_repo` (up to 4 non-forked repos), fetching languages, `package.json`, `requirements.txt`, README summary (first 1,500 chars), and notable files.
- **Assessment State Machine:** `PREREQUISITES` -> `INVESTIGATE` -> `PREPARE_INTERVIEW` -> `AWAITING_INTERVIEW` -> `EVALUATE_AND_REPORT` -> `COMPLETED` (or `ERROR` on critical failure / `max_steps_reached`).
- **Interview Flow:** Client connects to `/ws?id=<interviewId>&assessmentId=<assessmentId>`. `interviewSocket.js` loads the `Interview` doc, builds the system instruction with `verificationContext`, opens `GeminiLive`, queues incoming events sequentially (`messageQueue`), tracks turn ownership (`activeUserTurnId`), saves each Q&A turn via `InterviewState.saveQuestionAnswer()`, and triggers `POST /api/v1/agent/assess/:assessmentId/interview-complete` after 3 questions.
- **Report Generation Flow:** `resumeAssessment()` resumes from `AWAITING_INTERVIEW` into `EVALUATE_AND_REPORT`, loads Q&A from `Interview`, runs `evaluateInterview()`, computes `readinessScore.calculate()`, runs `generateReports()`, and persists `status: "completed"` to `Assessment`.
- **Error & Retry Handling:** `_runTool()` retries failed tools once after a 500 ms delay. GitHub discovery/inspection failures are marked `critical: false` and degrade gracefully (`unavailable: true`). Critical tool failures (`parse_resume`, `parse_job`, `analyze_evidence`, `identify_gaps`, `batch_evaluation`, `generate_reports`) transition the assessment to `STAGE.ERROR` via `_failAssessment()`.
- **Checkpoint / Resume Behavior:** `applyToolResult()` is the single state mutation boundary. `shouldSaveCheckpoint()` persists `agentState` and structured outputs to MongoDB at key boundaries (`analyze_evidence`, `identify_gaps`, `synthesize_verification_context`, `interview_linked`, `interview_completed`, `batch_evaluation`, `generate_reports`), enabling `resumeAssessment(assessmentId)` to continue after pauses or restarts.

---

## 9. Technical Implementation (Engineering Decisions)

- **Why a stage-based orchestrator is used:** Separating `PREREQUISITES`, `INVESTIGATE`, `PREPARE_INTERVIEW`, `AWAITING_INTERVIEW`, and `EVALUATE_AND_REPORT` ensures mandatory steps (resume/JD parsing, evidence classification, gap analysis) always execute deterministically while confining LLM tool-calling strictly to repository selection.
- **Why state is persisted:** Assessments span multiple async phases—including a live human voice interview—so `Assessment` stores `status`, `stepsUsed`, `evidenceClaims`, and reports in MongoDB rather than relying solely on process memory.
- **Why checkpointing is necessary:** Saving `agentState` at meaningful tool boundaries (`shouldSaveCheckpoint`) prevents redundant LLM/GitHub calls and allows `resumeAssessment()` to pick up at `EVALUATE_AND_REPORT` once the WebSocket interview finishes.
- **Why GitHub evidence is inspected before the interview:** Inspecting repositories beforehand lets `evidenceEngine.js` separate `SUPPORTED` skills from `CLAIMED`/`UNVERIFIED` skills so interview time is spent verifying unproven claims rather than re-testing proven ones.
- **Why interview questions are targeted to detected gaps:** `_buildVerificationContext()` extracts up to 5 `targetClaims` and `criticalGaps` with concrete `suggestedProbe` hints, instructing Gemini Live to ask 3 focused technical questions instead of generic prompts.
- **Why WebSockets are used for Gemini Live:** Real-time voice interviewing requires low-latency, full-duplex streaming of 16 kHz PCM audio chunks and incremental input/output transcriptions, which standard request/response HTTP cannot provide.
- **Why MongoDB is used for assessment and interview state:** Mongoose supports both structured queryable fields (`userId`, `status`, `evidenceClaims[]`) and flexible `Mixed` documents (`agentState`, `verificationContext`, `candidateReport`, `hiringReport`) that evolve across stages.
- **How the system behaves if GitHub or an LLM call fails:** GitHub failures (`discover_github`, `inspect_github_repo`) are non-critical (`critical: false`) and degrade gracefully so the assessment continues with resume-only `CLAIMED` statuses. Critical LLM/DB tools retry once (`maxAttempts = 2`, 500 ms backoff) before transitioning to `ERROR` with an explicit `errorMessage`.
- **How API abuse is limited:** `express-rate-limit` enforces `generalLimiter` (100 req / 15 min globally), `preInterviewLimiter` (5 req / hr per user/IP), and `atsLimiter` (20 req / hr authenticated, 5 req / hr anonymous).
- **How ownership is checked for interview completion:** `POST /api/v1/agent/assess/:assessmentId/interview-complete` checks `Interview.findOne({ _id: interviewId, userId })` (for external requests), verifies `assessment.interviewId?.toString() === interviewId`, and safely handles duplicate calls if `assessment.status` is already past `awaiting_interview`.

---

## 10. Project Structure

```text
Ai_Interview/
├── .github/
│   └── workflows/
│       └── ci.yml                       # GitHub Actions CI (Server tests + Client build/lint)
├── Client/                              # React 19 + TypeScript + Vite frontend
│   ├── .env.example                     # Frontend environment variable template
│   ├── public/
│   │   └── static/pcm-processor.js      # AudioWorklet for 16 kHz PCM capture
│   └── src/
│       ├── api/                         # Axios client + endpoint wrappers (agent, ats, interview, dashboard)
│       ├── components/                  # UI components (CandidateReport, HiringReport, Interviews, layout, ui)
│       ├── context/                     # ThemeContext
│       ├── hooks/                       # React Query hooks (useAssessment, useAts, useDashboard, useInterview)
│       ├── lib/                         # config.ts (BACKEND_URL, WS_URL) and utils
│       ├── page/                        # Route pages (Landing, AtsChecker, Dashboard, Form, Interview, Result, Assessment*)
│       ├── Services/                    # MediaHandler (Web Audio capture/playback)
│       └── types/                       # TypeScript definitions
└── Server/                              # Node.js + Express 5 backend
    ├── .env.example                     # Backend environment variable template
    ├── server.js                        # HTTP + WebSocket (/ws) server entry point
    └── src/
        ├── app.js                       # Express app, CORS, Clerk middleware, rate limiting, routes
        ├── agent/
        │   ├── orchestrator.js          # Stage-based assessment orchestrator & retry/checkpoint logic
        │   ├── state.js                 # In-memory state factory, applyToolResult(), checkpoint builder
        │   ├── orchestrator.test.js     # Unit tests for state, evidence, gaps, score, orchestrator
        │   ├── phase3.test.js           # Integration tests for interview linking & ownership checks
        │   └── phase4.test.js           # Integration tests for post-interview evaluation & retries
        ├── controller/                  # Route handlers (agent, atsAnalyzer, interview, pre_Interview, result)
        ├── db/                          # MongoDB connection (db.js)
        ├── middleware/                  # Clerk requireAuth, anonymous session cookie, rateLimiter
        ├── model/                       # Mongoose schemas (Assessment, Interview, Resume, AtsResult, User)
        ├── routes/                      # Express routers (agent, ats, interview)
        ├── services/                    # ai_service, jobParser, github, evidenceEngine, gapAnalysis, readinessScore, geminiLive, resume, result
        └── websocket/                   # interviewSocket.js (Gemini Live bridge) & interviewState.js
```

---

## 11. API Reference

### Health Check
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Public | Returns `{ status: "ok", message: "AI Interview API is running" }` |

### ATS Checker (`/api/v1/ats`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/ats/analyze` | Guest (`anonymousId` cookie) or Clerk | Upload `resume` (PDF/DOCX) + `jdText` or `jdFile`; returns ATS score, keywords, red flag, and teaser questions |
| `GET` | `/api/v1/ats/me` | Clerk (`requireAuth`) | Returns saved ATS check history for the signed-in user |

### Assessment Agent (`/api/v1/agent`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/agent/assess` | Clerk (`requireAuth`) | Starts a new background assessment (`resume`, `jdFile`/`jdText`, `githubUrl`) |
| `GET` | `/api/v1/agent/assess/me` | Clerk (`requireAuth`) | Lists all assessments for the authenticated user |
| `GET` | `/api/v1/agent/assess/:assessmentId` | Clerk (`requireAuth`) | Returns assessment status, evidence claims, and reports (scoped by `userId`) |
| `POST` | `/api/v1/agent/assess/:assessmentId/interview-complete` | Clerk or internal | Marks linked interview complete and triggers `EVALUATE_AND_REPORT` |

### Interviews & Results (`/api/v1`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/pre-interview` | Clerk (`requireAuth`) | Creates a standalone mock interview session (rate-limited: 5/hr) |
| `GET` | `/api/v1/interviews/me` | Clerk (`requireAuth`) | Lists all interviews for the authenticated user |
| `GET` | `/api/v1/interview/:id` | Clerk (`requireAuth`) | Fetches interview details and marks status `running` |
| `GET` | `/api/v1/result/:id` | Clerk (`requireAuth`) | Evaluates Q&A transcript via Groq and returns structured interview result |

### WebSocket
```text
ws://localhost:8080/ws?id=<interviewId>
ws://localhost:8080/ws?id=<interviewId>&assessmentId=<assessmentId>
```

---

## 12. Authentication & Security

- **JWT / Clerk Usage:** `@clerk/express` (`clerkMiddleware()`) parses Clerk session tokens on every request; `requireAuth()` enforces `req.auth.userId` on `/api/v1/agent/*`, `/api/v1/*` interview routes, and `/api/v1/ats/me`.
- **Ownership Validation:** Queries in `getAssessment`, `listAssessments`, `getInterview`, `getMyInterviews`, `getResult`, and `completeInterview` filter by `userId` so users can only access their own records.
- **Anonymous ATS Access:** `anonymousMiddleware` issues an `httpOnly` cookie (`anonymousId`, `sameSite: "none"`, `secure` in production) backed by a `User` document and assigns `req.userId = "anonymous_<id>"`.
- **Rate Limiting:** `generalLimiter` (100 req / 15 min), `preInterviewLimiter` (5 req / hr), and `atsLimiter` (20 req / hr authenticated, 5 req / hr guest).
- **File Upload Handling:** Multer stores uploads temporarily in `Server/uploads/`, `extractResumeText()` restricts parsing to `.pdf` and `.docx` extensions, and deletes the temporary file with `fs.unlink()` after extraction.
- **GitHub API Token Behavior:** `GITHUB_TOKEN` is optional; when set, `githubHeaders()` sends `Authorization: token <GITHUB_TOKEN>` to raise the GitHub API rate limit from 60 req/hr to 5,000 req/hr.
- **Known Security Limitations:**
  - `POST /api/v1/agent/assess/:assessmentId/interview-complete` accepts `x-internal-call: true` from the local WebSocket auto-complete call without a shared internal secret.
  - Multer (`upload = multer({ dest: "uploads/" })`) does not currently configure a `fileSize` limit or MIME-type filter at the Multer middleware level.
  - WebSocket connections (`/ws`) validate the `interviewId` against MongoDB but do not verify a Clerk JWT on the WebSocket handshake.

---

## 13. Testing

### Backend Unit & Integration Tests
```bash
cd Server
npm test                  # Runs both unit and integration suites
npm run test:unit         # Runs src/agent/orchestrator.test.js
npm run test:integration  # Runs src/agent/phase3.test.js and src/agent/phase4.test.js
```

### Frontend Build & Lint
```bash
cd Client
npm run build             # Production TypeScript + Vite build
npm run lint              # ESLint check
```

---

## 14. Local Setup

### Prerequisites
- Node.js 18+ (Node 20 recommended)
- MongoDB Atlas or local MongoDB instance
- API keys for Google Gemini, Groq, and Clerk

### 1. Clone the repository
```bash
git clone https://github.com/AyushBhardwaj-AdRuntime/Ai_Interview.git
cd Ai_Interview
```

### 2. Backend setup
```bash
cd Server
npm install
cp .env.example .env
# Fill in MONGO_URL, GEMINI_API_KEY, GROK_API_KEY, CLERK_PUBLISHABLE_KEY, CLERK_SECRET_KEY
npm run dev
```

### 3. Frontend setup
```bash
cd ../Client
npm install
cp .env.example .env
# Fill in VITE_BACKEND_URL, VITE_WS_URL, VITE_CLERK_PUBLISHABLE_KEY
npm run dev
```

---

## 15. Environment Variables

### Server (`Server/.env`)
| Variable | Required | Description |
|---|---|---|
| `PORT` | Optional | HTTP/WebSocket server port (defaults to `8080`) |
| `NODE_ENV` | Optional | Set to `production` in deployed environments for secure cookies |
| `MONGO_URL` | Required | MongoDB connection string |
| `GEMINI_API_KEY` | Required | Google Gemini API key for Gemini Live voice interviews |
| `GROK_API_KEY` / `GROQ_API_KEY` | Required | Groq API key for resume/JD parsing, repo selection, ATS, and evaluation |
| `RESULT_GROK_API_KEY` | Optional | Optional Groq API key override for `result.service.js` |
| `GITHUB_TOKEN` | Optional | GitHub Personal Access Token (raises rate limit from 60 to 5,000 req/hr) |
| `CLERK_PUBLISHABLE_KEY` | Required | Clerk publishable key |
| `CLERK_SECRET_KEY` | Required | Clerk secret key |

### Client (`Client/.env`)
| Variable | Required | Description |
|---|---|---|
| `VITE_BACKEND_URL` | Optional | Backend base URL (e.g. `http://localhost:8080`; defaults to localhost in dev) |
| `VITE_WS_URL` | Optional | WebSocket base URL (e.g. `ws://localhost:8080`; `/ws` is appended automatically) |
| `VITE_CLERK_PUBLISHABLE_KEY` | Required | Clerk publishable key for React (`ClerkProvider`) |

---

## 16. Deployment

- **Frontend:** Deployed via Vercel (`Client/vercel.json` configures SPA rewrites).
- **Backend:** Hosted Node.js/Express + WebSocket server (`Server/server.js`). CORS in `Server/src/app.js` allows `http://localhost:5173`, `http://localhost:5174`, `https://mockhire.me`, `https://www.mockhire.me`, and `*.vercel.app` origins.

---

## 17. Known Limitations

- **Verification Interview Question Cap:** Fixed at 3 questions (`MAX_VERIFICATION_QUESTIONS = 3` in `Server/src/websocket/interviewSocket.js`).
- **GitHub Inspection Cap:** Inspects at most 4 non-forked repositories out of the 30 most recently updated public repositories.
- **GitHub Rate Limits:** Without `GITHUB_TOKEN`, unauthenticated GitHub API requests are limited to 60 requests/hour.
- **ESLint Backlog:** The client currently has pre-existing TypeScript/ESLint errors (`no-explicit-any`, unused imports, and hook lint rules) that do not block `vite build` but cause `npm run lint` to exit non-zero.
- **Production Metrics:** Live telemetry, latency, and user counts are not instrumented in the repository (`Not measured yet`).

---

## 18. Future Improvements

- Add shared-secret or JWT verification on the internal `interview-complete` callback and WebSocket handshake.
- Enforce Multer `fileSize` limits and MIME-type validation on resume/JD uploads.
- Resolve the remaining ESLint errors (`no-explicit-any` and unused imports) in `Client/src`.
- Add screenshot/demo GIF assets to the repository and expand Playwright E2E coverage against a local test server.

---

## 19. My Contribution

Designed and built MockHire end-to-end, including:
- Stage-based assessment orchestrator (`orchestrator.js`, `state.js`) with checkpointed MongoDB persistence, retry handling, and graceful GitHub degradation.
- Deterministic evidence classification (`evidenceEngine.js`), gap analysis (`gapAnalysis.js`), and readiness scoring (`readinessScore.js`).
- Bidirectional Gemini Live WebSocket audio bridge (`interviewSocket.js`, `MediaHandler`) with turn-ownership tracking and 3-question verification auto-completion.
- React 19 + TypeScript frontend with Clerk authentication, ATS checker, assessment progress tracking, and structured evaluation reports.

---

## 20. License

ISC (per `Server/package.json`).
