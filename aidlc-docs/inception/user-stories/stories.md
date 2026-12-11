# User Stories - Domestic Household Manager (MVP)

**Structure** (approved): 11 feature-area epics (the approved plan said about 10; accessibility and localisation was kept as its own epic). Each epic contains journey-based child stories. Acceptance criteria use Given / When / Then. Error cases are criteria inside the main stories. Future-release stories are in a separate section at the end.

**Traceability**: each story lists the requirement IDs (FR-*) and decisions (D*) it implements. Personas are in `personas.md`.

**Priority**: MoSCoW labels (approved Q10 A).

---

## Epic 1 - Accounts and Household Setup

### US-01 Sign in with a magic link
- **Persona**: Manager, Domestic worker, Household member
- **Priority**: Must
- **Traces**: FR-HH-01, D5
- **Story**: As a user, I want to sign in with a link sent to my email, so that I do not have to remember a password.

```gherkin
Scenario: Link signs me in once
  Given I have requested a sign-in link for my email address
  When I open the link within its validity window
  Then I am signed in
  And the same link cannot be used again

Scenario: Unknown email does not reveal accounts
  Given I request a sign-in link for an email with no account
  When the request is processed
  Then I see the same confirmation message as for a registered email
```

### US-02 Create a household
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-HH-02, README section 2
- **Story**: As a manager, I want to create a household, so that I can set up its routine.

```gherkin
Scenario: Creator becomes Manager
  Given I am signed in with no household
  When I create a household with a name
  Then the household exists
  And I am assigned the Manager role in it
```

### US-03 Belong to one household at a time
- **Persona**: Manager, Domestic worker
- **Priority**: Must
- **Traces**: FR-HH-04, FR-WS-06, D7
- **Story**: As a user, I want my account tied to one household, so that my tasks and information are not mixed up.

```gherkin
Scenario: Second household refused
  Given I am a member of household A
  When I accept an invitation to household B
  Then I am told I can belong to only one household
  And I remain a member of household A only
```

---

## Epic 2 - Invitations and Membership

### US-04 Invite a member
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-HH-03, D6
- **Story**: As a manager, I want to invite members with a link and an invitation code, so that they can join quickly.

```gherkin
Scenario: Invitation created with expiry
  Given I am the Manager of a household
  When I create an invitation for a member role
  Then I receive a shareable link and an invitation code
  And the invitation has an expiry date

Scenario: Invitation revoked
  Given an invitation has not been accepted
  When I revoke it
  Then it can no longer be used
```

### US-05 Accept an invitation
- **Persona**: Domestic worker, Household member
- **Priority**: Must
- **Traces**: FR-HH-03, D6
- **Story**: As an invitee, I want to join the household with a link or code, so that I can start receiving tasks or using the blackboard.

```gherkin
Scenario: Accept by link
  Given I have a valid invitation link for household A
  When I sign in and accept it
  Then I join household A with the invited role

Scenario: Invitation not reusable by others
  Given an invitation was accepted by another user
  When I try to use the same link
  Then I am told the invitation has already been used
```

### US-06 Manage members and roles
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-HH-05, D8, D9
- **Story**: As a manager, I want to add, remove and change the roles of members, so that I control who can do what.

```gherkin
Scenario: Any Manager can manage members
  Given a household has two Managers
  When either Manager changes a member's role
  Then the change is saved

Scenario: Last Manager protected (proposed)
  Given I am the only Manager of a household
  When I try to remove or demote myself
  Then the action is refused and I am told a household needs a Manager
```

---

## Epic 3 - Recurring Task Engine

### US-07 Create a household task
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-RS-01, README section 4
- **Story**: As a manager, I want to create a recurring task with its details, so that the worker receives it automatically.

```gherkin
Scenario: Preview before saving
  Given I am creating a task with name, area, worker, frequency, duration, priority and instructions
  When I open the generated-task preview
  Then I see the task summary as the worker will see it
  And I can save or go back to edit

Scenario: Required fields validated
  Given I leave the task name empty
  When I try to save
  Then I am told the name is required and the task is not saved
```

### US-08 Choose a frequency
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-RS-02, D10
- **Story**: As a manager, I want to choose daily, weekly, monthly, yearly or once-off, so that tasks follow the household's needs.

```gherkin
Scenario: Presets generate correct dates
  Given I set a task to monthly starting 1 March
  When the schedule is generated for March and April
  Then occurrences fall on the expected dates in both months

Scenario: Once-off creates one occurrence
  Given I set a task to once-off on a chosen date
  When the schedule is generated
  Then exactly one occurrence exists on that date
```

### US-09 Choose the scheduling basis
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-RS-03, D11, README section 4
- **Story**: As a manager, I want to choose fixed calendar or relative-to-last-completion scheduling for each task, so that the routine matches how the task is done.

```gherkin
Scenario: Fixed calendar anchor
  Given a task is set to the first Monday of each month
  When the schedule is generated
  Then occurrences fall on the first Monday of each month regardless of completion

Scenario: Relative to last completion
  Given a task is set to repeat one month after last completion
  When the worker completes an occurrence on 10 June
  Then the next occurrence is scheduled from 10 June
```

### US-10 Carry forward or expire incomplete occurrences
- **Persona**: Manager, Domestic worker
- **Priority**: Must
- **Traces**: FR-RS-04, D12, Clarification 15
- **Story**: As a manager, I want to choose whether incomplete tasks carry forward or expire, so that the routine handles missed work the way I want.

```gherkin
Scenario: Default is expire
  Given a new task is created without changing the setting
  When an occurrence is not completed by the end of its period
  Then the occurrence expires and is recorded as Not completed

Scenario: Carry forward when configured
  Given a task is set to carry forward
  When an occurrence is not completed by the end of its period
  Then the occurrence appears on the next working day
```

### US-11 Distribute tasks across working days
- **Persona**: Manager, Domestic worker
- **Priority**: Must
- **Traces**: FR-RS-05, D13
- **Story**: As a worker, I want tasks spread across my working days, so that I am not handed an impossible day.

```gherkin
Scenario: Overload avoided
  Given six monthly deep-clean tasks become due in the same week
  And the worker has 240 available minutes on each working day
  When the schedule is generated
  Then no day exceeds the worker's available minutes
  And the tasks are spread across the working days

Scenario: Priority respected
  Given a High priority task and a Low priority task are both due on a day that is nearly full
  When the schedule is generated
  Then the High priority task is placed on that day
```

### US-12 Respect task dependencies
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-RS-06, D13
- **Story**: As a manager, I want to set that one task must follow another, so that the work is done in the right order.

```gherkin
Scenario: Dependent task not before prerequisite
  Given task B depends on task A
  When the schedule is generated
  Then task B is not scheduled before task A
```

### US-13 Edit a task without changing history
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-RS-07
- **Story**: As a manager, I want changes to a task to affect only future occurrences, so that completed history stays accurate.

```gherkin
Scenario: Past occurrences unchanged
  Given a task has completed occurrences in the history
  When I change its duration
  Then completed occurrences keep their original values
  And future occurrences use the new duration
```

---

## Epic 4 - Working Days, Holidays and Absence

### US-14 Set a working pattern
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-WK-01, D14
- **Story**: As a manager, I want to set each worker's weekly pattern and change a single week or month, so that schedules match real working arrangements.

```gherkin
Scenario: Override for one week
  Given a worker's default pattern is Monday to Friday, 8 hours
  When I override the week of 14 July to Monday to Wednesday
  Then that week uses the override
  And other weeks keep the default pattern
```

### US-15 Apply public holidays
- **Persona**: Manager, Domestic worker
- **Priority**: Must
- **Traces**: FR-WK-02, D15, D28
- **Story**: As a manager, I want South African public holidays applied automatically, so that tasks are not scheduled on days off.

```gherkin
Scenario: Holiday is not a working day
  Given 16 June is a South African public holiday
  When the schedule is generated
  Then no task is scheduled on 16 June for that worker
```

### US-16 Record leave and reschedule
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-WK-03, D15, Clarification 11 A
- **Story**: As a manager, I want to record leave and have affected tasks moved automatically, so that nothing is missed while the worker is away.

```gherkin
Scenario: Tasks moved on leave
  Given a worker has an occurrence on Wednesday
  When I record leave for that Wednesday
  Then the occurrence moves to the next available working day
  And the worker is notified of the change
```

---

## Epic 5 - Worker Workspace

### US-17 See today's tasks
- **Persona**: Domestic worker
- **Priority**: Must
- **Traces**: FR-WS-01, README section 5
- **Story**: As a worker, I want to see today's tasks grouped by frequency with progress, so that I know what to do without working it out.

```gherkin
Scenario: Progress shown
  Given I have 7 tasks today and have completed 2
  When I open the today screen
  Then I see "2 of 7" and 29%
  And I see the estimated minutes remaining
```

### US-18 Set a task status
- **Persona**: Domestic worker
- **Priority**: Must
- **Traces**: FR-WS-02, D16
- **Story**: As a worker, I want to set a task to any of the seven statuses, so that the manager sees what really happened.

```gherkin
Scenario: Status recorded with time
  Given a task is Pending
  When I set it to Partially completed
  Then the status is saved with the time and my name
```

### US-19 Report a blocked task
- **Persona**: Domestic worker
- **Priority**: Must
- **Traces**: FR-WS-03, D17, Clarification 7 B
- **Story**: As a worker, I want to report that a task is blocked and say what is needed, so that the household can fix it.

```gherkin
Scenario: Blackboard item created on confirmation
  Given I mark a task as Blocked
  When the app asks what must be bought and why, and I enter a reason and confirm
  Then the task is Blocked
  And a blackboard item is created with my reason and linked to the task

Scenario: Declining creates no item
  Given I mark a task as Blocked
  When I decline to add a blackboard item
  Then the task is Blocked
  And no blackboard item is created
```

### US-20 Task returns after purchase
- **Persona**: Domestic worker
- **Priority**: Must
- **Traces**: FR-WS-04, D18, Clarification 8 A
- **Story**: As a worker, I want a blocked task to return to my list once the item is bought, so that I can finish it.

```gherkin
Scenario: Task reopens on purchase
  Given a blocked task has a linked blackboard item
  When a member marks the item as purchased
  Then the task returns to Pending
  And I am notified
```

### US-21 See my own history
- **Persona**: Domestic worker
- **Priority**: Must
- **Traces**: FR-WS-05, D32
- **Story**: As a worker, I want to see my own completion history, so that I can see my work.

```gherkin
Scenario: Only own history visible
  Given other workers have completed tasks in the household
  When I open my history
  Then I see only tasks I completed
```

---

## Epic 6 - Household Blackboard

### US-22 Add a blackboard item
- **Persona**: Household member, Domestic worker, Manager
- **Priority**: Must
- **Traces**: FR-BB-01, FR-BB-02, D19
- **Story**: As a member, I want to add an item to a category, so that the household knows what is needed.

```gherkin
Scenario: Item added with category and author
  Given I am a member of a household
  When I add "Milk" under Groceries
  Then the item appears under Groceries
  And it shows that I added it and when
```

### US-23 Manage blackboard categories
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-BB-01, D19
- **Story**: As a manager, I want to add new categories, so that the blackboard fits our household.

```gherkin
Scenario: Manager adds category
  Given I am the Manager
  When I add a category "Pool supplies"
  Then members can add items to it

Scenario: Member cannot add category
  Given I am a household member
  When I try to add a category
  Then the option is not available to me
```

### US-24 Mark an item completed
- **Persona**: Household member, Domestic worker, Manager
- **Priority**: Must
- **Traces**: FR-BB-03
- **Story**: As a member, I want to mark an item completed, so that the list stays current.

```gherkin
Scenario: Counts update
  Given the Groceries list has 4 outstanding and 1 completed item
  When I mark one item completed
  Then the list shows 3 outstanding and 2 completed
```

### US-25 Mark an item purchased
- **Persona**: Household member, Domestic worker, Manager
- **Priority**: Must
- **Traces**: FR-BB-04, D20
- **Story**: As a member, I want to mark an item purchased, so that others do not buy it too.

```gherkin
Scenario: Purchase updates all members
  Given I am online
  When I mark "Washing powder" as purchased
  Then every member's list shows it as purchased in real time
  And the Manager and household users are notified
```

### US-26 Keep purchase state under conflict
- **Persona**: Household member, Domestic worker
- **Priority**: Must
- **Traces**: FR-BB-05, D24
- **Story**: As a member, I want a purchased item to stay purchased even if another member edits it offline, so that we do not lose the purchase.

```gherkin
Scenario: Purchased stays purchased
  Given an item was marked purchased on one device
  And another member edited the same item offline
  When the devices synchronise
  Then the item remains purchased
```

---

## Epic 7 - Notifications

### US-27 Blackboard notifications
- **Persona**: Household member, Manager, Domestic worker
- **Priority**: Must
- **Traces**: FR-NT-01, D21
- **Story**: As a member, I want to be notified of new blackboard items and updates, so that I know what has changed.

```gherkin
Scenario: New item notifies members
  Given I am a household member
  When another member adds a new blackboard item
  Then I receive a push notification for the item
```

### US-28 Task notifications
- **Persona**: Manager, Domestic worker
- **Priority**: Must
- **Traces**: FR-NT-02, D18, D21
- **Story**: As a manager or worker, I want to be notified about task changes, so that I can act on them.

```gherkin
Scenario: Blocked task notifies manager
  Given a worker marks a task as Blocked
  When the status is saved
  Then the Manager receives a push notification

Scenario: Rescheduled task notifies worker
  Given a task is rescheduled for leave
  When the change is saved
  Then the worker receives a push notification
```

### US-29 Push through the mobile app
- **Persona**: Domestic worker, Household member, Manager
- **Priority**: Must
- **Traces**: FR-NT-03, FR-NT-04, D22, Clarification 16 A
- **Story**: As a user of the mobile app, I want push notifications on my phone; as a manager using the web app, I want in-app notices, so that alerts reach me where I work.

```gherkin
Scenario: Mobile push delivered
  Given I have the mobile app installed and allowed notifications
  When a notification is triggered for me
  Then I receive a native push notification

Scenario: Web app shows in-app notice without push
  Given I am using the manager web app
  When a notification is triggered for me
  Then I see an in-app notice
  And no push notification is sent to my browser
```

### US-30 Choose notification categories
- **Persona**: Household member, Domestic worker, Manager
- **Priority**: Should
- **Traces**: FR-NT-05 (proposed)
- **Story**: As a user, I want to turn off some notification types, so that I am not overloaded.

```gherkin
Scenario: Optional category turned off
  Given I have turned off blackboard notifications
  When a new blackboard item is added
  Then I do not receive a notification for it

Scenario: Safety notice cannot be turned off (proposed)
  Given I am a worker
  When I try to turn off notices about a reassignment
  Then the option is not available and the notice is still sent
```

---

## Epic 8 - Setup Wizard and Templates

### US-31 Complete the setup wizard
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-SU-01, D25, Clarification 14 A
- **Story**: As a manager, I want a guided six-step setup, so that I do not have to enter every responsibility by hand.

```gherkin
Scenario: Six steps completed
  Given I start a new household
  When I complete the six wizard steps in order
  Then the household has a defined structure, workforce, suggested responsibilities and invitations
```

### US-32 Add responsibility templates
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-SU-02
- **Story**: As a manager, I want to add responsibilities from a template library mapped to our features, so that setup is quick.

```gherkin
Scenario: Template suggested for a feature
  Given the household has a swimming pool
  When I open suggested responsibilities
  Then "Empty baskets, skim pool, check water level" is suggested
  And I can add or remove each one
```

### US-33 Resume the wizard
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-SU-03
- **Story**: As a manager, I want to leave the wizard and return later, so that I can finish when I have the information.

```gherkin
Scenario: Progress kept
  Given I completed steps 1 to 3 and left
  When I return to the wizard
  Then I am on step 4 with my earlier answers kept
```

---

## Epic 9 - Manager Overview

### US-34 Weekly overview
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-DB-01, D26
- **Story**: As a manager, I want to see the week's completed, outstanding and blocked tasks and the blackboard count, so that I understand the household at a glance.

```gherkin
Scenario: Overview shows counts
  Given this week has 38 completed and 7 outstanding tasks, 2 blocked and 8 blackboard items
  When I open the overview
  Then I see those four figures
```

### US-35 See expired occurrences
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-DB-02, FR-RS-04
- **Story**: As a manager, I want expired occurrences shown on the overview, so that I can decide whether to act.

```gherkin
Scenario: Expired shown
  Given an occurrence expired last week
  When I open the overview
  Then the expired occurrence is listed with its task and worker
```

### US-36 See a worker's tasks and history
- **Persona**: Manager
- **Priority**: Must
- **Traces**: Requirements section 3 (View assigned tasks, View completion history: All)
- **Story**: As a manager, I want to see a worker's assigned tasks and full completion history, so that I can check the routine is working.

```gherkin
Scenario: Manager sees all workers' history
  Given two workers have completed tasks
  When I open completion history
  Then I see the tasks of both workers
```

---

## Epic 10 - Offline and Sync

### US-37 Work offline as a worker
- **Persona**: Domestic worker
- **Priority**: Must
- **Traces**: FR-OF-01, FR-OF-02, D23
- **Story**: As a worker, I want to view today's tasks, complete them and add blackboard items without a connection, so that I can work in areas with no signal.

```gherkin
Scenario: Complete a task offline
  Given I have no connection
  When I mark a task as Completed
  Then the change is saved on my phone
  And today's list still shows the task as completed

Scenario: View blackboard offline
  Given I have no connection
  When I open the blackboard
  Then the last synchronised items are shown
```

### US-38 Manager edits offline
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-OF-03, D23
- **Story**: As a manager, I want to create and edit tasks offline, so that setup can continue without signal.

```gherkin
Scenario: Create task offline
  Given I have no connection
  When I create a recurring task
  Then it is saved and marked as waiting to sync
```

### US-39 Synchronise changes
- **Persona**: Domestic worker, Manager, Household member
- **Priority**: Must
- **Traces**: FR-OF-04, NFR-06
- **Story**: As a user, I want my offline changes to upload when I reconnect, so that everyone sees the same information.

```gherkin
Scenario: Pending changes uploaded
  Given I have 3 changes waiting to sync
  When I reconnect
  Then the changes upload
  And the pending count reaches 0
```

### US-40 Flag sync conflicts to the manager
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-OF-04, D24, Clarification 9 A
- **Story**: As a manager, I want conflicts I cannot resolve automatically flagged to me, so that I decide the outcome.

```gherkin
Scenario: Conflict flagged
  Given two members edited the same task offline with different values
  When the changes sync
  Then the conflict appears in the manager's overview for a decision
```

---

## Epic 11 - Localisation and Accessibility

### US-41 Use the app in English or isiZulu
- **Persona**: Domestic worker, Household member, Manager
- **Priority**: Must
- **Traces**: FR-CO-01, NFR-07, D27
- **Story**: As a user, I want the app in English or isiZulu, so that I can use it in my language.

```gherkin
Scenario: Language switch
  Given I am signed in
  When I choose isiZulu in my profile
  Then the interface labels are shown in isiZulu
```

### US-42 Local currency, time and dates
- **Persona**: Manager
- **Priority**: Must
- **Traces**: FR-CO-02, D28
- **Story**: As a manager, I want amounts in rand and times in South African time, so that the information matches my context.

```gherkin
Scenario: South African formats
  Given I am in South Africa
  When I view a task time and a blackboard date
  Then the time is in SAST and the date uses South African format
```

### US-43 Large, simple worker controls
- **Persona**: Domestic worker
- **Priority**: Must
- **Traces**: FR-CO-03, README section 5, D30
- **Story**: As a worker, I want large controls and little navigation, so that I can use the app quickly while working.

```gherkin
Scenario: Task completion in two taps
  Given I am on today's list
  When I want to mark a task as Completed
  Then I can do it in two taps or fewer
```

### US-44 Accessible to assistive technology
- **Persona**: Domestic worker, Household member, Manager
- **Priority**: Must
- **Traces**: NFR-04, D30
- **Story**: As a user who relies on assistive technology, I want to complete the main tasks, so that the app is usable for me.

```gherkin
Scenario: Screen reader completes a task
  Given I use a screen reader
  When I complete a task from today's list
  Then every control is announced with a name and I can complete the action
```

---

## Future-Release Stories (not in MVP)

These are written in full at the request of the approved plan (Clarification 4 A), kept separate from the MVP set, and marked **Future**. They are not included in the MVP story count.

### F-01 Additional recurrence presets (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: D10
- **Story**: As a manager, I want every-two-weeks, every-3-months, every-6-months, custom and as-needed frequencies, so that every responsibility in the README table can be modelled.

```gherkin
Scenario: Every 3 months preset
  Given a task is set to every 3 months
  When the schedule is generated
  Then occurrences fall three months apart
```

### F-02 Multi-household membership for workers (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: D7, README section 3
- **Story**: As a domestic worker, I want to work for several households with separate schedules, so that I can serve several clients.

```gherkin
Scenario: Separate schedules
  Given I belong to households A and B
  When I open today's list
  Then I see the tasks for each household separately
```

### F-03 Configurable permissions (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: D8, README section 3
- **Story**: As a manager, I want to set custom permissions per member, so that a child has blackboard-only access and a spouse can also manage.

```gherkin
Scenario: Custom permission set
  Given a member has a custom permission set without task access
  When they open the app
  Then they see only the blackboard
```

### F-04 Voice-enabled blackboard (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: README section 9
- **Story**: As a worker, I want to record a voice message that becomes a blackboard item, so that I can add items without typing.

```gherkin
Scenario: Voice converted to item
  Given I record "We need bleach"
  When I save the recording
  Then a blackboard item "bleach" is created in Cleaning supplies
```

### F-05 Automatic translation and review (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: README section 9, D27
- **Story**: As a manager, I want instructions translated automatically and reviewable, so that workers receive them in their language.

```gherkin
Scenario: Translated instruction reviewed
  Given an English instruction is translated to isiXhosa
  When I open the review screen
  Then I can accept or correct the translation before publishing
```

### F-06 AI-generated household routines (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: README section 12
- **Story**: As a manager, I want the app to suggest a complete routine from my household description, so that setup takes minutes.

```gherkin
Scenario: Routine suggested
  Given I describe my household
  When I request a suggested routine
  Then a list of suggested responsibilities is shown for review
```

### F-07 Consumables forecasting (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: README section 9, section 12
- **Story**: As a manager, I want the app to predict when products will run out, so that I buy them in time.

```gherkin
Scenario: Forecast shown
  Given washing powder has been replenished every 4 weeks
  When 3 weeks have passed
  Then the app shows washing powder is likely to run out soon
```

### F-08 Special occasion planning (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: README section 9, section 12
- **Story**: As a manager, I want to create an event and get preparation tasks before it, so that guests are ready.

```gherkin
Scenario: Preparation tasks created
  Given I create a party on Saturday
  When the schedule is generated
  Then preparation tasks appear on the days before Saturday
```

### F-09 Maintenance history and advanced maintenance (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: README section 9, section 12
- **Story**: As a manager, I want to see when things were last cleaned or serviced, so that I never have to ask.

```gherkin
Scenario: Last serviced date shown
  Given the air conditioner was serviced on 2 March
  When I open its history
  Then I see 2 March as the last service date
```

### F-10 Household instruction manual (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: README section 9
- **Story**: As a manager, I want to document how appliances and tasks should be done, with photos or videos, so that instructions are never lost.

```gherkin
Scenario: Instruction attached to task
  Given I attach a photo to a task's instructions
  When the worker opens the task
  Then the photo is shown with the instructions
```

### F-11 Billing and premium tiers (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: D31, README section 13
- **Story**: As a household manager, I want to subscribe to a premium tier, so that the household gets more workers and features.

```gherkin
Scenario: Upgrade to premium
  Given I am on the free tier
  When I upgrade to premium
  Then I can add a second domestic worker
```

### F-12 Web push for the manager web app (Future)
- **Priority**: Won't (MVP) - Future
- **Traces**: D22
- **Story**: As a manager using the web app, I want push notifications in my browser, so that I hear about blocked tasks when I am not in the app.

```gherkin
Scenario: Browser push
  Given I have allowed browser notifications
  When a task is blocked
  Then my browser shows a push notification
```

---

## Persona Map

| Persona | Stories (MVP) |
|---|---|
| Manager | US-01, US-02, US-03, US-04, US-06, US-07, US-08, US-09, US-10, US-11, US-12, US-13, US-14, US-15, US-16, US-22, US-23, US-24, US-25, US-26, US-27, US-28, US-29, US-30, US-31, US-32, US-33, US-34, US-35, US-36, US-38, US-39, US-40, US-41, US-42, US-44 |
| Domestic worker | US-01, US-03, US-05, US-10, US-11, US-15, US-17, US-18, US-19, US-20, US-21, US-22, US-24, US-25, US-26, US-27, US-28, US-29, US-30, US-37, US-39, US-41, US-43, US-44 |
| Household member | US-01, US-05, US-22, US-24, US-25, US-26, US-27, US-29, US-30, US-39, US-41, US-44 |

## Requirements Coverage Check

Every requirement ID in requirements.md is covered by at least one story:

| Requirement group | Stories |
|---|---|
| FR-HH-01 to FR-HH-05 | US-01, US-02, US-03, US-04, US-05, US-06 |
| FR-RS-01 to FR-RS-07 | US-07, US-08, US-09, US-10, US-11, US-12, US-13 |
| FR-WK-01 to FR-WK-03 | US-14, US-15, US-16 |
| FR-WS-01 to FR-WS-06 | US-17, US-18, US-19, US-20, US-21, US-03 |
| FR-BB-01 to FR-BB-06 | US-22, US-23, US-24, US-25, US-26, US-19 |
| FR-NT-01 to FR-NT-05 | US-27, US-28, US-29, US-30 |
| FR-SU-01 to FR-SU-03 | US-31, US-32, US-33 |
| FR-DB-01, FR-DB-02 | US-34, US-35 |
| FR-OF-01 to FR-OF-04 | US-37, US-38, US-39, US-40 |
| FR-CO-01 to FR-CO-03 | US-41, US-42, US-43 |
| NFR-04 (accessibility) | US-44 |
| NFR-06 (data consumption) | US-39 |
| NFR-07 (localisation) | US-41 |
| Manager persona capabilities (view all history) | US-36 |

Security and PBT rule compliance is verified at Application Design and Functional Design, not at the story level. Stories do not conflict with SECURITY-08 (object-level access: US-03, US-21) or SECURITY-12 (magic-link expiry: US-01).

## INVEST Check

| Criterion | Result |
|---|---|
| Independent | Mostly independent. US-20 depends on the blackboard link created by US-19, so they should be built in that order. |
| Negotiable | Acceptance criteria can change without changing the story statement. |
| Valuable | Each story names a persona goal and benefit. |
| Estimable | Each story has bounded criteria; estimates are for a later stage. |
| Small | Each story covers one behaviour. |
| Testable | Every story has at least one Given / When / Then scenario. |

## Proposed Items to Confirm

These stories use criteria marked "(proposed)" in requirements.md, as approved in Q5 A:
- US-06: last Manager protection
- US-30: safety notices cannot be turned off
