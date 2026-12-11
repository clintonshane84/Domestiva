# Story Planning Clarification Questions

Your story plan answers are recorded. Several answers conflict, so I have not generated the stories yet. Please answer each question by filling in the letter after `[Answer]:`.

Accepted without questions: Q3 (standard format with IDs and traceability), Q5 (carry all "(proposed)" criteria into stories as written), Q6 (detailed personas with week walkthroughs), Q7 (role names only), Q10 (MoSCoW labels).

---

## Clarification 1 - Story size vs separate error stories (Q1 vs Q9)
Q1 chose epic-level stories (about 10 stories). Q9 chose a separate story for each error case. Separate error stories would push the count well above 10.

A) About 10 epic-level stories; error cases are acceptance criteria inside the main stories (Q9 option B)
B) About 30 to 40 feature-level stories; separate stories only for high-risk error cases (offline conflicts, blocked-task flow, invitation expiry) (Q9 option C)
C) Fine-grained, 80 to 120 stories, with a separate story for each error case (Q9 option A, with Q1 option C)
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 2 - Organisation: journeys vs feature-area epics (Q1 vs Q2)
Q1 grouped stories by feature area. Q2 chose user-journey based stories.

A) Journey-based stories, grouped under feature-area epics (for example, "Worker starts the day" sits under the Daily tasks epic)
B) Feature-area epics only; no journey stories (Q2 option B)
C) Journey-based stories only; no epics
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 3 - Given / When / Then scope (Q1 vs Q4)
Q4 chose Given / When / Then for every criterion. Q1 chose feature-level criteria. Please confirm which applies.

A) Given / When / Then for every criterion in every story, whatever the story size
B) Given / When / Then only for high-risk stories (recurrence engine, blocked-task flow, offline sync); plain bullets elsewhere
C) Plain bullets everywhere (Q4 option A)
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 4 - Future-release stories (Q8)
Q8 chose to write stories for future features and mark them "Future". Please confirm how much detail they get.

A) Full stories with acceptance criteria, marked "Future", kept separate from the MVP story set
B) Short placeholder stories only: one title and one sentence each, no acceptance criteria
C) Other (please describe after [Answer]: tag below)

[Answer]: A
