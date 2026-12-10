<!-- markdownlint-disable-file -->

# UX Artifact: Proposal Builder Experience

## Artifact Context

* Project: proposal-builder-aibs
* Subject: Proposal Builder Experience
* Mode: prepare-handoff
* Status: partial
* Sources: .copilot-tracking/research/2026-12-10/proposal-manager-aibs-session-context.md; .copilot-tracking/research/2026-12-10/proposal-manager-aibs-context-discovery-research.md; .copilot-tracking/research/2026-12-10/proposal-manager-aibs-lean-canvas-research.md; .copilot-tracking/ux-artifacts/map-journey.md; .copilot-tracking/dt/proposal-builder-aibs/journey-notes.md; .copilot-tracking/dt/proposal-builder-aibs/screens/proposal-intake-review.md; user-provided process and pain-point account in this session (2026-12-10). No separate experience draft existed; this draft combines the current journey artifact, journey notes, and intake sketch.

## Observed

* No direct user observation or participant study evidence was supplied.

## Reported

* Sales enters initial requirements in the pre-sales CRM; pre-sales and solution architects review the information and work with sales; pre-sales or solution architects build the proposal; the team checks, approves, and validates it.
* Manual information gathering, repeated communication, and documentation are described as slow and error-prone. No baseline or measured impact was supplied.
* The research synthesis describes a framework with a standard proposal template, internal review, customer-facing release, and delivery handover. The user has not confirmed that all of these steps reflect current practice.
* The session evidence boundary permits only approved synthetic or public workshop material and prohibits copying sensitive content into the repository.

## Assumed

* Microsoft 365 Copilot could help draft proposal content from approved opportunity information and approved templates, subject to source visibility, grounding, and human review.
* If Teams conversations are part of the current clarification workflow and are authorized for use, Copilot could help summarize decisions and unresolved questions for human confirmation.
* If Outlook email is part of the current clarification workflow and is authorized for use, Copilot could help identify proposed requirement changes for human confirmation.
* These are experience hypotheses, not verified product capabilities, approved integrations, or demonstrated benefits.

## Unresolved

* Whether proposal work currently happens in Teams, Outlook, or another collaboration channel is unknown.
* The approved CRM fields, source permissions, available Microsoft 365 Copilot capabilities, and integration paths are not established.
* The primary user, proposal template meaning, review criteria, and measurable success thresholds remain unresolved.
* An experience draft was not present at the requested location; this draft is based on the available journey notes and screen sketch.

## Experience Flow

| Step or state | User intent and action | System response | Success or exit condition | Recovery path | Basis and source |
|---|---|---|---|---|---|
| Capture requirements | Sales enters initial requirements in the pre-sales CRM | **Assumed:** Surface only authorized opportunity information and flag missing items against a human-approved checklist | Sales confirms the information is ready for pre-sales review | If fields are unavailable or permissions are unclear, continue with the approved manual process and ask the CRM owner | Reported current step; proposed system response is Assumed. User account, 2026-12-10 |
| Review and clarify | Pre-sales and solution architects review the information and work with sales | **Assumed:** If authorized, Copilot may summarize relevant Teams discussion or Outlook messages as suggested clarifications, with source references and no silent CRM updates | A responsible person confirms or corrects each proposed clarification | If no approved conversation source is available, ask sales directly and record the confirmed answer through the current process | Reported collaboration; Teams/Outlook use and Copilot assistance are Assumed. User account, 2026-12-10 |
| Draft proposal | Pre-sales or solution architects prepare the proposal from supplied information | **Assumed:** Copilot may produce an editable draft from approved opportunity information and an approved template, identifying unsupported or missing content for review | The author verifies the draft against its sources and submits it for team validation | If sources conflict, are missing, or cannot support a statement, leave the content unresolved and use the existing manual drafting process | Drafting is Reported; Copilot assistance and template fit are Assumed. User account and context-discovery-research.md, evidence C7 |
| Team validation | The team checks, approves, and validates the proposal | **Assumed:** Present the draft with source references and a clear way to accept, correct, or return it; do not send or approve automatically | An authorized reviewer records a human decision | Return the draft for correction with the reviewer's reason; preserve unresolved issues rather than filling gaps | Team validation is Reported; proposed review interaction is Assumed. User account, 2026-12-10 |

Customer-facing release and delivery handover are described in the framework but are not included as confirmed current-flow states. Confirm them before extending the experience.

## Potential Workflow Benefits

| Experience candidate | Fit with the reported workflow | Potential end-user benefit to validate | Evidence boundary |
|---|---|---|---|
| Microsoft 365 Copilot-assisted proposal drafting | After CRM requirements are reviewed, an author could request an editable draft using approved opportunity information and an approved proposal template | May reduce repetitive documentation and re-entry for pre-sales or solution architects | Manual proposal preparation is Reported; reduced effort, source grounding, template availability, and capability fit are Assumed |
| Teams-assisted clarification summary | During an existing Teams conversation or meeting, a user could review a proposed summary of confirmed requirements and unresolved questions before recording them | May reduce missed decisions or repeated clarification if Teams is already used for this work | Back-and-forth communication is Reported; Teams usage, accessible conversation content, and benefit are Assumed |
| Outlook-assisted change capture | When users receive proposal-related email, they could review suggested requirement changes before adding them to the CRM or draft | May reduce manual transfer of email details and overlooked changes if Outlook is already used for this work | Email usage and missed changes are not established; the integration and benefit are Assumed |

None of these candidates establishes that Microsoft 365 Copilot currently has the required access, integration, or workflow configuration. Do not treat generated content or extracted conversation details as approved requirements without human confirmation.

## Research to Validate Benefits

### Users to Involve

* Salespeople who enter initial requirements in the pre-sales CRM
* Pre-sales staff and solution architects who review information and draft proposals
* Pre-sales managers and team members who validate or approve proposals
* CRM and Microsoft 365 service owners, plus security or privacy reviewers, to confirm permitted data access and controls

These are proposed research participants and reviewers, not confirmed study participants.

### Questions to Investigate

* Which CRM fields are available at intake, which information is gathered manually, and what is repeatedly requested?
* What causes clarification loops, and which channels do participants actually use for them?
* What does “built from scratch” mean in practice, and which approved templates or reusable content are used?
* Where do errors or rework occur, how are they detected, and what is their impact?
* Would users trust a Copilot-generated draft or summary if each claim linked to an authorized source? What review and correction controls are required?
* Are Teams messages, meeting content, or Outlook messages used for proposal work, and what access, consent, retention, and permission boundaries apply?
* Which workflow should remain manual if source material is missing, conflicting, or inaccessible?

### Methods

* Conduct consent-based workflow walkthroughs with the proposed user roles using approved synthetic or public workshop material.
* Review a non-sensitive CRM field list, approved proposal template, and sanitized process example to map required inputs and current handoffs.
* Test low-fidelity alternatives for CRM intake, clarification capture, proposal drafting, and team review; include Teams and Outlook concepts only if participants confirm those channels are used.
* Compare a prototype-assisted task with the current process using the same approved scenario. Do not use live customer or regulated data in this repository.
* Establish a baseline before testing. Have the responsible business owner set success thresholds before interpreting results.

### Evidence of Success

* Measure elapsed effort, manual information gathering, clarification cycles, rework, and detected errors against a documented baseline.
* Check proposal completeness and factual support against approved source material; record unsupported statements and human corrections.
* Observe whether users can identify missing information, correct generated content, and complete the review without losing source context.
* Verify that only authorized source content is used and that CRM changes, approvals, and external messages require the appropriate human action.
* Treat benefits as supported only if results meet thresholds set in advance by the responsible owner; no numeric target is established here.

## Design Rationale

* Start with the reported CRM-to-review workflow because it is the only current-flow sequence supplied by the user.
* Keep Teams and Outlook as conditional hypotheses because current channel use and permission boundaries are unknown.
* Preserve human authorship and review because the user reports team validation and the research synthesis describes internal review; no autonomous approval or sending is supported.
* Keep the existing manual path available when sources are incomplete, conflicting, or not authorized.

## Inclusion and Accessibility Handoff

* Inclusion decisions: None supplied; validate participant coverage and access needs during research.
* Technical conformance questions for `accessibility`: Review keyboard, screen-reader, and other technical requirements when a concrete interface is defined; no conformance assessment is made here.
* Build-checkable surface meaning: No Design Intent Record candidate is established by the current evidence.

## Engineering Questions

* Which Microsoft 365 Copilot experiences and approved integrations are available in the target tenant, and what permissions govern CRM, Teams, and Outlook content?
* Can generated statements retain a human-reviewable link to the approved source material?
* What data may be retained, and how should unavailable, stale, or conflicting content be surfaced?
* Which system remains the authoritative source for opportunity details, proposal content, and approval decisions?
* Who owns decisions about CRM permissions, the proposal template, and the review workflow?

## Acceptance Inputs

| User-visible outcome or state | Basis and source |
|---|---|
| Users can review the opportunity information and identify missing requirements before proposal drafting | Reported intake workflow; proposed interface behavior is Assumed. User account, 2026-12-10 |
| Any Copilot-proposed clarification or proposal content is editable and reviewable against authorized source material before use | Assumed; requires validation with users and service owners |
| Users can continue through the existing manual process when content is missing, conflicting, or inaccessible | Assumed recovery behavior based on the reported manual workflow |
| A proposal is not approved, sent, or written back to CRM without the appropriate human confirmation | Reported team validation; specific control behavior is Assumed pending owner approval |

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
