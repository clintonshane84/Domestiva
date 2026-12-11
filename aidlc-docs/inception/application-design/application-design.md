# Application Design - Domestic Household Manager (MVP) - Consolidated

**Status**: Draft for user review
**Sources**: components.md, component-methods.md, services.md, component-dependency.md, approved requirements.md and stories.md, Clarifications 1 to 5 of the application design.

---

## 1. Architecture Decisions

| Decision | Choice | Source |
|---|---|---|
| Backend style | Modular monolith (one codebase; containers `api` and `worker`) | Clarification 1 A |
| Containers | api, worker, redis, reverse proxy; PostgreSQL on free hosted service initially | Clarification 3 B, plan Q8 A, requirements D4 |
| API style | REST with JSON | Plan Q2 A |
| Occurrence storage | Stored for a rolling 8-week horizon; recalculated on change; nightly roll-forward | Clarification 2 A |
| Background jobs | Redis queue with the worker container | Clarification 3 B |
| Offline sync | Outbox and ordered change log with sync cursor. CRDT merge for blackboard purchase state. Simple fields last-write-wins. Other conflicts flagged to Manager | Clarification 4 B, D24 |
| Sessions | Access and refresh tokens. Web: Secure, HttpOnly, SameSite cookies. Mobile: device secure storage | Clarification 5 A, SECURITY-12 |
| Notifications | Notification record per recipient; push to mobile; in-app notice for web | Plan Q9 A, Clarification 16 A |
| Data isolation | Household ID on every household-owned row; enforced at data-access layer | Plan Q10 A |
| Web delivery | Static files served by the reverse proxy from the same VPS | Plan Q8 A |

**Interpretation to confirm**: Clarification 4 B says CRDTs for the blackboard. I have applied CRDT merging only to the purchase state. Blackboard text and category use last-write-wins, consistent with D24. Please confirm.

## 2. Component Summary

**Backend modules (13 feature + 4 platform)**: Authentication, Households and Membership, Invitations, Recurring Task Definitions, Calendar and Working Patterns, Scheduler, Worker Workspace, Blocked-Task Workflow, Blackboard, Notifications, Setup Wizard, Manager Overview, Sync Service, Audit Trail, Access Control, Job Runner, Platform Utilities.

**Mobile components**: Shell, Worker screens, Manager screens, Local store, Sync client, Push registration.

**Web components**: Shell, Setup wizard UI, Overview UI, Routine and working-day editor, Blackboard and member management UI.

Full definitions: components.md.

## 3. Services

Routine Service, Blocked-Task Service, Sync Service, Notification Service, Nightly Horizon Job, Onboarding Service, Authentication Service. Full flows: services.md.

## 4. Story and Requirement Coverage

| Area | Components | Services |
|---|---|---|
| Accounts and invitations (US-01 to US-06) | C-AUTH, C-HH, C-INV, C-ACCESS | S-AUTH, S-SETUP |
| Recurring tasks (US-07 to US-13) | C-ROUTINE, C-SCHED, C-CAL | S-ROUTINE, S-SCHEDULE-JOB |
| Working days and leave (US-14 to US-16) | C-CAL, C-SCHED | S-SCHEDULE-JOB |
| Worker workspace (US-17 to US-21) | C-WORK, C-BLOCK | S-BLOCKED |
| Blackboard (US-22 to US-26) | C-BB | S-BLOCKED, S-SYNC |
| Notifications (US-27 to US-30) | C-NOTIFY, C-JOBS | S-NOTIFY |
| Setup (US-31 to US-33) | C-SETUP | S-SETUP |
| Overview (US-34 to US-36) | C-OVERVIEW | - |
| Offline (US-37 to US-40) | C-M-LOCAL, C-M-SYNC, C-SYNC | S-SYNC |
| Localisation and accessibility (US-41 to US-44) | C-M-SHELL, C-W-SHELL | - |

Every FR-* and US-* from requirements.md and stories.md maps to at least one component.

## 5. Security Design Checks (for Application Design)

| Rule | Design response |
|---|---|
| SECURITY-05 Input validation | C-PLATFORM.validate on every endpoint |
| SECURITY-08 Access control | C-ACCESS on every service; ownership checks for history; household scoping |
| SECURITY-11 Secure design | C-ACCESS and C-AUTH isolated; rate limiting on sign-in; misuse cases: link replay, cross-household IDs, worker editing a Manager-only setting |
| SECURITY-12 Authentication | Single-use expiring magic links; refresh-token rotation; cookies with Secure, HttpOnly, SameSite; session revocation |
| SECURITY-13 Integrity | C-AUDIT on writes; merge rules for purchase state |
| SECURITY-03 / 14 Logging | C-PLATFORM logger with correlation IDs; audit log append-only (detail at NFR Design) |
| SECURITY-15 Exceptions | Global handler; fail closed in C-ACCESS |

Full compliance is checked at NFR Design and Code Generation.

## 6. Open Items for Later Stages
- Specific frameworks and libraries (HTTP framework, ORM, queue library, React Native and web frameworks): NFR Requirements.
- PBT framework selection (PBT-09): NFR Requirements.
- Exact scheduling algorithm and property candidates: Functional Design.
- Hosting configuration, TLS, firewall, logging destinations, free-service compliance (SECURITY-01, POPIA): Infrastructure Design.
- Units decomposition confirmation: Units Generation.

## 7. Proposed Units (for Units Generation)
1. **Unit 1 - Backend**: all backend modules, the worker container and the database schema.
2. **Unit 2 - Mobile app**: mobile shell, worker, manager and member screens, local store, sync client, push registration.
3. **Unit 3 - Manager web app**: web shell, setup wizard, overview, routine editor, blackboard and member UI.
