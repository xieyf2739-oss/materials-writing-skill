---
name: material-writing-skill
description: Draft, revise, consolidate, and QA formal project materials, acceptance documents, implementation plans, requirements documents, design documents, user manuals, test reports, reports, summaries, and official business materials from user-provided references, templates, screenshots, rough notes, feedback, and formatting rules. Use when Codex needs to transform rough materials into polished deliverables with a formal enterprise/government project style, especially Chinese acceptance-material writing similar to the Shipping Exchange Mini Program task.
---

# Material Writing Skill

## Overview

Use this skill to convert reference materials, templates, rough notes, screenshots, meeting feedback, and revision instructions into formal project documents. Produce deliverables that read like finished professional materials, not explanations of the writing process.

## Required Behavior

1. Treat all references as source material to absorb, not content to expose. Do not write phrases such as "based on the provided materials", "according to the screenshot", "this section references", "as requested", "AI-generated", or similar process traces in the deliverable unless the user explicitly asks for source attribution.
2. Preserve the user's required document structure, heading hierarchy, numbering style, template format, file type, and naming convention. If a template is provided, match it before inventing a new structure.
3. Write in a formal, restrained, project-delivery tone. Prefer precise declarative sentences and normative expressions such as "系统应...", "本文档用于...", "本项目...", "用户可...", "提交后系统...".
4. Transform rough material into document language. Do not mechanically paste notes, screenshots, comments, issue lists, or draft feedback into the final text.
5. Scope content conservatively. Include only confirmed functions, confirmed project facts, and user-approved assumptions. Convert backend-only operations into user-visible status or result descriptions unless the target document is explicitly about backend operations.
6. Before delivery, self-check for structure completeness, style consistency, exposed reference traces, unsupported claims, duplicated sections, mismatched numbering, weak wording, and formatting risks.

## Workflow

Read [references/workflow.md](references/workflow.md) for the full step-by-step workflow before drafting substantial materials.

Use this summary for small tasks:

1. Identify the target document type, audience, delivery context, output file type, language, template, and revision goal.
2. Inventory all source materials and rank authority. For software/project acceptance work, prefer confirmed system screenshots or delivered artifacts over rough requirement drafts when describing implemented user-facing functions.
3. Build a document outline from the required format. Map source facts into sections before writing paragraphs.
4. Draft with formal project wording. Use requirement, design, manual, test, implementation, or report patterns from [references/templates.md](references/templates.md).
5. Apply writing rules from [references/writing-rules.md](references/writing-rules.md).
6. Run the avoidance checklist in [references/mistakes-checklist.md](references/mistakes-checklist.md).
7. If producing `.docx`, `.pptx`, HTML, or another formatted artifact, use the appropriate generation/rendering workflow and visually verify the final layout where tools are available.

## Reference Files

- [references/workflow.md](references/workflow.md): required end-to-end process, input handling, authority ranking, drafting, revision, and QA.
- [references/writing-rules.md](references/writing-rules.md): tone, wording, logic, scope, format, and transformation rules distilled from the Shipping Exchange Mini Program acceptance-material work.
- [references/templates.md](references/templates.md): reusable outlines and sentence patterns for requirements, design, manual, test report, implementation plan, acceptance summary, and revision work.
- [references/mistakes-checklist.md](references/mistakes-checklist.md): common mistakes and explicit avoidance rules.
- [references/shipping-exchange-lessons.md](references/shipping-exchange-lessons.md): concrete rules extracted from the Shipping Exchange Mini Program writing and revision conversation.
- [references/example-prompts.md](references/example-prompts.md): example user prompts that should trigger this skill.

## Assets

- [assets/formal-document-outline.md](assets/formal-document-outline.md): copyable generic formal document skeleton.
- [assets/acceptance-material-outline.md](assets/acceptance-material-outline.md): copyable acceptance-material skeleton for project delivery packages.

Use assets only as starting structures. Replace placeholders with actual project content and remove all placeholder text before final delivery.
