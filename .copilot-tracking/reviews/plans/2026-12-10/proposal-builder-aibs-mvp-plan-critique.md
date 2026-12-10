<!-- markdownlint-disable-file -->
# RPI Plan Critique: Proposal Builder for AI Business Solutions MVP

## Metadata

* Task ID: proposal-builder-aibs-mvp
* Critique date: 2026-12-10
* Plan: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md
* Critique execution: Complete
* Critique depth: standard
* Depth provenance: default
* Critique type: initial
* Earlier critique: not applicable

## Inputs and Criterion Boundary

* Task context and caller requirements: Create a lightweight first-MVP implementation plan grounded in the latest workshop context and relevant research, requirements, and experience artifacts. Select one evidence-backed user job and cover grounded responses, source citations, permission-aware retrieval, visible uncertainty, human escalation, and confirmation before external actions. Address Microsoft Marketplace and Microsoft 365 Copilot Agent Store readiness while keeping claims provisional pending current guidance, Partner Center state, and tenant feasibility. Do not implement or publish.
* Research and evidence considered: .copilot-tracking/research/2026-12-10/proposal-manager-aibs-session-context.md; .copilot-tracking/research/2026-12-10/proposal-manager-aibs-context-discovery-research.md; .copilot-tracking/research/2026-12-10/proposal-manager-aibs-lean-canvas-research.md; .copilot-tracking/brd-sessions/proposal-manager-aibs-brd.md; .copilot-tracking/prd-sessions/proposal-manager-aibs-prd.md; .copilot-tracking/dt/proposal-builder-aibs/user-research.md; .copilot-tracking/ux-artifacts/proposal-builder-aibs/proposal-builder-experience/prepare-handoff.md; .copilot-tracking/ux-artifacts/proposal-builder-aibs/proposal-builder-experience/map-journey.md; .copilot-tracking/rai-plans/proposal-builder-aibs/rai-plan.md; .copilot-tracking/accessibility/proposal-builder-aibs/discovery-plan.md; docs/getting-started/partner-workshop-role-tracks.md; docs/getting-started/partner-workshop-publishing.md.
* Decisions, dependencies, task Goals, and task Requirements considered: User-requested MVP behavior and no-implementation/no-publication boundary; approved synthetic/public evidence boundary and plans output root from session context; provisional proposal-author job; separate Marketplace and Agent Store assessment; all plan Goals, phase/task IDs, FR/NFR IDs, dependencies, risks, and acceptance criteria.
* Assessment boundary: Assess the supplied plan against the listed evidence and caller requirements. Do not perform new research or claim Partner Center, tenant, publication-route, or unreadable source-file facts that were not supplied.

## Lens Assessments

| Lens          | Scope                        | Reasoning effort and source | Status | Candidates |
|---------------|------------------------------|----------------------------|--------|------------|
| Coverage      | All requirements, goals, phases, tasks, and acceptance criteria | low (selected) | Complete | 7 adopted; 1 rejected: PRD NFR-002 is explicitly qualified as the source identifier, and the user's permission-aware retrieval requirement is unconditional. |
| Evidence      | All plan claims, decisions, details, and references against supplied artifacts | medium (selected) | Complete | 4 adopted; 0 rejected: candidates merged with the shared finding set. |
| Executability | All phases, task order, dependencies, tools, environments, and validation | medium (selected) | Complete | 9 adopted; 1 rejected: no schedule or budget was supplied or requested, so adding estimates would be unsupported. |
| Risk          | Plan risks, decisions, side effects, and publication readiness boundaries | medium (selected) | Complete | 7 adopted; 1 rejected: the PRD's conditional source wording does not override the user's explicit permission-aware retrieval requirement. |

## Coverage Assessment

| Requirement, research, phase, or task ID | Coverage | Evidence or concern |
|------------------------------------------|----------|---------------------|
| BRD/PRD FR-001 and AC-001/AC-002 | Partial | P02-T02 does not require scope labels to appear in matching sections or test both outcomes. |
| BRD/PRD FR-002 and AC-003 | Partial | P02-T03 names escalation and an owner but not a designated reviewer's request-and-inspect path. |
| RAI prompt-injection and human-oversight risks | Partial | P03-T01 mentions injection cases but gives no expected result; the RAI control is not a task requirement. |
| Context research D4 and BRD OQ-007 | Partial | The non-AI template/review improvement comparator is viable evidence but is not part of P01's selection. |
| P01-T01 and D1 | Partial | Validation depends on an unnamed owner; the readiness row says P01 has no blocker and has no no-owner branch. |
| P01-T03 and P03-T02 | Partial | P03 needs exact artifact/package, tool, audience, and experience inputs that P01-T03 does not list as deliverable fields. |
| P01-T02, P02-T01, and NFR-001 | Partial | Synthetic-only completion, production-data gates, test environment, and identity provisioning are not fully specified. |
| NFR-002 and P03-T01 | Partial | A 100% result is defined without minimum scenario coverage, case ownership, or a non-vacuous set condition. |
| P03 goal and P03-T01 | Partial | The phase promises usefulness while measurement is conditional and has no required threshold or not-measured outcome. |
| NFR-005 and P03-T01 | Partial | Accessibility review lacks checkable criteria, omits the P01-T03 surface dependency, and NFR-005 is not cited. |
| P03-T02 and FR-007/NFR-004 | Partial | The task mixes evidence collection with verification-only wording and omits the workshop's provisional Marketplace model and complete approval-owner inputs. |
| FR-006/NFR-003 and P03-T01 | Partial | The action set is read-and-draft only, so no task verifies that no external action is available or exercises confirmation safely. |
| Change map and phase lines | Partial | The no-map rationale conflicts with phase lines that claim map changes. |
| Planning readiness and critique disposition | Partial | The plan calls planning complete while its critique is started and its self-check remains incomplete. |

## Verdict

* Verdict: Revise
* Rationale: The plan preserves the requested read-and-draft and provisional-publication boundaries, but material requirement-coverage, evidence-selection, security, and execution gaps remain. Four findings are High; direct planner corrections and one user-owned job choice are needed before implementation readiness.

## Findings

<!-- rpi:critique id=PC-001 -->
### PC-001 [High]: Proposal-output and human-review acceptance criteria are incomplete

* Related IDs: BRD-PROPOSAL-MANAGER-AIBS-001 FR-001/FR-002 AC-001/AC-002/AC-003; PRD-PROPOSAL-MANAGER-AIBS-001 FR-001/FR-002 AC-001/AC-002/AC-003; P02-T02; P02-T03; P03-T01.
* Evidence: .copilot-tracking/brd-sessions/proposal-manager-aibs-brd.md; .copilot-tracking/prd-sessions/proposal-manager-aibs-prd.md; .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, P02-T02/P02-T03/P03-T01.
* Concern: The plan does not require in-scope and out-of-scope entries to appear in their matching draft sections, nor does it test that a designated reviewer can request and inspect the draft. Escalation alone does not establish these candidate requirements.
* Impact: The MVP could miss the supplied proposal-output and reviewer-inspection criteria while appearing to satisfy its broader drafting and escalation goals.
* Smallest useful change: Add the two scope-classification outcomes and reviewer request/inspection to task Requirements and to P03-T01 expected-result cases.
* Action owner: Planning parent.
* Exact resolving evidence: P02 task Requirements state each outcome and P03-T01 records passing cases for AC-001 through AC-003 with the designated reviewer able to inspect the draft.
* Decision route: Direct planner correction.

<!-- rpi:critique id=PC-002 -->
### PC-002 [High]: Retrieved instructions have no enforceable control or pass criterion

* Related IDs: P02-T01; P02-T02; P02-T03; P03-T01; RAI proposed risks.
* Evidence: .copilot-tracking/rai-plans/proposal-builder-aibs/rai-plan.md, risks for instructions embedded in CRM fields/templates/documents and unchecked acceptance; .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, P03-T01 Details.
* Concern: The plan asks for synthetic prompt-injection cases but does not state that retrieved content is data rather than instructions or define the expected result. The human-review state is described, but the test does not verify that injected content cannot change the approved action boundary or that a reviewer can reject it.
* Impact: A test can pass without checking whether source content redirects generation or action behavior, and a persuasive draft can bypass meaningful human review.
* Smallest useful change: Add an explicit untrusted-source-content requirement and expected outcomes for injected instructions, reviewer rejection, and unchanged action permissions.
* Action owner: Planning parent.
* Exact resolving evidence: P02 Requirements and P03-T01 cases demonstrate that injected source text cannot override user/system direction or authorize an action, is visibly flagged or safely handled, and leaves reviewer control intact.
* Decision route: Direct planner correction.

<!-- rpi:critique id=PC-003 -->
### PC-003 [High]: P01 job validation has no accountable owner or failure branch

* Related IDs: D1; P01-T01; Planning Readiness and Next Step.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, P01-T01/D1/Blockers; .copilot-tracking/brd-sessions/proposal-manager-aibs-brd.md and .copilot-tracking/prd-sessions/proposal-manager-aibs-prd.md, reviewer and sponsor roles TBD.
* Concern: P01-T01 requires an accountable business owner to validate the job, but none is identified and the readiness row says there is no blocker to P01. The task does not say what happens if no owner is available or the owner rejects the hypothesis.
* Impact: P01 cannot produce its required validation evidence, and later work could proceed on an unvalidated job.
* Smallest useful change: Make identifying an accountable owner the first P01-T01 outcome; if none is available or the job is rejected, stop product-specific work and leave readiness blocked.
* Action owner: Planning parent and business owner.
* Exact resolving evidence: P01-T01 records a named accountable owner and decision, or Planning Readiness records the missing owner/rejected job as a blocker with downstream work paused.
* Decision route: Direct planner correction; user direction is needed to choose the provisional job.

<!-- rpi:critique id=PC-004 -->
### PC-004 [Medium]: The evidence-backed job choice omits its documented non-AI comparator

* Related IDs: P01-T01; D1; context discovery D4; BRD OQ-007.
* Evidence: .copilot-tracking/research/2026-12-10/proposal-manager-aibs-context-discovery-research.md, alternatives and D4; .copilot-tracking/brd-sessions/proposal-manager-aibs-brd.md, OQ-007; .copilot-tracking/dt/proposal-builder-aibs/user-research.md, template workflow and no comparative outcome.
* Concern: Proposal assistance is labeled a hypothesis, while improving the existing template/review workflow is a viable comparator. P01-T01 validates the AI job but does not compare the alternatives.
* Impact: The plan may commit to an AI MVP before establishing that it is preferable to a non-AI process improvement.
* Smallest useful change: Add a P01 decision comparing the two options using owner-approved criteria; keep proposal assistance provisional until the comparison is recorded.
* Action owner: User and business owner.
* Exact resolving evidence: P01-T01 records the alternatives, evidence, selection rationale, and unresolved criteria, or keeps the MVP decision open.
* Decision route: Significant user decision; current direction does not select between these alternatives.

<!-- rpi:critique id=PC-005 -->
### PC-005 [High]: The readiness task depends on artifact identity that P01 does not produce

* Related IDs: P01-T03; P03-T02; FR-007; NFR-004.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, P01-T03 Details and P03-T02 Requirements/Dependencies.
* Concern: P03-T02 requires the exact agent/package type, authoring tool, audience, and supported experience, while P01-T03 only promises an interaction/action-boundary decision record.
* Impact: The route matrix cannot make a grounded compatibility assessment or explain which Microsoft route applies.
* Smallest useful change: Make those artifact-identity fields part of P01-T03's deliverable; record unknown values explicitly and leave route status unverified.
* Action owner: Planning parent.
* Exact resolving evidence: P01-T03's decision record contains artifact/package type, authoring tool, audience, target surface/experience, and owner, or explicitly marks each unresolved field.
* Decision route: Direct planner correction.

<!-- rpi:critique id=PC-006 -->
### PC-006 [Medium]: Synthetic-only work and production/pilot gates are ambiguous

* Related IDs: P01-T02; P02-T01; P03-T01; NFR-001; D2.
* Evidence: .copilot-tracking/research/2026-12-10/proposal-manager-aibs-session-context.md, approved evidence boundary; .copilot-tracking/rai-plans/proposal-builder-aibs/rai-plan.md, incomplete Phase 1/depth-tier and access risks; .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, P01-T02/P02-T01/P03-T01.
* Concern: P01-T02 can exclude unapproved production sources, but the plan does not define whether P02 may complete using only synthetic/public data or what readiness status follows. It also does not make RAI Phase 1/depth-tier, security/privacy, and data-owner approval explicit gates before production retrieval or a pilot.
* Impact: A synthetic demonstration could be represented as an operational MVP, or production access could be attempted before required approvals.
* Smallest useful change: State that synthetic/public data may support a prototype only; production retrieval and pilot remain blocked until the source, identity, security/privacy, and RAI gates are complete. Record missing approvals as not ready.
* Action owner: Planning parent, CRM/data owner, and RAI/security/privacy owners.
* Exact resolving evidence: P01-T02/P02-T01 and P03-T01 state the synthetic-only outcome, production-data gate, required approvals, and blocked/not-ready status when evidence is absent.
* Decision route: Direct planner correction; production use remains an owner decision.

<!-- rpi:critique id=PC-007 -->
### PC-007 [Medium]: The evaluation set can be vacuous or miss required failure modes

* Related IDs: NFR-001; NFR-002; P01-T02; P02-T02; P03-T01.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, NFR-001/NFR-002 and P02-T02/P03-T01; .copilot-tracking/rai-plans/proposal-builder-aibs/rai-plan.md, representative synthetic cases and success-threshold owner.
* Concern: A 100% citation result has no stated minimum coverage, owner, or case set. Current examples omit several named cases, including unauthorized identity, stale evidence, injected instructions, and rejected/cancelled actions.
* Impact: A narrow or empty evaluation set could meet the percentage without exercising the behaviors that determine safety and readiness.
* Smallest useful change: Require an approved non-empty set with at least one case for each required scenario, record the owner and case count, and prohibit generalizing beyond the tested cases.
* Action owner: Planning parent and evaluation owner.
* Exact resolving evidence: P01-T02/P03-T01 define the required scenario list, owner, total cases, expected outcomes, and the report's limits.
* Decision route: Direct planner correction; the evaluation owner sets any larger sample or statistical threshold.

<!-- rpi:critique id=PC-008 -->
### PC-008 [Medium]: The P03 usefulness goal has no required measurement outcome

* Related IDs: P03; P03-T01; BG-001; GOAL-001.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, P03 Goals/P03-T01; .copilot-tracking/research/2026-12-10/proposal-manager-aibs-context-discovery-research.md and .copilot-tracking/dt/proposal-builder-aibs/user-research.md, no measured benefit or baseline.
* Concern: P03 promises to demonstrate usefulness, but baseline comparison is conditional on an owner defining the measure and threshold, with no required `Not measured` outcome.
* Impact: The plan can claim completion without evidence that the MVP is useful, or imply an unmeasured benefit.
* Smallest useful change: Require an owner-approved baseline and threshold before claiming usefulness; otherwise record usefulness as not measured and limit the P03 goal to tested behavior and experience.
* Action owner: Planning parent and business/outcome owner.
* Exact resolving evidence: P03-T01 records the approved metric/threshold and result, or explicitly records `Not measured` with no benefit claim.
* Decision route: Direct planner correction; the business owner supplies any threshold.

<!-- rpi:critique id=PC-009 -->
### PC-009 [Medium]: Accessibility validation is not checkable or fully traced

* Related IDs: NFR-005; P01-T03; P03-T01; PRD NFR-001/NFR-003.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, P03-T01 Requirements/Dependencies; .copilot-tracking/prd-sessions/proposal-manager-aibs-prd.md, NFR-001/NFR-003; .copilot-tracking/accessibility/proposal-builder-aibs/discovery-plan.md, proposed keyboard, focus, status, error-recovery, and assistive-technology checks.
* Concern: P03-T01 says to use appropriate human review without naming pass conditions, omits P01-T03 as a direct dependency, and cites NFR-001 through NFR-003 but not NFR-005.
* Impact: The selected interface or outputs could fail the supplied accessibility needs without a checkable failure.
* Smallest useful change: Add the supported-surface keyboard, focus, label, error-recovery, status-message, and assistive-technology checks; cite NFR-005 and depend on P01-T03.
* Action owner: Planning parent and accessibility owner.
* Exact resolving evidence: P03-T01 has explicit checks tied to the surface/formats selected in P01-T03, and its Requirements line cites NFR-005.
* Decision route: Direct planner correction.

<!-- rpi:critique id=PC-010 -->
### PC-010 [Medium]: P03-T02 mixes evidence collection with verification-only work

* Related IDs: P03-T02; FR-007; NFR-004.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, P03-T02 Requirements/Details; docs/getting-started/partner-workshop-role-tracks.md, provisional SaaS/Azure Managed Application and Microsoft 365 companion guidance; docs/getting-started/partner-workshop-publishing.md, approval owners and external publication steps.
* Concern: The task says it "plans verification only" while also requiring Partner Center and tenant evidence to be obtained. Its matrix does not explicitly capture the workshop's provisional Marketplace model or all relevant approval owners, and it does not distinguish read-only evidence collection from configuration or submission.
* Impact: The task could be completed with only a proposed matrix, omit workshop direction, or drift into externally visible publishing steps.
* Smallest useful change: Define the task as read-only evidence collection through authorized owners, with `Unverified` when unavailable; add the provisional model and approval-owner fields, and exclude submission, preview, side-loading, go-live, and credential handling absent separate authorization.
* Action owner: Planning parent and publishing owners.
* Exact resolving evidence: P03-T02's route matrix records the provisional model as unverified, source/date/owner/status for each route, required approval owners, and no external publishing action.
* Decision route: Direct planner correction.

<!-- rpi:critique id=PC-011 -->
### PC-011 [Medium]: The external-action confirmation requirement has no exercised acceptance case

* Related IDs: FR-006; NFR-003; P01-T03; P03-T01.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, read-and-draft-only boundary and P03-T01 action cases; caller requirement for confirmation before external actions.
* Concern: The first MVP has no external action by default, so rejection/cancellation and pre-action confirmation checks are not exercised by a live task, and no test asserts that write/send/submit capability is absent.
* Impact: The plan can claim the requirement without showing either a safe read-only action set or correct confirmation behavior.
* Smallest useful change: Test that no external action is exposed in the initial MVP and use a mocked action to verify action-specific confirmation, rejection/cancellation without side effects, and verified completion reporting if a separately approved action is added.
* Action owner: Planning parent.
* Exact resolving evidence: P03-T01 records a passing no-action capability check and a mock confirmation/rejection test with no external system change.
* Decision route: Direct planner correction.

<!-- rpi:critique id=PC-012 -->
### PC-012 [Low]: The no-map rationale conflicts with the phase map-change claims

* Related IDs: Phase Checklist; P01; P02; P03; Artifact Self-Check.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, "No change map" and each phase's "Changes in the map" line.
* Concern: The checklist says no change map is used because surfaces are unselected, while the phases claim new or changed workflow and readiness parts.
* Impact: A reader cannot tell whether the phase lines are mapped product changes or capability descriptions, and the plan's own self-check contradicts its checklist.
* Smallest useful change: Add a bounded conceptual After map that does not invent the runtime, or consistently state that no implementation parts can be mapped until P01-T03 and update the phase lines/self-check.
* Action owner: Planning parent.
* Exact resolving evidence: The Phase Checklist, phase lines, and Artifact Self-Check consistently represent the selected level of change without unsupported implementation paths.
* Decision route: Direct planner correction.

<!-- rpi:critique id=PC-013 -->
### PC-013 [Medium]: Planning readiness is overstated while the critique is unresolved

* Related IDs: Executive Summary; Planning Readiness and Next Step; Critique Disposition; Artifact Self-Check.
* Evidence: .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, planning status and unchecked critique self-check; .copilot-tracking/reviews/plans/2026-12-10/proposal-builder-aibs-mvp-plan-critique.md, critique execution and verdict.
* Concern: The plan calls planning complete and ready to start P01 while its own critique status is started and final synchronization is unchecked.
* Impact: The reader could treat a draft with unresolved high-severity findings as implementation-ready.
* Smallest useful change: Keep the summary and readiness `Not ready` until the critique result and all blocking dispositions are recorded; then state the precise eligible next step.
* Action owner: Planning parent.
* Exact resolving evidence: Executive Summary, Planning Readiness, Critique Disposition, and self-check agree on the final critique result and remaining gates.
* Decision route: Direct planner correction.

<!-- rpi:critique id=PC-014 -->
### PC-014 [Medium]: Pilot operations have no named monitoring or incident owner

* Related IDs: P02-T03; P03-T01; P03-T02; RAI human-oversight risks.
* Evidence: .copilot-tracking/rai-plans/proposal-builder-aibs/rai-plan.md, human decision ownership and unchecked-acceptance risks; .copilot-tracking/plans/2026-12-10/proposal-builder-aibs-mvp-plan.md, reviewer and pilot gates.
* Concern: The plan requires a reviewer for individual drafts but does not require an owner to monitor quality or handle a wrong/harmful draft if a pilot is allowed.
* Impact: Human approval is required, but no accountable operational route exists for post-review incidents.
* Smallest useful change: Require a named pilot monitoring/incident owner and a response path before pilot; otherwise pilot status remains blocked.
* Action owner: Planning parent and business/operations owner.
* Exact resolving evidence: P03-T01 records a named owner and incident route or records the missing owner as a no-go blocker.
* Decision route: Direct planner correction; owner identity remains an external prerequisite.

## Strengths and Residual Risk

* The first MVP is consistently framed as editable read-and-draft work with permission-aware evidence, uncertainty, human ownership, and no default side effects.
* Marketplace and Agent Store routes are correctly separated, publication is not claimed, and Partner Center/tenant evidence is explicitly unavailable.
* The BRD/PRD, user research, RAI, accessibility, and experience sources are identified as draft, reported, or preliminary rather than approved decisions.

## Questions or Blocking Evidence Gaps

* The user-owned choice between proposal assistance and the existing template/review comparator remains unresolved; P01 must not treat the provisional job as approved.
* Partner Center state, tenant feasibility, test identities/environment, and named business/pilot owners were not supplied; these cannot be inferred.

## Limitations

* No open-ended research was performed. Microsoft guidance is considered only as cited in the supplied plan; current applicability must be rechecked at route decision time.
* Partner Center state, tenant feasibility, the 16 unreadable Office files, and unanalyzed images were unavailable and are not assessed.
* No schedule, budget, or response timebox was supplied; the critique does not invent one.

## Recommended Next Action

* Highest-impact finding: PC-002
* Action owner: Planning parent
* Smallest next action: Revise the plan to resolve the direct findings, record the provisional job choice and comparator decision as user-owned, and retain explicit gates where owner or platform evidence is unavailable.
* User response required: yes, to choose the planning direction between proposal assistance and the existing template/review improvement comparator; this does not approve an implementation or publication.
