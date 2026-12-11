# Application Design Clarification Questions

Your application design plan answers are recorded. Five answers need clarification before I can generate the design artifacts. Please fill in the `[Answer]:` tags.

---

## Clarification 1 - Architecture style (Plan Q1 B: microservices)
You chose microservices. The pilot is fewer than 100 households, and you plan to run a Docker container on a single Linux VM.

A) Modular monolith: one deployable API with separate domain modules, run as one Docker container
B) Microservices as chosen, run as several containers on the same VM
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 2 - Occurrence storage vs scheduling (Plan Q3 B vs Q4 A)
Q3 chose calculating occurrences on demand, with nothing stored ahead. Q4 chose a nightly job that rolls a stored horizon forward. Intelligent distribution (FR-RS-05) needs stored placements so that no day is overloaded, and offline work (FR-OF-01) needs the worker's tasks on the device.

A) Store occurrences and placements for a rolling horizon (for example, 8 weeks ahead). Recalculate on change, with a nightly roll-forward job
B) Store placements only for the current and next week; older and further dates are calculated on demand
C) Calculate on demand, with no stored placements (intelligent distribution would then be recalculated each time)
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 3 - Background jobs (Plan Q5)
Your answer was "scheduling (going to run docker container in linux vm, just for pilot)". This does not pick one of the options.

A) Scheduled jobs and a job table in PostgreSQL, with no extra service (the scheduler runs as a container alongside the API)
B) A dedicated queue service (for example, Redis with a job library) as an extra container
C) Other (please describe after [Answer]: tag below)

[Answer]: B

## Clarification 4 - Offline sync conflicts (Plan Q6 B vs requirement D24)
You chose CRDTs for every synchronised record. CRDTs merge changes automatically. D24 requires simple fields to use last write wins, purchased items to stay purchased, and other conflicts to be flagged for the Manager to resolve (Clarification 9 A).

A) Outbox and ordered change log (sync cursor); conflict rules as D24, with unresolved conflicts stored and flagged to the Manager
B) CRDTs for the blackboard only (purchase state merges automatically); outbox and flagged conflicts for tasks and working patterns
C) CRDTs for every record, as chosen; conflicts are merged automatically and not flagged (this changes D24)
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Clarification 5 - Web session storage (Plan Q7 A vs SECURITY-12)
SECURITY-12 requires session cookies with Secure, HttpOnly and SameSite attributes. Q7 A uses JWTs for both mobile and web, without saying where the web app keeps its token.

A) Web: access and refresh tokens kept in Secure, HttpOnly, SameSite cookies. Mobile: tokens kept in the device's secure storage
B) Web: short-lived access token in memory, refresh token in a Secure, HttpOnly, SameSite cookie. Mobile: device secure storage
C) Other (please describe after [Answer]: tag below)

[Answer]:  A
