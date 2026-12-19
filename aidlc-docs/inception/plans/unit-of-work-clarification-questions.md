# Unit of Work Clarification Questions

Your answers to the unit-of-work plan are recorded (commit 812f72b). Two pairs of answers need clarification before I can generate the unit artifacts. Please fill in the `[Answer]:` tags.

Recorded answers: Q1 A, Q2 A, Q3 B, Q4 A, Q5 B, Q6 A, Q7 A, Q8 B.

---

## Clarification 1 - Number of units vs worker placement (Q1 A vs Q8 B)
Q1 A chose three units: Backend, Mobile app and Manager web app. Q8 B chose a separate unit for the background worker, which makes four units.

A) Keep three units (Q1 A). The worker code lives inside Unit 1 Backend and is built as a second container image (Q8 option A)
B) Four units (Q8 B). Backend API, Background worker, Mobile app and Manager web app, each with its own build and deployment
C) Other (please describe after [Answer]: tag below)

[Answer]: 

## Clarification 2 - Shared code vs API contract (Q2 A vs Q3 B)
Q2 A includes a shared package for common types. Q3 B chose an OpenAPI contract, with clients generated from it. Both can apply, but they overlap for the API types.

A) Shared TypeScript package for domain types, validation and the API types. Also publish an OpenAPI document generated from the backend, used for documentation and for checking the contract only (no generated client code)
B) OpenAPI contract is the single source of API types. Clients are generated from it. The shared package holds only domain validation rules that are not part of the API (for example, the recurrence rules)
C) Other (please describe after [Answer]: tag below)

[Answer]: 
