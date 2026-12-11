# Application Design Plan - Domestic Household Manager (MVP)

**Inputs**: requirements.md (approved), stories.md and personas.md (approved), execution-plan.md (approved)
**Outputs** (to be generated after answers): components.md, component-methods.md, services.md, component-dependency.md, application-design.md (in aidlc-docs/inception/application-design/)

---

## Plan Checklist

- [x] Step 1: Analyse context (requirements, stories, execution plan)
- [x] Step 2: Create application design plan (this document)
- [x] Step 3: Include mandatory design artifacts (listed below)
- [x] Step 4: Generate context-appropriate questions (below)
- [x] Step 5: User answers all [Answer]: tags
- [x] Step 6: Analyse answers for ambiguity; add follow-ups if needed
- [x] Step 7: Generate components.md
- [x] Step 8: Generate component-methods.md (signatures only; business rules deferred to Functional Design)
- [x] Step 9: Generate services.md
- [x] Step 10: Generate component-dependency.md (dependency matrix, communication patterns, data flow)
- [x] Step 11: Generate application-design.md (consolidated document)
- [ ] Step 12: Validate design completeness against requirements and stories (every FR-* and US-* maps to a component)
- [ ] Step 13: Obtain explicit approval

---

## Questions

Please answer each question by filling in the letter after the `[Answer]:` tag. If none fit, choose the last option (Other) and describe your preference.

## Question 1 - Architecture style
Which architecture should the backend use for the pilot?

A) Modular monolith: one deployable API with separate domain modules (accounts, households, tasks, blackboard, notifications, sync)
B) Microservices: separate deployable services per domain
C) Serverless functions per use case
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 2 - API style
What API style should the mobile app and web app use?

A) REST with JSON
B) Type-shared RPC between TypeScript client and server (for example, tRPC)
C) GraphQL
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 3 - How occurrences are stored
How should generated task occurrences be stored?

A) Materialised in the database for a rolling horizon (for example, 8 weeks ahead), regenerated when a task or working pattern changes
B) Calculated on demand each time a day or week view is opened (nothing stored ahead)
C) Materialised for the full history from the day a task is created
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 4 - When scheduling runs
When should the scheduler recalculate placement (FR-RS-05, FR-WK-03)?

A) On each change to a task, working pattern, leave or holiday, plus a nightly job to roll the horizon forward
B) Nightly job only (changes take effect the next day)
C) Real-time on every change, with no nightly job
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 5 - Background jobs and queues
Where should background work run (scheduling, notifications, sync processing)?

A) Scheduled jobs and a job table in the PostgreSQL database (no extra service)
B) A dedicated queue service (for example, Redis with a job library)
C) Inline in the request, with no background jobs
D) Other (please describe after [Answer]: tag below)

[Answer]: scheduling (going to run docker container in linux vm, just for pilot)

## Question 6 - Offline sync model
How should offline changes be synchronised (FR-OF-04, D24)?

A) Each client keeps an outbox of changes. The server keeps an ordered change log per household; clients push their outbox and pull changes since their last sync cursor
B) Conflict-free replicated data types (CRDTs) for every synchronised record
C) Full-record snapshots: the client uploads the whole record each time
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 7 - Authentication tokens and sessions
How should sessions be handled after a magic-link sign-in (SECURITY-12)?

A) Short-lived access tokens (JWT) plus refresh tokens stored server-side, the same model for mobile and web
B) Server-side session records with secure cookies for the web app, and refresh tokens for mobile
C) Opaque server-side session tokens for all clients, with no JWT
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 8 - Manager web app delivery
How should the manager web app be served?

A) Built as static files served from the same VPS, behind the same reverse proxy as the API
B) Hosted on a separate static hosting service
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 9 - Notification delivery
How should notifications be produced and delivered (FR-NT-01 to FR-NT-04)?

A) The backend writes a notification record for each recipient, then a dispatcher sends push (FCM/APNs) to mobile and writes in-app notices for the web app; email is used only for invitations and sign-in links
B) Clients poll for changes and show notifications locally; no server push
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 10 - Multi-household data isolation
How should data be isolated per household (SECURITY-08)?

A) Every household-owned row carries a household ID; every query is scoped by the caller's household membership at the data-access layer
B) Separate database schema per household
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Mandatory Artifacts (generated after approval)
- components.md: component names, purposes, responsibilities, interfaces
- component-methods.md: method signatures, purpose, input and output types
- services.md: service definitions, responsibilities, orchestration
- component-dependency.md: dependency matrix, communication patterns, data flow diagrams
- application-design.md: consolidated design document
