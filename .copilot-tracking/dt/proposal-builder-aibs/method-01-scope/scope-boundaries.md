<!-- markdownlint-disable-file -->

# Method 1: Scope Boundaries (rough)

* Date: 2026-12-10
* Sources: User statements in this session; existing project artifacts
* Status: Draft for discussion

## Original request vs. discovered problem

* Original request: "Proposal Builder for AI Business Solutions", a named solution, so treated as a frozen request.
* Emerging problem (provisional): Pre-Sales and Solution Architects spend effort gathering, clarifying, and re-documenting sales requirements before producing a review-ready proposal, across varied AI Business Solutions project types. Reported as slow and error-prone; not yet measured.
* The gap: the request names a builder, but the reported pain sits as much in requirements intake and clarification as in drafting. A drafting tool alone may not reduce the back-and-forth.

## In scope

* Proposal workflow from sales requirements in CRM to team validation
* AI Business Solutions project types, with tenant migration as the first example
* Pre-Sales/SA as the primary user
* GitHub Copilot as the fixed AI capability

## Out of scope (for now)

* Customer-facing release, pricing approval, and delivery handover, until confirmed as part of the current flow
* Replacing the CRM or the team review step
* Use of real customer or production data in this repository

## Constraints

| Constraint | Frozen or fluid | Basis |
|---|---|---|
| GitHub Copilot is the AI tool | Frozen | Reported by user |
| Team validation before submission | Frozen (assumed) | Reported by user; treated as non-negotiable |
| Requirements start in the pre-sales CRM | Fluid | Reported by user; intake format could change |
| Proposals drafted from templates | Fluid | Reported by user; conflicts with earlier "from scratch" statement |
| Production context; no customer data copied into the repository | Frozen | User said "Production"; session evidence boundary |

## Open questions

* Do Pre-Sales/SAs already work in VS Code or GitHub, or would GitHub Copilot be a new tool for them?
* Which other AI Business Solutions project types are in scope, and what repeats versus varies between them?
* Where exactly does the back-and-forth with sales happen, and what triggers it?
* What outcome matters most: speed, fewer corrections, first-pass completeness, or consistency?
