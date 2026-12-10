<!-- markdownlint-disable-file -->

# Method 1: Assumptions Log (rough)

* Date: 2026-12-10
* Status: Captured as-is; not yet prioritized or validated

## Known (reported)

* Pre-Sales/SA is the primary user (user, 2026-12-10)
* Sales provides requirements via the pre-sales CRM; Pre-Sales/SA drafts from templates; the team checks and validates (user, 2026-12-10)
* Manual gathering, back-and-forth, and documentation are described as slow and error-prone (user, 2026-12-10)
* GitHub Copilot is fixed (user, 2026-12-10)
* Scope covers AI Business Solutions projects beyond tenant migration (user, 2026-12-10)

## Assumed (to validate)

| Assumption | Why it matters | How to validate |
|---|---|---|
| Pre-Sales/SAs can and will use GitHub Copilot in their daily work | GitHub Copilot mainly runs in developer tools; adoption is at risk if users work mainly in Office and the CRM | Ask users where they draft proposals today; check licensing and tool access |
| Incomplete or unclear sales requirements cause most of the back-and-forth | Decides whether to focus on intake or on drafting | Review recent clarification threads with Pre-Sales/SAs |
| Proposal structure is similar enough across project types to share one approach | Decides whether one solution can serve the whole portfolio | Compare 3-4 templates or past proposals across project types |
| Errors are mostly caught at team validation, not after submission | Shows where the cost of errors lands | Ask the Pre-Sales Manager what corrections they typically make |
| CRM opportunity data can be made available to Copilot within policy | Required for any data-grounded drafting | Confirm with CRM, security, and Copilot administrators |

## Open questions

* What does "Production" mean for this project: the operating environment, or use of live data?
* Is there a baseline for proposal turnaround time or correction rate?
