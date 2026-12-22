# StudyAI Assistant

## Project overview

StudyAI Assistant is a final-year group project that turns a student's uploaded notes into material for revision. A student can open a document, ask a question about a passage, read a summary, take a multiple-choice quiz, or review flashcards.

**Contents**

- [Problem statement](#problem-statement) · [Main features](#main-features) · [Technology stack](#technology-stack)
- [Architecture diagram](#architecture-diagram) · [Application workflow](#application-workflow) · [User authentication flow](#user-authentication-flow)
- [Document upload and processing](#document-upload-and-processing) · [Text extraction and chunking](#text-extraction-and-chunking) · [Retrieval methodology](#retrieval-methodology)
- [LLM integration](#llm-integration) · [Hosted versus local model behaviour](#hosted-versus-local-model-behaviour) · [Study tools](#study-tools)
- [Database structure](#database-structure) · [Frontend and backend organisation](#frontend-and-backend-organisation)
- [Setup and installation](#setup-and-installation) · [Environment variables](#environment-variables) · [Running the application](#running-the-application)
- [Existing evaluation and testing](#existing-evaluation-and-testing) · [Technical limitations](#technical-limitations) · [Future improvement opportunities](#future-improvement-opportunities) · [Group-project acknowledgement](#group-project-acknowledgement)

## Problem statement

Lecture notes are usually organised for reading. Finding a specific explanation or turning a chapter into practice questions requires a second pass through the material. StudyAI lets students use the same source for targeted questions, a first-pass summary and recall practice.

## Main features

- Manage uploaded notes from a personal dashboard.
- Ask questions about one selected note and revisit saved conversations.
- Generate a summary, submit answers to a scored quiz, or review question-and-answer flashcards.

## Technology stack

| Layer | Implementation |
|---|---|
| Browser | React, React Router, Axios and Tailwind CSS |
| Application API | Node.js and Express |
| Persistence | MongoDB with Mongoose, plus filesystem storage for uploaded originals |
| Authentication | bcryptjs, JSON Web Tokens and optional Google sign-in |
| Document processing | Multer, pdf-parse, Mammoth and Node.js filesystem utilities |
| Hosted inference | Groq SDK with `llama-3.3-70b-versatile` |
| Optional local inference | Flask, PyTorch, Hugging Face Transformers and PEFT |

## Architecture diagram

```mermaid
flowchart LR
    A[React browser app] -->|HTTP API| B[Express]
    B -->|Accounts, note text and history| M[(MongoDB)]
    B -->|Original files| D[Uploads directory]
    B -->|Context and question or study task| G[Groq hosted inference]
    B -->|Eligible short chat task| F[Optional Flask service]
    F --> T[TinyLlama with LoRA adapter]
```

## Application workflow

A student signs in, uploads a document and opens it from the dashboard. The backend extracts and stores its text once. Each subsequent request identifies the selected note or its chat session. The API assembles the model input, requests generation and returns either conversational text or data the frontend can render as a study activity.

## User authentication flow

Email registration hashes the password with bcrypt using a cost of 10. Login compares the supplied password with the stored hash. The Google sign-in route verifies a Google ID token. The backend issues a JWT containing the user ID with a seven-day expiry. The browser keeps the token in local storage and attaches it as a Bearer token. Express middleware verifies it before passing the user ID to protected handlers.

## Document upload and processing

The protected `POST /api/files/upload` endpoint accepts a multipart field named `file`. Multer checks the declared MIME type, enforces a 10 MiB limit and writes the original to `Backend/uploads/`. The controller saves the extracted content, passages and file metadata in a note associated with the signed-in user.

## Text extraction and chunking

The backend reads PDF text with pdf-parse, extracts raw DOCX text with Mammoth and reads plain text directly. Image-only pages need OCR, which this pipeline does not implement. The chunker targets 1,000 characters per passage. When a period occurs in the last 30% of a window, it can end the passage there. The next window starts 100 characters before the previous end so a definition crossing a boundary can appear in both passages.

## Retrieval methodology

For chat, the backend lowercases the question and splits it on spaces. For each passage, it counts question words longer than three characters that occur as substrings in the lowercased passage. It keeps positive scores, sorts them from highest to lowest and joins up to five passages. With no match, it falls back to the note text starting at the beginning.

The joined text is truncated to 800 characters for hosted chat or 600 for local chat, with an ellipsis appended on truncation. The model receives this context and the current question. A highly ranked passage can therefore use the whole budget. The note schema includes an embedding field, but upload stores passage text and retrieval uses keyword scores. [Chat controller](Backend/controllers/aiController.js)

## LLM integration

Express calls Groq for hosted generation. The optional Flask endpoint loads `TinyLlama/TinyLlama-1.1B-Chat-v1.0` and applies a LoRA adapter with PEFT. The adapter supplies learned task behaviour, while the uploaded note supplies context at inference time. The service selects CUDA when available and otherwise uses the CPU.

## Hosted versus local model behaviour

Chat first tries Flask only for messages under 100 characters containing a recognised task phrase such as “summarize”, “summary”, “quiz”, “flashcard” or “generate questions”. A service error, timeout, empty result or response rejected by the controller's quality checks triggers a Groq request. Other chat messages go directly to Groq. These checks detect output problems such as prompt echo and do not establish factual accuracy.

## Study tools

| Action | API endpoint (POST) | Input and result |
|---|---|---|
| Chat | `/api/ai/chat` or `/api/ai/sessions/message` | Uses retrieved context and the current message. User and assistant turns are saved. Earlier turns are available for display but are omitted from the generation prompt. |
| Summary | `/api/ai/summarize` | Sends the note content directly to Groq and returns summary text. |
| Quiz | `/api/ai/generate-quiz` | Sends note content to Groq and requests five questions by default. The frontend scores selections against the generated correct-answer indices. |
| Flashcards | `/api/ai/generate-flashcards` | Sends note content to Groq and requests ten question-and-answer pairs by default. |

The dedicated quiz and flashcard handlers use helpers that extract and parse a JSON array from the generated text. All three dedicated study tools bypass the chat router, even when the local service is running.

## Database structure

| Mongoose model | Stored data and relationship |
|---|---|
| User | Account identity and password hash |
| Note | Owner reference, filenames, file size, full text, passages and upload time |
| Chat | User and note references with message history for the note-level chat endpoint |
| ChatSession | User and note references, a session title and a separate message history for each conversation |

## Frontend and backend organisation

[Frontend/src](Frontend/src) contains page components, authentication context, protected navigation and API clients. [Backend](Backend) contains the Express entry point, route definitions, authentication and upload middleware, controllers, document utilities and Mongoose models. [Backend/ml-api](Backend/ml-api) contains the optional Flask service, adapter configuration, benchmark prompts and evaluation script.

## Setup and installation

Use Node.js with npm, a running local MongoDB instance or an accessible Atlas database, and a Groq API key. From the repository root in PowerShell, run the following for a fresh checkout. The directory creation step supplies the destination expected by Multer.

```powershell
cd Backend
npm ci
New-Item -ItemType Directory -Force uploads | Out-Null
Copy-Item .env.example .env
cd ../Frontend
npm ci
Copy-Item .env.example .env
```

## Environment variables

Edit the two local environment files before starting the servers. Keep database credentials, JWT secrets and provider keys on the backend.

| File | Variable | Value or purpose |
|---|---|---|
| Backend/.env | MONGODB_URI | For local MongoDB, use `mongodb://127.0.0.1:27017/studyai`. For Atlas, supply your own authorised connection string. |
| Backend/.env | JWT_SECRET | Set a private, randomly generated signing secret. |
| Backend/.env | GROQ_API_KEY | Supply your own Groq key for hosted generation. |
| Backend/.env | PORT, FRONTEND_URL | Express defaults to 5000. Localhost port 3000 is already allowed. Set FRONTEND_URL for an additional frontend origin. |
| Backend/.env | FINE_TUNED_API_URL, FINE_TUNED_TIMEOUT_MS | Optional overrides for the local inference endpoint and timeout. Defaults are `http://127.0.0.1:5001/generate` and 15000 ms. |
| Frontend/.env | REACT_APP_API_URL | Use `http://localhost:5000/api` for local development. |
| Both | GOOGLE_CLIENT_ID / REACT_APP_GOOGLE_CLIENT_ID | For Google sign-in, set the backend and frontend variables respectively to the same configured web client ID. |

## Running the application

Start MongoDB or confirm Atlas connectivity. In separate terminals opened at the repository root, start Express and React.

```powershell
cd Backend
npm start
```

```powershell
cd Frontend
npm start
```

Open [the local application](http://localhost:3000). Check [API health](http://localhost:5000/api/health) and the backend's MongoDB connection log separately. The health endpoint reports that Express is responding.

**Optional Flask service.** A fresh clone needs the compatible trained adapter weights in `Backend/ml-api/fine-tuned-model/adapter_model.safetensors`. The weights are present in the reviewed workspace but are not tracked by Git. Obtain the matching artifact from the project team. Python and access to the base model are also required. From the repository root in a separate PowerShell terminal run:

```powershell
cd Backend/ml-api
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python app.py
```

Flask defaults to port 5001 and reads `PORT` from its own process environment. The hosted application path can run independently of Flask.

## Existing evaluation and testing

The Python evaluator sends benchmark prompts directly to the local endpoint. A successful request returns a readable JSON response. Non-empty output and task-format validity are separate checks. The saved percentages below use the full prompt count as their denominator.

| Saved report | Prompts | Request success | Non-empty | Valid format | Mean latency |
|---|---:|---:|---:|---:|---:|
| [Benchmark](Backend/ml-api/last_eval_report.json) | 15 | 53.33% | 6.67% | 6.67% | 11.49 s |
| [Smoke](Backend/ml-api/smoke_eval_report.json) | 3 | 33.33% | 0% | 0% | 13.75 s |
| [Smoke v2](Backend/ml-api/smoke_eval_report_v2.json) | 3 | 100% | 66.67% | 0% | 13.01 s |

These are prototype-level samples. In the last smoke run all three requests succeeded, two returned text and none passed the format check. The evaluator does not grade factual correctness or verify that an answer is supported by the uploaded notes. The reports cover local inference, independently of the web application and Groq fallback. Exact historical results cannot be reproduced from the reports alone.

With Flask running, execute the following from `Backend/ml-api` to record a separate smoke result:

```powershell
python evaluate_finetuned.py --dataset benchmark_smoke.json --save smoke_local.json
```

**Manual application check.** Register an account, log in and upload a short TXT file containing a distinctive fact. Open the note, ask about that fact and compare the answer with the source. Reopen the session to check persistence. Generate a summary, submit a quiz and review flashcards. Compare each output with the original note, including the quiz answer marked correct.

## Technical limitations

- Keyword scoring depends on shared wording. Semantic vector retrieval compares numerical representations of meaning and can match paraphrases. The current scorer can miss synonyms and short terms, and truncation can discard relevant passages.
- Text extraction loses page layout. Generated answers lack page citations, and large notes sent to dedicated study tools may exceed hosted-model limits.
- Hosted requests transmit note text to Groq. The server also retains original files on disk and exposes the uploads directory through static middleware. Authentication is present, but ownership checks are inconsistent across note operations, including deletion and summary generation.

**This project is an academic prototype. It should not be used with confidential educational, personal or sensitive documents without further security and privacy hardening.**

## Future improvement opportunities

Priorities include consistent ownership checks, access-controlled file storage and explicit retention rules. For answer quality, a useful next evaluation would label the supporting passages for each question, test paraphrases and unanswerable questions, and score retrieval separately from factual accuracy. Preserving page references could then let students check generated answers directly against their notes.

## Group-project acknowledgement

StudyAI Assistant was completed as a final-year academic group project. The architecture and results described here represent the team's work.

**Verified individual contributions:** Reserved for the project team to add confirmed member names and responsibilities.
