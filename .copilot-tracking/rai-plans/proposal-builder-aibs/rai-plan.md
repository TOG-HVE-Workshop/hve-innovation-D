<!-- markdownlint-disable-file -->

# Responsible AI Scoping and Experience Draft Handoff

* Date: 2026-12-10
* Status: Preliminary Phase 1 scoping and suggested design considerations; not a completed risk classification, standards mapping, or impact assessment
* Framework: NIST AI Risk Management Framework 1.0, National Institute of Standards and Technology, U.S. Government work; https://www.nist.gov/itl/ai-risk-management-framework
* Sources: User statements in this session; .copilot-tracking/dt/proposal-builder-aibs/journey-notes.md; .copilot-tracking/dt/proposal-builder-aibs/method-01-scope/scope-boundaries.md; .copilot-tracking/ux-artifacts/proposal-builder-aibs/proposal-builder-experience/prepare-handoff.md
* Evidence boundary: Use only approved synthetic or public workshop material in this repository; do not copy customer, regulated, confidential, or production information. Production use and authorized data access are separate decisions.

## System Definition

**Reported:** Pre-Sales and Solution Architects prepare proposals for AI Business Solutions projects, including but not limited to tenant migration. Sales provides initial CRM requirements; proposal authors clarify them, use templates, and submit the proposal for team checking and validation. GitHub Copilot is fixed as the AI tool. Manual gathering and communication are described as slow and error-prone; no impact baseline was supplied.

**Open:** The exact Copilot workflow, model, deployment, CRM integration, data flow, retention, access permissions, user interface, and boundaries on AI actions are not confirmed. The existing UX handoff also proposes Microsoft 365 Copilot, Teams, and Outlook ideas; these are unverified alternatives and must not be presented as the selected GitHub Copilot design.

### AI Component Inventory

| Component | Purpose and evidence | Inputs and outputs | Status |
|---|---|---|---|
| GitHub Copilot | User-selected AI capability; intended to assist proposal work | Possible proposal-related inputs and draft output; exact integration and model unknown | Reported tool selection; workflow is unconfirmed |
| CRM opportunity source | Sales provides initial requirements | Opportunity information; fields, access and transfer methods unknown | Reported source; AI access unconfirmed |
| Proposal templates | Authors use templates in the tenant-migration example | Template content and proposal draft | Reported example; applicability across project types unknown |
| Team review | Pre-Sales manager and team check and validate proposals | Draft and review feedback | Reported current process; exact authorization and criteria unknown |

## Stakeholder Impact

* Pre-Sales and Solution Architects: draft authors and primary users, reported by the user.
* Sales: provides requirements and participates in clarification, reported by the user.
* Pre-Sales manager and team: check and validate proposals, reported by the user.
* Proposal recipients and delivery teams: potential downstream stakeholders; actual handoff and effects need confirmation.
* CRM, GitHub Copilot, security and privacy owners: potential reviewers for access and operational decisions; ownership not confirmed.

## Preliminary Experience Considerations

These are **proposed requirements and mitigations**, not existing controls, validated risks, or compliance conclusions. Formal classification and assessment follow the phase gates.

| Potential harm or failure | Proposed requirement or mitigation idea | Experience draft update to consider | Evidence needed |
|---|---|---|---|
| Fabricated scope, pricing, technical claims, or omitted exclusions could mislead reviewers or recipients | Ground draft claims in approved sources; distinguish missing, stale, and unsupported information; require author and team verification | Show editable draft, accessible source references where available, and unresolved fields; permit correction before submission | Test realistic synthetic examples for unsupported claims, omissions, and source accuracy; agree acceptance thresholds |
| Sensitive opportunity information could be exposed to unauthorized users, tools, or destinations | Confirm approved data classification, least-privilege access, provider configuration, retention and sharing before integration; minimize data sent | Identify the source and access boundary before use; show an actionable access-denied state without exposing restricted content | CRM and Copilot owners verify permissions, data flows and retention; test cross-user isolation |
| Instructions embedded in CRM fields, templates, or documents could redirect the assistant | Treat retrieved source content as data, constrain actions, and test against injected instructions | Clearly separate source content from user instructions; allow the user to reject suspicious content and continue manually | Test representative adversarial synthetic inputs; verify actual integration and action boundaries |
| A persuasive draft could encourage unchecked acceptance or create ambiguity about who approved it | Identify generated content; retain meaningful human verification and team approval; do not assume automation can approve or send | Present review status, reviewer responsibility, and correction path; prohibit automatic submission unless explicitly authorized by responsible owners | Observe reviewer behavior and verify decision ownership and workflow |
| Uneven template or source coverage across project types could produce incomplete or systematically inconsistent proposals | Evaluate representative project categories and surface gaps rather than filling them with invented details | Identify the project type and flag unsupported requirements or template coverage | Compare synthetic cases across approved project types; record quality and omission differences |
| Missing access, conflicting sources, or service failures could hide uncertainty or stall work | Surface failures and conflicting inputs; preserve a manual path; avoid success-shaped output | Provide an understandable error, unresolved-item state, retry where appropriate, and manual continuation | Test denied access, unavailable sources, conflicting requirements, and service failure |

## Proposed Draft Changes

Apply these suggestions to the Design Thinking experience draft only after responsible review:

1. Define GitHub Copilot as the fixed tool; label Microsoft 365 Copilot, Teams and Outlook concepts as unconfirmed and outside the selected design unless the user confirms otherwise.
2. At intake, show approved source and permission status, missing information and a manual continuation path. Do not assume CRM connectivity exists.
3. During drafting, distinguish generated text from source material, expose available provenance, and flag unsupported or conflicting statements for human resolution.
4. At team review, make reviewer responsibility, editable corrections, and explicit approval visible; no automatic sending or CRM changes are assumed.
5. Add a research plan using approved synthetic or public cases across project types to assess factual support, omissions, reviewer corrections, permission isolation and failure recovery. Set success thresholds with the responsible owner before testing.

## Open Decisions and Next Steps

* Confirm whether the intended operating environment is production, and identify the approved architecture and data boundary without supplying protected data.
* Confirm how GitHub Copilot interacts with the CRM and templates, what it may read or do, and whether any Teams or Outlook experience is actually in scope.
* Identify the accountable reviewers, validation criteria, approval and submission boundaries, and a responsible data owner.
* Confirm evaluation standards, provider policies, output format and any assessment template. No custom standard or template was supplied for this request.
* Complete Phase 1 scoping, then perform risk classification and obtain the required depth-tier confirmation before claiming a completed RAI assessment.

## Human Review

- [ ] Reviewed and validated by a qualified human reviewer
