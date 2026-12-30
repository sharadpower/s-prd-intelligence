<p align="center">
  <img src="assets/banner.webp" alt="S-PRD Intelligence — Think. Validate. Specify." width="100%" />
</p>

<h1 align="center">S-PRD Intelligence</h1>
<p align="center"><strong>From product ideas to evidence-driven specifications.</strong></p>
<p align="center">v0.2.0 · MIT License · AI Agent Skill</p>
<p align="center">Developed by <strong>Sharad Sharma</strong></p>
<p align="center">
  <a href="#why-s-prd">Why S-PRD</a> &nbsp;·&nbsp;
  <a href="#how-it-works">Methodology</a> &nbsp;·&nbsp;
  <a href="#design-decisions">Design decisions</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="s-prd/SKILL.md">Explore the skill</a>
</p>

## Why S-PRD?

**A well-written PRD cannot rescue a poorly validated product idea.**

S-PRD Intelligence is a modular AI agent skill for product discovery, requirements engineering and decision governance. It treats a product idea as a hypothesis to investigate, not an instruction to build.

Rather than jumping straight into features, S-PRD is designed to research the problem, challenge assumptions, evaluate alternatives and assess viability before translating approved decisions into implementation-ready requirements.

> AI-led execution. Evidence-led recommendations. Human-controlled consequential decisions.

Built for product owners, business analysts, product consultants and AI-assisted engineering teams.

## What it does

| Capability | Outcome |
| :--- | :--- |
| **Discover** | Source-backed research, competing solutions, assumptions and unresolved questions. |
| **Validate** | Product viability assessment, measurable success criteria and a Go / Validate / Pivot / No-Go recommendation. |
| **Specify** | Prioritised requirements, user journeys, business rules, data and interaction specifications where relevant, and testable acceptance criteria. |
| **Govern** | Revision-scoped approvals, risk escalation, change traceability and implementation readiness checks. |
| **Hand off** | An approved, self-contained specification for an engineering team or another AI agent. |

## How it works

![S-PRD workflow: product idea, research and approval, V1 direction and approval, V2 requirements and approval, readiness checks, and approved or conditional handoff. Revision loops return each approval to its preceding stage.](assets/methodology.svg)

Approvals apply to explicit revisions and scope. Critical blockers prevent affected work from proceeding, even when acknowledged. The AI can handle routine decisions within delegated authority; consequential decisions remain with the human.

## Design decisions

The framework is organised around nine principles that connect product strategy with implementation readiness.

| Principle | Design intent |
| :--- | :--- |
| Critical collaboration | Challenge weak assumptions and offer reasoned alternatives, without manufacturing objections. |
| Adaptive discovery | Research independently where possible; ask questions when answers materially affect a decision. |
| Evidence governance | Distinguish verified facts, user statements, assumptions, inferences, conflicts and unknowns. |
| Product viability | Assess value, usability, technical feasibility and business viability alongside relevant cross-cutting risks. |
| Requirements engineering | Maintain stable requirement IDs, rationale, dependencies and observable acceptance criteria. |
| Modular specification | Separate product requirements (what and why), technical design (how) and development planning (sequence). |
| Minimum sufficient specification | Match documentation depth to complexity and risk: Lightweight, Standard or Enterprise. |
| Risk-based autonomy and QA | Escalate consequential decisions and check evidence, scope, consistency and readiness. |
| Modular skill architecture | Load focused reference guides and reusable templates when needed. |

These design choices reflect a practical approach to AI-enabled business analysis: give an agent room to investigate and reason, while making its recommendations reviewable and its authority explicit.

## Four operating modes

| Mode | Use it when you need to… |
| :--- | :--- |
| **A — Create** | Investigate a new idea and define approved product requirements. |
| **B — Audit** | Evaluate an existing PRD for gaps, risks, consistency and readiness. |
| **C — Update** | Integrate requirement changes, analyse downstream impact and track affected approvals. |
| **D — Handoff** | Prepare approved requirements for an engineer or an AI development agent. |

## Quick start

Install the complete [`s-prd/`](s-prd/) directory in your compatible agent’s skills directory. Keep the references and templates together with `SKILL.md`. Refresh the agent and verify discovery before invoking the skill.

In Codex, start with:

```text
$s-prd
Help me assess a product idea, challenge my assumptions, and define
an evidence-driven MVP. Identify what must be validated before we
commit to development.
```

Or ask it to audit, update or hand off an existing PRD. The skill is designed to support specification work; it does not build or deploy the application merely because a PRD has been approved.

## Explore the implementation

```text
s-prd-intelligence/
├── README.md
├── LICENSE
├── ATTRIBUTION.md
├── assets/
│   ├── banner.webp
│   └── methodology.svg
├── s-prd/
│   ├── SKILL.md               # Core instructions and operating modes
│   ├── LICENSE
│   ├── ATTRIBUTION.md
│   ├── references/           # Six methodology guides
│   └── assets/               # Six reusable document templates
└── docs/
    └── activation-verification.md
```

Start with [`SKILL.md`](s-prd/SKILL.md), then explore the [methodology guides](s-prd/references/) and [document templates](s-prd/assets/).

## Verification and limitations

Version 0.2.0 is an early release candidate. A reported fresh-process Codex Cloud smoke test confirmed explicit skill invocation and accessibility of its supporting files. Interactive catalog visibility, broader behavioural validation and compatibility across clients remain unverified. See [activation verification](docs/activation-verification.md).

The framework is not a guarantee of product success, model accuracy, compliance or production readiness. Research and requirements must be reviewed in the context of each project.

## About the project

Developed by **Sharad Sharma** with AI assistance as a practical demonstration of product intelligence, requirements engineering and responsible AI workflow design.

S-PRD builds on [PRD Writer by Chitu](https://github.com/chituai/prd-writer) and extends its foundations with adaptive research, evidence and risk governance, requirements traceability, documentation profiles, conditional autonomy, versioned approvals, quality gates and technical handoffs.

Licensed under [MIT](LICENSE). The original copyright and permission notices are preserved. See [attribution](ATTRIBUTION.md) for upstream provenance. This is not an official Chitu release or endorsement.

---

<p align="center"><strong>Think. Validate. Specify.</strong></p>
