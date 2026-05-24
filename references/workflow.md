# Workflow

## 1. Confirm Task Frame

Identify these items before writing:

- Target document type: requirements, detailed design, user manual, test report, implementation plan, acceptance report, summary, meeting material, official letter, PPT script, or other formal material.
- Audience: project owner, acceptance reviewer, customer, internal management, user, developer, tester, or operations team.
- Output format: Markdown, Word `.docx`, PowerPoint `.pptx`, HTML, table, or plain text.
- Language: default to the user's source language. For Chinese project materials, use formal simplified Chinese.
- Template authority: user-provided template, existing delivered document, required heading list, previous accepted draft, or rough outline.
- Revision mode: create new material, rewrite draft, merge references, shorten, expand, formalize, align format, or address feedback.

If any item is absent but can be inferred safely, proceed with the conservative assumption and mention the assumption outside the final deliverable if needed.

## 2. Inventory Input Materials

Create a private source map before drafting:

- Templates and required formats.
- Reference documents.
- Screenshots, recordings, system pages, tables, and delivered artifacts.
- Rough notes, meeting feedback, comments, and correction requests.
- Known constraints: scope exclusions, wording preferences, terms, naming rules, date/version rules, and forbidden phrases.

Do not place the source map into the final deliverable unless the user asks for a traceability table.

## 3. Rank Source Authority

Use the highest-authority source when inputs conflict.

General authority order:

1. User's latest direct instruction.
2. Required template or official format.
3. Confirmed final accepted draft or revision feedback.
4. Current system screenshot, recording, delivered artifact, or executed result.
5. Entrance/function list, acceptance checklist, test case list, or signed-off scope table.
6. Requirements/use-case documents.
7. Rough notes, historical drafts, assumptions, or background material.

For Shipping Exchange Mini Program-style writing:

1. Current mini program screenshots and confirmed delivered pages determine what can be written as implemented user-facing function.
2. Entrance tables and function lists determine module coverage and section mapping.
3. Requirement use cases supply business logic and wording, but backend-only operations must be converted to user-visible states, results, or constraints.
4. Follow the user's latest rule for remarks columns. If the user says to ignore an Excel "备注" column, do not use that column to delete scope, and do not quote it in the deliverable.
5. Items marked "未实现", "开发中", "待明确", or similar must not be written as completed current-state functions unless the user has explicitly instructed that those remarks should be ignored for scope or later evidence confirms completion.

## 4. Build the Outline

Start from the required structure. If no structure is provided, use the closest template in `templates.md`.

For each section, map:

- Section purpose.
- Source facts to use.
- Facts to exclude.
- Required tone and paragraph pattern.
- Tables, screenshots, figures, or attachments required.
- Open assumptions or missing materials.

Do not start long-form drafting until the outline is internally consistent.

## 5. Transform Rough Material Into Formal Content

Apply these transformations:

- Convert scattered notes into coherent section paragraphs.
- Convert issue/feedback wording into neutral delivery language.
- Convert backend or implementation details into user-visible behavior when the document is user-facing.
- Convert screenshots into confirmed page elements, page entry points, operation steps, and operation results.
- Convert use cases into function positioning, applicable roles, preconditions, inputs, outputs, business rules, exception handling, and status feedback.
- Convert revision feedback into explicit constraints instead of mentioning the feedback.

Example transformations:

- Rough note: "报名没实现 / 我的交易待开发"
  Formal handling: exclude from completed user manual, or write only as planned scope if the target document explicitly includes future scope.
- Rough note: "后台审核员审批"
  User-facing handling: "提交后，系统更新为待审核状态；审核结果可在详情页或个人记录中查看。"
- Rough note: "截图首页有 8 个入口"
  Formal handling: "首页提供交易大厅、竞价大厅、信息大厅、公告大厅、服务大厅、资讯中心、会员管理和用户中心等快捷入口。"

## 6. Draft by Document Type

Use the relevant template:

- Requirements document: focus on business needs, function scope, role permissions, inputs/outputs, rules, exceptions, nonfunctional needs.
- Detailed design document: focus on architecture, page structure, entry relationships, interaction logic, function flow, data/API behavior, technical constraints.
- User manual: focus on users, entry points, operation prerequisites, steps, results, notes, and screenshots. Avoid unconfirmed functions.
- Test report: focus on purpose, background, environment, methods, execution, coverage, quality results, defects, risks, and conclusion.
- Implementation plan: focus on goals, organization, schedule, quality management, testing, trial operation, training, acceptance, risk control.
- Report/summary: focus on objective, completed work, progress, issues, risks, next steps, and decisions required.

## 7. Revise Against Feedback

When the user provides corrections:

1. Extract each correction into a rule.
2. Apply the rule globally where applicable, not only to the named sentence.
3. Re-check adjacent sections for the same error.
4. Preserve accepted wording patterns unless the feedback asks to change them.
5. Do not write a meta explanation inside the deliverable. Provide revision notes separately only if requested.

## 8. Format and Artifact Handling

For Markdown:

- Use clean heading hierarchy and formal section numbering when required.
- Keep tables readable and avoid over-wide columns.
- Remove all placeholders unless explicitly requested.

For Word:

- Preserve template cover, revision history, table of contents, heading levels, fonts, paragraph spacing, tables, captions, and page flow.
- If editing `.docx`, use structured document tooling where available instead of manual archive edits unless necessary.
- Ensure real Word heading styles are applied to heading paragraphs so the navigation pane can show the required levels; bold normal text is not enough.
- Render or inspect the final document when possible. Check title pages, TOC, headings, tables, captions, screenshots, and page breaks.

For PPT:

- Keep one clear message per slide.
- Avoid text-heavy pages, tiny text, crowded tables, and style drift.
- Use formal reporting language and balanced layout.

For HTML prototype or visual material:

- Produce only the business page or material itself.
- Do not add design notes, AI notes, reference explanations, or placeholder explanations.
- Verify no text overflow, overlap, excessive blank area, inconsistent component style, or unrealistic content.

## 9. Final QA

Before final response, verify:

- The deliverable follows the requested format and structure.
- All references are absorbed, not exposed.
- The document reads like a formal project deliverable.
- Scope is defensible and does not claim unconfirmed implementation.
- Terminology is consistent.
- Numbering and headings are coherent.
- There are no placeholder labels such as "待补充", "此处", "占位", "根据材料", unless the user explicitly requested them.
- For generated files, the file exists at the expected path and can be opened or validated.
