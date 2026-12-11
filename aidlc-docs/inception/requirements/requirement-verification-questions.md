# Requirements Verification Questions

**Project**: Domestic Household Manager (greenfield)
**Source**: README.md (concept document). Many features are described as "could" or "potentially". Section 12 (Recommended MVP scope) is treated as the authoritative MVP boundary unless you say otherwise.

Please answer each question by filling in the letter after the `[Answer]:` tag. If none of the options fit, choose the last option (Other) and describe your preference after the tag. Let me know when you are done.

---

## Question 1
What client platform should the MVP target first?

A) Mobile-first responsive web app (PWA), installable on phones
B) Native mobile apps (Android and iOS)
C) Cross-platform mobile framework (Flutter or React Native)
D) Web app plus native mobile apps in the MVP
E) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 2
Which technology stack should be used?

A) TypeScript end-to-end (Node.js backend, React or Next.js frontend)
B) Python (FastAPI or Django backend, web frontend)
C) Java or Kotlin (Spring Boot backend)
D) Dart / Flutter end-to-end
E) No preference - choose the most suitable stack and justify it in NFR Requirements
F) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 3
Where should the MVP be hosted and which backend services should be used?

A) Managed backend-as-a-service (e.g. Firebase or Supabase)
B) Cloud provider with self-managed services (AWS, Azure or GCP)
C) Self-hosted on own servers or a VPS
D) No decision yet - recommend one during Infrastructure Design
E) Other (please describe after [Answer]: tag below)

[Answer]: E, Vultr.com, SA Based VPC servers, which is linux vm machine. I will host postgresql server seperately on a free offering to get the service running and off the ground for starters. Later I will add a dedicated premium postgresql service. Email will be sent by a free offering to use email API.

## Question 4
Which authentication method should users use to sign in?

A) Email and password
B) Phone number with one-time PIN (OTP)
C) Passwordless email magic link
D) Social login (Google, Apple)
E) Combination of phone OTP and email (please describe which is primary after [Answer]: tag below)
F) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 5
How should household invitations be delivered (README section 12 requires invitations in the MVP)?

A) Shareable invitation link sent by SMS or WhatsApp
B) Email invitation with a link
C) Invitation code entered inside the app
D) Combination of link and invitation code
E) Other (please describe after [Answer]: tag below)

[Answer]: D

## Question 6
Should one user account be able to belong to multiple households with different roles in each (README section 3)?

A) Yes, in the MVP
B) No - one household per account in the MVP, multi-household is a future release
C) Yes, but the domestic worker persona only in the MVP
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 7
Which permission model should the MVP use?

A) Three fixed roles only (Manager, Domestic worker, Household member) as per the README persona table
B) Three fixed roles, where a single user can hold more than one role within a household
C) Configurable per-user permissions in the MVP
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 8
Can a household have more than one Manager?

A) Yes - any Manager can invite and manage members, configure tasks and working days
B) Yes, but only the original creator can manage members
C) No - exactly one Manager per household
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 9
Which recurrence types must the MVP support (README section 4 frequency table)?

A) All frequencies in the table: daily, weekly, every two weeks, monthly, every 3 months, every 6 months, yearly, custom, once-off, as needed
B) All fixed-interval frequencies plus once-off and as-needed, but custom only as "every chosen weekday"
C) Daily, weekly, monthly, yearly and once-off only (presets), custom and as-needed deferred
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 10
How should the manager choose the scheduling basis for a recurring task (README section 4)?

A) Per task: fixed calendar scheduling OR relative to last completed occurrence, selectable when the task is created
B) Fixed calendar scheduling only in the MVP
C) Relative-to-last-completion scheduling only in the MVP
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 11
What should happen to an incomplete occurrence at the end of its period?

A) Configurable per task: carry forward to the next working day, or expire
B) Always carry forward to the next working day
C) Always expire, and the manager is shown it on the dashboard
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 12
How intelligent should task placement be in the MVP? (README section 4 "Intelligent scheduling"; README section 12 lists "Intelligent workload balancing" as a future release.)

A) Basic: place each due task on its due day (or next working day), no redistribution
B) Basic plus capacity check: move tasks to another working day only when the worker's estimated daily minutes would be exceeded
C) Full intelligent distribution as described in the README (holidays, leave, dependencies, priorities)
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 13
How should working days and hours be configured?

A) Per weekday: working days and start and end time, per worker
B) Per weekday: working days and daily available minutes, per worker
C) A single weekly pattern (e.g. Mon-Fri, 8 hours) per household
D) Other (please describe after [Answer]: tag below)

[Answer]: D,  single weekyl pattern but with the ability customize a week or a month

## Question 14
Which public holiday and leave handling should the MVP include (README section 4 and 9)?

A) Public holidays for one country (please name it after [Answer]: tag below) plus manual leave/absence dates entered by the manager
B) Manual leave and absence dates only, no public holidays
C) Public holidays and leave, plus automatic rescheduling of tasks
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 15
Which task completion statuses should the MVP support (README section 5)?

A) All seven: Pending, In progress, Completed, Blocked, Partially completed, Not required today, Rescheduled
B) Pending, In progress, Completed, Blocked, Partially completed
C) Pending, Completed, Blocked only
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 16
When a worker marks a task as Blocked, what should happen to the blackboard (README section 5 and 7)?

A) Automatically create a blackboard item, and automatically return the task to Pending when the item is marked purchased
B) Automatically create a blackboard item; the manager manually reschedules the task when the item is purchased
C) Worker chooses whether to create a blackboard item when blocking a task
D) Other (please describe after [Answer]: tag below)

[Answer]: D, ask the domestic user if there is something that needs to be bought which is blocking the task and ask for a reason to be supplied with it. blackboard is to let the household know what must be bought and what is running low.

## Question 17
Which blackboard categories should the MVP include (README section 6)?

A) All seven: Groceries, Cleaning supplies, Household supplies, Maintenance, Special requests, Notices, Reminders
B) Groceries, Cleaning supplies, Household supplies and Maintenance only
C) Free-form items with no categories
D) Other (please describe after [Answer]: tag below)

[Answer]: D, All seven with ability to add new categories for the manager only

## Question 18
Should blackboard items support "Mark as purchased" with notification to other members?

A) Yes - marking purchased updates all members' lists in real time (or on next sync)
B) Yes - but only the item is marked, no other member notification in the MVP
C) No purchase tracking in the MVP
D) Other (please describe after [Answer]: tag below)

[Answer]: D, marking purchased updates all members lists in real time and must notify the manager and household users.

## Question 19
Which push notifications must the MVP send (README section 12 requires push notifications)?

A) Worker: daily task list ready and new/rescheduled tasks; Manager: blocked tasks and new blackboard items
B) Worker only: daily task list and rescheduled tasks
C) All members: new blackboard items and blackboard updates, plus manager and worker task notifications
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 20
How should push notifications be delivered on the web and mobile platforms?

A) Web push through the PWA plus native push (FCM/APNs) if native apps are built
B) Native push only (requires native apps)
C) Web push only (PWA)
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 21
What level of offline functionality is required in the MVP (README section 12: "Offline task completion")?

A) Worker can view today's tasks, complete tasks and add blackboard items offline; changes sync when online
B) As A, plus the blackboard can be viewed offline
C) As B, plus manager configuration (create or edit tasks) works offline
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 22
How should conflicting offline edits be resolved?

A) Last write wins
B) Field-level merge; manager decides on unresolved conflicts
C) Changes are queued as events and applied in order; no conflicts are expected because each change is a discrete action
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 23
Which setup wizard scope belongs in the MVP (README section 8 and section 12 "Basic responsibility templates")?

A) Full six-step guided wizard with suggested responsibilities
B) Basic responsibility template library with add/remove, without the guided wizard
C) Simple manual creation of tasks with a template picker only
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 24
Which manager dashboard items belong in the MVP (README section 10)? The dashboard is not in the MVP table.

A) Simple overview: tasks completed/outstanding this week, blocked tasks, blackboard item count
B) Overview plus the weekly workload chart with overallocation warning
C) No dashboard in the MVP
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 25
What languages should the MVP user interface support?

A) English only
B) English and Afrikaans
C) English and one or more of isiZulu, isiXhosa, Sesotho (please name them after [Answer]: tag below)
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 26
Which region and data-protection rules should the MVP target?

A) South Africa (ZAR, SAST, South African public holidays, POPIA compliance)
B) Another single country (please name it and the applicable data-protection law after [Answer]: tag below)
C) Multiple countries from launch (please describe after [Answer]: tag below)
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 27
What scale should the MVP be designed for at launch?

A) Pilot: fewer than 100 households
B) Early market: 100 to 10,000 households
C) Large scale: more than 10,000 households
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 28
Should accessibility be a formal requirement?

A) Yes - WCAG 2.2 Level AA
B) Yes - WCAG 2.1 Level AA
C) Best-practice only (large controls, readable contrast), no formal conformance target
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 29
Should billing or subscriptions be implemented in the MVP? (README section 13 says no pricing decisions are needed yet.)

A) No - the MVP is free only, billing is a future release
B) Yes - free and premium household tiers in the MVP
C) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 30
Should the manager dashboard and worker view show the worker's own completion history only, or can workers see household-wide history?

A) Workers see only their own completed tasks (README section 3: "Own")
B) Workers see own history plus household-wide blackboard and task status
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Extension Opt-In Questions

## Question: Security Extensions
Should security extension rules be enforced for this project?

A) Yes — enforce all SECURITY rules as blocking constraints (recommended for production-grade applications)
B) No — skip all SECURITY rules (suitable for PoCs, prototypes, and experimental projects)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question: Property-Based Testing Extension
Should property-based testing (PBT) rules be enforced for this project?

A) Yes — enforce all PBT rules as blocking constraints (recommended for projects with business logic, data transformations, serialization, or stateful components)
B) Partial — enforce PBT rules only for pure functions and serialization round-trips (suitable for projects with limited algorithmic complexity)
C) No — skip all PBT rules (suitable for simple CRUD applications, UI-only projects, or thin integration layers with no significant business logic)
X) Other (please describe after [Answer]: tag below)

[Answer]: A
