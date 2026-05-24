---
name: material-writing-skill
description: General-purpose formal material writing for business, project, product, operations, acceptance, reporting, summary, meeting, administrative, and institutional documents. Use when Codex needs to analyze user-provided references, examples, templates, formatting requirements, business background, target audience, and revision feedback, then produce polished structured documents with accurate facts, appropriate tone, reusable document logic, and template-aligned formatting.
---

# Material Writing Skill

## Overview

Use this skill to turn reference materials, rough notes, examples, templates, screenshots, tables, meeting records, background descriptions, and correction feedback into formal work documents. The skill is universal: it is not tied to any project, business domain, file type, or single document category.

The core job is to understand the user's writing purpose, extract reliable facts, organize scattered material into a clear structure, write in the right formal style, follow the provided template, and revise based on feedback without inventing unsupported content.

## Use This Skill For

- Project acceptance documents, delivery materials, rectification reports, and implementation descriptions.
- Project summaries, work reports, progress reports, leadership briefings, and meeting/reporting materials.
- Business analysis materials, operation plans, product requirement summaries, and process descriptions.
- Administrative, institutional, policy, procedure, governance, notice, and internal management documents.
- Formal document rewriting, polishing, expansion, condensation, format alignment, and feedback incorporation.
- QA review of formal materials for unsupported claims, exposed source traces, weak structure, inconsistent terminology, or template mismatch.

## Core Rules

1. Treat references as input, not as text to expose. The final document should not mention the writing process, source files, screenshots, drafts, examples, or corrections unless the user explicitly asks for traceability.
2. Match the target document type and usage scenario before writing. A report, plan, requirement summary, user guide, meeting memo, and administrative policy require different structures and wording density.
3. Follow the user's template. Imitate structure, heading levels, numbering, paragraph density, table style, and wording logic, not the template's unrelated business content.
4. Preserve factual accuracy. Do not invent achievements, dates, names, organizations, metrics, conclusions, responsibilities, test results, approval opinions, or implementation status.
5. Transform rough material into formal language. Extract, merge, reorganize, and polish; do not mechanically paste notes or copy source phrasing.
6. Prioritize the user's latest instruction over earlier assumptions. Convert every correction into a reusable writing constraint and apply it globally where relevant.
7. Keep tone formal, objective, concise, and institutionally appropriate. Avoid marketing exaggeration unless the requested material is explicitly promotional.

## Workflow

For substantial writing tasks, read [references/workflow.md](references/workflow.md) before drafting.

Short workflow:

1. Identify the document type, purpose, audience, use scenario, output format, template, and revision goal.
2. Inventory source materials and separate confirmed facts, inferred summaries, user preferences, and missing information.
3. Rank source authority using [references/workflow.md](references/workflow.md), with the latest user instruction first.
4. Build or adapt the outline before writing. Use [references/templates.md](references/templates.md) when no required outline is provided.
5. Draft using [references/writing-rules.md](references/writing-rules.md), matching the target material's formal style.
6. Check the draft against [references/mistakes-checklist.md](references/mistakes-checklist.md).
7. If feedback arrives, revise the document and update the implicit writing constraints.

## Reference Files

- [references/workflow.md](references/workflow.md): end-to-end material analysis, drafting, revision, and QA workflow.
- [references/writing-rules.md](references/writing-rules.md): tone, wording, template adaptation, extraction, ambiguity handling, and factual-control rules.
- [references/templates.md](references/templates.md): reusable structures and sentence patterns across common formal document types.
- [references/mistakes-checklist.md](references/mistakes-checklist.md): common failure modes and final self-check rules.
- [references/example-prompts.md](references/example-prompts.md): prompts that should trigger this skill.
- [references/origin-case-notes.md](references/origin-case-notes.md): generalized lessons extracted from the original source case; not a domain-specific scope file.

## Assets

- [assets/formal-document-outline.md](assets/formal-document-outline.md): generic formal document skeleton.
- [assets/structured-material-package-outline.md](assets/structured-material-package-outline.md): skeleton for multi-document or multi-section work material packages.

Use assets as starting structures only. Replace placeholders with actual content and remove all placeholder text before final delivery unless the user asks for a draft template.
