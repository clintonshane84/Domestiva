# Personas - Domestic Household Manager (MVP)

Source: requirements.md section 3 (capabilities), README sections 2, 3, 5 and 6. Role names only, per the approved plan (Q7 B).

---

## Persona 1: Manager

**Role in the household**: Owns the household account. Sets up the routine, invites members, configures tasks and working days, and oversees what gets done.

**Goals**
- Have the household run on its routine without repeating instructions.
- See at a glance what is done, outstanding, blocked or running low.
- Keep the worker's workload reasonable.

**Frustrations**
- Repeatedly telling the worker the same things.
- Not remembering when something was last cleaned or serviced.
- Being told about supplies only after they have run out.

**Technology and access**
- Uses a smartphone for day-to-day work and a laptop or desktop browser for setup and the weekly overview.
- Comfortable with forms, but wants setup to be guided.
- Works in English; may read isiZulu.

**Capabilities (MVP)**: configure recurring tasks, assign responsibilities, view and complete tasks, view all completion history, report task difficulties, add and view blackboard items, manage household members, configure working days, add blackboard categories.

**Typical week walkthrough**
- **Sunday evening**: opens the manager overview on the web app. Sees last week's completions, two outstanding tasks and one blocked task. Checks the blackboard for groceries.
- **Monday morning**: reviews the week's scheduled workload. Moves a deep-clean task to Thursday because the worker has leave on Wednesday.
- **Midweek**: receives a push notification that a task was reported as blocked because the bathroom cleaner ran out. Opens the blackboard item to see the worker's reason.
- **Friday**: adds a new special request for the guest room on the blackboard and marks an item as purchased after shopping.

---

## Persona 2: Domestic worker

**Role in the household**: Receives and completes the responsibilities assigned to them, on working days. Works through the mobile app, often without reliable data coverage.

**Goals**
- Know exactly what to do today, without working out what is due.
- Finish the day's work and see clear progress.
- Report problems (for example, no cleaner) quickly, without writing a long message.

**Frustrations**
- Forgetting infrequent tasks.
- Not knowing what to prioritise.
- Having to ask for supplies in person or over messages.

**Technology and access**
- Uses a smartphone (mobile app only). Often in areas with patchy connectivity.
- Prefers large buttons and very little navigation.
- May prefer isiZulu for instructions; interface available in English and isiZulu (D27).

**Capabilities (MVP)**: view assigned tasks, complete tasks, report difficulties with a reason, add blackboard items, view blackboard, view own completion history.

**Typical week walkthrough**
- **Monday, start of day**: opens the app with no connection. "Today" shows 7 tasks in order, with estimated minutes. Makes the beds and marks the first task done.
- **Monday, midday**: reaches the bathroom task and marks it Blocked. The app asks what must be bought and why. The worker enters "cleaner finished" and confirms. A blackboard item is created.
- **Monday, evening**: reconnects. Changes sync and the app shows one pending change waiting to upload.
- **Wednesday**: sees a weekly task rescheduled because the household has a public holiday. Completes two tasks and marks one as Partially completed.
- **Friday**: opens "My history" and sees only her own completed work.

---

## Persona 3: Household member

**Role in the household**: Lives in the household and uses the shared blackboard. Has no task assignments and no configuration rights.

**Goals**
- Let the household know when something is needed, quickly.
- See what has already been bought so nobody buys it twice.
- Not have to learn a complicated system.

**Frustrations**
- Forgetting to write down that milk has run out.
- Finding out the item is already on the list only after they have bought it.

**Technology and access**
- Uses a smartphone (mobile app). Less frequent user; opens the app when they need something.
- Works in English or isiZulu.

**Capabilities (MVP)**: add blackboard items, view the blackboard, mark items completed or purchased, receive blackboard notifications.

**Typical week walkthrough**
- **Tuesday**: runs out of washing powder. Opens the blackboard, selects "Cleaning supplies" and adds "Washing powder finished". Done in under 30 seconds.
- **Wednesday**: receives a notification that the item was marked purchased by the worker. Stops planning to buy it.
- **Saturday**: adds "Guests arriving Saturday" under Notices. Other members receive a notification.

---

## Persona-to-Story Coverage

The full mapping of stories to personas is in `stories.md`, section "Persona Map".
