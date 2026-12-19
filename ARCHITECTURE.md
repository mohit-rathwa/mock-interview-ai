# Architecture & System Design — InterviewAI

## 1. High-Level Design (HLD)

```
Client (React 19 + Vite SPA on Vercel)
   │
   ├── Auth & Protected Routes (httpOnly JWT Cookie)
   │
   ▼
API Gateway / Express 5 Server (Render)
   ├── /api/auth       ──► Auth Controller ──► MongoDB Atlas (users, blacklisttokens)
   └── /api/interview  ──► Interview Controller
                              ├── Multer (RAM) + pdf-parse (PDF -> Text)
                              ├── Gemini AI (@google/genai + Zod JSON Schema)
                              ├── Puppeteer (HTML -> A4 PDF Buffer)
                              └── MongoDB Atlas (interviewreports)
```

### Deployment Split
- **Frontend (Vercel):** Static SPA built from `Frontend/dist` with client-side rewrite to `/index.html`.
- **Backend (Render):** Node.js/Express 5 web service (`node server.js`), chosen over Vercel serverless because Puppeteer/Chromium exceeds serverless bundle limits.
- **Database (MongoDB Atlas):** Document store for users, interview reports, and blacklisted JWTs.

---

## 2. Where Extracted Data Is Stored

| Data | Storage Location | Lifecycle / Details |
| :--- | :--- | :--- |
| **Uploaded PDF File** | **RAM only** (`multer.memoryStorage()`, 5MB max) | Never written to disk. Discarded immediately after `pdf-parse` extracts text. |
| **Extracted Resume Text** | **MongoDB** (`interviewreports.resume`) | Stored as a plain `String` inside the `InterviewReport` document for authenticated users. |
| **Job & Self Description** | **MongoDB** (`interviewreports.jobDescription`, `selfDescription`) | Stored alongside the generated report. |
| **AI Report (Qs, Score, Gaps, Plan)** | **MongoDB** (`interviewreports`) | Persisted for authenticated users; **not saved** in `/api/interview/demo` (returned directly). |
| **User Credentials** | **MongoDB** (`users`) | `username`, `email`, `password` (bcrypt hash, 10 salt rounds). |
| **Logged-Out JWTs** | **MongoDB** (`blacklisttokens`) | Auto-deleted after 24h via MongoDB TTL index (`expires: 86400`). |
| **Tailored Resume PDF** | **Generated on-the-fly in RAM** | Puppeteer renders AI-generated HTML to a PDF buffer and streams it to the client; not stored in DB or disk. |

---

## 3. Low-Level Design (LLD)

### Database Schemas (Mongoose)
1. **`User` (`users`):** `username` (unique), `email` (unique, lowercase), `password` (hashed), `timestamps`.
2. **`InterviewReport` (`interviewreports`):**
   - `user`: `ObjectId` ref `users`
   - `title`: `String`
   - `jobDescription`, `resume`, `selfDescription`: `String`
   - `matchScore`: `Number` (0–100)
   - `technicalQuestions[]`: `{ question, intention, answer }` (`_id: false`)
   - `behavioralQuestions[]`: `{ question, intention, answer }` (`_id: false`)
   - `skillGaps[]`: `{ skill, severity: "low" | "medium" | "high" }` (`_id: false`)
   - `preparationPlan[]`: `{ day, focus, tasks[] }` (`_id: false`)
3. **`BlacklistToken` (`blacklisttokens`):** `token`, `createdAt` (TTL `86400s`).

### Key API Endpoints
- `POST /api/auth/register` & `POST /api/auth/login` — Issues 1-day JWT in `httpOnly`, `secure`, `sameSite: "none"` cookie.
- `GET /api/auth/logout` — Blacklists cookie token & clears cookie.
- `GET /api/auth/get-me` — Returns current user (`authUser` middleware).
- `POST /api/interview/demo` — Public guest endpoint; uses `DEMO_SAMPLE_RESUME`, no DB write.
- `POST /api/interview/` — Protected; `upload.single("resume")` -> `pdf-parse` -> Gemini -> MongoDB.
- `GET /api/interview/` — Protected; lists user's reports (excludes heavy text/arrays).
- `GET /api/interview/report/:interviewId` — Protected; ownership-checked (`_id` + `user`).
- `POST /api/interview/resume/pdf/:interviewReportId` — Protected; ownership-checked; Gemini HTML -> Puppeteer PDF stream.

---

## 4. System Design & Trade-Offs (Interview Talking Points)

1. **Why `memoryStorage()` instead of disk/S3?**
   - Avoids ephemeral filesystem issues on Render/containers and eliminates cleanup jobs. For scale, we would stream to S3 and process asynchronously via a queue.
2. **Why `zod-to-json-schema` with Gemini?**
   - Guarantees deterministic JSON output matching the Mongoose schema, preventing frontend crashes from malformed LLM responses.
3. **Why split Vercel (Frontend) + Render (Backend)?**
   - Puppeteer bundles Chromium (~170MB+), which breaks serverless function size/timeout limits on Vercel.
4. **How would you scale this?**
   - **Puppeteer:** Reuse a single browser instance or offload PDF generation to a worker queue (BullMQ/Redis).
   - **JWT Blacklist:** Move from MongoDB to Redis for O(1) in-memory lookup on every authenticated request.
   - **Demo Endpoint:** Add IP-based rate limiting (`express-rate-limit`) to protect Gemini API quota.
