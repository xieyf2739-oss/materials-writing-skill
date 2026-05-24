# Writing Rules

## Applicable Scenarios

Use these rules for:

- Project acceptance documents.
- Requirements specifications and scope documents.
- Detailed design documents.
- User operation manuals.
- Test reports.
- Implementation plans.
- Project summaries, progress reports, rectification reports, meeting materials, and formal reporting text.
- Any task where the user provides reference materials, templates, screenshots, formats, or feedback and asks for a polished official deliverable.

## Input Material Requirements

Prefer receiving:

- Target document name and purpose.
- Required format or template.
- Reference materials.
- Confirmed project scope and exclusions.
- Target audience.
- Required language and terminology.
- Revision feedback or examples of accepted wording.
- Output file type and naming rule.

If materials are incomplete:

- Use confirmed facts only.
- Mark missing content outside the deliverable if the user needs to know.
- Do not fill formal documents with speculative placeholder content.
- Do not invent dates, names, responsible parties, test numbers, defect counts, or acceptance conclusions.
- If the user asks to preserve a Word/WPS template, treat formatting as part of the deliverable, not as a secondary concern.

## Formal Tone

Use a stable enterprise/government project delivery tone:

- Professional, restrained, objective, and complete.
- Neutral and defensible.
- No self-reference.
- No process narration.
- No exaggerated marketing language unless the target is a promotional material.
- No casual wording, chatty transitions, or emotional statements.

Preferred sentence openings:

- "本文档用于..."
- "本文档范围包括..."
- "本项目..."
- "系统应..."
- "平台应..."
- "用户可..."
- "系统支持..."
- "提交后，系统..."
- "当...时，系统应..."
- "该模块主要用于..."
- "本报告用于..."
- "本方案用于..."

Avoid:

- "根据你提供的资料..."
- "参考了..."
- "以下内容..."
- "我已..."
- "我们可以看到..."
- "大概/可能/应该是/看起来..."
- "这个功能很方便..."
- "AI/模型/生成"
- "占位/待补充/示例" in final deliverables unless explicitly requested.

## Wording Logic

Use document-specific verbs:

- Requirements: "应提供", "应支持", "应展示", "应校验", "应记录", "应限制", "应提示", "应保持".
- Design: "采用", "承载", "组织", "通过...实现", "页面展示", "流程包括", "接口返回", "状态控制".
- Manual: "进入", "点击", "选择", "填写", "提交", "查看", "系统展示", "操作完成后".
- Test report: "用于记录", "测试范围包括", "测试方法采用", "执行结果显示", "缺陷统计", "遗留风险".
- Implementation plan: "明确", "组织", "保障", "安排", "推进", "控制", "验收".

Use complete functional logic:

- Role/applicable object.
- Entry point.
- Preconditions.
- Main operation or display content.
- Inputs.
- Outputs.
- Status changes.
- Exception handling.
- Business constraints.

## Scope Rules

Write only what the document should cover.

- Requirements documents should not over-describe page implementation or backend review operations unless required.
- Detailed design documents may include page structure, interaction, route, component, architecture, and API details.
- User manuals should describe actual user operations, not backend processing or unconfirmed future functions.
- Test reports should distinguish tested scope, untested scope, unsupported performance/security testing, defects, and residual risks.
- Implementation plans should focus on management and delivery arrangements, not low-level code details.

For mini program or frontend acceptance materials:

- Use mobile-user language for user-facing pages.
- Describe list cards, tabs, segmented modules, detail sections, forms, status labels, and payment/authorization flows where relevant.
- Avoid copying PC/table-heavy language into mobile workflows unless the mini program actually uses that form.
- Convert backend operation names into user-visible states, notices, records, or results.

## Reference Handling

Use references as follows:

- Absorb content, structure, tone, and terminology.
- Preserve official names, module names, role names, dates, and status labels when confirmed.
- Rewrite source language into the target document's voice.
- Merge duplicate material.
- Resolve contradictions by authority ranking.
- Keep any source attribution outside the final deliverable unless explicitly requested.

Do not:

- Paste reference notes with their original informal phrasing.
- Mention "reference document", "screenshot", "Excel", "draft", "feedback", or "previous round" in the final text unless those are actual document objects that must be cited.
- Write independent formal documents with trace phrases such as "对应《船舶交易用例入口说明》", "参考需求用例", "根据截图可见", or "本节依据...".
- Use source remarks such as "未实现", "开发中", "待明确" as final business text.

## Structure Rules

Use a clear heading hierarchy:

- Formal Chinese documents usually use "一、", "1.1", "1.1.1", "1.1.1.1" consistently.
- For the Shipping Exchange acceptance documents, the confirmed pattern was large chapters with Chinese numerals and smaller headings with Arabic decimal hierarchy. Avoid mixed prefixes such as "（一）", "（4）", and "3.1.1.1 （一）" in the same heading.
- Do not mix heading numbering styles in the same level.
- Keep section granularity balanced. Avoid one section with many pages and adjacent sections with one sentence.
- Place overview, scope, audience, and principles before detailed sections.
- Place conclusions, risks, or next steps after evidence sections.
- Keep headings as nouns or topic labels where the user expects catalog-style titles. Avoid adding action words such as "设计" to every detailed-design heading when the section title itself is the object, for example use "首页与发布入口" rather than "首页与发布入口设计".

For long documents:

- Start each module with positioning or overview.
- Then describe function scope, user roles, page/operation logic, rules, exceptions, and outputs.
- Use tables only where comparison or structured records are clearer than paragraphs.

## Output Format Rules

Markdown:

- Use formal headings and tables.
- Avoid code-fence blocks unless the user asks for source text.
- Remove drafting comments.

Word:

- Match the template's cover, title, company line, revision history, TOC, heading styles, captions, and table style.
- Avoid manual formatting drift.
- Keep screenshots and tables within page margins.
- Center inserted screenshots horizontally when the user requests screenshots.
- For tables, remove unintended paragraph indentation inside cells before centering. Centering alone is not enough if left/right indent remains.
- Keep table text vertically and horizontally centered when the template or feedback requires it.
- Use captions such as "图x-x ..." or "表x-x ..." only when the document style requires them.

PowerPoint:

- Use crisp slide titles and grouped content.
- Avoid explaining that the deck is generated or based on materials.
- Keep formal reporting density: enough substance, no clutter.

HTML:

- Produce the actual page or prototype, not a design explanation.
- Ensure business copy is real and polished.

## Revision Rules

When revising:

- Preserve accepted structure and wording patterns.
- Apply the latest feedback over previous drafts.
- Avoid rewriting stable sections unnecessarily.
- If the user says a type of wording is wrong, search the whole draft for similar wording and fix all instances.
- If the user asks to align to a template, prioritize layout and heading compatibility over new creative structure.
