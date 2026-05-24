# Shipping Exchange Mini Program Lessons

This file captures concrete, reusable rules from the Shipping Exchange Mini Program material-writing conversation. Apply these rules to similar acceptance-material tasks unless the user's latest instruction says otherwise.

## Source and Scope Rules

- Start from the user's required document type and template. In the original task, the deliverables were Word/WPS documents: user operation manual, requirements document, detailed design document, test report, and implementation/acceptance materials.
- Use the function entrance table to establish module and function coverage when the user says it is the main scope source.
- If the user explicitly says to ignore an Excel "备注" column, do not use that column to delete functions from scope.
- Use screenshots to understand actual mini program pages, page names, tab structure, and screenshot placement.
- Use requirement use cases to enrich business rules, roles, preconditions, event flows, inputs/outputs, validation rules, status changes, and exception handling.
- Do not mechanically copy PC/Web page expression into mini program documents. Describe the mini program's actual mobile interaction form.
- For user-facing mini program materials, include only these user roles unless the user expands scope: 游客、注册用户、认证用户、已认证的个人用户、公司管理员、会员公司用户.
- Treat "中台", "初审", "复审", "审核", "审批", backend review flow, backend operators, and operation statistics as outside mini program user-side scope. Convert them into user-visible states or results when needed.
- If the target document includes CMS, keep CMS separate from mini program. CMS is a management backend for maintaining front-end display content such as news, policies, announcements, and rules.
- Do not mention "PC端" in final standalone documents unless the document explicitly discusses migration or source comparison.

## Confirmed Module Organization

For the mini program, use these five major modules in this order when applicable:

1. 首页
2. 交易大厅
3. 竞价大厅
4. 自主交易
5. 我的

Additional organization rules:

- Place "我的委托" under "我的".
- Merge "公告大厅" under "首页" when following the confirmed detailed-design structure.
- Split "交易大厅" into "非国资" and "国资".
- Split "竞价大厅" into "观摩室" and "我的竞价".
- In "自主交易", use "我要卖船" and "我要买船" as major function titles. Both follow the logic of selecting ship type first, then filling the form.
- For "公告大厅", use the actual page categories: "竞价公告" and "成交公告". "竞价公告" does not split into 国资/非国资; "成交公告" splits into 非国资 and 国资.
- For "资讯中心", split content into concrete functions such as 航运新闻、通知公告、政策法规、规则指引、市场指数 rather than one broad paragraph.
- For "我的", align 我的交易、我的收藏、我的发布 with the writing and subdirectory logic used for 我的委托 when that is the accepted pattern.

## Document-Type Rules

### User Operation Manual

- Write from the user's operation perspective.
- Include function description, usage scenario, operation prerequisite, operation steps, operation result, and notes.
- Add clear step-by-step operations.
- Use actual page names and confirmed button/entry names.
- Insert corresponding screenshots near the matching function.
- Center all screenshots horizontally.
- Do not include backend approval operations.
- Do not include unconfirmed or unsupported functions as current operations.

### Requirements Document

- Do not insert screenshots.
- Do not copy the detailed design directory too deeply. Keep the structure readable and not fragmented while covering all major modules and core function points.
- Use detailed design function points as the main line when they are closer to actual implementation.
- Use requirement use cases to enrich the requirement content.
- Do not write as detailed design or operation manual.
- Do not over-describe page buttons, click paths, or UI implementation.
- Write from the angle of "系统需要支持什么功能、面向哪些对象、满足什么业务场景、遵循什么规则、异常时如何处理".
- Avoid generic unsupported section labels such as "通用规则与异常" or "输入输出与异常" if the source materials do not contain those sections. Instead, integrate real rules, inputs, outputs, and exceptions into the relevant function sections.
- For each matched use case, extract and integrate applicable details: 用例名称、用户角色/面向对象、前置条件、后置条件、基本事件流、备选事件流、异常事件流、业务规则、表单校验规则、输入输出信息、状态变化、错误提示和处理方式.
- Do not settle for vague sentences such as "系统支持提交求购信息". Include the key roles, entry options, saved-draft behavior, validation rules, status changes, and failure handling when the source use case provides them.

### Detailed Design Document

- Focus on design, page structure, page composition, interaction logic, function flow, entry relationships, key display content, and mini program implementation form.
- Insert corresponding screenshots and center them.
- Use the accepted high-level structure when applicable:
  - 一、概述
  - 二、技术方案
  - 2.1 小程序
  - 2.2 CMS
  - 三、功能模块
  - 3.1 小程序
  - 3.2 CMS
- If the user says CMS sections remain empty, keep them structurally present but do not invent CMS content.
- Keep headings under 3.1 extending logically from 3.1; do not break hierarchy.
- Use catalog-style headings. Avoid appending "设计" to every title, for example use "首页与发布入口" instead of "首页与发布入口设计".
- Use module titles without redundant words when the user requests it: "首页" instead of "首页模块"; "服务大厅" instead of "服务大厅入口页面"; "资讯中心"与市场指数 instead of "资讯中心"与市场指数页面.
- If a module name could be ambiguous in a sentence, use Chinese double quotation marks: "我的"页面承担...

## Word/WPS Formatting Rules

- Treat Word formatting as part of acceptance quality. The user rejected plain text output because it did not preserve template format.
- Work inside or strongly match the provided template whenever possible.
- Preserve cover, title styles, revision history, directory/table of contents, paragraph spacing, heading hierarchy, body style, table style, and caption style.
- Use real Word heading styles so WPS/Word navigation can show expandable headings. Visual bolding alone is not enough.
- Large chapters use Chinese numerals such as "一、", "二、", "三、"; smaller headings use Arabic decimal hierarchy such as "3.1", "3.1.2", "3.1.2.1".
- Remove mixed heading prefixes such as "（一）" or "（4）" when the accepted style is Arabic decimal hierarchy.
- Apply the same font, size, bolding, line spacing, indentation, paragraph spacing, and alignment to the same heading level across the whole document.
- Apply the same body font, size, line spacing, first-line indent, before/after spacing, and alignment across the whole document.
- If only formatting is requested, do not alter business content.
- If one section, such as "3.2 CMS", has inconsistent font or spacing, align its whole title and body formatting to the confirmed standard section, such as "3.1 小程序"; do not just patch the visible example.
- Body text was corrected to 小四 in the original Word-formatting rounds where requested. In future tasks, use the user's template or latest explicit size instruction.

## Table Rules

- Remove unintended indentation inside all body table cells before centering.
- Center table content horizontally and vertically when requested.
- Check that cell content is truly centered after indent removal; apparent centering may still look right-shifted if paragraph indents remain.
- Keep table formatting consistent across the whole document.
- When the user asks to delete revision-history author or description cells for a specific task, do that only for that task or template rule.

## Screenshot Rules

- Every screenshot used in a Word document should be tied to the matching function point.
- A function can use multiple screenshots when a long page is split across images.
- Do not stack unrelated screenshots under one generic function.
- If a real screenshot exists, do not write a "待补充截图" placeholder for that same item.
- If the screenshot only shows an empty state and the user says to delete empty-state content, remove that content and image; if needed, leave only a permitted placeholder.
- Do not duplicate screenshot captions and placeholders.
- Keep screenshots sized so the page remains clean and readable.

## Independent Document Language

Avoid source-exposing wording:

- "对应《船舶交易用例入口说明》..."
- "根据截图..."
- "参考需求用例..."
- "本节依据..."
- "Excel 表中..."

Use independent wording:

- "客户用户管理覆盖注册账户、登录、账户信息查看与维护、密码管理和登出等功能。"
- "首页提供交易大厅、竞价大厅、信息大厅、公告大厅、服务大厅、资讯中心、会员管理和用户中心等快捷入口。"
- "提交成功后，系统将记录状态更新为已提交；提交失败时，系统保留当前输入并提示需修正的字段。"

## Revision Behavior

- When the user points out a mistake, convert it into a reusable rule and apply it globally.
- If the user says "这俩没改" or "你没有修改", re-check the exact text in the document, not only the generation logic.
- If the user asks "你哪来的", identify whether a section, label, or claim was inferred rather than sourced. Remove unsupported labels or explain the inference outside the deliverable, then revise.
- If a heading or placeholder is wrong in one place, search all similar headings/placeholders.
- After formatting changes, inspect the full document for inconsistent fonts, sizes, line spacing, indents, headings, and table alignment.
