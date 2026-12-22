# StudyAI Assistant

StudyAI Assistant is a full-stack study application that helps students revise from their own lecture notes. A student can upload a chapter, ask about a specific concept, read a summary, and practise recalling the material through quizzes and flashcards.

## How it works

1. **Upload a note.** After signing in, the student adds a PDF, DOCX or plain text file to their dashboard. Uploads can be up to 10 MiB. The backend extracts the text and stores it in MongoDB alongside overlapping passages of roughly 1,000 characters each, with a 100-character overlap.
2. **Ask a question.** The student opens a note and asks about a topic. The backend uses keyword-based retrieval-augmented generation (RAG). It ranks passages by matching words in the question, selects up to five matches, and sends a length-limited excerpt with the question to a language model. When there are no matches, it uses the beginning of the note. The conversation is saved so the student can revisit it.
3. **Review and practise.** The student can also generate a summary, take a scored multiple-choice quiz or review question-and-answer flashcards. These tools use the selected note's text directly. By default, the quiz requests five questions and the flashcard activity requests ten cards.

## Application architecture

```mermaid
flowchart LR
    Student[Student] --> App[React dashboard]
    App --> API[Express API]
    API --> DB[(MongoDB: notes and conversations)]
    API --> Groq[Groq hosted model]
    API --> Local[Optional Flask service: TinyLlama with LoRA]
```

| Component | Role |
|---|---|
| React frontend | React Router connects the dashboard and study views, Tailwind CSS styles the interface, and Axios sends requests to the API. |
| Node.js and Express | Handle authentication with bcrypt and JWTs, accept uploads with Multer, and coordinate document processing and AI requests. |
| Document storage | Original files are stored on disk. The backend extracts PDF text with pdf-parse, reads Word documents with Mammoth, and reads TXT files directly. MongoDB stores accounts, extracted text, passages and chat history through Mongoose. |
| AI services | Groq hosts the Llama 3.3 70B model used for general chat and the dedicated study tools. Short task requests typed in chat can first use a local TinyLlama 1.1B model with a LoRA adapter. If that service fails or returns an unusable reply, the backend calls Groq. |

## Repository layout

| Directory | Contents |
|---|---|
| [Frontend/src](Frontend/src) | React pages, shared components, sign-in state and API client. |
| [Backend](Backend) | Express routes, request handlers, upload middleware and Mongoose models. |
| [Backend/ml-api](Backend/ml-api) | Optional Flask inference service, LoRA configuration and evaluation scripts. |

## Prototype scope

Chat retrieval relies on shared wording, so a paraphrased question can miss a relevant passage. Generated answers and quiz keys can also contain errors. The project's [local model evaluation](Backend/ml-api/last_eval_report.json) measures response availability and formatting on a small prompt set. Factual accuracy remains unverified.

Hosted generation sends note text to Groq. This project is an academic prototype. It should not be used with confidential educational, personal or sensitive documents without further security and privacy hardening.

---

**StudyAI Assistant · Final-Year Group Mini Project**
