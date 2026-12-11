# Execution Plan - Domestic Household Manager (MVP)

## Detailed Analysis Summary

### Transformation Scope
- **Project type**: Greenfield (no existing code). Reverse Engineering not applicable.
- **Scope**: System-wide. Mobile app (worker, member, manager), manager web app, backend API, scheduling engine, notifications, offline sync, database, hosting.

### Change Impact Assessment
- **User-facing changes**: Yes. Three personas, mobile and web interfaces, English and isiZulu, WCAG 2.2 AA.
- **Structural changes**: Yes. New system with separate client applications, a backend, a scheduling engine and a sync layer.
- **Data model changes**: Yes. Households, members and roles, recurring tasks, occurrences, completion history, working patterns, holidays, leave, blackboard items and categories, notifications.
- **API changes**: Yes. New API for both clients, plus sync endpoints.
- **NFR impact**: Yes. Security Baseline (full), Property-Based Testing (full), POPIA data residency, offline operation, low data use.

### Component Relationships
- **Mobile app** (React Native, TypeScript): worker, member and manager screens; local store; sync client; push registration.
- **Manager web app** (React): setup wizard, manager overview, task and working-day configuration, in-app notices.
- **Backend API** (Node.js, TypeScript): authentication, households, membership, recurring task engine, scheduler, blackboard, notifications, sync.
- **Database**: PostgreSQL (free hosted service initially; premium later).
- **Infrastructure**: Vultr Linux VPS in South Africa for the API and web app; free email API; push providers (FCM/APNs).

### Risk Assessment
- **Risk Level**: High
- **Why high**: Offline sync across two clients (conflict handling, D24), a scheduling engine with intelligent distribution (D13), household personal data under POPIA, and a stack choice (free-tier database) that must still meet SECURITY-01.
- **Rollback Complexity**: Moderate (single-region pilot; data migrations need care once households are live)
- **Testing Complexity**: Complex (property-based tests for the recurrence engine and sync, multi-client end-to-end flows, accessibility testing)

---

## Workflow Visualization

```mermaid
flowchart TD
    Start(["User Request"])

    subgraph INCEPTION["INCEPTION PHASE"]
        WD["Workspace Detection - COMPLETED"]
        RE["Reverse Engineering - SKIP"]
        RA["Requirements Analysis - COMPLETED"]
        US["User Stories - COMPLETED"]
        WP["Workflow Planning - COMPLETED"]
        AD["Application Design - EXECUTE"]
        UG["Units Generation - EXECUTE"]
    end

    subgraph CONSTRUCTION["CONSTRUCTION PHASE (per unit)"]
        FD["Functional Design - EXECUTE"]
        NFRA["NFR Requirements - EXECUTE"]
        NFRD["NFR Design - EXECUTE"]
        ID["Infrastructure Design - EXECUTE"]
        CG["Code Generation - EXECUTE"]
        BT["Build and Test - EXECUTE"]
    end

    subgraph OPERATIONS["OPERATIONS PHASE"]
        OPS["Operations - PLACEHOLDER"]
    end

    Start --> WD
    WD --> RA
    RA --> US
    US --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRA
    NFRA --> NFRD
    NFRD --> ID
    ID --> CG
    CG --> BT
    BT -.-> OPS
    BT --> End(["Complete"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style CG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style BT fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style RE fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### Text Alternative
```
INCEPTION
  Workspace Detection ........ COMPLETED
  Reverse Engineering ........ SKIP (greenfield)
  Requirements Analysis ...... COMPLETED
  User Stories ............... COMPLETED
  Workflow Planning .......... COMPLETED
  Application Design ......... EXECUTE
  Units Generation ........... EXECUTE
CONSTRUCTION (per unit)
  Functional Design .......... EXECUTE
  NFR Requirements ........... EXECUTE
  NFR Design ................. EXECUTE
  Infrastructure Design ...... EXECUTE
  Code Generation ............ EXECUTE (always)
  Build and Test ............. EXECUTE (always)
OPERATIONS
  Operations ................. PLACEHOLDER
```

---

## Phases to Execute

### INCEPTION PHASE
- [x] Workspace Detection (COMPLETED)
- [x] Reverse Engineering - SKIP
  - **Rationale**: Greenfield project. No existing code to analyse.
- [x] Requirements Analysis (COMPLETED, approved)
- [x] User Stories (COMPLETED, approved)
- [x] Workflow Planning (COMPLETED - this document)
- [ ] Application Design - EXECUTE
  - **Rationale**: New components (mobile app, web app, API, scheduling engine, sync service, notifications), new service boundaries and component methods need definition. Business rules for recurrence and blocked-task flow must be designed.
- [ ] Units Generation - EXECUTE
  - **Rationale**: The system has several independently buildable parts with different technologies. Proposed decomposition for confirmation at Units Generation: Unit 1 Backend API and domain core; Unit 2 Mobile app; Unit 3 Manager web app. Shared infrastructure is covered in Infrastructure Design.

### CONSTRUCTION PHASE (per unit)
- [ ] Functional Design - EXECUTE
  - **Rationale**: Complex business logic: recurrence engine (fixed vs relative scheduling), intelligent distribution, carry-forward, blocked-task flow, offline conflict rules. PBT-01 requires testable properties to be identified here.
- [ ] NFR Requirements - EXECUTE
  - **Rationale**: Tech stack details still open (web framework, offline storage and sync technology, PostgreSQL client, PBT framework per PBT-09, security tooling). Requirements section 8 lists these as decided at this stage.
- [ ] NFR Design - EXECUTE
  - **Rationale**: Security Baseline requires patterns to be designed in: rate limiting (SECURITY-11), session and link handling (SECURITY-12), logging (SECURITY-03), error handling (SECURITY-15).
- [ ] Infrastructure Design - EXECUTE
  - **Rationale**: Vultr VPS, reverse proxy, free PostgreSQL, free email API, push providers. SECURITY-01 (encryption at rest and in transit) and SECURITY-02 (access logging) must be verified against these services. POPIA data residency (NFR-03) must be confirmed for the free database.
- [ ] Code Generation - EXECUTE (ALWAYS)
  - **Rationale**: Implementation of each unit, with planning and generation parts, plus property-based and example-based tests.
- [ ] Build and Test - EXECUTE (ALWAYS)
  - **Rationale**: Build, unit, integration, end-to-end and accessibility tests, with PBT seed logging (PBT-08).

### OPERATIONS PHASE
- [ ] Operations - PLACEHOLDER
  - **Rationale**: Future deployment and monitoring workflows.

---

## Package Change Sequence
Not applicable (greenfield). Suggested build order for Construction, to be confirmed at Units Generation:
1. Unit 1 Backend API and domain core (other units depend on its API)
2. Unit 3 Manager web app and Unit 2 Mobile app (can proceed in parallel once the API contract exists)

## Estimated Timeline
- **Total stages to execute**: 8 (Application Design, Units Generation, Functional Design, NFR Requirements, NFR Design, Infrastructure Design, Code Generation, Build and Test), repeated per unit for the per-unit stages.
- **Timeline**: Not estimated at this stage (out of scope for AIDLC planning).

## Success Criteria
- **Primary goal**: A pilot-ready MVP for fewer than 100 households, meeting all requirements in requirements.md and the MVP stories in stories.md.
- **Key deliverables**: Mobile app, manager web app, backend API, database schema, infrastructure definition, test suites (example-based and property-based), build and test instructions.
- **Quality gates**:
  - All Security Baseline rules (SECURITY-01 to SECURITY-15) compliant or N/A with rationale at each applicable stage
  - All PBT rules (PBT-01 to PBT-10) compliant or N/A with rationale
  - WCAG 2.2 AA checks passing for the worker screens
  - All MVP acceptance criteria in stories.md covered by tests
