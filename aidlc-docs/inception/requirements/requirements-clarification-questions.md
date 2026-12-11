# Requirements Clarification Questions

Your answers to the verification questions were analysed. The items below are contradictions (answers that conflict with the README MVP scope or with each other) and ambiguities (answers that need a concrete choice). Please answer each by filling in the letter after `[Answer]:`. If none of the options fit, choose Other and describe your preference after the tag.

I have not generated requirements.md yet. It will be created once these are resolved.

---

## Clarification 1 - Recurrence presets (Q9 vs README section 4)
You chose presets of daily, weekly, monthly, yearly and once-off only (custom and as-needed deferred). The README examples also include every two weeks, every 3 months and every 6 months (e.g. "Clean windows", "Wash curtains", "Deep clean carpets").

A) Keep only the presets I chose, and defer every two weeks, 3 months and 6 months to a later release
B) Add every two weeks, every 3 months and every 6 months as presets in the MVP
C) Keep the presets I chose, and add a generic "every N days/weeks" interval instead
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 2 - Carry-forward of incomplete tasks (Q11 vs README section 4)
You chose "always expire". The README task configuration includes a "Carry forward if not completed" option per task.

A) Always expire (no carry-forward in the MVP)
B) Configurable per task: carry forward or expire
C) Always carry forward to the next working day
D) Other (please describe after [Answer]: tag below)

[Answer]: D: B but default to expire

## Clarification 3 - Intelligent scheduling in the MVP (Q12 vs README section 12)
You chose full intelligent distribution (holidays, leave, dependencies, priorities). The README MVP table lists "Intelligent workload balancing" as a future release, and Q12 option B was "basic plus capacity check".

A) Basic plus capacity check (Q12 option B) in the MVP; full intelligent distribution in a future release
B) Full intelligent distribution in the MVP, as I answered
C) Basic only (Q12 option A): no capacity check in the MVP
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Clarification 4 - Domestic workers in multiple households (Q6 vs README section 3)
The README says a domestic worker should be able to belong to multiple households with separate schedules. You chose one household per account in the MVP.

A) One household per account in the MVP; multi-household membership in a future release
B) Multi-household membership for domestic workers in the MVP
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 5 - Cross-platform framework (Q1 vs Q2)
You chose a cross-platform mobile framework (Q1 option C) and TypeScript end-to-end (Q2 option A). Q1 option C names Flutter (Dart) or React Native. Only React Native works with a TypeScript stack.

A) React Native (TypeScript) for Android and iOS
B) Flutter (Dart), and change the stack choice from TypeScript to Dart
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 6 - Manager access beyond the mobile app (Q1)
Q1 option C targets mobile apps only. The README manager dashboard and household setup wizard (sections 8 and 10) are very large screens to build as mobile-only.

A) Mobile app for all personas, plus a responsive web app for managers in the MVP
B) Mobile app for all personas only; no web app in the MVP
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 7 - Blackboard creation when a task is blocked (Q16)
Your answer says the worker should be asked whether something needs buying, with a reason. It does not say whether the item is created automatically.

A) Blackboard item is created automatically with the worker's reason, linked to the blocked task
B) Worker is asked and creates the blackboard item only if they confirm
C) Other (please describe after [Answer]: tag below)

[Answer]: B

## Clarification 8 - Re-opening a blocked task (Q16 vs README section 7)
The README flow says the task becomes available again when the item is purchased and the worker is notified. Your answer does not say how this happens.

A) Automatic: task returns to Pending when the blackboard item is marked purchased, and the worker is notified
B) Manual: the manager reschedules the task after purchase
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 9 - Offline conflict resolution (Q22 vs Q21)
You chose offline support for configuration as well (Q21 option C), but Q22 says conflicts are not expected. Two members can edit the same task or buy the same blackboard item while offline.

A) Simple fields: last write wins. Blackboard purchase state: once purchased, stays purchased. Other conflicts: flagged for the manager to resolve
B) Any conflicting change is flagged for the manager to resolve
C) Keep Q22 as answered (ordered event queue, conflicts accepted as rare)
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 10 - Working pattern owner (Q13)
Your answer was "single weekly pattern but with the ability to customise a week or a month". Q13 offered working days per worker, so the owner of the pattern is unclear.

A) One weekly pattern per worker, with overrides for a specific week or month
B) One weekly pattern per household, shared by all workers, with overrides for a specific week or month
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 11 - Automatic rescheduling for absence (Q14 vs README section 9)
You chose automatic rescheduling of tasks in addition to public holidays and leave (Q14 option C). The README lists "Holiday and absence mode" under additional creative features, not the MVP.

A) Automatic rescheduling in the MVP
B) Manual rescheduling in the MVP (manager reschedules tasks); automatic rescheduling in a future release
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 12 - Languages (Q25)
You chose "English and one or more of isiZulu, isiXhosa, Sesotho" but did not say which. The answer to this decides the translation and testing scope.

A) English and isiZulu
B) English, isiZulu and isiXhosa
C) English, isiZulu, isiXhosa and Sesotho
D) Other (please name the languages after [Answer]: tag below)

[Answer]: D: A

## Clarification 13 - Billing tiers (Q29 vs README sections 12 and 13)
You chose free and premium household tiers in the MVP. The README MVP table does not include billing, and section 13 says no pricing decisions are needed yet.

A) No billing in the MVP (free only); premium tiers in a future release
B) Free and premium household tiers in the MVP, as I answered
C) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 14 - Setup wizard scope (Q23 vs README section 12)
You chose the full six-step guided wizard (Q23 option A). The README MVP table only lists "Basic responsibility templates", and the wizard is not in the table.

A) Full six-step guided wizard in the MVP, as I answered
B) Basic responsibility template library in the MVP; guided wizard in a future release
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Non-blocking note (no answer required now)
Q3 names a Vultr VPS in South Africa, a free hosted PostgreSQL service and a free email API. The specific providers will be confirmed during Infrastructure Design and do not change the requirements. Please tell me now if any of them are already fixed.
