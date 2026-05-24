# Example Prompts

Use this skill for prompts like:

1. "Use the attached reference documents and template to draft the preliminary acceptance materials for this project."
2. "把这些需求用例整理成一份正式的需求说明书，格式参考我给的 Word 模板。"
3. "根据截图和入口表写小程序用户操作手册，不要写未实现功能。"
4. "把这份粗略项目说明改成正式的实施方案，语气要像验收材料。"
5. "根据测试用例和缺陷统计生成测试报告，结构按模板来。"
6. "请把这几轮修改意见沉淀到文档里，删除所有说明性、过程性文字。"
7. "参考上一版验收材料，重新写详细设计说明书，重点补页面结构和交互逻辑。"
8. "把会议纪要和项目进展整理成正式汇报材料。"
9. "将这些系统截图和功能清单合并成验收汇报 PPT 的文字稿。"
10. "检查这份验收文档是否还有 AI 痕迹、占位内容、范围错误或格式问题。"

Prompt pattern for users:

```text
Use $material-writing-skill to draft [document type] for [project name].

Reference materials:
- [file/path/material 1]
- [file/path/material 2]

Required format:
- [template/outline/heading rules]

Writing requirements:
- [tone/scope/exclusions/terms]

Output:
- [Markdown/Word/PPT/HTML]
```

Prompt pattern for revisions:

```text
Use $material-writing-skill to revise [file/document].

Keep:
- [accepted structure/style]

Fix:
- [feedback item 1]
- [feedback item 2]

Avoid:
- [phrases or mistakes to remove]
```
