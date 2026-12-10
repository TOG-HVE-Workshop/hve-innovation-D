---
brd_id: "BRD-PROPOSAL-MANAGER-AIBS-001"
title: "Proposal Builder for AI Business Solutions - Business Requirements Outline"
description: "Draft business requirements outline for workshop review."
status: "draft"
version: "0.1.0"
owners: ["TBD - business owner"]
reviewers: ["TBD - business and delivery reviewers"]
created_date: "2026-12-10"
last_updated: "2026-12-10"
business_goal_ids: ["BG-001"]
business_goal_smart_status: "deferred"
fr_to_ac_coverage_threshold_pct: 80.0
diagram_format: "none"
lineage:
  supersedes: []
  superseded_by: []
requirement_id_prefixes:
  fr: "FR"
  ac: "AC"
  nfr: "NFR"
  con: "CON"
  br: "BR"
---

## Executive Summary

**Draft for human review.** This outline explores business needs for a Proposal Builder for AI Business Solutions. The documented pre-sales process includes proposal preparation, internal review, and delivery handover [R1, C7]. Actual pain, costs, intended users, and measurable benefits have not been established.

The goal, requirements, and acceptance criteria below are **candidates for discussion**, not approved obligations or implementation commitments. Discover remains open until scope and ownership are confirmed.

## Business Context

### Evidence-backed context

* The workshop topic and evidence boundary are recorded in the session context [S1].
* A pre-sales framework describes a proposal template, scope and exclusions, review, customer-facing release through an account role, and delivery handover [R1, C7]. It does not prove that these steps are consistently followed or costly.
* A draft service SOP describes entitlement and scope-expansion handling for a specific service workflow. Its approval status and broader applicability are unconfirmed [R1, C8].
* One separate knowledge-agent proposal describes permission-aware retrieval and a governed library. It does not establish a policy for this initiative [R1, C9].

### Business problem

**Hypothesis:** Preparing and reviewing proposals may involve repeated coordination or manual work. The affected workflow, pain, cost of doing nothing, and evidence of failures remain unknown [R1].

### Scope and non-goals

* In scope for this outline: business context, possible proposal preparation and review needs, candidate outcomes, and decisions requiring validation.
* Proposed product scope: the specific proposal types, capabilities, users, and boundaries are undecided.
* Out of scope for this draft: implementation, external release, tracker mutation, approval decisions, and the creation of production commitments.

### Dependencies

* Business and process owners must confirm current workflow, responsibilities, approved source material, and applicable policies.
* Measurement owners must establish a baseline and agree on any outcome targets.
* Readable approved exports or summaries are needed if the 16 previously unreadable Office files are material; relevant images also remain unexamined [R1].

## Stakeholders

Roles below appear in the documented process or are potential review participants. Their participation in this initiative, power, interest, and decision authority remain unconfirmed.

| Cohort | Potential interest | Power / interest | Engagement |
|---|---|---|---|
| Pre-sales contributors and management | Proposal preparation and review | Unknown / unknown | Validate workflow and nominate representative |
| Architects and solution contributors | Scope and technical input | Unknown / unknown | Validate contribution and review needs |
| Account management | Customer-facing coordination and release | Unknown / unknown | Confirm role and approval boundaries |
| Delivery and project management | Handover and delivery context | Unknown / unknown | Validate downstream needs |
| Business sponsor, buyer, and decision owner | Business case and investment | Unknown / unknown | Identify accountable individuals or roles |
| Security, privacy, and compliance reviewers | Potential data and AI governance | Unknown / unknown | Confirm applicability and required review |

No RACI accountability or sign-off authority has been assigned.

## Design Decisions

No product or design decision is approved. Improving the existing template workflow and exploring proposal assistance are alternatives for comparison [R1].

## Business Goals

**BG-001 - Candidate:** Improve the ability of proposal contributors and reviewers to prepare and assess proposal content for AI business solutions.

* Status: Proposed; business owner and affected users not confirmed.
* Candidate measures from the lean canvas: proposal preparation time, review effort, and proposal quality [R2]. These are not approved metrics.
* Baseline, target, timeframe, measurement source, and owner: unknown. SMART assessment: deferred.
* Outcome hypothesis handoff: none supplied.

## Business Rules

No initiative-wide standing business rule has been verified or approved. The draft service SOP's entitlement and scope-expansion provisions apply only to its described service context until an owner confirms otherwise [R1, C8].

## Functional Requirements

The following are **unapproved candidate requirements** intended to seed discovery. Priority, actor identity, feasibility, and final scope remain to be confirmed.

| ID | Candidate business capability | Trigger and expected outcome | Affected stakeholders | Goal | Acceptance |
|---|---|---|---|---|---|
| FR-001 | The proposal preparation process should distinguish included and excluded scope in a draft. | When a contributor prepares scope, the draft presents its classification. | Proposal contributors and reviewers, to confirm | BG-001 | AC-001, AC-002 |
| FR-002 | The proposal preparation process should make a draft available for human review before a release decision. | When a draft is ready for review, a reviewer can inspect it. | Proposal contributors and reviewers, to confirm | BG-001 | AC-003 |

These candidates reflect the documented framework [R1, C7]; they do not establish an approved product design, mandate automation, or replace existing approval authority.

## Non-Functional Requirements

No initiative-specific NFR thresholds or obligations are approved. Availability, accessibility, privacy, security, source quality, and AI-output assurance require owner decisions and supporting evidence. The permission-aware example is not an initiative-wide requirement [R1, C9].

## Constraints

* CON-001 - Workshop evidence boundary: use only approved synthetic or public workshop material and do not copy sensitive source content into the repository [S1]. This is a constraint on this work, not a confirmed product deployment policy. The session owner controls changes to this boundary.
* Other product, commercial, regulatory, technical, budget, and schedule constraints: unknown.

## Acceptance Criteria

**Draft criteria, subject to acceptance of the candidate requirements:**

* AC-001 - Given an entry labeled in scope, when the draft is prepared, then the entry appears in the in-scope section. Covers FR-001.
* AC-002 - Given an entry labeled out of scope, when the draft is prepared, then the entry appears in the out-of-scope section. Covers FR-001.
* AC-003 - Given a draft ready for review, when a designated reviewer requests it, then the reviewer can inspect the draft. Covers FR-002. Reviewer designation is unresolved.

These criteria test illustrative capability behavior, not a measured business benefit. No acceptance target for a business outcome is agreed.

## Traceability Matrix

### FR-to-AC Coverage

| Candidate FR | Candidate AC |
|---|---|
| FR-001 | AC-001, AC-002 |
| FR-002 | AC-003 |

Candidate links: 2 of 2 FRs linked to at least one AC. This scaffold is not a quality-gate result.

### FR-to-BG Alignment

| Candidate FR | Candidate BG |
|---|---|
| FR-001 | BG-001 |
| FR-002 | BG-001 |

Candidate links: 2 of 2 FRs linked to a goal. The goal itself lacks an agreed baseline, target, timeframe, and owner.

### BR-to-FR Enforcement

No confirmed initiative-wide business rules or enforcement links.

## Risks and Assumptions

### Key Assumptions

| ID | Assumption | Evidence status | Impact if false | Validation |
|---|---|---|---|---|
| A-001 | Proposal preparation has meaningful friction. | Untested | The business case may not justify change. | Observe the workflow and establish a baseline. |
| A-002 | Proposal contributors and reviewers would benefit from the candidate capabilities. | Untested | Scope may miss the primary user need. | Interview affected roles. |
| A-003 | The documented pre-sales framework is relevant to this initiative. | Partially supported | Proposed scope and review assumptions may be misplaced. | Confirm current practice and process ownership. |

### Research Finding Dispositions

| Finding | Evidence | Disposition | BRD treatment |
|---|---|---|---|
| Documented preparation, review, and handover | R1, C7 | Incorporated as context | Business context and candidate requirements; not asserted as universal policy |
| Service entitlement exceptions | R1, C8 | Deferred | Draft, service-specific source; applicability requires confirmation |
| Permission-aware retrieval example | R1, C9 | Deferred | Example only; no initiative-wide AI policy inferred |
| Unmeasured pain, users, and value | R1, C1-C3, C7-C9 | Retained as open | Goals, assumptions, and questions remain provisional |

### Risk Register

| Risk | Probability / impact | Mitigation |
|---|---|---|
| An assumed problem or benefit is not real. | Unknown / unknown | Validate affected users and measure a baseline. |
| Draft or context-specific rules are treated as binding policy. | Unknown / unknown | Obtain current approved rules and applicability from owners. |
| Incomplete evidence obscures requirements or risks. | Unknown / unknown | Obtain readable approved inputs and stakeholder evidence. |
| AI output or access risks are addressed without approved governance. | Unknown / unknown | Obtain relevant policies and human review decisions. |

## Open Questions

| ID | Question or gap | Why it matters | Owner | Status | Source |
|---|---|---|---|---|---|
| OQ-001 | What proposal problem is costly or risky, and what is the cost of doing nothing? | Establishes the business case. | TBD | Open | R1, R2 |
| OQ-002 | Who are the primary users, sponsor, payer, decision owner, and sign-off authorities? | Establishes stakeholder ownership and accountability. | TBD | Open | R1 |
| OQ-003 | What proposal types and workflow steps are in and out of product scope? | Bounds the initiative. | TBD | Open | R1 |
| OQ-004 | Which outcomes, baselines, targets, timeframes, and measurement owners are approved? | Makes BG-001 measurable. | TBD | Open | R2 |
| OQ-005 | Which current business rules, approval responsibilities, and AI/data controls apply? | Prevents unverified obligations. | TBD | Open | R1 |
| OQ-006 | Which unreadable sources or images are material, and can approved readable versions be provided? | Addresses evidence gaps. | TBD | Open | R1 |
| OQ-007 | How do existing templates and non-AI process improvements compare with proposal assistance? | Enables an evidence-backed choice. | TBD | Open | R1 |

## Glossary

* Proposal: The business document prepared and reviewed in the cited pre-sales process.
* In scope / out of scope: Candidate classifications of work included or excluded from a proposal.
* Entitlement: A service provision described in the cited draft service SOP; not a universal rule for this initiative.

## Sign-Off

Business sponsor, product owner, delivery lead, quality reviewer, and any required compliance reviewer: **TBD**. No approvals or waivers have been granted.

Handoff readiness: **Not ready.** Discover ownership and scope are unresolved; no quality report, sign-off, or BRD-to-PRD handoff exists.

## Sources

* S1: [Workshop session context](../research/2026-12-10/proposal-manager-aibs-session-context.md).
* R1: [Context discovery research](../research/2026-12-10/proposal-manager-aibs-context-discovery-research.md), evidence IDs C1-C9 and source-access limits.
* R2: [Lean canvas](../research/workshop-input/leancanvas.md), draft assumptions and candidate measures.

## Disclaimer

> [!CAUTION]
> **Disclaimer:** This agent is an assistive tool only. It does not provide business approval, regulatory compliance validation, or executive sign-off and does not replace business analysts, stakeholder representatives, compliance teams, or other qualified human reviewers. The output consists of suggested business requirements, objectives, and scope definitions to support a user's own business analysis and decision-making. All Business Requirements Documents, business objectives, stakeholder analysis, and requirement traceability generated by this tool must be independently reviewed and validated by appropriate business and compliance reviewers before adoption. Outputs from this tool do not constitute business approval, requirements sign-off, or stakeholder commitment.

## Document Metadata

Based on the requirements-author BRD template. Status and all candidate items remain subject to responsible human review.
