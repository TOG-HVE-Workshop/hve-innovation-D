---
title: Proposal Builder Accessibility Discovery Plan
description: Preliminary accessibility needs and proposed experience updates for human review.
ms.date: 2026-12-10
---

## Status and evidence

* Evidence type: Preliminary planning hypotheses and proposed requirements, not an accessibility assessment.
* Date: 2026-12-10.
* Sources: [Journey notes](../../dt/proposal-builder-aibs/journey-notes.md), [intake sketch](../../dt/proposal-builder-aibs/screens/proposal-intake-review.md), and [preliminary Responsible AI plan](../../rai-plans/proposal-builder-aibs/rai-plan.md).
* Reported: Sales supplies requirements; pre-sales and solution architects prepare proposals for team review; GitHub Copilot is the selected AI tool.
* Observed: No direct accessibility observations or assistive-technology testing have been supplied.
* Assumed: Users may need alternative input, visual presentation, or assistive technology. The sketch is a concept, not a confirmed surface.
* Open question: The user interface, delivery environments, accessibility commitments, and prior assessment evidence remain unconfirmed.

The scope includes AI Business Solutions projects broadly; tenant migration is one example. No framework has been selected, no criterion has been mapped, and no conformance claim is made.

## User needs to validate

* Complete intake, clarification, drafting, and review without requiring a mouse or precise pointer movements.
* Understand field instructions, errors, generated content, and review status through the available input and output modes.
* Read and navigate lengthy proposals at a comfortable text size and layout, without losing the source or review context.
* Resume interrupted work, identify unresolved items, and distinguish draft content from human approval without relying on memory or color alone.
* Access proposal documents and participate in review using the formats and assistive technologies actually supported by the organization.

These are task-based hypotheses, not participant findings or claims about a particular person's disability.

## Proposed experience requirements

Apply these proposals only to surfaces the team confirms and owns:

1. Intake and clarification: provide meaningful labels, instructions, logical keyboard order, visible focus, and errors that identify the field and suggest recovery. Preserve entered work when an error occurs.
2. Drafting: identify generated text and its available source references in a readable, navigable way. Give users a predictable way to inspect, edit, and return to content.
3. Dynamic feedback: present progress, completed generation, missing information, and errors in text and make important changes available to assistive technology without unnecessary interruptions.
4. Team review: provide clear reviewer, approval, and unresolved-item status; do not rely on color, position, or icons alone. Allow users to navigate and review without a pointer.
5. Presentation and output: support readable contrast, text resizing and reflow, clear structure, and accessible proposal documents in the confirmed formats. Preserve meaningful headings and links when generating or exporting documents.
6. Recovery: make unavailable sources, failed generation, and permission errors understandable; provide an accessible retry or manual continuation path where permitted.

The host, integration, permissions, and ownership of GitHub Copilot and any CRM interface are not confirmed. Determine which requirements the project can implement and which need upstream evidence or escalation.

## Validation approach

After surfaces and acceptance targets are confirmed, inventory each route or view and its default, focused, open, empty, loading, error, and review states where applicable. Use approved synthetic or public examples.

* Review structure, labels, contrast, and document semantics using appropriate automated checks and manual inspection.
* Exercise the full intake-to-review journey with keyboard-only interaction, including focus changes, errors, recovery, and editing.
* Test selected browser, operating system, and assistive-technology combinations with qualified reviewers and users, including announcements and reading order.
* Inspect resizing, reflow, and relevant text-spacing or contrast modes in rendered interfaces. Review exported documents in their supported readers.
* Record the tested environment, surface, state, method, result, and evidence location. Static scans alone cannot establish interaction behavior, announcement correctness, or adaptive rendering.

No product or prototype has been assessed by this plan. Keep sensitive customer and regulated information out of this repository; reference an approved source location instead of copying protected material.

## Discovery questions

1. Where will authors and reviewers perform the workflow, and which interface parts will the project build or control?
2. What devices, browsers, assistive technologies, and proposal document formats must the team support?
3. Which markets, contracts, accessibility targets, and existing audits or accessibility reports apply?
4. Will the solution generate user-interface elements, alternative text, or captions, or only proposal content? What approval and review steps must remain accessible?

## Review gate

Discovery remains open. Framework selection and later assessment phases require explicit confirmation.

* [ ] Reviewed and validated by a qualified human accessibility reviewer
