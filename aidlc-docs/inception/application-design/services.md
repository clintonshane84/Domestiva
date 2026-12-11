# Services - Domestic Household Manager (MVP)

Services orchestrate components. Within the modular monolith they are in-process; the worker container runs the scheduled and asynchronous parts.

---

## S-ROUTINE: Routine Service
- **Purpose**: Creates or changes a recurring task and makes sure its occurrences exist.
- **Orchestrates**: C-ROUTINE, C-CAL, C-SCHED, C-AUDIT, C-NOTIFY, C-ACCESS.
- **Flow (create or change task)**:
  1. C-ACCESS checks the actor is Manager of the household.
  2. C-ROUTINE validates and stores the definition (or patch for future occurrences only).
  3. C-SCHED recalculates occurrences and placements for the 8-week horizon.
  4. C-AUDIT records the change.
  5. C-NOTIFY tells the worker when a task is new or rescheduled (FR-NT-02).

## S-BLOCKED: Blocked-Task Service
- **Purpose**: Blocked task to blackboard item and back.
- **Orchestrates**: C-BLOCK, C-WORK, C-BB, C-NOTIFY, C-AUDIT.
- **Flow (blocked)**:
  1. C-WORK sets the occurrence to Blocked with the worker's actor ID.
  2. If the worker confirmed the purchase prompt, C-BB creates the item linked to the occurrence.
  3. C-NOTIFY notifies the Manager (FR-NT-02).
- **Flow (purchase)**:
  1. C-BB marks the item purchased (merged state, D24).
  2. C-BLOCK reopens the linked occurrence to Pending.
  3. C-NOTIFY tells the worker (US-20).

## S-SYNC: Sync Service
- **Purpose**: Offline changes are applied and conflicts are handled.
- **Orchestrates**: C-SYNC, C-ROUTINE, C-BB, C-WORK, C-AUDIT, C-ACCESS.
- **Flow (push)**:
  1. C-ACCESS checks each change's entity belongs to the caller's household.
  2. Changes are applied in the order received for the device.
  3. Simple fields: last write wins. Blackboard purchase: merged (grow-only, CRDT). Other conflicts: stored as SyncConflict for the Manager (D24).
  4. C-AUDIT records each applied change.
- **Flow (pull)**: returns the change log entries after the caller's cursor, limited to the caller's household.

## S-NOTIFY: Notification Service
- **Purpose**: Creates and delivers notifications.
- **Orchestrates**: C-NOTIFY, C-JOBS.
- **Flow**: a domain event produces one notification record per recipient. C-JOBS dispatches push for mobile recipients. Web recipients receive an in-app notice only (Clarification 16 A).

## S-SCHEDULE-JOB: Nightly Horizon Job
- **Purpose**: Keeps the 8-week horizon filled and handles overnight changes.
- **Runs on**: `worker` container, scheduled by C-JOBS.
- **Flow**: for each household, C-SCHED rolls the horizon forward, places new occurrences and moves any occurrence that falls on leave or a holiday (FR-WK-03). Failed households are retried and logged; they do not block other households.

## S-SETUP: Onboarding Service
- **Purpose**: Guided six-step setup.
- **Orchestrates**: C-SETUP, C-HH, C-INV, C-ROUTINE, C-CAL.
- **Flow**: each step saves progress (resume, FR-SU-03). Step 4 suggests responsibilities; step 5 creates the accepted ones through S-ROUTINE; step 6 creates invitations through C-INV.

## S-AUTH: Authentication Service
- **Purpose**: Sign-in and sessions.
- **Orchestrates**: C-AUTH, C-PLATFORM (rate limiting, logging).
- **Flow**: request link (rate limited, same response for all emails), redeem once, issue tokens; refresh rotates tokens; logout revokes the session.

---

## Cross-Cutting Service Rules
- **Deny by default**: every service call starts with C-ACCESS (SECURITY-08).
- **Fail closed**: an error in a service stops the operation and returns a generic error (SECURITY-15).
- **Audit**: every write that changes task, blackboard, role or occurrence data calls C-AUDIT (SECURITY-13).
- **Transactions**: a service's database writes run in one transaction where they must stay consistent (for example, Blocked status and the linked blackboard item).
