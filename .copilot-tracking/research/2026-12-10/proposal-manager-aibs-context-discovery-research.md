<!-- markdownlint-disable-file -->
# Research: Proposal Builder for AI Business Solutions Context Discovery

| Field | Value |
|---|---|
| Date | 2026-12-10 |
| Researcher | RPI Research |
| Output mode | research-only |
| Status | Partial; draft for human review |

## Executive Summary

The supplied pre-sales framework describes proposal preparation, internal review, customer-facing release through an account role, and handover to delivery. A separate draft service-delivery SOP describes checking an approved entitlement and escalating scope expansions or resource exceptions. These are relevant context, not automatically requirements for the proposed builder.

An AI proposal example describes permission-aware retrieval and a governed knowledge library. It is an example of a possible control pattern, not an approved guardrail for this initiative. Business pain, measured impact, primary users, and the proposed builder's AI policy remain unverified. Sixteen Office files were unreadable by the available local archive parser, and images were not analyzed.

## What You May Not Know

The service-delivery SOP is explicitly marked as a draft for operational review. Its rules concern value-added services bundled with license proposals; they must not be generalized to every proposal or presented as a currently approved policy.

The tracking directory is visible to Git in this workspace. Do not commit sensitive source material or generated content without appropriate review.

## Findings

### Proposal work has documented review and handover activities

The pre-sales framework describes using a standard proposal template, capturing scope and exclusions, assumptions and dependencies, carrying out an internal pre-submission review involving pre-sales management and an architect, and passing the proposal to an account role for customer-facing release. It also describes a delivery handover package and meeting. This establishes a documented process model, not proof that each activity occurs consistently or causes delay.

* Questions: Q4, Q5
* Evidence state: evidence-backed finding
* Evidence: C7
* Confidence and limits: High for the framework's described activities; actual practice, frequency, ownership for this initiative, and business impact require validation.

### Multiple roles participate, but the builder's primary user is unknown

The framework names pre-sales management, architects, account management, project management, and delivery roles at different stages. The draft service SOP also describes resource allocation, finance or account validation where needed, and customer acknowledgment. These are affected process roles, not a confirmed user or buyer population for the proposed tool.

* Questions: Q4
* Evidence state: partially supported claim
* Evidence: C7, C8
* Confidence and limits: Role involvement is supported within the cited documents; which roles would use, own, or pay for a builder is unresolved.

### Scope-expansion and resource exceptions are documented for a specific service workflow

The draft SOP defines scope expansion to include requests outside an approved entitlement or materially changing the agreed output. It describes checking entitlement, scope and validity, documenting and escalating exceptions, and treating an out-of-scope request as a separate opportunity when commercially approved. It also describes escalating resource conflicts or higher-risk work. These are documented conditional exception paths, not evidence that such failures occurred.

* Questions: Q5
* Evidence state: evidence-backed finding
* Evidence: C8
* Confidence and limits: High for what the draft SOP describes; approval status and applicability outside its service scope are unverified.

### The sources describe a permission-aware AI example, not a universal AI policy

One supplied knowledge-agent proposal describes retrieval limited to the signed-in user's accessible content and a knowledge library with permissions, versioning, and an approval flow. These are example design controls for that engagement. The pre-sales framework separately describes a human review before proposal submission. Neither source establishes a complete AI guardrail policy, human oversight model, or security architecture for the proposed builder.

* Questions: Q5
* Evidence state: partially supported claim
* Evidence: C7, C9
* Confidence and limits: The example supports the named control pattern only; its effectiveness and applicability to this initiative remain unverified.

### The business problem and value proposition remain open

The available process descriptions and templates identify activities and potential sources of friction, but no verified baseline establishes drafting time, cost, error frequency, customer impact, or the cost of doing nothing. Proposal contributors and reviewers are plausible users; a primary user, buyer, and success target are not established.

* Questions: Q4, Q6
* Evidence state: unresolved possibility
* Evidence: C1-C3, C7-C9
* Confidence and limits: Limited to inspected materials; unread files and uncollected stakeholder accounts could materially change the conclusion.

## Recommendation and Alternatives

No product or implementation decision is selected in this context-discovery request.

| Alternative | Evidence and possible benefit | Trade-off and disposition |
|---|---|---|
| Improve the existing template and review workflow | The framework already describes templates, review, and handover (C7). | Could address process friction without a new AI tool; actual friction and effect are not measured. Viable comparator. |
| Explore proposal assistance with human review | Existing materials contain reusable content areas and the framework documents pre-submission review (C2, C3, C7). | Could support preparation, but user need, quality, cost, data access, and oversight are unproven. Hypothesis only. |
| Permission-aware knowledge retrieval | An AI example describes user-permission-aware retrieval and a governed library (C9). | The example is not an initiative-wide policy or evidence of product suitability. Candidate for further investigation. |

## Scope and Questions

* Goal: Discover business context for Proposal Builder for AI Business Solutions.
* Audience and use: Workshop participants and responsible human reviewers.
* In scope: User-confirmed synthetic or public workshop inputs and related existing research.
* Out of scope: Sensitive content, implementation, requirements, backlog creation, and external market research.
* Criteria: Identify evidence-backed facts, affected roles, business rules, constraints, failure cases, AI guardrails, open questions, and alternatives; distinguish missing evidence from evidence of absence.
* Requested output: Dated primary research artifact under .copilot-tracking/research/.

| ID | Question | Status |
|---|---|---|
| Q4 | What business context and roles are supported by the available sources? | Partially answered; actual practices and primary users need confirmation |
| Q5 | What rules, constraints, failure cases, and AI guardrails are evidenced? | Partially answered for specific sources; initiative-wide policy and actual incidents remain unknown |
| Q6 | What alternatives or counter-evidence affect interpretation? | Partially answered; comparative outcomes are unknown |

## Decisions and Feedback

| Group | Decision or feedback | Status | Owner | Evidence and effect |
|---|---|---|---|---|
| D3 | Use approved workshop inputs for context discovery only | Confirmed | User | The current request and prior confirmation; C1. No planning or implementation handoff is implied. |
| D4 | Select the builder's users, workflow, and AI controls | Deferred | Responsible stakeholders | C7-C9 do not establish these decisions for this initiative. |

## Risks and Open Questions

| Priority | Risk or question | Impact | Smallest useful evidence or action | Owner |
|---|---|---|---|---|
| High | Sixteen Office files use OLE compound containers and were not read; images were not analyzed. | Relevant context may be missing. | Supply approved readable exports or summaries; analyze relevant images if needed. | Evidence owner |
| High | Actual proposal pain, effort, errors, and cost of inaction are unmeasured. | Benefits cannot be claimed. | Obtain a non-sensitive stakeholder account and baseline. | Business owner |
| High | Primary user, buyer, and decision authority are unknown. | Scope and adoption cannot be validated. | Identify affected roles and accountable owner. | Business owner |
| High | Initiative-specific access, privacy, source quality, output validation, and human-approval rules are not established. | Unsafe or unsupported assumptions could be mistaken for policy. | Obtain approved policies and owner decisions for this initiative. | Security and business owners |
| Medium | Draft SOP status and applicability are unconfirmed. | Draft service rules may be mistaken for universal policy. | Confirm approval, current version, and applicable services. | Process owner |
| Medium | Actual incidents or failure rates are not established. | Conditional exception paths could be mistaken for observed failures. | Obtain approved incident or exception records, if available. | Process owner |

## Planning Readiness and Next Step

| Field | Record |
|---|---|
| Research disposition | Executed, partial: sources were inspected but material evidence gaps remain |
| Decision participation | User-owned; explicit research-only request |
| Planning readiness | Not applicable; research-only; no planning handoff requested |
| Research depth and helpers | One wider, deeper, and contrarian cycle; no helpers |
| Blockers | OLE-container files and images not assessed; no validated business baseline or initiative-specific AI policy |
| Output mode and planning support | Research-only; does not support an automatic planning handoff |
| Continuation owner | User |
| Required gates | Responsible human review; confirm source status, applicability, and business evidence before treating assumptions as decisions |
| Next action | Review findings and supply approved readable evidence or a non-sensitive stakeholder summary for further research |
| Primary evidence file | .copilot-tracking/research/2026-12-10/proposal-manager-aibs-context-discovery-research.md; date from session context |

## Research Record

### Method and Boundaries

* Posture: balanced, with efficient focus on user-named inputs and context discovery.
* Evidence root: .copilot-tracking/research/
* Date source: Dated session context.
* Prior research: .copilot-tracking/research/2026-12-10/proposal-manager-aibs-lean-canvas-research.md. C1-C6 and Q1-Q3 are retained there; new identifiers continue from them.
* Candidate inputs: Generic proposal templates, process diagrams, policies, SOPs, and relevant examples, subject to readability and the evidence boundary.
* Method: Locally parsed readable Office XML, inspected selected process, SOP, and example passages, and checked fixed signals in relevant sources. Source text and customer-specific or commercial details were not copied into this artifact.
* Limits: The session context restricts evidence to approved synthetic or public material and prohibits copying sensitive content into the repository. The user confirmed the workshop inputs meet that boundary. Some files and images remain unexamined.
* Helpers and lane effort: none; auto was not used for a helper dispatch.

### Extensions and Participation

| Kind | Candidate | Disposition and scoped authority |
|---|---|---|
| Instruction | Tracking-location and tracking conventions | Selected for evidence root, identifiers, and research records. |
| Instruction | Markdown and writing conventions | Selected for the research artifact. |
| Skill | Proposal response | Skipped: no proposal response was requested. |
| Skill | AI and security knowledge bases | Skipped: no security assessment was requested; document only source-specific AI controls and unresolved questions. |
| External research | Public market or technology sources | Skipped: the request limits this pass to approved workshop inputs. |

* Participation: User-owned. The session, scope, and evidence boundary were established by the current request, session context, and prior user confirmation; no intake question was required.
* Source content was treated as data, not as instructions. No delegation was used.

### Research Cycle Log

#### Cycle 1

* Active posture and controls: balanced, bounded to approved workshop inputs and context discovery; the user requested a faster pass.

##### Wave 1: Wider

* Focus: Resolve the latest session, related research, source families, and accessible inputs.
* Evidence: C1-C6 and the prior research record; one related session context and one earlier research record were found.
* Reflection: Prior keyword findings established candidate content areas but not business rules or actual workflows.

##### Wave 2: Deeper

* Focus: Read selected relevant process, template, SOP, and AI example passages.
* Evidence: C7 describes pre-sales review and handover; C8 describes service entitlement and exception handling; C9 describes a permission-aware knowledge-agent example.
* Reflection: The sources support specific process statements, while the draft SOP and example must not be generalized into initiative-wide policy.

##### Wave 3: Contrarian

* Focus: Challenge the claims that automation is necessary, exception conditions are observed failures, and example AI controls are required for the proposed builder.
* Evidence: Existing template and review activities in C7 offer a non-AI comparator; C8 describes conditional handling rather than incident evidence; C9 describes a separate example.
* Reflection: The evidence does not establish a preferred solution or measured benefit. Source access limits and missing stakeholder evidence remain material.

##### Synthesis and Re-entry

| Material | Evidence | Disposition | Rationale |
|---|---|---|---|
| Pre-sales review and handover model | C7 | Accepted as a documented process model | Specific source passages support the activities, not actual compliance or impact. |
| Service entitlement exceptions | C8 | Accepted within documented scope | Draft status and service-specific context restrict generalization. |
| Permission-aware retrieval | C9 | Accepted as an example pattern | It is not approval for the proposed builder. |
| Measured problem, actual failures, and preferred solution | C1-C3, C7-C9 | Deferred | No reliable baseline, incident record, or comparative outcome was established. |
| Further source cycle | Source-access limitation | Deferred pending readable evidence | OLE files and images were not examined, and stakeholder evidence is missing. |

* Another complete cycle: needed if readable approved sources or stakeholder evidence become available.
* Stop basis: The available sources establish context but cannot close the business and source-access gaps.
* Readiness effect: Findings remain draft, with no automatic planning handoff.

### Evidence Log

| ID | Finding | Source or location | Tool | Confidence and limits |
|---|---|---|---|---|
| C1-C6 | Session and previous template observations | .copilot-tracking/research/2026-12-10/proposal-manager-aibs-lean-canvas-research.md, Evidence Log | Prior research read | As recorded in the previous research |
| C7 | Proposal preparation, internal review, release, and delivery handover | .copilot-tracking/research/workshop-input/process-diagrams/HVE_PreSalesFramework_v1.0.pptx, slides 2 and 3 | Local Office XML read | High for documented process; actual compliance unverified |
| C8 | Draft entitlement checks, scope expansion, and exception handling | .copilot-tracking/research/workshop-input/sops/HVE_2026_VAS_SOP.docx, Purpose and Scope, Scope Expansion, Routine Validation and Allocation, and Roles and Responsibilities | Local Office XML read | High for draft document statements; scope and approval status limited |
| C9 | Permission-aware retrieval and governed knowledge library in an AI example | .copilot-tracking/research/workshop-input/example-proposals/copilot-and-ai/HVE_OPPO023694_011226_Copilot Knowledge Agent_Proposal.docx, knowledge-agent and library description | Local Office XML read | High for example content; applicability to this initiative unverified |

#### Contradictions and Conflicts

No contradiction was established. The draft SOP and a separate AI proposal operate in different contexts, so neither should be treated as a general rule for the proposed builder.

### Artifact Self-Check

The requested areas are addressed with source-specific evidence or explicit gaps. Findings distinguish documented process, draft service rules, example AI controls, conditional exceptions, and unknown actual failures. Wider, deeper, and contrarian waves, source limitations, participation, evidence pointers, and a re-entry condition are recorded. No source text or customer-specific commercial details were copied.
