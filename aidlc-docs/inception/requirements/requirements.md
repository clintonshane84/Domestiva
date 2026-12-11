# Requirements - Domestic Household Manager (MVP)

**Status**: Draft for user review (Requirements Analysis complete, approval pending)
**Source documents**: README.md; requirement-verification-questions.md; requirements-clarification-questions.md; requirements-clarification-questions-round-2.md

---

## 1. Intent Analysis

| Item | Assessment |
|---|---|
| User request | Build a household management platform: a household routine engine that generates recurring tasks for domestic workers, a shared household blackboard, and household onboarding (README.md) |
| Request type | New project (greenfield) |
| Scope estimate | System-wide: mobile app, manager web app, backend API, database, notifications, offline sync |
| Complexity estimate | Complex: recurrence engine with two scheduling bases, intelligent scheduling, offline sync, multi-role membership, push notifications |
| Requirements depth | Comprehensive: three personas, traceability to README sections, acceptance criteria, security and privacy constraints |
| Extensions enabled | Security Baseline (Full), Property-Based Testing (Full) |

---

## 2. Key Decisions (from user answers)

These decisions override or narrow the README where they differ. Items marked **README deviation** were confirmed by the user in the clarification rounds.

| # | Decision | Source | Notes |
|---|---|---|---|
| D1 | Client: cross-platform mobile app (React Native, TypeScript) for Android and iOS | Q1 C, Clar 5 A | |
| D2 | Stack: TypeScript end-to-end (Node.js backend; React-based web app for managers) | Q2 A | Exact web framework and libraries decided at NFR Requirements |
| D3 | Manager web app: responsive web app in addition to mobile | Clar 6 A | |
| D4 | Hosting: Vultr Linux VPS in South Africa for the application; PostgreSQL on a free hosted service initially, premium managed PostgreSQL later; transactional email via a free email API | Q3 E | Specific providers confirmed at Infrastructure Design |
| D5 | Sign-in: passwordless email magic link | Q4 C | |
| D6 | Invitations: shareable link plus invitation code | Q5 D | |
| D7 | One household per account in the MVP | Q6 A, Clar 4 A | **README deviation**: README section 3 says a domestic worker can belong to multiple households. Deferred to a later release. |
| D8 | Three fixed roles: Manager, Domestic worker, Household member | Q7 A | |
| D9 | Any Manager can invite members and configure tasks and working days | Q8 A | |
| D10 | Recurrence presets: daily, weekly, monthly, yearly, once-off | Q9 C, Clar 1 A | **README deviation**: every two weeks, every 3 months and every 6 months are deferred. Custom and as-needed frequencies are deferred. |
| D11 | Scheduling basis chosen per task: fixed calendar or relative to last completion | Q10 A | |
| D12 | Incomplete occurrences: configurable per task (carry forward or expire); default is expire | Q11 D, Clar 2, Clar 15 A | |
| D13 | Intelligent scheduling in the MVP: distribution across working days considering hours, duration, existing daily load, priority, holidays, leave, outstanding tasks and dependencies | Clar 3 B | **README deviation**: README section 12 lists intelligent workload balancing as future. Confirmed by user. |
| D14 | Working pattern: one weekly pattern per worker, with overrides for a specific week or month | Q13 D, Clar 10 A | |
| D15 | Public holidays (South Africa) and manual leave or absence dates; tasks are automatically rescheduled | Q14 C, Clar 11 A | **README deviation**: README section 9 lists holiday and absence mode as an additional feature. Confirmed for MVP. |
| D16 | Task statuses: Pending, In progress, Completed, Blocked, Partially completed, Not required today, Rescheduled | Q15 A | |
| D17 | Blocked task: worker is asked what must be bought and why; blackboard item is created only if the worker confirms | Q16 D, Clar 7 B | |
| D18 | When the linked blackboard item is marked purchased, the task automatically returns to Pending and the worker is notified | Clar 8 A | |
| D19 | Blackboard categories: all seven from README; Manager can add new categories | Q17 D | |
| D20 | Marking an item purchased updates all members' lists in real time (when online) and notifies the Manager and household users | Q18 D | |
| D21 | Push notifications: members receive blackboard item and update notifications; Manager and worker receive task notifications | Q19 C | |
| D22 | Push delivery: native push (FCM/APNs) through the mobile app only. Managers using the web app receive in-app notices only, without push | Q20 B, Clar 16 A | |
| D23 | Offline: workers can view today's tasks, complete tasks and add blackboard items offline; blackboard can be viewed offline; Managers can create and edit tasks offline | Q21 C | |
| D24 | Offline conflicts: simple fields use last write wins; once an item is purchased it stays purchased; other conflicts are flagged for the Manager to resolve | Q22 A, Clar 9 A | |
| D25 | Setup: full six-step guided onboarding wizard in the MVP, plus the responsibility template library | Q23 A, Clar 14 A | **README deviation**: README section 12 lists only basic templates. Confirmed for MVP. |
| D26 | Manager dashboard: simple overview (tasks completed and outstanding this week, blocked tasks, blackboard item count) | Q24 A | |
| D27 | Languages: English and isiZulu | Q25 D, Clar 12 A | |
| D28 | Region: South Africa (ZAR, SAST, South African public holidays, POPIA) | Q26 A | |
| D29 | Launch scale: pilot of fewer than 100 households | Q27 A | |
| D30 | Accessibility: WCAG 2.2 Level AA | Q28 A | |
| D31 | No billing in the MVP; free only | Q29 B, Clar 13 A | **README deviation**: README section 12 excludes billing; user chose a free-only MVP. |
| D32 | Workers see only their own completion history; Managers see all | Q30 A | |
| D33 | Extensions: Security Baseline and Property-Based Testing, both enforced in full | Extension opt-ins: A and A | |

---

## 3. Personas and Roles

| Capability | Manager | Domestic worker | Household member |
|---|---|---|---|
| Configure recurring tasks and working days | Yes | No | No |
| Assign responsibilities | Yes | No | No |
| View assigned tasks | Yes | Yes | No |
| Complete assigned tasks | Yes | Yes | No |
| View completion history | All | Own only | No |
| Report task difficulties (Blocked, Partially completed, etc.) | Yes | Yes | No |
| Add blackboard items | Yes | Yes | Yes |
| View blackboard | Yes | Yes | Yes |
| Manage household members | Yes | No | No |
| Add blackboard categories | Yes | No | No |

Permissions are fixed per role in the MVP (D8). Configurable permissions are a future release (README section 3).

---

## 4. Functional Requirements

Each requirement traces to README sections. Acceptance criteria (AC) define the minimum testable behaviour.

### FR-HH: Household and accounts
- **FR-HH-01** Users sign in with a passwordless email magic link (D5).
  - AC: A link is single-use and expires within a defined window. Requesting a link does not reveal whether an account exists.
- **FR-HH-02** A user creates a household and becomes its Manager (README section 2).
  - AC: A household has at least one Manager. The creator is assigned the Manager role.
- **FR-HH-03** A Manager invites members by shareable link and invitation code (D6, README section 8 step 6).
  - AC: An invitation can be accepted only by the invited user. Invitations can be revoked and have an expiry.
- **FR-HH-04** Each account belongs to one household in the MVP (D7).
  - AC: Attempting to join a second household is refused with a clear message.
- **FR-HH-05** Any Manager can add or remove members and change their roles within the three fixed roles (D8, D9).
  - AC (proposed): The last Manager of a household cannot be removed or demoted.

### FR-RS: Recurring task engine
- **FR-RS-01** A Manager creates a household task with: name, room or area, assigned worker, frequency, estimated duration, priority (Low, Normal, High), special instructions, and carry-forward setting (README section 4, D12).
  - AC: All fields are validated. A generated-task preview is shown before saving.
- **FR-RS-02** Frequencies: daily, weekly, monthly, yearly, once-off (D10).
  - AC: Each frequency generates occurrences on the correct dates.
- **FR-RS-03** Each task chooses fixed-calendar or relative-to-last-completion scheduling (D11).
  - AC: For relative scheduling, the next occurrence is calculated from the completion date of the last completed occurrence. For fixed scheduling, occurrences fall on the calendar anchor (for example, first Monday of each month).
- **FR-RS-04** Incomplete occurrences are either carried forward to the next working day or expire, per task. Default is expire (D12).
  - AC: Expired occurrences are retained in history with status "Not completed" and appear on the manager dashboard.
- **FR-RS-05** Occurrences are placed on working days and distributed to avoid overloading a worker (D13).
  - AC: Placement considers working hours, estimated duration, existing daily responsibilities, priority, holidays, leave, outstanding tasks and dependencies. A day is never scheduled beyond the worker's available minutes unless the Manager overrides it.
- **FR-RS-06** Task dependencies can be defined, and a dependent task is not scheduled before its prerequisite.
  - AC: The scheduler respects dependency order on the same day or a later day.
- **FR-RS-07** A Manager can edit or deactivate a recurring task. Changes apply to future occurrences only.
  - AC: Completed history is not altered by edits.

### FR-WK: Working days, holidays and absence
- **FR-WK-01** Each worker has a weekly working pattern: working days and available hours per day (D14).
  - AC: The pattern can be overridden for a specific week or a specific month without changing the default pattern.
- **FR-WK-02** The system applies South African public holidays by default (D15, D28).
  - AC: Public holiday dates are loaded for the current and next year and can be viewed by the Manager.
- **FR-WK-03** A Manager records leave and absence dates for a worker (D15).
  - AC: Occurrences falling on leave or absence dates are automatically rescheduled to the next available working day.

### FR-WS: Domestic worker workspace
- **FR-WS-01** The worker sees "today" first: task list grouped by frequency (Daily, Weekly, Monthly, Yearly) plus Special requests with estimated minutes and progress (README section 5).
  - AC: Progress shows completed count and percent, and remaining estimated minutes.
- **FR-WS-02** Tasks are completed with large controls (D16 statuses).
  - AC: The worker can set any of the seven statuses. Each status change is recorded with time and actor.
- **FR-WS-03** When a worker sets Blocked, the app asks what must be bought and why (D17).
  - AC: If the worker confirms, a blackboard item is created, linked to the task, with the worker's reason. If the worker declines, no item is created and the task is marked Blocked.
- **FR-WS-04** When the linked blackboard item is marked purchased, the task returns to Pending and the worker is notified (D18).
  - AC: Notification is delivered per FR-NT rules.
- **FR-WS-05** The worker sees only their own completion history (D32).
- **FR-WS-06** A worker can belong to only one household at a time (D7).

### FR-BB: Household blackboard
- **FR-BB-01** Members add blackboard items with a text description and one of the categories (D19): Groceries, Cleaning supplies, Household supplies, Maintenance, Special requests, Notices, Reminders.
  - AC: Manager can add new categories. Other roles cannot.
- **FR-BB-02** Items show who added them and when (README section 6).
- **FR-BB-03** Items can be marked Completed (outstanding or completed counts shown).
- **FR-BB-04** Any member can mark an item as purchased (D20).
  - AC: Purchased state updates all members' lists in real time when online, and notifies the Manager and household users.
- **FR-BB-05** Purchased items stay purchased even if a conflicting edit arrives offline (D24).
- **FR-BB-06** Items created by blocked tasks are linked to the originating task (FR-WS-03, README section 7).

### FR-NT: Notifications
- **FR-NT-01** Members receive notifications for new blackboard items and blackboard updates (D21).
- **FR-NT-02** Managers and workers receive task notifications: new or rescheduled tasks, tasks reported as Blocked, and tasks returned to Pending after purchase (D21, D18).
- **FR-NT-03** Native push (FCM/APNs) is delivered through the mobile app (D22).
- **FR-NT-04** Managers using the web app receive in-app notices; web push is not sent (D22).
- **FR-NT-05** (proposed) Users can turn off notification categories in their profile.
  - AC: Required safety notices (for example, a worker reassigned) cannot be turned off.

### FR-SU: Setup and templates
- **FR-SU-01** Six-step guided onboarding wizard (D25, README section 8):
  1. Define the household (bedrooms, bathrooms, living areas, kitchens, outdoor areas)
  2. Select household features (pool, garden, pets, dishwasher, washing machine, carpets, and others)
  3. Configure workforce (workers, gardeners, working days and hours)
  4. Generate suggested responsibilities
  5. Customise the routine (remove tasks, adjust frequencies, add instructions)
  6. Invite members
- **FR-SU-02** Responsibility template library mapped to household features (README section 8 table), with add and remove.
- **FR-SU-03** The wizard can be exited and resumed without losing progress.

### FR-DB: Manager overview
- **FR-DB-01** Overview for the current week (D26): tasks completed, tasks outstanding, blocked tasks, and blackboard item count.
- **FR-DB-02** Expired occurrences (FR-RS-04) are shown on the overview.

### FR-OF: Offline behaviour
- **FR-OF-01** Worker can view today's tasks, change status, and add blackboard items without connectivity (D23).
- **FR-OF-02** Blackboard can be viewed offline (D23).
- **FR-OF-03** Manager can create and edit tasks offline (D23).
- **FR-OF-04** Offline changes are queued and synchronised when connectivity returns, with conflict handling per D24.
  - AC: Sync shows pending changes. Conflicts flagged for the Manager appear in the Manager's overview.

### FR-CO: Accessibility, language and region
- **FR-CO-01** Interface in English and isiZulu (D27). Translation review by a Manager is not in the MVP (README section 9).
- **FR-CO-02** Currency ZAR, timezone SAST, dates in South African format.
- **FR-CO-03** Large controls and simple navigation for the worker experience (README section 5).

---

## 5. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Scale | Support a pilot of fewer than 100 households (D29). Design should not preclude growth to the early-market range later. |
| NFR-02 | Availability | Pilot target: single-region deployment in South Africa. Specific SLA to be set at NFR Requirements. |
| NFR-03 | Data residency and privacy | Personal data stored in South Africa and handled to POPIA requirements (D28). |
| NFR-04 | Accessibility | WCAG 2.2 Level AA for web and mobile (D30). |
| NFR-05 | Performance | (proposed) Worker "today" screen loads within 2 seconds on a typical mobile connection; works offline thereafter. |
| NFR-06 | Data consumption | Minimal data usage: sync sends only changed records. |
| NFR-07 | Localisation | English and isiZulu strings externalised so translations can be added (D27). |
| NFR-08 | Security | Enforce Security Baseline rules SECURITY-01 to SECURITY-15 (D33). See section 7. |
| NFR-09 | Testing | Enforce Property-Based Testing rules PBT-01 to PBT-10 (D33). See section 7. |
| NFR-10 | Hosting | Application on a South African Vultr VPS; managed PostgreSQL moved from free to premium later (D4). |
| NFR-11 | Auditability | Critical data changes (task status, blackboard purchase, role changes) are auditable with actor and timestamp (SECURITY-13). |

---

## 6. Out of Scope for MVP (Future Releases)

- Two-week, 3-month and 6-month recurrence presets; custom and as-needed frequencies (D10)
- Multi-household membership for domestic workers (D7)
- Configurable per-user permissions beyond the three roles (D8)
- Voice-enabled blackboard
- Automatic translation and translation review
- AI-generated household routines
- Consumables forecasting
- Special occasion planning
- Advanced maintenance management and maintenance history
- Household instruction manual, photographs and videos
- Billing, subscriptions and premium tiers (D31)
- Web push for the manager web app (D22)

---

## 7. Extension Compliance Summary (Requirements Stage)

### Security Baseline (Full enforcement)
Requirements-stage check: compliant where a requirement states the control; otherwise marked for verification at Application Design or Code Generation. No blocking findings at this stage.

| Rule | Status at Requirements | Rationale / where verified |
|---|---|---|
| SECURITY-01 Encryption at rest and in transit | Requirement stated (NFR-03) | Verified at Infrastructure Design. Free hosted PostgreSQL must meet this rule; check before adoption. |
| SECURITY-02 Access logging on intermediaries | Deferred | Infrastructure Design (VPS reverse proxy) |
| SECURITY-03 Application logging | Deferred | NFR Requirements |
| SECURITY-04 HTTP security headers | Deferred | Web app design (manager web app) |
| SECURITY-05 Input validation | Deferred | Application Design |
| SECURITY-06 Least privilege | Deferred | Infrastructure Design |
| SECURITY-07 Restrictive network config | Deferred | Infrastructure Design |
| SECURITY-08 Application access control | Requirement stated (FR-HH-05, FR-WS-05, D32) | Verified at Application Design |
| SECURITY-09 Hardening | Deferred | Infrastructure Design |
| SECURITY-10 Supply chain | Deferred | NFR Requirements / Code Generation |
| SECURITY-11 Secure design | Requirement stated (FR-NT-05, FR-RS-07 audit) | Verified at Application Design (misuse cases needed) |
| SECURITY-12 Authentication | Requirement stated (FR-HH-01: single-use, expiring links) | Verified at Application Design (rate limiting, sessions) |
| SECURITY-13 Integrity | Requirement stated (NFR-11) | Verified at Application Design |
| SECURITY-14 Alerting and monitoring | Deferred | Infrastructure Design |
| SECURITY-15 Exception handling | Deferred | Code Generation |

### Property-Based Testing (Full enforcement)
Requirements stage: PBT-01 (property identification) is performed in Functional Design. Recurrence engine (FR-RS-02, FR-RS-03), scheduling placement (FR-RS-05), offline sync (FR-OF-04), and blackboard state (FR-BB-05) are identified as candidates for PBT. Framework selection (PBT-09) is deferred to NFR Requirements.

| Rule | Status at Requirements | Rationale |
|---|---|---|
| PBT-01 to PBT-10 | Deferred | Applicable at Functional Design, NFR Requirements, Code Generation and Build and Test. No non-compliance at this stage. |

---

## 8. Open Items Carried Forward

- Acceptance criteria, NFR thresholds and notification rules marked **(proposed)** were drafted by the analyst and have not been confirmed by the user. Review them with the requirements.

- Free PostgreSQL and free email providers: confirm they meet SECURITY-01 and the POPIA requirement (NFR-03) before the pilot.
- Manager web framework (React, Next.js, or other): decide at NFR Requirements.
- Offline sync technology: decide at NFR Requirements.
- Translation review for isiZulu: not confirmed; future release unless decided otherwise.
