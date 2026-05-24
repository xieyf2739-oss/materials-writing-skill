# Workflow

## 1. Establish the Writing Frame

Before drafting, identify:

- Document type: report, summary, plan, requirements summary, implementation description, acceptance material, meeting material, administrative document, operation plan, product document, analysis material, manual, policy, notice, or other formal writing.
- Purpose: inform, report, apply for approval, support acceptance, guide operation, summarize work, analyze a business issue, explain implementation, standardize management, or record decisions.
- Audience: leadership, client, project owner, reviewer, cross-functional team, operations staff, users, vendors, auditors, internal departments, or public readers.
- Use scenario: meeting presentation, formal submission, archive, internal circulation, customer delivery, management review, training, handover, or public release.
- Required output: Markdown, Word, PPT outline, complete PPT content, HTML page, table, email, memo, or plain text.
- Required template: existing document, fixed outline, sample wording, corporate style, official format, or user-provided structure.
- Revision objective: create, rewrite, formalize, condense, expand, reorganize, align style, remove unsupported content, or apply feedback.

If the user has not supplied one of these items, infer conservatively when safe. Ask only when the missing item changes the document's meaning, responsibility, conclusion, or risk.

## 2. Inventory the Materials

Create a private source map:

- Reference documents and prior drafts.
- Templates, examples, required formats, and style samples.
- User instructions, correction feedback, and forbidden wording.
- Business background, project scope, roles, timelines, decisions, data, and current status.
- Screenshots, tables, diagrams, meeting notes, issue lists, test records, or system outputs.
- Known exclusions and uncertainty.

Do not place this source map in the final deliverable unless the user requests a traceability table or comparison note.

## 3. Separate Facts, Inferences, and Writing

Classify every useful item:

- **Source facts**: directly stated in authoritative materials or by the user.
- **Derived summaries**: safe consolidation across multiple source facts.
- **Writing choices**: wording, structure, transitions, and level of detail.
- **Open questions**: missing or conflicting details that should not be invented.

Use polished wording to express facts, but never let polished wording create new facts.

## 4. Rank Source Authority

When materials conflict, use this order:

1. User's latest direct instruction.
2. Required template, official format, or explicit customer requirement.
3. Latest approved draft or accepted correction.
4. Current confirmed evidence, such as screenshots, signed-off tables, final data, or delivered artifacts.
5. Formal reference documents, requirements, contracts, meeting minutes, or test records.
6. Rough notes, historical drafts, examples, and inferred background.

If the user says to ignore a source field, remark, or earlier assumption, do not use it for scope decisions.

## 5. Choose the Document Logic

Map the material to the appropriate logic:

- **Report logic**: background -> work completed -> evidence/results -> problems/risks -> next steps.
- **Plan logic**: objective -> scope -> tasks -> organization -> schedule -> safeguards -> risks -> expected output.
- **Summary logic**: timeframe/context -> key work -> outcomes -> issues -> follow-up.
- **Requirement/product logic**: users/scenarios -> scope -> functions -> rules -> data/status -> constraints.
- **Implementation logic**: background -> overall approach -> module/process -> technical or operational measures -> quality/risk control.
- **Acceptance/delivery logic**: project overview -> delivered scope -> materials/results -> testing/verification -> issues/rectification -> conclusion or application.
- **Administrative/institutional logic**: purpose -> scope -> definitions/responsibilities -> process/rules -> supervision -> effective date or appendix.

Do not force one document type's logic onto another. For example, a requirement summary should not read like an operation manual, and a work report should not read like promotional copy.

## 6. Build the Outline

When a template is provided:

- Preserve its section order unless the user asks to change it.
- Match heading level depth, numbering style, paragraph density, and table usage.
- Replace template content with the user's business content.
- Do not keep irrelevant business examples from the template.

When no template is provided:

- Use [templates.md](templates.md) to select a starting outline.
- Keep the outline balanced: enough detail to cover the work, not so fragmented that it becomes hard to read.
- Group scattered points under meaningful sections rather than listing them in source order.

## 7. Draft the Document

Draft section by section:

- Start each major section with purpose or positioning.
- Use confirmed facts first, then derived summaries.
- Use formal, neutral verbs matched to the document type.
- Turn rough notes into complete paragraphs.
- Merge duplicate points.
- Keep terminology, names, dates, and status labels consistent.
- Put detailed evidence in tables only when a table improves readability.

Avoid writing source-process phrases such as "based on the materials", "from the screenshot", "according to the draft", or "the user asked".

## 8. Handle Missing or Ambiguous Information

If information is missing:

- Do not invent it.
- Write a neutral, fact-safe sentence if possible.
- Leave a placeholder only if the user explicitly wants a template with placeholders.
- Mention missing items outside the deliverable when needed.

If information conflicts:

- Follow source authority.
- If the conflict affects the conclusion, ask the user.
- If a safe draft can proceed, write only the non-conflicting parts.

If a conclusion is not supported:

- Downgrade the wording from conclusion to current status.
- Use "已完成..." only when confirmed.
- Use "计划...", "拟...", or "后续..." only when the task asks for planning or future work.

## 9. Revise Based on Feedback

For every correction:

1. Identify the rule behind the correction.
2. Search for similar issues across the whole document.
3. Revise globally where applicable.
4. Preserve already accepted structure and wording.
5. Do not insert an explanation of the correction into the formal document.

Typical corrections become rules:

- "This sounds too promotional" -> use objective reporting language.
- "This wasn't in the source" -> remove unsupported content and check for other invented claims.
- "Match this template" -> align headings, numbering, density, and paragraph style.
- "Don't mention the reference" -> remove all source-trace wording.
- "This section is too thin" -> extract more rules, scenarios, process, data, or constraints from sources.

## 10. Final QA

Check:

- Document type and purpose are clear.
- Structure follows the user-provided template or a suitable formal logic.
- No source-trace or AI-process language remains.
- No unsupported facts, dates, people, metrics, conclusions, or achievements were added.
- Tone matches the audience and use scenario.
- Terminology is consistent.
- Headings and numbering are coherent.
- Tables, figures, and formatting are clean if producing a formatted artifact.
- User's latest instructions override earlier assumptions.
