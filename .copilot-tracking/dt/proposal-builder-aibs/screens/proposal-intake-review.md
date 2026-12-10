<!-- markdownlint-disable-file -->

# Lo-Fi Screen Sketch: Proposal Intake Review

## Artifact Metadata

* Evidence type: Concept sketch; interaction and layout assumptions are unvalidated
* Date: 2026-12-10
* Source: User-reported process and pain points in this session; .copilot-tracking/dt/proposal-builder-aibs/journey-notes.md
* Status: Draft concept for review; not a tested design

## Evidence Status

* Observed: No screen behavior directly observed
* Reported: Sales enters initial requirements in the pre-sales CRM; pre-sales and solution architects review the information and work with sales; proposal preparation is reported as manual and prone to errors
* Assumed: A review screen could consolidate CRM opportunity context, initial requirements, clarification needs, and review status
* Open questions: Approved CRM fields and permissions, clarification workflow, assigned owners, and actions available to each role

## Screen Sketch

```text
+------------------------------------------------------------------+
| Proposal Builder                         Opportunity: [Select]  |
+------------------------------------------------------------------+
| 1. Requirements  >  2. Review and clarify  >  3. Proposal  >  4. |
|                                                        Team check |
+------------------------------------------------------------------+
| Opportunity context                                              |
| CRM opportunity information: [Fields and permissions TBD]        |
+------------------------------------------------------------------+
| Initial requirements from sales                                  |
| [Requirements summary; exact source fields TBD]                   |
|                                                                  |
+------------------------------------------------------------------+
| Review and clarification                                        |
| Information to confirm: [___________________________________]   |
| Question or note:          [_________________________________]   |
|                                                                  |
| [Save draft]  [Request clarification]  [Continue to proposal]    |
+------------------------------------------------------------------+
| Review status: [Not reviewed]     Owner: [Role or person TBD]    |
+------------------------------------------------------------------+
```

## Annotations

* The reported process informs the sequence from CRM requirements through review and proposal drafting.
* The staged progress indicator, consolidated review screen, clarification field, status, owner, and actions are assumptions for discussion, not approved requirements.
* No real CRM, customer, or regulated data is included. Confirm authorized CRM access and role permissions before using live opportunity information.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
