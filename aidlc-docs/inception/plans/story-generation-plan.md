# Story Generation Plan - Domestic Household Manager (MVP)

**Inputs**: aidlc-docs/inception/requirements/requirements.md (approved), README.md
**Outputs**: aidlc-docs/inception/user-stories/stories.md and aidlc-docs/inception/user-stories/personas.md

---

## Part A - Planning Steps (checklist)

- [x] Step 1: Assess need for user stories (see user-stories-assessment.md - Execute: Yes)
- [x] Step 2: Create story plan (this document)
- [x] Step 3: Generate context-appropriate questions (below)
- [x] Step 4: User answers all [Answer]: tags (answered)
- [x] Step 5: Analyse answers for ambiguity; follow-up questions in story-clarification-questions.md and story-clarification-round-2-questions.md (all resolved)
- [x] Step 6: Obtain explicit approval of this plan (approved by user)

## Part B - Generation Steps (checklist, runs after Part A approval)

- [x] Step 7: Create personas.md (Manager, Domestic worker, Household member) with goals, pains, typical day, and capabilities from requirements section 3
- [x] Step 8: Create stories grouped by the approved breakdown approach (Q2), mapping each story to requirement IDs (FR-*) and decisions (D*)
- [x] Step 9: Write acceptance criteria for every story in the approved format (Q4)
- [x] Step 10: Check every story against INVEST (Independent, Negotiable, Valuable, Estimable, Small, Testable) and record results
- [x] Step 11: Map each persona to its stories and confirm every MVP requirement is covered by at least one story
- [ ] Step 12: Update aidlc-state.md and request approval of generated stories

---

## Questions

Please answer each question by filling in the letter after the `[Answer]:` tag. If none fit, choose the last option (Other) and describe your preference.

## Question 1 - Story granularity
What story size should be used?

A) Epic-level stories only (one per feature area, about 10 stories), with acceptance criteria at feature level
B) Feature-level stories (about 30 to 40 stories), each with several acceptance criteria
C) Fine-grained stories (about 80 to 120 stories), one behaviour per story, each with 2 to 4 acceptance criteria
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 2 - Breakdown approach
How should stories be organised?

A) User-journey based (for example: "Worker starts the day", "Manager sets up a routine")
B) Feature based (for example: Recurrence engine, Blackboard, Offline sync)
C) Persona based (stories grouped under Manager, Domestic worker, Household member)
D) Epic based: epics per feature area with child stories, plus a journey index
E) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 3 - Story format
Which story format should be used?

A) Standard: "As a [persona], I want [capability], so that [benefit]"
B) Standard, plus a unique ID and a link to the requirement IDs (FR-*) and decisions (D*) on every story
C) Gherkin style (Given / When / Then) for every acceptance criterion
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 4 - Acceptance criteria format
How should acceptance criteria be written?

A) Plain bullet list, one testable statement each
B) Given / When / Then scenarios, one per criterion
C) Plain bullet list, with Gherkin only for the recurrence engine, blocked-task flow and offline sync
D) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 5 - Proposed acceptance criteria already in requirements
requirements.md includes acceptance criteria and NFR thresholds marked "(proposed)" (for example, the worker screen loads within 2 seconds). Should these be carried into the stories?

A) Yes, carry all proposed criteria into the stories as written
B) Carry them in, but mark each one as "proposed" until confirmed
C) Do not carry them into stories; stories use only the confirmed criteria
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 6 - Persona depth
How much detail should personas have?

A) Lightweight: name, role, goals, key frustrations
B) Standard: as A, plus a typical day, technology comfort, language preference and access context (for example, mobile only, shared phone)
C) Detailed: as B, plus scenario walkthroughs of a typical week
D) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 7 - Persona names
Should personas use named example characters?

A) Yes, one named example per persona (fictional names, South African context)
B) No, use role names only (Manager, Domestic worker, Household member)
C) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 8 - Stories for the non-MVP scope
Should stories be written for future-release features (for example, voice blackboard, automatic translation, consumables forecasting)?

A) No, MVP stories only; future features listed in an appendix with no stories
B) Yes, write stories for future features and mark them "Future"
C) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 9 - Negative and edge-case stories
How should error and edge-case behaviour be captured?

A) Separate stories for each error case (for example, "Worker reports a blocked task", "Invitation expires")
B) Edge cases inside the acceptance criteria of the main story
C) Both: main stories carry the common edge cases, and separate stories cover the high-risk cases (offline conflicts, blocked-task flow, invitation expiry)
D) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 10 - Priority and MVP labelling
Should stories carry priority labels?

A) Must have, Should have, Could have (MoSCoW) for every story
B) No priority labels; all stories are MVP
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Resolved Decisions (after clarification rounds)

| Area | Decision | Source |
|---|---|---|
| Structure | About 10 epics at the top level, one per feature area. Each epic contains journey-based child stories. Total child story count is not capped. | Q1 A, Q2 A, Clarification 5 A |
| Error cases | Captured as acceptance criteria inside the main stories, not as separate stories | Q9 A (with Q1 A, Clarification 1 A) |
| Acceptance criteria | Given / When / Then for every criterion | Q4 B, Clarification 3 A |
| Proposed criteria | All "(proposed)" criteria from requirements.md carried in as written | Q5 A |
| Story format | Standard "As a [persona], I want [capability], so that [benefit]", with unique ID and FR-* / D* traceability | Q3 A |
| Personas | Standard depth plus typical week walkthroughs; role names only (no named characters) | Q6 C, Q7 B |
| Future features | Full stories with acceptance criteria, marked "Future", kept separate from the MVP story set | Q8 B, Clarification 4 A |
| Priority | MoSCoW label on every story | Q10 A |

## Approval Requested

Approve this story approach so generation (Part B) can start. Reply "Approve" or describe changes.

---

## Notes
- This plan covers stories and personas only. Prioritisation, sprint planning and technical design are out of scope for this stage (AIDLC Step 11).
- Once all answers are provided, I will check them for ambiguity before generating the stories.
