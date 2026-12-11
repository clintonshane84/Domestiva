# Components - Domestic Household Manager (MVP)

**Architecture** (Clarification 1 A): modular monolith. One backend codebase, deployed as two containers from the same image: `api` (HTTP) and `worker` (background jobs). Plus `redis` (queue, Clarification 3 B), a reverse proxy, and PostgreSQL (free hosted service initially).
**Clients**: React Native mobile app (worker, member, manager screens); React manager web app.

Component IDs are used in component-methods.md, services.md and component-dependency.md.

---

## Backend Modules (modular monolith)

### C-AUTH Authentication
- **Purpose**: Magic-link sign-in, token issuing and refresh, session revocation.
- **Responsibilities**: Issue single-use, expiring magic links (FR-HH-01); issue access and refresh tokens (SECURITY-12); revoke sessions on logout; rate-limit sign-in requests.
- **Requirements**: FR-HH-01, SECURITY-12, SECURITY-11 (rate limiting).

### C-HH Household and Membership
- **Purpose**: Households, memberships and roles.
- **Responsibilities**: Create households; assign the three fixed roles (FR-HH-02, D8); enforce one household per account (FR-HH-04, D7); enforce at least one Manager (proposed, US-06).
- **Requirements**: FR-HH-02, FR-HH-04, FR-HH-05, D7, D8, D9.

### C-INV Invitations
- **Purpose**: Shareable invitation links and codes.
- **Responsibilities**: Create, expire, revoke and accept invitations (FR-HH-03, D6).
- **Requirements**: FR-HH-03, D6.

### C-ROUTINE Recurring Task Definitions
- **Purpose**: Task definitions and their recurrence rules.
- **Responsibilities**: Store task definitions; validate frequency presets (D10); store scheduling basis (D11) and carry-forward setting (D12); store dependencies (FR-RS-06); apply edits to future occurrences only (FR-RS-07).
- **Requirements**: FR-RS-01 to FR-RS-04, FR-RS-06, FR-RS-07.

### C-CAL Calendar and Working Patterns
- **Purpose**: Working days, hours, overrides, public holidays, leave.
- **Responsibilities**: Weekly pattern per worker with week and month overrides (D14); South African public holidays (D15, D28); leave and absence dates (FR-WK-03).
- **Requirements**: FR-WK-01 to FR-WK-03.

### C-SCHED Scheduler
- **Purpose**: Places occurrences on working days.
- **Responsibilities**: Maintain a rolling 8-week horizon of stored occurrences and placements (Clarification 2 A); distribute occurrences across working days within available minutes, priority and dependencies (FR-RS-05, D13); recalculate on change; move occurrences affected by leave or holidays (FR-WK-03); roll the horizon forward nightly.
- **Requirements**: FR-RS-02, FR-RS-03, FR-RS-05, FR-WK-03, D13.

### C-WORK Worker Workspace
- **Purpose**: The worker's "today" view and status changes.
- **Responsibilities**: Return today's occurrences grouped by frequency with progress (FR-WS-01); record the seven statuses with time and actor (FR-WS-02, D16); return the worker's own history only (FR-WS-05).
- **Requirements**: FR-WS-01, FR-WS-02, FR-WS-05, D16, D32.

### C-BLOCK Blocked-Task Workflow
- **Purpose**: Turns a blocked task into a blackboard item and returns the task when the item is bought.
- **Responsibilities**: Ask for the reason and create the linked item only on confirmation (FR-WS-03, Clarification 7 B); reopen the task to Pending on purchase (FR-WS-04, Clarification 8 A).
- **Requirements**: FR-WS-03, FR-WS-04, FR-BB-06.

### C-BB Blackboard
- **Purpose**: Shared household list.
- **Responsibilities**: Items and categories (FR-BB-01, D19); manager-only category creation; completion and purchase state (FR-BB-03, FR-BB-04); keep purchased items purchased (FR-BB-05, D24).
- **Requirements**: FR-BB-01 to FR-BB-06, D19, D20, D24.

### C-NOTIFY Notifications
- **Purpose**: Creates and delivers notifications.
- **Responsibilities**: Write one notification record per recipient (FR-NT-01, FR-NT-02); dispatch native push to mobile via FCM/APNs (FR-NT-03); store in-app notices for web users with no push (FR-NT-04, Clarification 16 A); respect optional categories but never switch off safety notices (FR-NT-05, proposed).
- **Requirements**: FR-NT-01 to FR-NT-05, D21, D22.

### C-SETUP Setup Wizard and Templates
- **Purpose**: Six-step onboarding and the responsibility template library.
- **Responsibilities**: Store wizard progress for resume (FR-SU-03); suggest templates from household features (FR-SU-02); generate suggested responsibilities (FR-SU-01).
- **Requirements**: FR-SU-01 to FR-SU-03, D25.

### C-OVERVIEW Manager Overview
- **Purpose**: Weekly figures for managers.
- **Responsibilities**: Completed, outstanding and blocked counts and blackboard item count (FR-DB-01); list expired occurrences (FR-DB-02); list sync conflicts awaiting decision (FR-OF-04).
- **Requirements**: FR-DB-01, FR-DB-02, FR-OF-04, D26.

### C-SYNC Sync Service
- **Purpose**: Server side of offline synchronisation.
- **Responsibilities**: Maintain an ordered change log per household (Clarification 4 B); accept client outboxes; apply rules: last-write-wins for simple fields, purchase state merged, other conflicts stored for the Manager (D24); return changes since a client's sync cursor.
- **Requirements**: FR-OF-01 to FR-OF-04, NFR-06, D23, D24.

### C-AUDIT Audit Trail
- **Purpose**: Records who changed what and when.
- **Responsibilities**: Record task status changes, blackboard purchase, role changes and occurrence moves with actor, timestamp and before and after values (NFR-11, SECURITY-13).
- **Requirements**: NFR-11, SECURITY-13, SECURITY-14.

### C-ACCESS Access Control
- **Purpose**: One place that decides what a caller may see or change.
- **Responsibilities**: Check the caller's membership and role for every household-scoped request (SECURITY-08, D9); check object ownership for worker history (D32); enforce household ID scoping at the data-access layer (Plan Q10 A).
- **Requirements**: SECURITY-08, D8, D9, D32, FR-WS-05.

### C-JOBS Job Runner
- **Purpose**: Runs background work on the `worker` container using the Redis queue.
- **Responsibilities**: Nightly horizon roll-forward (C-SCHED); notification dispatch (C-NOTIFY); retry and dead-letter handling.
- **Requirements**: Clarification 3 B, NFR-01.

### C-PLATFORM Platform Utilities
- **Purpose**: Cross-cutting concerns used by all modules.
- **Responsibilities**: Structured logging with correlation IDs (SECURITY-03); input validation (SECURITY-05); global error handler that returns generic messages (SECURITY-15); security headers (SECURITY-04); rate limiting (SECURITY-11).
- **Requirements**: SECURITY-03, SECURITY-04, SECURITY-05, SECURITY-11, SECURITY-15.

---

## Mobile App Components (React Native, TypeScript)

### C-M-SHELL Mobile Shell
- **Purpose**: Navigation, role-based screens and language selection.
- **Responsibilities**: Show worker, member or manager screens by role (FR-WS, FR-BB); English and isiZulu strings (FR-CO-01).
- **Requirements**: FR-CO-01, FR-CO-03, NFR-07.

### C-M-WORKER Worker Screens
- **Purpose**: Today's list, status controls, blocked-task prompt, history, blackboard.
- **Requirements**: FR-WS-01 to FR-WS-05, FR-BB-01, FR-BB-03.

### C-M-MANAGER Manager Mobile Screens
- **Purpose**: Task editing, working days, member management, overview on the phone.
- **Requirements**: FR-RS-01, FR-WK-01, FR-HH-05, FR-DB-01.

### C-M-LOCAL Local Store
- **Purpose**: Offline data for today's occurrences, blackboard and manager configuration.
- **Responsibilities**: Keep the last synchronised state; hold the outbox of pending changes; store tokens in device secure storage (Clarification 5 A).
- **Requirements**: FR-OF-01 to FR-OF-03, SECURITY-12.

### C-M-SYNC Sync Client
- **Purpose**: Client side of synchronisation.
- **Responsibilities**: Push the outbox; pull changes since the sync cursor; show pending counts and flagged conflicts.
- **Requirements**: FR-OF-04, NFR-06.

### C-M-PUSH Push Registration
- **Purpose**: Registers the device for FCM/APNs and routes notification taps.
- **Requirements**: FR-NT-03.

---

## Manager Web App Components (React, TypeScript)

### C-W-SHELL Web Shell
- **Purpose**: Layout, navigation and in-app notices.
- **Responsibilities**: Show in-app notices instead of push (FR-NT-04); sign-in state via cookies (Clarification 5 A).
- **Requirements**: FR-NT-04, SECURITY-04.

### C-W-SETUP Setup Wizard UI
- **Requirements**: FR-SU-01 to FR-SU-03.

### C-W-OVERVIEW Overview UI
- **Requirements**: FR-DB-01, FR-DB-02, FR-OF-04.

### C-W-ROUTINE Routine and Working-Day Editor
- **Requirements**: FR-RS-01 to FR-RS-07, FR-WK-01 to FR-WK-03.

### C-W-BB Blackboard and Member Management UI
- **Requirements**: FR-BB-01 to FR-BB-04, FR-HH-03, FR-HH-05.
