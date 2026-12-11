# Component Dependencies - Domestic Household Manager (MVP)

## Dependency Matrix (backend)

Read as: row depends on column. `X` = direct dependency.

| Component | AUTH | HH | INV | ROUTINE | CAL | SCHED | WORK | BLOCK | BB | NOTIFY | SETUP | OVERVIEW | SYNC | AUDIT | ACCESS | JOBS | PLATFORM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AUTH | | | | | | | | | | | | | | | | | X |
| HH | | | | | | | | | | | | | | X | X | | X |
| INV | | X | | | | | | | | X | | | | X | X | | X |
| ROUTINE | | | | | X | X | | | | X | | | | X | X | | X |
| CAL | | | | | | X | | | | | | | | X | X | | X |
| SCHED | | | | | X | | | | | X | | | | X | | X | X |
| WORK | | | | X | | X | | | | | | | | X | X | | X |
| BLOCK | | | | | | | X | | X | X | | | | X | X | | X |
| BB | | | | | | | | | | X | | | | X | X | | X |
| NOTIFY | | | | | | | | | | | | | | | X | X | X |
| SETUP | | X | X | X | X | | | | | | | | | | X | | X |
| OVERVIEW | | | | | | | | | | | | | X | | X | | X |
| SYNC | | | | X | | | X | | X | | | | | X | X | | X |
| AUDIT | | | | | | | | | | | | | | | | | X |
| ACCESS | | X | | | | | | | | | | | | | | | X |
| JOBS | | | | | | X | | | | X | | | | | | | X |

Rules:
- C-ACCESS and C-PLATFORM are leaves used by all modules; no cycles are allowed between feature modules.
- C-SCHED depends on C-CAL (holidays, leave) and C-ROUTINE (definitions) but not the reverse.
- C-NOTIFY does not depend on feature modules; features call it with events.

## Communication Patterns

| From | To | Pattern | Reason |
|---|---|---|---|
| Mobile and web clients | API (api container) | Synchronous HTTPS JSON (REST) | Clarification and plan Q2 A |
| API | Worker (worker container) | Redis queue (enqueue from API, consume in worker) | Clarification 3 B |
| Worker | API database | Shared PostgreSQL, through the same modules | Modular monolith |
| Mobile sync client | API sync endpoints | Outbox push and cursor pull | Clarification 4 B |
| Worker | FCM / APNs | HTTPS to provider | FR-NT-03 |
| Worker | Email API | HTTPS to provider | Q3 E (sign-in links, invitations) |
| Reverse proxy | API and static web files | HTTP reverse proxy | Plan Q8 A |

## Data Flow

```mermaid
flowchart LR
    Mobile["Mobile app"]
    Web["Manager web app"]
    Proxy["Reverse proxy"]
    Api["API container"]
    Worker["Worker container"]
    Redis["Redis queue"]
    Db["PostgreSQL"]
    Push["FCM and APNs"]
    Mail["Email API"]

    Mobile --> Proxy
    Web --> Proxy
    Proxy --> Api
    Proxy --> Web
    Api --> Db
    Api --> Redis
    Redis --> Worker
    Worker --> Db
    Worker --> Push
    Worker --> Mail
    Api --> Mail
```

Text alternative:
```
Mobile app ----> Reverse proxy ----> API container ----> PostgreSQL
Manager web ---> Reverse proxy ----> API container ----> Redis queue ----> Worker container ----> PostgreSQL
                       |                                                          |
                       +----> static web files                                    +----> FCM / APNs and email
```

## Key Data Flows

1. **Task creation**: Manager client -> API (C-ROUTINE) -> Scheduler (C-SCHED) -> PostgreSQL -> Notifications (queued) -> Worker dispatch.
2. **Nightly roll-forward**: Worker scheduled job -> C-SCHED for each household -> PostgreSQL.
3. **Blocked task**: Worker client -> API (C-WORK, C-BLOCK, C-BB) -> PostgreSQL -> notification queued.
4. **Offline sync**: Mobile outbox -> API sync push (C-SYNC) -> change log in PostgreSQL -> other clients pull on next sync.
5. **Sign-in**: Client -> API (C-AUTH) -> email API (link) -> client redeems link -> tokens (web cookies, mobile secure storage).
