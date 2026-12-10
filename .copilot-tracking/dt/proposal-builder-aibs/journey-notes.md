<!-- markdownlint-disable-file -->

# Journey Notes

## Artifact Metadata

* Evidence type: Documented process model; not an observed user journey
* Date: 2026-12-10
* Source: User-provided current-process account in this session (2026-12-10); .copilot-tracking/research/2026-12-10/proposal-manager-aibs-context-discovery-research.md; .copilot-tracking/research/2026-12-10/proposal-manager-aibs-lean-canvas-research.md
* Status: Partial; reported stages and pain points are captured, but direct observation and measures are unavailable

## Scenario

* Users: Sales, pre-sales, solution architects, and pre-sales managers are named in the user's account. Ownership and buyer roles remain unknown.
* Starting context: Sales enters initial requirements in the pre-sales CRM.
* Intended outcome: The proposal is checked, approved, and validated by the team; subsequent customer release and delivery handover are not confirmed as part of this reported flow.

## Documented Process Stages

| Stage | Documented activity | User thoughts or questions | Pain points | Basis and source |
|---|---|---|---|---|
| Initial requirements | Sales enters initial requirements into the pre-sales CRM | Unknown; no participant account supplied | Manual data gathering is reported across the process; stage-specific friction is unknown | Reported by the user in this session, 2026-12-10 |
| Review and clarification | Pre-sales and solution architects review the CRM information and work with sales | Unknown | Back-and-forth communication is reported; frequency and duration are unknown | Reported by the user in this session, 2026-12-10 |
| Proposal drafting | Pre-sales or solution architects build the proposal from the provided information | Unknown | Manual documentation and slower, error-prone work are reported; no baseline is supplied | Reported by the user in this session, 2026-12-10 |
| Team check and approval | The proposal is submitted to the team for checking, approval, and validation | Unknown; exact reviewers and criteria are unspecified | No stage-specific pain is established | Reported by the user in this session, 2026-12-10 |

These stages reflect the user's reported current process, not direct observation or a formal participant study. The existing pre-sales framework describes a standard proposal template, customer-facing release, and delivery handover; whether those details match this reported flow is unresolved.

## Conditional Exception Context

* **Reported by the user** — The solution needs access to sales CRM opportunity information, and the pre-sales manager and team check and validate proposals. Formal approval status, access permissions, and validation criteria are not supplied.
* **Reported in the research synthesis** — A draft service SOP describes entitlement checks and escalation for scope expansion or resource exceptions within its specific service workflow. It does not establish that an exception occurred, that the SOP is approved, or that its rules apply to all proposals.

## Key Pain Points

* **Reported by the user** — Proposal building requires manual information gathering, back-and-forth communication, and documentation; the process is described as slower and prone to errors.
* **Open question** — The frequency, duration, error rate, and impact of these difficulties have not been measured.

## Decisions

* **Reported by the user** — GitHub Copilot is fixed as the AI tool; the implementation and integrations remain undecided.
* **Reported by the user** — The stated access need is sales CRM opportunity information; the stated review is checking and validation by the pre-sales manager and team.
* **Open question** — Formal control approval, detailed permissions, the primary solution owner, and AI controls remain undecided or unverified.

## Cross-Journey Findings

* **Reported by the user** — The current flow uses CRM requirements, collaborative clarification, proposal drafting by pre-sales or solution architects, and team review.
* **Reported synthesis** — Existing templates and review activities should be treated as a baseline for comparison, not proof that an AI tool is needed. The user's description of drafting “from scratch” needs reconciliation with the framework's standard-template description.

## Unresolved Questions

* **Open question** — Who owns or buys the solution, beyond the reported roles involved in the process?
* **Open question** — Does “from scratch” mean without reusable templates, and how does it relate to the framework's standard-template step?
* **Open question** — What baseline measures quantify effort, back-and-forth, errors, or impact?
* **Open question** — Who specifically approves the proposal, and what validation criteria and CRM permissions are formally approved?
* **Open question** — Do customer-facing release and delivery handover occur in the current flow?

## Evidence Status

* Observed: No direct observation supplied
* Reported: User-provided process and pain-point account; process statements attributed to underlying documents in the cited research syntheses
* Assumed: None recorded
* Open questions: Ownership, drafting-template meaning, measured impact, approval criteria, CRM permissions, and downstream handoffs
* Source availability: The user declined to provide additional unread files or unanalyzed images at this time

## Responsible AI Experience Draft

* Evidence type: Preliminary design proposals and potential harms; not observed incidents or approved controls
* Date: 2026-12-10
* Sources: User-reported GitHub Copilot selection and workflow; [preliminary RAI plan](../../rai-plans/proposal-builder-aibs/rai-plan.md)
* Status: Proposed for human review; classification and impact assessment remain incomplete

| Experience stage | Potential harm | Proposed design requirement or mitigation |
|---|---|---|
| Intake | Unauthorized exposure of CRM opportunity information | Confirm permitted sources and access before retrieval; show missing or denied access and permit manual continuation. |
| Clarification | Instructions hidden in source content could redirect the assistant | Treat source content as data, constrain actions, and let users flag suspicious content. Test with synthetic adversarial examples. |
| Drafting | Unsupported scope, pricing, or technical claims could mislead reviewers or recipients | Distinguish generated content from sources, provide available source references, and flag missing or conflicting information for correction. |
| Team review | Reviewers could over-trust generated text or misunderstand approval responsibility | Make the responsible reviewer and review state clear; require human verification and approval before any proposed submission. |
| Across project types | Missing or uneven template coverage could produce incomplete proposals | Identify the project type, flag unsupported requirements, and compare quality across representative synthetic cases. |
| Error recovery | Unavailable sources or conflicting inputs could result in an apparently complete but unreliable draft | Show a clear error or unresolved state and allow the author to continue through the existing manual process. |

These are proposals, not evidence that the controls exist. GitHub Copilot is the selected tool; CRM connectivity, permissions, model behavior, and Teams or Outlook integrations remain unconfirmed. Keep customer and regulated data out of the repository. Validate the proposed experience with authors, sales, reviewers, and data owners using approved synthetic or public examples, and agree success criteria before testing.

## Accessibility Experience Proposals

* Evidence type: Preliminary user-need hypotheses and design proposals; not observed barriers or verified controls
* Date: 2026-12-10
* Sources: The reported journey, the unvalidated [intake sketch](screens/proposal-intake-review.md), and the [accessibility discovery plan](../../accessibility/proposal-builder-aibs/discovery-plan.md)
* Status: Proposed for qualified human review; surfaces, supported assistive technologies, and framework targets remain open

For any confirmed project-owned interface, plan keyboard access and visible focus across intake, drafting, and review; clear labels and recoverable errors; readable, resizable content; and status and generated-content updates that do not depend on color or visual attention alone. Consider accessible proposal documents and source references in the final supported formats. Verify the journey with keyboard and assistive-technology testing; automated scans alone cannot establish accessibility.

Confirm the delivery host, ownership of GitHub Copilot and CRM surfaces, supported environments, applicable commitments, and existing evidence before converting these proposals into implementation requirements. No accessibility conformance is claimed.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
