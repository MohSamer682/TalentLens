# TalentLens

Resume screening and hiring pipeline for recruiting teams.

A recruiter creates a screening session, sets how much each criterion counts, and uploads a job description and a pile of resumes. A background worker sends each resume to an LLM, scores it on five criteria, and ranks the candidates. From there the team shortlists, schedules interviews, collects interviewer feedback, runs the offer through approvals and records the start date. Everyone works in the same app, and what each person can do depends on their role.

Any OpenAI-compatible endpoint works as the model: OpenAI, Gemini, OpenRouter, DeepSeek, a local server. Switching is a change to three environment variables.

| Ranked standings | Candidate detail |
|---|---|
| ![Session standings](<docs/design/screens/Recruiter/Session_Detail_Standings.png>) | ![Candidate detail](<docs/design/screens/Recruiter/Candidate_Detail_View.png>) |
| **Hiring pipeline** | **Recruiting analytics** |
| ![Hiring pipeline](<docs/design/screens/Admin/Hiring_Pipeline.png>) | ![Recruiting analytics](<docs/design/screens/Admin/Recruiting_Analytics.png>) |

More screens, grouped by role, are in [docs/design/screens](docs/design/screens).

## What it does

- **Scoring.** Each session weighs technical skills, experience, education, soft skills and culture fit. The weights must add up to 100. Every candidate gets five criterion scores, a composite, strengths, gaps, extracted skills and a short justification.
- **Batch runs.** Upload single PDFs or ZIP files, up to 1000 resumes per session. The worker shows live progress, can be cancelled, and a resume that fails doesn't stop the rest. Results export to Excel.
- **Pipeline.** Shortlisted, Contacted, Interviewing, Interviewed, Offer, Offer approved, Offer sent, Accepted or Declined, Joining. Interviews can be onsite, online or by phone.
- **Feedback.** Interviewers see their interviews under *My Interviews* and submit a recommendation (Strong Hire to Strong No Hire), a 1 to 5 rating and a written assessment.
- **Offers.** The recruiter uploads the offer letter. It goes to the department director when asked, then to the HR chief. Once approved it can be marked sent and the candidate's answer recorded.
- **Candidate portal.** HR can invite a candidate by link. The candidate signs in to follow their application and ask to move an interview.
- **Notes and timeline.** Private team notes and a history of every stage change per candidate.
- **Analytics.** Funnel, throughput and score distribution over 30, 90 or 365 days.

## Roles

Admins edit the permission matrix at `/admin/roles`. These are the defaults:

| Role | Default permissions |
|---|---|
| Admin | All ten; can't be edited |
| HR Chief | `SESSION_VIEW_ALL`, `CANDIDATE_REVIEW`, `OFFER_APPROVE`, `ANALYTICS_VIEW` |
| Recruiter | `SESSION_RUN`, `CANDIDATE_REVIEW`, `PIPELINE_MANAGE` |
| HR Interviewer, Technical Interviewer, CEO, Chairman | `INTERVIEW_FEEDBACK` |
| Department Director | `INTERVIEW_FEEDBACK`, `OFFER_APPROVE` |

Only the recruiter who owns a session, or an admin, can move its candidates through the pipeline. Anyone else who can open the session sees the pipeline read-only.

## Run it

You need Docker and an API key for an OpenAI-compatible provider.

```bash
cp .env.example .env
# set LLM_API_KEY, LLM_BASE_URL, LLM_MODEL, JWT_SECRET, BATCH_WORKER_SHARED_SECRET,
# POSTGRES_PASSWORD, MINIO_ROOT_PASSWORD, BOOTSTRAP_ADMIN_EMAIL, BOOTSTRAP_ADMIN_PASSWORD
docker compose up -d --build
```

Open http://localhost:3000. On first start, while there is no active admin, the API creates one from `BOOTSTRAP_ADMIN_EMAIL` and `BOOTSTRAP_ADMIN_PASSWORD`. Sign in at `/admins`, change the password, then add staff under `/admin/users`. Public sign-up at `/register` only creates candidate accounts.

`JWT_SECRET` is a base64-encoded 256-bit key (`openssl rand -base64 32`). `LLM_RATE_LIMIT_RPM` caps requests per minute to the provider and defaults to 60.

| Service | URL |
|---|---|
| UI | http://localhost:3000 |
| API | http://localhost:8080, docs at `/swagger-ui.html` |
| MinIO console | http://localhost:9001 |
| Adminer | http://localhost:8085 |

## Develop

Java 21, Maven, Node 20 or later.

```bash
docker compose up -d postgres minio
mvn clean verify
mvn -pl api-service spring-boot:run     # :8080
mvn -pl batch-worker spring-boot:run    # :8081
cd ui && npm install && npm run dev
```

UI tests: `cd ui && npx vitest run`.

## Layout

```
 Browser ── React UI (nginx :3000)
              │  REST + JWT
              ▼
         api-service :8080 ──HTTP + shared secret──▶ batch-worker :8081
              │                                          │
              └────────── PostgreSQL 16 + MinIO ◀────────┘
```

| Module | What's in it |
|---|---|
| `common/` | JPA entities, repositories, DTOs and the Flyway migrations. Shared by both services. |
| `api-service/` | Spring Boot 3.3 REST API: auth, sessions, review, pipeline, interviews, offers, portal, analytics, admin. |
| `batch-worker/` | PDF text extraction (PDFBox), LLM calls with Resilience4j retry and rate limiting, Excel reports (POI). |
| `ui/` | React 18, TypeScript, Vite, Tailwind. Light and dark themes. |

Every response uses the same envelope: `{ "success": true, "message": "...", "data": ... }`. Resumes and offer letters sit in a private MinIO bucket and are downloaded through short-lived presigned URLs. Secrets come from the environment only; the services refuse to start without them. Admin actions, role changes and scoring runs go to the audit log.

[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) covers the design and its known gaps. Decisions are in [docs/adr](docs/adr).

## License

[MIT](LICENSE)
