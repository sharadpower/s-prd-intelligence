# Requirements engineering

## Profiles

Lightweight: compact core, stable IDs, rationale/source, priorities, observable acceptance criteria, essential states/risks/dependencies and scope. Standard: add detailed core feature specs, key wireframes, data/copy/integration details as relevant, structured traceability and tests for key requirements. Enterprise: comprehensive relevant controls, complex workflows, traceability, security/compliance, migration, validation and independent review as warranted. Recommend, explain and obtain profile approval in an existing gate. Never remove critical controls for brevity.

## Classification and traceability

Business (BR), stakeholder (SR), functional (FR), non-functional (NFR), transition (TR), acceptance criteria (AC), test (TC). Stable IDs are unique within the project; reuse IDs on updates, retire rather than recycle. Link each requirement to an approved objective, stakeholder need, evidence or necessary dependency/risk. A simple inline source link is enough for lightweight work. Separate user stories (as a [role], I want [capability], so that [benefit]) from verifiable system behavior. Not every requirement needs a user story. Priorities: Must (current MVP), Should (important if capacity), Could (optional), Deferred (not current scope). Explain exceptions and dependencies; avoid making everything Must.

## Core feature specification (apply relevant fields)

- ID/name, source/rationale, priority, approval status, user role and goal, preconditions/trigger, expected observable behavior, business rules, dependencies and permissions.
- Main journey and exception paths (Mermaid or plain steps); show key page wireframe (ASCII is acceptable) only when layout matters. Avoid pixel-level design unless essential.
- Interaction feedback, destructive-operation confirmations, empty-state guidance and recovery. For each core interactive element specify default, loading, success, failure, disabled and empty states where applicable, including user actions and preventing duplicate actions. Note why any important state is N/A.
- Boundary conditions: empty/oversized/invalid inputs, timeouts/network failures, permissions, concurrent changes, duplicate submissions, cancellation/recovery where relevant. Consider malformed encoding, unexpected line breaks/control characters, unsafe output rendering and untrusted input/content where relevant (see [QA](quality-assurance.md)). Specify rejection or safe rendering, failure recovery and preservation of valid data; do not invent business limits or unnecessarily restrict languages. Use approved constraints or explicit TBD.
- Content types (if relevant): display, interaction, loading and fallback for images/PDF/links/video or other formats.
- Data fields: name, type, required, default, format, length/size, validation, relationship, retention or access when relevant. Distinguish conceptual data from physical database design.
- Product copy: define tone and separate developer field descriptions from UI text. Specify action labels, clear errors with next action, empty/loading/success states and consequential confirmations. Include accessibility requirements where applicable.
- Acceptance criteria: observable Given/When/Then or equivalent, normal and material negative paths, objective thresholds where known. Link to tests where useful; a proposed test is not an executed test.

## Additional modules as needed

Integrations: required capabilities, authentication, permissions, data exchange, failure handling, limits, costs and dependencies; verify material claims. Non-functional: performance conditions/thresholds, reliability, compatibility, security, privacy, accessibility, retention, recovery and monitoring as relevant. AI: inputs/outputs, grounding, unsupported claim handling, evaluation data and metrics, guardrails, failure/fallback, human review, sensitive data and cost/latency constraints as relevant. Transition: migration, onboarding, operational ownership, rollback. Use `[TBD: next action/owner]` where no approved measurable value exists. Do not treat a TBD critical constraint as implementation-ready.

## Change control

Keep a stable vocabulary and one authoritative requirement definition; link rather than duplicate. Track change impact on objectives, requirements, journeys, data, tests, dependencies and risks. Update affected items and record old/new values and scoped approvals via the [canonical ledger](autonomy-and-escalation.md); never silently overwrite unrelated requirements.
