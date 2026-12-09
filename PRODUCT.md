# Product

<!-- impeccable:product-schema 1 -->

## Platform

Web app: React 18, Vite and Tailwind single-page app. Built for desktop, usable on a tablet.

## Users

Hiring teams, with access set per role:

- **Admins:** configure the LLM, manage users, and decide what each role can do.
- **HR chiefs:** open any recruiter's sessions, see analytics, give final offer approval.
- **Recruiters:** own a session from upload to offer: resumes, shortlist, pipeline, interviews, offer letter.
- **HR and technical interviewers:** read the scores of candidates they interview and submit feedback.
- **Department directors, CEO, chairman:** sit on management interviews. Directors also give first offer approval when the recruiter asks for it.
- **Candidates:** invited by link to a portal where they follow their application and can ask to reschedule an interview.

## Product Purpose

Screen resumes with an LLM, rank them against weighted criteria, and carry the people worth hiring through interviews, offer approval and joining, in one place.

## Positioning

Every score can be explained. A ranking breaks down into five weighted criteria with a written justification, so a recruiter can defend a shortlist to a hiring manager. The same app then tracks the candidate until their first day.

## Operating Context

- **Screening sessions** run asynchronously: upload, text extraction, scoring, ranked. Progress updates live.
- **Pipeline stages:** Shortlisted, Contacted, Interviewing, Interviewed, Offer, Offer approved, Offer sent, Accepted or Declined, Joining. Each change is logged with who and when.
- **Interviews** are onsite (location and room), online (link and passcode) or by phone.
- **Offers** need approval before they can be sent.

## Capabilities and Constraints

- Light and dark themes, switchable instantly.
- Spring Boot 3.3 REST API, Spring Security with JWT.
- Ten permissions: `SESSION_RUN`, `SESSION_VIEW_ALL`, `CANDIDATE_REVIEW`, `PIPELINE_MANAGE`, `OFFER_APPROVE`, `INTERVIEW_FEEDBACK`, `ANALYTICS_VIEW`, `USER_MANAGE`, `ROLE_MANAGE`, `AUDIT_VIEW`.
- A separate worker scores resumes, with rate limiting, retries, and per-resume failure isolation. Any OpenAI-compatible endpoint.
- Documents in MinIO, downloaded through short-lived presigned URLs.
- Fonts are self-hosted; no external CDN.

## Product Principles

- **Show the reasoning.** Criterion scores, justification, strengths and gaps sit next to every composite score.
- **Fast to scan.** The standings table and radar chart should answer "who's on top" at a glance.
- **Clear state and permissions.** People only see actions they're allowed to take. Session status and model health are always visible.
- **One record per candidate.** From resume upload to joining date.

## Accessibility & Inclusion

WCAG AA contrast, visible keyboard focus, reduced motion respected, semantic HTML.
