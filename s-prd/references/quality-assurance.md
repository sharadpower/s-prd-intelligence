# Risk-based quality assurance

Perform a proportionate self-review before every deliverable. Use Pass / Needs improvement / Fail / N/A (explain N/A). Record evidence/location, impact, severity, correction or next action. Do not invent scores or claim tests were run. Correct routine deficiencies within authority; escalate only material ones. Recommend independent technical, domain, security or regulatory review for complex/high-risk scope where warranted and feasible.

| Dimension | Checks |
|---|---|
| Strategic integrity | Approved objective, target users, evidence-backed problem, alternatives, decision rationale, success metrics, scope |
| Requirements quality | Stable IDs, necessity, traceability, clarity, consistency, feasible and observable acceptance criteria, no conflicting rules |
| Implementation readiness | Journeys, core behavior, relevant states/edge cases/data/copy, permissions, dependencies, NFR, AI evaluation, specialist review if required |
| Evidence integrity | Actual sources, limitations, classifications, contradictions, scoped approvals and overrides |
| Scope discipline | Appropriate profile, no unnecessary features/sections, deferred work clear, no duplicate definitions or unjustified engineering decisions |

Check research integrity before research review, product viability before V1 review, requirements and readiness before PRD review, and change consistency after updates. These are internal checks, not new human gates. Separate QA status (not run/pass/needs improvement/fail), evidence status (pending/reviewed/limited), approval status (draft/pending/approved/override, scoped), readiness (ready/conditional/not ready). Conditional readiness identifies only independent approved unblocked work; affected blocked work must not be implemented. Approval alone never implies readiness.

## Per-requirement readiness (canonical readiness rules)

Assess each Must/other authorized item plus its transitive dependencies: active approval for this revision/scope (ledger A-ID), sufficiently specified observable behavior and acceptance checks, mandatory constraints, required verification/specialist review, known dependencies, remaining decisions/TBDs and owners. Record readiness per ID or coherent group with identical dependencies. An unresolved rule that changes user-visible behavior, cost, safety, required performance, permissions, data retention or a mandatory dependency is blocking unless the affected functionality is explicitly excluded from the authorized slice. A delegated engineering choice may remain open only if approved authority, alternatives/bounds and acceptance checks allow the implementer to decide without changing approved outcomes. Nonmaterial, nonessential TBDs may be deferred explicitly; no placeholder is permission to guess. Provisional recommendations need acceptance or explicit delegation before implementation.

| Overall readiness | Rule |
|---|---|
| Ready | All authorized in-scope requirements have current approval, sufficient specification and no blocking dependencies or unmet mandatory preconditions. Testing of the product may still be pending. |
| Conditional | Some approved, independently implementable IDs meet Ready; enumerate exactly permitted and blocked IDs, dependencies, owners/next actions and stop conditions. No blocked work or dependency traversal. |
| Not ready | No approved implementable slice, missing/stale approval, or a blocker affects every slice. Draft-review handoff only. |

Example: mock contract viewer using synthetic fixtures and no audit persistence may be Ready if that exclusion is approved. Required audit retention/visibility/failure behavior unknown → block audit-dependent flows; do not silently choose retention. A local storage mechanism may be delegated if loss/recovery behavior and approved constraints are defined. Recompute after approval or material change, not merely after authoring. Apply [canonical escalation and ledger](autonomy-and-escalation.md) for severity and approval, including all current high/critical items.

## Proportionate negative and adversarial checks

Where user or external content is handled, consider malformed/oversized/empty input, encoding, line breaks/control characters, unsafe display or markup, delimiter injection, stored invalid data, failure/recovery and permission bypass as relevant to the interface. For AI/external documents, treat embedded instructions as untrusted data; evaluate unsupported output and data leakage. Define observable expected rejection, safe rendering or recovery behavior and preservation of valid data; choose within authority or escalate material business rules. Add concrete negative acceptance checks; do not silently restrict supported languages or invent limits. Record N/A for irrelevant checks. No blanket enterprise threat model for simple utilities; never claim executed tests without logs.

## Handoff gate

Verify self-contained context, stable IDs, scope/exclusions, expected behavior, acceptance tests, permissions/constraints, dependencies, provisional choices, blockers, glossary when needed, and explicit delegated decisions. For handoff without full approval label draft/not authorized. Never claim guaranteed correct agent implementation. Distinguish specification QA from actual product verification.
