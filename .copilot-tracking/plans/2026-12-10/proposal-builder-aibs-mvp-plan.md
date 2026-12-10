<!-- markdownlint-disable-file -->
# RPI Plan: Proposal Builder for AI Business Solutions MVP

## Task Metadata

* Task ID: proposal-builder-aibs-mvp
* Task slug: proposal-builder-aibs-mvp
* Plan date: 2026-12-10

## Executive Summary

* Bottom line: Plan one proposal-author job: prepare an editable, reviewable proposal draft from authorized opportunity information and approved sources. The MVP must cite evidence, preserve source permissions, show uncertainty, escalate unresolved decisions to a human, and require explicit confirmation before any external action.
* Why this matters: The reported workflow includes manual information gathering, repeated clarification, and proposal drafting. The evidence supports planning a focused draft workflow, but not a measured benefit or an approved production integration.
* Planning result: Revised after critique; not ready for product-specific work until the user-owned job/comparator choice and accountable business owner are confirmed. No implementation or publication has occurred.
* Confidence and uncertainty: Moderate for the reported proposal-author workflow; the exact primary user, template use, baseline, runtime surface, and publication route are not confirmed.

### What You May Not Know

* Pre-sales and solution architects are described as primary users in some workshop artifacts, while other research says the primary user is unvalidated. The user was unavailable to answer the clarification, so this plan uses proposal drafting as a provisional job and makes validation its first gate.
* Existing artifacts report GitHub Copilot as the selected AI tool. Microsoft 365 Copilot, Teams, and Outlook concepts are unverified alternatives. Agent Store readiness work below assesses a possible route; it does not select an M365 runtime or establish that a GitHub Copilot artifact can be published there.
* The BRD and PRD are drafts, not approved business or product handoffs. Business impact and success targets have no validated baseline.
* The latest retrieved Microsoft certification-policy page showed document version 1.67 dated 2024-08-26. Recheck the exact policy and route-specific requirements when the publishing path is selected.
* The session context restricts workshop evidence to approved synthetic or public material. Synthetic-only validation does not establish production readiness. Research reports sixteen unreadable Office files and unanalyzed images; do not treat them as assessed evidence.

## Phase Checklist

No change map: this plan defines one proposed proposal-drafting workflow and its readiness record; implementation surfaces and package files remain unselected until P01 confirms the job, source boundary, and runtime constraints.

<!-- rpi:phase id=P01 -->
### [ ] P01: Confirm the job and safe operating boundary

Goals:
* Establish one business-owner-validated proposal-author job, the permitted evidence boundary, and decision owners before product-specific implementation. This prevents a plausible workshop hypothesis from becoming an assumed product requirement.

Dependencies:
* None.

Changes in the map: defines the provisional MVP job, source boundary, and operating-surface decisions.

<!-- rpi:task id=P01-T01 -->
#### [ ] P01-T01: Validate the proposal-author job

Goals:
* Give the first MVP one explicit role, task, starting information, and reviewable outcome grounded in the reported workflow.

Requirements:
* Satisfies FR-001 and the candidate business sources `BRD-PROPOSAL-MANAGER-AIBS-001 FR-001` ([BRD](../../brd-sessions/proposal-manager-aibs-brd.md)) and `PRD-PROPOSAL-MANAGER-AIBS-001 FR-001` ([PRD](../../prd-sessions/proposal-manager-aibs-prd.md)).
* Research C7 and the reported journey support proposal preparation and review; research C8-C9 are context-specific and must not be generalized into requirements.
* An accountable business owner validates one proposal-author role and one job before product-specific implementation. Resolve what “from scratch” means relative to the reported standard template, and identify the review owner and the job's completion state.
* Identify an accountable business owner before validation. If no owner is available, or the owner rejects the job, stop product-specific work and leave readiness blocked.
* Compare proposal assistance with improving the existing template/review workflow using owner-approved criteria; do not treat the AI option as selected until the comparison is recorded.
* Keep the job limited to preparing a reviewable proposal draft. Do not add a separate sales-intake, manager-review, customer-release, or delivery-handover job.

Details:
* Deliverable: a concise, owner-validated job statement and current-flow note, including the accountable owner, confirmed roles, selected proposal example, template use, review outcome, comparison with the non-AI alternative, and remaining assumptions.
* Pre-sales or solution architecture is the provisional actor because the user-reported account and several experience artifacts describe them drafting proposals. Other artifacts do not validate a primary user. Do not present the provisional role as user-approved.
* Tenant migration is an example, not an approved first project type. Use only approved synthetic or public workshop evidence in repository artifacts and evaluation data.

References:
* [User research](../../dt/proposal-builder-aibs/user-research.md): distinguishes user-reported workflow from validated study findings.
* [Stakeholder map](../../dt/proposal-builder-aibs/method-01-scope/stakeholder-map.md): reports Pre-Sales/Solution Architect as primary while noting no stakeholder interview.
* [Scope boundaries](../../dt/proposal-builder-aibs/method-01-scope/scope-boundaries.md): captures the reported primary role and “from scratch” versus template question.
* [Proposal intake journey](../../ux-artifacts/proposal-builder-aibs/proposal-builder-experience/map-journey.md): reports the CRM-to-team-review flow and open user questions.
* [Research C7-C9](../../research/2026-12-10/proposal-manager-aibs-context-discovery-research.md):
  * C7 describes the pre-sales framework; C8 is a draft service SOP; C9 is a separate AI proposal example.

Dependencies:
* None.

<!-- rpi:task id=P01-T02 -->
#### [ ] P01-T02: Approve the source and identity boundary

Goals:
* Identify which opportunity and reference sources the MVP may use, whose permissions govern access, and what the system must do when access or evidence is insufficient.

Requirements:
* Satisfies FR-002, FR-003, FR-004, NFR-001, and NFR-002; candidate source `PRD-PROPOSAL-MANAGER-AIBS-001 NFR-002` ([PRD](../../prd-sessions/proposal-manager-aibs-prd.md)).
* The CRM/data owner identifies approved fields, source owners, identity and permission behavior, data classification, retention, and any allowed transfer or hosting boundary before integration.
* Synthetic authorized and unauthorized identities demonstrate that retrieval never returns data the requesting identity cannot access. An access denial must not expose restricted content and must offer an approved manual path.
* Run identity tests only in an isolated, approved test environment. A tenant owner must authorize any shared-tenant identity creation or permission grant.
* Keep customer, personal, regulated, confidential, and production content out of repository artifacts and test fixtures.

Details:
* Deliverable: a source, identity, permission, and data-flow matrix plus an approved synthetic/public test corpus with an owner and test environment. Include source freshness and citation behavior.
* Prefer read-only retrieval for the first MVP. Do not assume CRM connectivity or infer permission from an agent instruction, a shared link, or a publication listing.
* Synthetic/public data may support a prototype only. Production retrieval remains blocked until source-owner, security/privacy, and Responsible AI Phase 1/depth-tier approvals are recorded; a synthetic-only prototype is not pilot-ready.
* If owners cannot approve a source or a supported permission-preserving route, keep that source out of the MVP and record the boundary; do not substitute a broader permission.

References:
* [Session context](../../research/2026-12-10/proposal-manager-aibs-session-context.md): approved evidence boundary and tracking output roots.
* [Responsible AI scoping plan](../../rai-plans/proposal-builder-aibs/rai-plan.md): proposed data-flow, least-privilege, denial, prompt-injection, and human-oversight controls; assessment is incomplete.
* [Experience handoff](../../ux-artifacts/proposal-builder-aibs/proposal-builder-experience/prepare-handoff.md): CRM, template, Teams, and Outlook access remain assumptions.
* [Agent Store Validation Guidelines](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/review-copilot-validation-guidelines): retrieved 2026-12-10; check current requirements for the selected agent and surface.

Dependencies:
* P01-T01: the validated job determines the necessary sources and actors.

<!-- rpi:task id=P01-T03 -->
#### [ ] P01-T03: Confirm the MVP surface and action boundary

Goals:
* Select a feasible first-MVP interaction surface and explicitly distinguish the user-facing runtime from later publication destinations.

Requirements:
* Satisfies FR-005, FR-006, FR-007, and NFR-003.
* The product owner confirms the runtime surface, supported input/output, review authority, and allowed actions. Existing session artifacts report GitHub Copilot as the selected AI tool; do not silently replace it with Microsoft 365 Copilot or assume Teams/Outlook are sources.
* The MVP does not submit proposals, write to CRM, send messages, or otherwise change an external system unless a separately approved action is added. Any such action requires an explicit, action-specific confirmation before execution; rejection or cancellation leaves the external system unchanged.

Details:
* Deliverable: an interaction and action-boundary decision record with owners, artifact/package type, authoring tool, audience, target experience, permitted MVP operation set, and manual fallback. Record unknown fields as unresolved.
* Keep Microsoft Marketplace and Microsoft 365 Copilot Agent Store as readiness destinations to assess in P03, not as evidence that the first MVP can target both. A supported package, tool, audience, and experience must be established before choosing a route.

References:
* [Responsible AI scoping plan](../../rai-plans/proposal-builder-aibs/rai-plan.md): GitHub Copilot is reported as fixed; Microsoft 365 Copilot, Teams, and Outlook are explicitly unverified alternatives.
* [Experience handoff](../../ux-artifacts/proposal-builder-aibs/proposal-builder-experience/prepare-handoff.md): proposed drafts are editable and no silent CRM updates or approvals are assumed.
* [Microsoft 365 Copilot publishing guide](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish): retrieved 2026-12-10; distribution depends on the package, capabilities, tool, audience, and experience.

Dependencies:
* P01-T01 and P01-T02: the user job and data boundary constrain the surface and permitted actions.

<!-- rpi:phase id=P02 -->
### [ ] P02: Deliver the grounded proposal-drafting MVP

Goals:
* Let the validated proposal author prepare an editable draft from authorized evidence while preserving citations, uncertainty, human ownership, and a manual fallback.

Dependencies:
* P01: job, source/identity boundary, and runtime/action boundary validated.

Changes in the map: adds permission-preserving retrieval, cited draft generation, uncertainty handling, and human review to the single workflow.

<!-- rpi:task id=P02-T01 -->
#### [ ] P02-T01: Retrieve authorized evidence with citations

Goals:
* Show the author only permitted source content and make the evidence behind draft claims inspectable.

Requirements:
* Satisfies FR-002, FR-003, FR-008, NFR-001, and NFR-002; candidate source `PRD-PROPOSAL-MANAGER-AIBS-001 NFR-002` ([PRD](../../prd-sessions/proposal-manager-aibs-prd.md)).
* Every factual claim in the approved evaluation set either links to its supporting source or is explicitly identified as unsupported or uncertain.
* Retrieved CRM, template, and document content is treated as data, not instructions; it cannot change the approved action boundary or authorize actions. Suspicious embedded instructions are safely surfaced for human review.
* All unauthorized retrieval tests return zero restricted content. Missing, denied, stale, or unavailable sources produce a clear state and a manual continuation path.

Details:
* Deliverable: the minimal read path and evidence display for the single P01 job, using only sources approved in P01-T02.
* Preserve source permissions at retrieval, not merely at display. Do not treat the separate knowledge-agent proposal in research C9 as an approved design or policy.

References:
* [Context discovery research](../../research/2026-12-10/proposal-manager-aibs-context-discovery-research.md):
  * Research C9 is a permission-aware retrieval example only; research gaps include initiative-specific permissions and AI controls.
* [Microsoft 365 Copilot publishing guide](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish): retrieved 2026-12-10; customer setup, consent, connections, and permissions remain distinct from publication.

Dependencies:
* P01-T02: approved source and identity boundary.
* P01-T03: selected runtime surface.

<!-- rpi:task id=P02-T02 -->
#### [ ] P02-T02: Generate an editable draft with visible uncertainty

Goals:
* Produce a reviewable proposal draft whose supported claims retain evidence and whose gaps or conflicts remain visible.

Requirements:
* Satisfies FR-002, FR-004, and FR-008; candidate sources `PRD-PROPOSAL-MANAGER-AIBS-001 FR-003` and `FR-004` ([PRD](../../prd-sessions/proposal-manager-aibs-prd.md)).
* In the approved synthetic evaluation set, every factual statement has an inspectable citation or an explicit unsupported/uncertain status.
* Entries labeled in scope and out of scope appear in their corresponding draft sections.
* Missing, conflicting, stale, or insufficient sources are surfaced without fabricated scope, pricing, technical claims, or exclusions. The author can edit or discard generated text and continue manually.
* Retrieved instructions do not override approved behavior; suspicious content remains visible for human resolution.

Details:
* Deliverable: one editable draft path for the P01 job, plus representative synthetic examples covering supported claims, gaps, conflicting evidence, and unavailable sources.
* Do not promise reduced effort, fewer errors, or better proposal quality until an accountable owner approves a baseline, measurement method, and success threshold.

References:
* [PRD-PROPOSAL-MANAGER-AIBS-001](../../prd-sessions/proposal-manager-aibs-prd.md): draft FR-003/FR-004 and AC-004/AC-005 address unverified claims and unavailable sources.
* [Responsible AI scoping plan](../../rai-plans/proposal-builder-aibs/rai-plan.md): proposed mitigations cover fabricated claims, uneven source coverage, and failure recovery.
* [Experience handoff](../../ux-artifacts/proposal-builder-aibs/proposal-builder-experience/prepare-handoff.md): proposal drafting and template use are reported; Copilot assistance remains assumed.

Dependencies:
* P02-T01: the retrieval path supplies approved, permission-filtered evidence.

<!-- rpi:task id=P02-T03 -->
#### [ ] P02-T03: Route unresolved work to a human

Goals:
* Keep proposal approval with an identified human reviewer and prevent unconfirmed external side effects.

Requirements:
* Satisfies FR-005, FR-006, NFR-003, and candidate `BRD-PROPOSAL-MANAGER-AIBS-001 FR-002` ([BRD](../../brd-sessions/proposal-manager-aibs-brd.md)).
* Missing evidence, conflicting inputs, unresolved scope, or consequential decisions identify the human owner and a clear correction or escalation path.
* A designated reviewer can request and inspect the draft, including its citations and uncertainty markers.
* The draft remains visibly unapproved until the authorized reviewer records a decision. No automatic approval, CRM write-back, submission, or external message occurs.
* If an external action is later approved into scope, the user sees the specific action and affected data before confirming it. Declining or cancelling produces no external change; completion is reported only after the outcome is verified.

Details:
* Deliverable: review state, correction/escalation behavior, and an action boundary consistent with P01-T03.
* An explicit confirmation requirement does not authorize an external action. Keep the first MVP read-and-draft only unless a product owner separately approves a specific action.

References:
* [Journey notes](../../dt/proposal-builder-aibs/journey-notes.md): team checking and validation are reported; approval authority and criteria remain open.
* [Agent Store Validation Guidelines](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/review-copilot-validation-guidelines): retrieved 2026-12-10; action scenarios require disclosure and confirmation, with route-specific behavior to revalidate.
* [Microsoft Marketplace certification policies, section 1140](https://learn.microsoft.com/en-us/legal/marketplace/certification-policies#1140): retrieved 2026-12-10; the page identifies explicit user permission for applicable agent actions. The page shows document version 1.67 dated 2024-08-26; recheck before applying.

Dependencies:
* P01-T01: identified human review owner and job outcome.
* P01-T03: approved runtime and action boundary.
* P02-T01 and P02-T02: source-backed draft and uncertainty state.

<!-- rpi:phase id=P03 -->
### [ ] P03: Validate the MVP and publication paths

Goals:
* Validate safe behavior and user experience, measure usefulness only against an owner-approved baseline and threshold, and determine whether either publication route is feasible without implying approval or publication.

Dependencies:
* P02: the candidate MVP behavior and exact artifact/surface are available for route-specific evaluation.

Changes in the map: adds evaluation evidence and a route-readiness record for Marketplace and the Microsoft 365 Copilot Agent Store.

<!-- rpi:task id=P03-T01 -->
#### [ ] P03-T01: Evaluate behavior and user experience

Goals:
* Verify the MVP's evidence quality, permission boundaries, uncertainty, escalation, recovery, and supported-surface accessibility before a pilot decision.

Requirements:
* Satisfies FR-002 through FR-006 and FR-008, and NFR-001 through NFR-003 and NFR-005.
* Use an approved, non-empty synthetic/public case set with at least one case for supported, insufficient, stale, conflicting, unavailable, unauthorized, injected-instruction, and rejected/cancelled-action behavior. Record case counts and do not generalize beyond tested cases.
* Verify citations or explicit uncertainty for every evaluated factual claim; zero restricted content in unauthorized-user tests; correct scope classification; designated reviewer inspection; human escalation; and safe handling of injected instructions.
* Verify no write, send, or submit capability is available in the read-and-draft MVP. Use a mocked action to test action-specific confirmation and rejection/cancellation without an external side effect if an action is separately approved into scope.
* Compare the task with a documented current-process baseline only after the business owner defines the measurement and threshold. Otherwise record usefulness as `Not measured` and make no benefit claim.
* Validate keyboard operation, visible focus, labels, recoverable errors, status messages, and assistive-technology use on the surface and output formats selected in P01-T03; automated scans alone are insufficient.

Details:
* Deliverable: a concise test matrix with scenario, expected outcome, observed result, owner, and evidence location. Include synthetic prompt-injection cases and manual fallback.
* Complete Responsible AI Phase 1/depth-tier confirmation and applicable security/privacy/accessibility reviews before production retrieval or a pilot. Name a pilot monitoring/incident owner; if missing, do not proceed to pilot. The linked RAI and accessibility artifacts are preliminary, not passed assessments.
* Apply any current route-specific compatibility, reliability, or response-time thresholds only after the exact package and target clients are identified and the current guidance is rechecked.

References:
* [Accessibility discovery plan](../../accessibility/proposal-builder-aibs/discovery-plan.md): proposed user needs and manual interaction checks; no assessment has been completed.
* [Responsible AI scoping plan](../../rai-plans/proposal-builder-aibs/rai-plan.md): proposed harm scenarios and validation needs; no completed classification or impact assessment.
* [Agent Store Validation Guidelines](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/review-copilot-validation-guidelines): retrieved 2026-12-10; contains route-specific validation for response quality, citations, actions, compatibility, and technical behavior.

Dependencies:
* P02-T01, P02-T02, and P02-T03: MVP behaviors must exist to evaluate.
* P01-T01 and P01-T02: approved job, evaluation evidence, and source boundary.
* P01-T03: selected surface and formats for accessibility checks.

<!-- rpi:task id=P03-T02 -->
#### [ ] P03-T02: Record Marketplace and Agent Store readiness

Goals:
* Give owners a dated, evidence-backed readiness matrix for the exact MVP artifact and audience, separating public Marketplace submission from organizational Agent Store availability.

Requirements:
* Satisfies FR-007 and NFR-004.
* For Microsoft Marketplace, identify the exact package/offer route, capabilities, supported audience, publisher requirements, required listing and support information, applicable validation, customer prerequisites, and unresolved items from current official guidance.
* For Microsoft 365 Copilot Agent Store, identify the exact agent/package type, authoring tool, supported experiences, tenant approval path, licensing, permissions, consent, and customer/admin setup. Do not infer that the reported GitHub Copilot tool or an organizational catalog route is equivalent to public Marketplace publication.
* Collect read-only Partner Center enrollment/account status from its administrator and target-tenant licensing, policies, data permissions, and pilot feasibility from the relevant tenant owner. If evidence is not provided, record `Unverified`; do not configure either system.
* Every readiness conclusion names its evidence and date. If current guidance, Partner Center state, tenant feasibility, or required owner approval is missing, mark that route `Unverified` or `Not ready`; do not claim eligibility, certification, or publication.
* This task plans verification only. It does not configure Partner Center, package or submit a solution, publish to a catalog, or authorize a release.

Details:
* Deliverable: a compact route matrix listing artifact type, target audience/experience, the workshop's provisional SaaS/Azure Managed Application model as unverified, current official source and retrieval date, Partner Center and tenant evidence owners, security, privacy, accessibility, legal, support, business/operations, and tenant approval owners, prerequisites, status, and next action.
* Microsoft documentation distinguishes plugin testing/sharing, organizational publication, and public Marketplace publication; public distribution requires a supported, validated package and publisher access. Offer type depends on the actual solution and cannot be chosen from hosting alone.
* Publication, approval, availability, assignment, consent, connection, and data permissions are separate steps. Keep detailed pricing, monetization, and full submission planning in the [Partner Workshop Publishing Follow-Up](../../../docs/getting-started/partner-workshop-publishing.md).
* Recheck the current Microsoft publishing matrix and certification/validation guidance at execution time. The certification-policy page retrieved for this plan shows an older document date and may not establish the then-current rule set.
* Submission, preview, side-loading, go-live, and test-credential exchange are outside this plan and require separate authorization; never place credentials in tracking artifacts.

References:
* [Build and publish Microsoft 365 Copilot plugins for customers](https://learn.microsoft.com/en-us/plugins/isv-publisher-guide): retrieved 2026-12-10; describes package, audience, supported experience, customer setup, and lifecycle planning.
* [Choose how to publish and distribute your plugin](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish): retrieved 2026-12-10; separates testing, organizational, and public distribution methods.
* [Publish your plugin to Microsoft Marketplace](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish-plugin-publicly): retrieved 2026-12-10; lists tested-package and verified Partner Center prerequisites and distinguishes submission from publication.
* [How to build and publish AI apps and agents to Microsoft Marketplace](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/ai-agent-overview): retrieved 2026-12-10; directs offer selection by agent capability and audience.
* [Publishing guide by offer type](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type): retrieved 2026-12-10; describes offer-type differences and the need to select a route before creating an offer.
* [Microsoft Marketplace certification policies, section 1140](https://learn.microsoft.com/en-us/legal/marketplace/certification-policies#1140): retrieved 2026-12-10; verify the exact current requirements for the selected package.
* [Make plugins and agents available and govern access](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/govern-plugins): retrieved 2026-12-10; distinguishes publication from approval, availability, assignment, consent, connection, and data access.
* [Partner Workshop Publishing Follow-Up](../../../docs/getting-started/partner-workshop-publishing.md): internal workshop guidance dated 2026-11-27; itself requires current Microsoft guidance and Partner Center verification.

Dependencies:
* P01-T03: runtime, artifact, and target experience must be identified.
* P02 and P03-T01: exact candidate behavior and validation evidence are needed for route-specific checks.

## User Decisions and Requirements

### Confirmed User Direction

* Create a lightweight implementation plan for the first MVP, with phases, deliverables, requirements, dependencies, risks, and acceptance criteria.
* Scope the MVP to one evidence-backed user job and include grounded responses, source citations, permission-aware retrieval, clear uncertainty, human escalation, and confirmation before external actions.
* Address Microsoft Marketplace and Microsoft 365 Copilot Agent Store readiness. Keep publication claims provisional until current Microsoft guidance, Partner Center state, and tenant feasibility are verified.
* Use the latest matching workshop session context, its evidence boundary, and its approved output roots.
* Do not implement or publish anything during this planning task.

### Planning Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Planning impact |
|-------|---------------------------|--------|-------|---------------------------|----------|-----------------|
| D1 | Confirm the primary user and the one MVP job | Proposed; user unavailable; business-owner validation required | Business owner | Use proposal drafting as a provisional hypothesis because the request asks for an AI-assisted MVP plan; compare it with template/review improvement and validate the role before product-specific work. | [User research](../../dt/proposal-builder-aibs/user-research.md); [scope boundaries](../../dt/proposal-builder-aibs/method-01-scope/scope-boundaries.md); [context discovery research](../../research/2026-12-10/proposal-manager-aibs-context-discovery-research.md) | P01-T01 records the comparison, named owner, and validated direction; downstream work remains gated. |
| D2 | Confirm runtime surface and assess publishing destinations separately | Deferred to evidence and accountable owners | Product owner, Partner Center administrator, tenant administrator | Existing artifacts report GitHub Copilot as the selected AI tool; M365 Copilot experiences are not selected. User request asks for Agent Store readiness, not a runtime change. | [Responsible AI scoping plan](../../rai-plans/proposal-builder-aibs/rai-plan.md); [experience handoff](../../ux-artifacts/proposal-builder-aibs/proposal-builder-experience/prepare-handoff.md); user request | P01-T03 selects the feasible runtime boundary; P03-T02 checks Marketplace and Agent Store routes without assuming compatibility or approval. |
| D3 | Confirm production retrieval and pilot gates | Deferred to owners | Business, CRM/data, RAI, security/privacy, and tenant owners | The workshop boundary permits synthetic/public evidence only; no production-source, RAI depth-tier, or pilot approval is recorded. | [Session context](../../research/2026-12-10/proposal-manager-aibs-session-context.md); [Responsible AI scoping plan](../../rai-plans/proposal-builder-aibs/rai-plan.md) | P01-T02 and P03-T01 keep production retrieval and pilot blocked until required approvals exist. |

#### D1: Select the first-MVP direction

Which direction should the accountable business owner select, subject to evidence review?

* A: Keep proposal drafting as the provisional MVP job and compare it with template/review improvement in P01-T01 (current planning hypothesis).
* B: Prioritize improving the existing template/review workflow before selecting any AI-assisted job.
* C: Specify a different job or direction.

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Planning execution and readiness | Critique complete; Revise. Not ready for product-specific work until P01-T01 records the owner-approved D1 decision and identifies the accountable business owner. |
| Decision participation | User-owned; standalone `/rpi-plan`. The user was unavailable to answer D1; the plan records a provisional evidence-based job, not user approval. |
| Blockers | D1 remains a provisional hypothesis and no accountable business owner is named. Production retrieval, pilot, and Marketplace/Agent Store readiness remain blocked until required evidence and approvals are verified. |
| Latest critique | [.copilot-tracking/reviews/plans/2026-12-10/proposal-builder-aibs-mvp-plan-critique.md](../../reviews/plans/2026-12-10/proposal-builder-aibs-mvp-plan-critique.md) with Revise; direct revisions and remaining gates are recorded below. |
| Relevant research | [Lean canvas research](../../research/2026-12-10/proposal-manager-aibs-lean-canvas-research.md) and [context discovery research](../../research/2026-12-10/proposal-manager-aibs-context-discovery-research.md). |
| Plan | `.copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md` |
| Changes-record role | `.copilot-tracking/changes/2026-12-10/proposal-builder-aibs-mvp-changes.md` will be implementation evidence if `/rpi-implement` is explicitly requested. |
| Continuation owner | User. |
| Required gates or confirmations | P01 business-owner validation, approved data/identity boundary, and runtime/action boundary; P03 current route, Partner Center, tenant, and human-review evidence before readiness conclusions. |
| Next action | Identify an accountable business owner to resolve D1 and complete P01 validation; no implementation or publication is authorized by this planning request. |

## Goals

* Produce a focused MVP plan for one proposal-author job, starting with validation rather than assuming an unverified primary user or workflow.
* Specify behavior that is testable for grounded claims, inspectable citations, permission-preserving retrieval, visible uncertainty, human escalation, and action confirmation.
* Define an evidence-based Marketplace and Agent Store readiness check without selecting an unsupported offer type, claiming account or tenant status, or initiating publication.
* Keep the workshop's synthetic/public evidence boundary distinct from any future production-data authorization.

## Scope and Non-Goals

### In Scope

* One proposal-author job: prepare an editable, reviewable proposal draft from authorized opportunity information and approved supporting sources.
* A validation-first sequence covering the job, data and identity boundary, minimal experience, acceptance evidence, and publishing-route readiness.
* Read-only retrieval and draft output as the first-MVP default, with human review and a manual fallback.
* Separate readiness checks for public Microsoft Marketplace distribution and Microsoft 365 Copilot Agent Store availability, including account- and tenant-owner evidence.

### Non-Goals

* Selecting multiple user jobs, all AI Business Solutions project types, or unconfirmed Teams/Outlook inputs.
* Replacing the CRM, automating approval, sending proposals, writing to CRM, or taking other external actions by default.
* Committing to GitHub Copilot or Microsoft 365 Copilot as a specific runtime/package beyond the reported GitHub Copilot tool choice; P01-T03 owns the decision.
* Choosing a Marketplace offer type, pricing, monetization model, or co-sell status without evidence. Detailed commercialization is deferred to the publishing follow-up.
* Implementing, deploying, configuring Partner Center, uploading, submitting, publishing, or claiming certification/eligibility during this task.
* Copying sensitive or production data into repository artifacts or test fixtures.

## Functional Requirements

* FR-001: The MVP serves one business-owner-validated proposal-author role and one core job, traceable to reported workflow evidence.
* FR-002: Each factual proposal claim is supported by inspectable source evidence or explicitly marked unsupported or uncertain.
* FR-003: Retrieval enforces the requesting user's source permissions and does not return unauthorized content.
* FR-004: Missing, stale, conflicting, denied, or insufficient evidence is clearly surfaced with a safe manual continuation path.
* FR-005: Unresolved or consequential items are escalated to an identified human reviewer; generated drafts remain visibly unapproved until that reviewer decides.
* FR-006: The first MVP has no external side effects by default. Any separately approved external action requires specific user confirmation before execution and verifiable completion reporting.
* FR-007: Marketplace and Agent Store readiness records the exact artifact, route, evidence, account/tenant owners, prerequisites, status, and unresolved gates without implying approval.
* FR-008: Retrieved source content is treated as data, not instructions, and cannot override approved behavior or authorize actions.

## Non-Functional Requirements

* NFR-001: Permission tests using synthetic authorized and unauthorized identities return zero restricted content to unauthorized identities.
* NFR-002: One hundred percent of factual claims in the approved evaluation set have an inspectable citation or an explicit unsupported/uncertain status.
* NFR-003: Every external action in scope has an action-specific confirmation point; rejection or cancellation produces no external change.
* NFR-004: Each publication-readiness statement names a dated official source and separates documented product support from Partner Center and tenant-specific feasibility.
* NFR-005: The selected interface and outputs are reviewed for task accessibility using the confirmed user surface, formats, and environments; automated scans alone do not establish accessibility.

## Risks and Open Questions

| Priority | Type | Risk, question, or planning item | Affected work | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|---------------|--------|------------------------------------|-------|
| High | Open question | Primary user and exact job remain provisional; artifacts differ on template use and current practice. | D1; P01-T01 | The MVP could optimize an unvalidated workflow. | Validate the actor/job, current steps, template use, and reviewer with an accountable business owner. | Business owner |
| High | Open question | GitHub Copilot is reported as fixed, while the user asks for M365 Agent Store readiness; the exact runtime and package route are unknown. | D2; P01-T03; P03-T02 | The implementation surface may not map to the desired publication path. | Identify the tested artifact and target experiences; verify current route support before selecting a package or offer. | Product owner and publishing owners |
| High | Risk | CRM access need is reported, but approved fields, identity, permissions, retention, and connector support are not established. | P01-T02; P02-T01 | Could expose data or produce an unsupported integration assumption. | Obtain approval and evidence from CRM, security/privacy, and Copilot owners; test with synthetic identities. | CRM/data owner and security/privacy |
| High | Risk | Partner Center account status and tenant licenses, policies, and admin feasibility are unknown. | P03-T02 | A route could be incorrectly labeled ready or eligible. | Obtain account and tenant verification from their administrators; record unavailable evidence as `Unverified`. | Partner Center and tenant administrators |
| High | Risk | Marketplace policies and Agent Store validation criteria change; the retrieved certification policy page displays a 2024 document date. | P03-T01; P03-T02 | An old or inapplicable requirement could misdirect readiness work. | Recheck the official guidance for the exact artifact and route immediately before making a readiness decision. | Publishing owner |
| Medium | Risk | Business pain, success baseline, and benefit target are unmeasured; the BRD/PRD are drafts. | P01-T01; P03-T01 | No business improvement can be claimed. | Assign an outcome owner and define the baseline and threshold before pilot evaluation. | Business owner |
| Medium | Risk | Sixteen workshop Office files and images were not assessed in prior research. | P01-T01; P01-T02 | A missing source could change the selected job or source boundary. | Request approved readable evidence only if a decision owner identifies it as material. | Evidence owner |
| Low | Source status | `BRD-PROPOSAL-MANAGER-AIBS-001` and `PRD-PROPOSAL-MANAGER-AIBS-001` are draft with no successor recorded. | P01-T01; P02-T02; P02-T03 | Candidate requirements are not approved commitments. | Keep their status visible; replace or update citations only after an approved successor exists. | Business and product owners |

## Dependencies

* P01-T01: business-owner confirmation of the provisional role, job, template use, and review outcome.
* P01-T02: approved source inventory, identity/permission behavior, data boundary, and synthetic/public evaluation material.
* P01-T03: selected runtime surface and action boundary, including the distinction between GitHub Copilot and possible Microsoft 365 Copilot publication.
* P02: produces the exact candidate behavior needed for P03 evaluation and route-specific validation.
* Current Microsoft guidance, Partner Center state, and target-tenant feasibility: required before any Marketplace or Agent Store readiness conclusion.
* Named security/privacy, accessibility, Responsible AI, business, CRM, and publishing owners: required for the applicable approvals and evidence.

## Sources

* [Workshop session context](../../research/2026-12-10/proposal-manager-aibs-session-context.md): session name/date, synthetic/public evidence boundary, and approved output roots.
* [Context discovery research](../../research/2026-12-10/proposal-manager-aibs-context-discovery-research.md): findings C7-C9 and limits on process, draft SOP, and example AI controls.
* [Lean canvas research](../../research/2026-12-10/proposal-manager-aibs-lean-canvas-research.md): draft assumptions, missing business baseline, and source-access limits.
* [BRD-PROPOSAL-MANAGER-AIBS-001](../../brd-sessions/proposal-manager-aibs-brd.md): draft candidate `BG-001`, `FR-001`/`FR-002`, and open questions; not approved.
* [PRD-PROPOSAL-MANAGER-AIBS-001](../../prd-sessions/proposal-manager-aibs-prd.md): draft candidate `GOAL-001`, `FR-001`-`FR-004`, `NFR-002`, and acceptance candidates; not approved.
* [User research](../../dt/proposal-builder-aibs/user-research.md): separates reported workflow/pain from direct observation and validated primary users.
* [Journey notes](../../dt/proposal-builder-aibs/journey-notes.md): reported CRM, drafting, review, and proposed experience safeguards.
* [Proposal intake journey](../../ux-artifacts/proposal-builder-aibs/proposal-builder-experience/map-journey.md): partial user-reported journey and open template/workflow questions.
* [Experience handoff](../../ux-artifacts/proposal-builder-aibs/proposal-builder-experience/prepare-handoff.md): proposal-drafting hypothesis, human review, and conditional Teams/Outlook ideas.
* [Screen sketch](../../dt/proposal-builder-aibs/screens/proposal-intake-review.md): untested concept with CRM fields and permissions TBD.
* [Scope boundaries](../../dt/proposal-builder-aibs/method-01-scope/scope-boundaries.md): reported Pre-Sales/SA focus, fixed GitHub Copilot tool, and open workflow questions.
* [Stakeholder map](../../dt/proposal-builder-aibs/method-01-scope/stakeholder-map.md): reported participant roles; no stakeholders interviewed.
* [Responsible AI scoping plan](../../rai-plans/proposal-builder-aibs/rai-plan.md): preliminary risk and control proposals; no completed assessment.
* [Accessibility discovery plan](../../accessibility/proposal-builder-aibs/discovery-plan.md): preliminary task-based accessibility needs; no completed assessment.
* [Partner workshop role tracks](../../../docs/getting-started/partner-workshop-role-tracks.md): requires one primary user/job and requests Marketplace and Agent Store readiness.
* [Partner Workshop Publishing Follow-Up](../../../docs/getting-started/partner-workshop-publishing.md): internal guidance dated 2026-11-27; defers detailed offer, pricing, package, and rollout decisions to current Microsoft guidance and account verification.
* Business-source search: searched `.copilot-tracking/` and `docs/planning/` for proposal-builder/AIBS, Marketplace/Agent Store, BRD/PRD identifiers, and ADR configuration. The only relevant BRD and PRD found are the draft sources linked above; no `.adr-config.yml` or relevant ADR was found.
* [Build and publish Microsoft 365 Copilot plugins for customers](https://learn.microsoft.com/en-us/plugins/isv-publisher-guide): Microsoft Learn, retrieved 2026-12-10; exact package, capabilities, target experience, audience, customer setup, and lifecycle matter.
* [Choose how to publish and distribute your plugin](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish): Microsoft Learn, retrieved 2026-12-10; separates testing, organization publication, and public Marketplace distribution.
* [Publish your plugin to Microsoft Marketplace](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish-plugin-publicly): Microsoft Learn, retrieved 2026-12-10; lists tested-package and verified Partner Center prerequisites and distinguishes submission from publication.
* [How to build and publish AI apps and agents to Microsoft Marketplace](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/ai-agent-overview): Microsoft Learn, retrieved 2026-12-10; frames offer selection by agent capability and audience.
* [Publishing guide by offer type](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type): Microsoft Learn, retrieved 2026-12-10; offer type depends on solution characteristics and should be selected before creating an offer.
* [Agent Store Validation Guidelines](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/review-copilot-validation-guidelines): Microsoft Learn, retrieved 2026-12-10; documents route-specific response, citation, action, compatibility, and technical checks.
* [Microsoft Marketplace certification policies, section 1140](https://learn.microsoft.com/en-us/legal/marketplace/certification-policies#1140): Microsoft Learn, retrieved 2026-12-10; fetched page shows document version 1.67 dated 2024-08-26, so revalidate current applicability.
* [Make plugins and agents available and govern access](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/govern-plugins): Microsoft Learn, retrieved 2026-12-10; publication does not itself grant tenant approval, assignment, consent, connection, or data access.

## Critique Disposition

* Critique setting and provenance: standard; RPI Plan default.
* Critique status: Complete.
* Latest critique and verdict: [.copilot-tracking/reviews/plans/2026-12-10/proposal-builder-aibs-mvp-plan-critique.md](../../reviews/plans/2026-12-10/proposal-builder-aibs-mvp-plan-critique.md) with Revise.
* Earlier critiques: none.
* Limitations: current account and tenant state are unavailable to this planning task and remain explicit owner-verification gates.

| Critique run and finding | Disposition | Action owner | Exact resolving evidence | Decision route | Plan response or residual risk |
|--------------------------|-------------|--------------|-------------------------|----------------|--------------------------------|
| PC-001 | Resolved | Planning parent | P02-T02/T03 and P03-T01 include scope-classification and reviewer-inspection outcomes. | Direct correction | Acceptance cases added. |
| PC-002 | Resolved | Planning parent | FR-008, P02-T01/T02, and P03-T01 define the untrusted-content control and expected result. | Direct correction | Injected instructions cannot change approved behavior. |
| PC-003 | Open | Planning parent; business owner | P01-T01 requires an accountable owner and a stop branch; the owner remains unnamed. | Direct correction; user direction on job | Product-specific work stays blocked until an owner is identified. |
| PC-004 | Open | User and business owner | D1 and P01-T01 require comparison with the non-AI option. | Significant user decision | Awaiting D1 direction. |
| PC-005 | Resolved | Planning parent | P01-T03 deliverable lists artifact/package, authoring tool, audience, surface, and unresolved fields. | Direct correction | Unknowns remain unverified. |
| PC-006 | Resolved | Planning parent and source owners | P01-T02/P02-T01/P03-T01 specify synthetic-only prototype scope and production/RAI gates. | Direct correction | Production remains blocked without approval. |
| PC-007 | Resolved | Planning parent and evaluation owner | P03-T01 requires scenario coverage and records case counts. | Direct correction | No generalization beyond tested cases. |
| PC-008 | Resolved | Planning parent and business owner | P03 goal/T01 requires an approved threshold or records usefulness as `Not measured`. | Direct correction | No unmeasured benefit claim. |
| PC-009 | Resolved | Planning parent and accessibility owner | P03-T01 lists checks, cites NFR-005, and depends on P01-T03. | Direct correction | Actual standards/surface remain owner decisions. |
| PC-010 | Resolved | Planning parent and publishing owners | P03-T02 defines read-only evidence collection, provisional model, approval owners, and excluded actions. | Direct correction | Missing evidence remains `Unverified`. |
| PC-011 | Resolved | Planning parent | P03-T01 checks the empty action set and mocked confirmation/rejection behavior. | Direct correction | No live external action. |
| PC-012 | Open | Planning parent | The selected runtime remains unknown; a conceptual map is not yet added. | Direct correction | Map limitation remains visible pending D1/D2. |
| PC-013 | Resolved | Planning parent | Executive Summary, readiness, critique disposition, and self-check agree on Revise/not-ready status. | Direct correction | No implementation handoff until D1 and P01 gates. |
| PC-014 | Resolved | Planning parent and operations owner | P03-T01 requires a named pilot monitoring/incident owner or a no-go blocker. | Direct correction | Owner identity remains an external prerequisite. |

## Artifact Self-Check

* [x] Executive Summary, What You May Not Know, and Phase Checklist lead the plan.
* [x] Confirmed direction, unresolved decisions, goals, scope, requirements, risks, dependencies, sources, readiness, and next action are recorded.
* [x] The provisional user/job choice is identified as unconfirmed and validated before product-specific implementation.
* [x] Every phase has Goals, Dependencies, and a Changes in the map line; every task has Goals, Requirements, Details, References, and Dependencies.
* [x] Every task cites applicable plan requirements and available BRD/PRD identifiers; source artifacts remain marked draft.
* [x] Acceptance conditions are recorded within task Requirements, not as separate task blocks.
* [x] Marketplace and Agent Store requirements separate documented support from account/tenant facts and do not claim publication readiness.
* [x] Code, commands, symbols, and identifiers use backticks; existing files are linked relative to this plan.
* [ ] The no-map rationale and phase map-change lines remain inconsistent until a conceptual change map is reconciled with the selected surface.
* [x] Human-review checkboxes in source artifacts remain untouched.
* [ ] Critique is complete, but D1, the accountable business owner, and the change-map limitation still prevent final readiness.
* Checked sections: scope, decisions, requirements, phase/task structure, critique findings, source status, external guidance, and artifact links.
* Missing or limited sections: conceptual change map and user-owned job choice; Partner Center, tenant-owner, and business-owner evidence remain unavailable.

## Follow-Up Items

* Validate a business baseline and success threshold with an accountable owner before claiming a benefit; owner and target are not yet established.
* Request readable approved workshop sources only if an evidence owner identifies one of the previously unread files or images as material to the selected job.
* Complete detailed pricing, monetization, commercial terms, and publication submission planning in the Partner Workshop Publishing Follow-Up after route feasibility is verified.

## Handoff

* Authoritative implementation handoff: Planning Readiness and Next Step.
