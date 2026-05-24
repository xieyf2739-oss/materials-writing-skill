# Example Prompts

Use this skill for prompts like:

1. "Use the attached reference materials and template to draft a formal project acceptance report."
2. "把这些会议记录整理成一份正式的工作汇报材料。"
3. "参考这个示例文档的结构和语气，帮我写一份运营方案。"
4. "根据这些需求讨论记录，整理一份产品需求摘要，不要写成操作手册。"
5. "把这份粗略说明改成正式的项目实施说明。"
6. "请把这几轮修改意见全部吸收到文档里，删除解释性和过程性文字。"
7. "按照这个 Word 模板的标题层级、编号和正文风格重写这份材料。"
8. "检查这份报告是否有 unsupported claims、AI 痕迹、格式不一致和逻辑不清的问题。"
9. "根据业务背景、数据表和访谈纪要，整理一份业务分析材料。"
10. "把这些部门制度要点写成一份正式管理办法。"

Prompt pattern:

```text
Use $material-writing-skill to draft [document type] for [topic/project/business context].

Reference materials:
- [file/path/material 1]
- [file/path/material 2]

Required format or example:
- [template/outline/style sample]

Writing requirements:
- [tone, audience, scope, exclusions, terminology]

Output:
- [Markdown/Word/PPT/HTML/plain text]
```

Revision prompt pattern:

```text
Use $material-writing-skill to revise [file/document].

Keep:
- [accepted structure/style/content]

Fix:
- [feedback item 1]
- [feedback item 2]

Avoid:
- [phrases, unsupported claims, structure mistakes, formatting issues]
```
