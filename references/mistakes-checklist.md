# Common Mistakes and Avoidance Rules

## Must Avoid in Final Deliverables

- Do not expose reference sources or process traces.
- Do not write "根据用户要求", "参考截图", "来源于某文档", "本页参考", "AI生成", or similar phrases.
- Do not include placeholders such as "待补充", "此处填写", "示例", "占位", unless the user explicitly asks for a draft with placeholders.
- Do not claim unconfirmed functions are implemented.
- Do not include "未实现", "开发中", "待明确" in current-state manuals or acceptance conclusions.
- Do not copy backend operator steps into a user manual.
- Do not mechanically paste rough notes, issue comments, or screenshot observations.
- Do not mix writing voices such as marketing copy, technical notes, and official acceptance language in one section.
- Do not overuse bullet lists when formal paragraphs are expected.
- Do not invent dates, people, test results, defect numbers, version numbers, contract facts, or acceptance conclusions.
- Do not write source-mapping phrases such as "对应某某表", "参考某某文档", or "来自某某截图" inside an independent formal document.

## Scope Mistakes

Avoid these errors:

- Requirements document becomes a page operation manual.
- Detailed design document becomes a generic requirements list without page/interaction/technical design.
- User manual includes backend approval operations.
- Test report states performance/security testing was completed when no evidence exists.
- Implementation plan drifts into low-level code implementation.
- Acceptance report includes future roadmap as completed scope.

Correct handling:

- Write "系统应..." for requirements.
- Write "页面采用/流程包括/接口返回..." for design.
- Write "用户进入/点击/填写/提交/查看..." for manuals.
- Write "本次测试..." and evidence-backed findings for test reports.
- Write "项目将/项目组应/计划安排..." for implementation plans.
- Write "已完成/已形成/经验证..." only when supported.

## Style Mistakes

Avoid:

- Colloquial words: "很方便", "大概", "差不多", "看起来", "应该没问题".
- Empty intensifiers: "全面强大", "极大提升", "非常优秀" unless source and context justify them.
- Unclear pronouns: "这个", "那个", "上述东西".
- Long sentences that combine purpose, scope, rule, exception, and result without structure.
- Repeating the same sentence opener in every sentence.

Correct handling:

- Use restrained, evidence-backed statements.
- Split long logic into separate sentences.
- Name the module, role, status, and result clearly.
- Keep terms consistent across the document.

## Structure Mistakes

Avoid:

- Missing overview, scope, audience, or purpose sections in formal documents.
- Inconsistent numbering such as mixing "一、", "1)", "(一)", and "1.1" randomly.
- Duplicate section titles with different content.
- Modules listed in one order in the outline and another order in body content.
- Tables without clear headers.
- Screenshots without captions when the template requires captions.

Correct handling:

- Build an outline first.
- Use one numbering system per heading level.
- Mirror the required template.
- For long materials, introduce each major module with "功能定位/页面定位/使用场景".

## Formatting Mistakes

Avoid:

- Word tables overflowing page margins.
- Captions detached from images.
- Heading styles applied as normal text.
- Headings that look correct visually but do not appear in the Word/WPS navigation pane because real heading styles were not applied.
- Manual TOC content inconsistent with body headings.
- PPT pages with tiny text, crowded tables, or large blank areas.
- HTML material with overlapping text, excessive whitespace, or non-business explanatory text.

Correct handling:

- Preserve template styles.
- Render or inspect the artifact when possible.
- Check cover, TOC, headings, tables, figures, captions, page breaks, and final file names.

## Shipping Exchange Mini Program Lessons

Apply these explicit constraints for similar acceptance-material tasks:

- Keep "小程序端" and "CMS" scope separate unless the document requires both.
- If a document includes both "小程序" and "CMS", do not write that the design scope only includes the mini program. Mention CMS as the management backend for maintaining front-end display content when appropriate.
- Do not mention "PC端" in an independent final acceptance document unless the user explicitly asks to explain source-system migration.
- For small-program user-facing documents, exclude backend account management, backend review, operation statistics, and internal approval handling unless the user asks for CMS/backend material.
- Treat homepage, transaction hall, bidding hall, information hall/autonomous transaction, service hall, news/resource center, membership, and "我的" as core module clusters when confirmed by sources.
- Convert "初审/复审/审核员" details into "待审核/审核通过/审核驳回/可修改后重新提交" user-visible states for user-facing materials.
- Use role-based wording: 游客、注册用户、认证用户、已认证的个人用户、公司管理员、会员公司用户.
- Use mobile interaction wording: 底部导航、快捷入口、页签切换、卡片列表、详情分段展示、分步表单、状态标签、空状态提示.
- When screenshots or entrance tables conflict with old use cases, follow current screenshots and confirmed entrance tables for user manuals and current-state acceptance materials.
- When the user says to ignore the entrance table remarks column, ignore it for scope decisions but do not write "入口表备注列不作为删减依据" into final user-facing text unless the target is an internal scope analysis.
- If a real screenshot exists for a function, do not also insert a "待补充截图" placeholder for the same function.
- Avoid documenting empty-state screenshots as substantive business functions unless the empty state itself is the feature being specified.

## Final Self-Check

Before delivery, ask:

1. Does the content look like an official human-prepared project material?
2. Are all reference/process traces removed?
3. Is every implemented-scope claim supported?
4. Does the document follow the requested template and numbering?
5. Are wording, terms, role names, module names, and statuses consistent?
6. Are rough notes fully transformed into formal language?
7. Are missing facts handled outside the deliverable instead of hidden as invented content?
8. For formatted files, has layout been checked for overflow, crowding, and style drift?
