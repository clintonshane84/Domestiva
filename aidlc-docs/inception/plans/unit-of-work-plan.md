# Unit of Work Plan - Domestic Household Manager (MVP)

**Inputs**: application-design/application-design.md (approved), components.md, services.md, requirements.md, stories.md
**Outputs** (after answers): aidlc-docs/inception/application-design/unit-of-work.md, unit-of-work-dependency.md, unit-of-work-story-map.md

---

## Plan Checklist

- [x] Step 1: Create unit of work plan (this document)
- [x] Step 2: Include mandatory unit artifacts (listed below)
- [x] Step 3: Generate context-appropriate questions (below)
- [ ] Step 4: User answers all [Answer]: tags
- [ ] Step 5: Analyse answers for ambiguity; add follow-ups if needed
- [ ] Step 6: Generate unit-of-work.md (includes code organisation strategy)
- [ ] Step 7: Generate unit-of-work-dependency.md
- [ ] Step 8: Generate unit-of-work-story-map.md (every story assigned)
- [ ] Step 9: Validate unit boundaries and that every story is assigned
- [ ] Step 10: Obtain explicit approval

## Proposed Starting Point (from Application Design section 7)
1. Unit 1 - Backend (modular monolith: all backend modules, worker container, database schema)
2. Unit 2 - Mobile app (React Native)
3. Unit 3 - Manager web app (React)

---

## Questions

Please answer each question by filling in the letter after the `[Answer]:` tag. If none fit, choose the last option (Other) and describe your preference.

## Question 1 - Number of units
How should the system be divided?

A) Three units as proposed: Backend, Mobile app, Manager web app
B) Two units: Backend, and a single client app that covers both mobile and web
C) Four units: API, background worker (scheduler and notifications), Mobile app, Manager web app
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 2 - Code organisation (greenfield)
How should the code be organised?

A) Monorepo with one workspace folder per unit (for example, services/api, apps/mobile, apps/web) and a shared package for common types
B) Separate repositories per unit
C) Single application folder with no separate units in the file structure
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 3 - Shared code between units
How should types and validation rules be shared between the backend and the clients?

A) A shared TypeScript package with the domain types, validation schemas and API contract types, used by all units
B) An OpenAPI contract, with clients generated from it
C) Each unit keeps its own copies, aligned by the API documentation
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 4 - Build order
In what order should the units be built?

A) Backend first; then mobile and web in parallel once the API contract is stable
B) Backend and mobile first; web after
C) Mobile first with a mock backend, then backend, then web
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 5 - Manager features on mobile and web
The Manager uses both the mobile app and the web app (Clarification 6 A). Which surface owns each manager feature?

A) Both surfaces support all manager features (more build effort, consistent experience)
B) Web owns setup, routine editing, working days and the weekly overview; mobile owns status checks, blackboard and member view
C) Web owns all manager features; mobile manager screens are limited to viewing the overview
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 6 - Story ownership across units
Most stories cross units (for example, US-19 needs the API, the worker app screen and the blackboard). How should stories be assigned?

A) Each story has one primary unit that owns its acceptance tests; other units are listed as dependencies
B) Stories are split per unit (for example, "US-19 backend" and "US-19 mobile")
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 7 - Team and ownership
Who will build the units?

A) One developer (you) with AI-assisted generation; units are built in sequence
B) Several developers, each owning one unit
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 8 - Background worker placement
The worker container runs the nightly horizon job and notification dispatch from the same codebase as the API (Clarification 1 A). Where should that code live?

A) Inside Unit 1 (Backend), built as a second container image
B) As a separate unit, with its own build and deployment
C) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Mandatory Artifacts (generated after approval)
- unit-of-work.md: unit definitions, responsibilities, code organisation strategy
- unit-of-work-dependency.md: dependency matrix and build sequence
- unit-of-work-story-map.md: every story mapped to a primary unit and dependent units
