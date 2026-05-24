# Reusable Templates and Patterns

## 1. Requirements Document

Use when the user asks for a requirement specification, scope document, or acceptance requirement document.

Recommended structure:

```markdown
# [项目名称]需求说明书

## 一、概述

### 1.1 编写目的
本文档用于说明[项目名称]的业务需求、功能范围和核心功能点，为开发、测试、验收及后续迭代提供依据。

### 1.2 文档范围
本文档范围包括[系统/端/模块]。[端/系统]面向[用户角色]提供[能力概述]。

### 1.3 目标用户
[系统/端]的目标用户包括[角色列表]。

### 1.4 基本原则
需求说明书重点描述业务需求、功能范围和功能边界，不展开[不属于本文档的内容]。

## 二、需求说明

### 2.1 [系统/端]

#### 2.1.1 总体需求

##### 2.1.1.1 功能范围
[系统/端]应提供[模块列表]，并通过[支撑能力]形成完整业务闭环。

##### 2.1.1.2 业务场景
[系统/端]应支持用户完成[场景列表]等典型业务场景。

##### 2.1.1.3 角色与权限
系统应依据[登录状态/认证状态/角色/权限]控制功能开放范围。

#### 2.1.2 [模块名称]

##### 2.1.2.1 功能定位
[模块]应作为[定位]，为用户提供[能力]。

##### 2.1.2.2 功能需求
系统应支持[角色]通过[入口]完成[操作/浏览/提交/管理]。

##### 2.1.2.3 输入与输出
[模块]的输入包括[字段/条件/操作]；输出包括[列表/详情/状态/结果/提示]。

##### 2.1.2.4 业务规则与异常
当[异常条件]时，系统应[提示/限制/保留上下文/引导处理]。
```

Stable wording patterns:

- "系统应支持用户从[入口]进入[模块]，查看[内容]并进入对应详情。"
- "列表应展示[核心字段]，并支持按[条件]筛选。"
- "详情页应展示[信息组]，并依据[角色/状态]控制可见范围。"
- "提交成功后，系统应生成[记录]并更新为[状态]；提交失败时，应保留当前输入并提示原因。"
- "对于[异常]，系统应给出明确提示并保持当前业务上下文。"

## 2. Detailed Design Document

Use when the user asks for detailed design, technical design, page design, or implementation design materials.

Recommended structure:

```markdown
# [项目名称]详细设计说明书

## 一、概述

### 1.1 编写目的
本文档用于说明[项目名称]的整体技术方案、功能结构、页面构成、入口关系、交互逻辑、功能流程和关键展示内容，为开发、测试和验收提供依据。

### 1.2 文档范围
本文档范围覆盖[系统/端/后台]。[范围说明]。

### 1.3 编写原则
文档内容以[当前系统架构/实际页面实现/确认范围]为准，采用[主要交互与承载方式]组织业务能力。

## 二、技术方案

### 2.1 项目概述
#### 2.1.1 项目背景
#### 2.1.2 技术选型
#### 2.1.3 运行环境

### 2.2 架构说明
#### 2.2.1 整体架构
#### 2.2.2 目录结构/模块结构
#### 2.2.3 路由体系/页面关系

## 三、模块详细设计

### 3.1 [模块名称]
#### 3.1.1 页面定位
#### 3.1.2 页面结构
#### 3.1.3 交互流程
#### 3.1.4 数据与状态
#### 3.1.5 异常处理

## 四、接口与数据设计

## 五、非功能设计
```

Stable wording patterns:

- "[模块]采用[页面结构/交互方式]承载[业务能力]。"
- "用户点击[入口]进入[页面]；点击[卡片/按钮]进入[详情/流程]。"
- "页面以[页签/卡片/分步表单/详情分段]组织内容，保证[体验目标]。"
- "系统按[状态]展示不同操作入口，并在[条件]下限制操作。"
- "接口应返回[列表/详情/状态/校验结果]，前端据此刷新页面展示。"

## 3. User Operation Manual

Use when the user asks for a user manual, operation guide, or user-facing help material.

Recommended structure:

```markdown
# [项目名称]用户操作手册

## 一、[端/系统]使用说明

### 1.1 总体说明
#### 1.1.1 信息架构
#### 1.1.2 页面入口关系
#### 1.1.3 权限状态
#### 1.1.4 功能点覆盖范围

### 1.2 [模块名称]

#### 1.2.1 [功能名称]
使用场景：[用户在什么情况下使用本功能]。
操作前提：[登录、认证、权限、状态等]。
操作步骤：
1. 进入[入口/页面]。
2. 点击[按钮/列表/卡片]。
3. 填写或选择[内容]。
4. 点击[提交/保存/查看]。
操作结果：系统展示[页面/结果/状态/提示]。
注意事项：[限制、异常、后续处理]。
```

Stable wording patterns:

- "用户进入[页面]后，可通过[入口]查看[内容]。"
- "点击[卡片/列表项]后，系统进入[详情页]。"
- "填写完成后点击[提交]，系统校验通过后生成[记录]。"
- "若用户未登录，系统引导用户先完成登录。"
- "若当前状态不允许操作，系统展示对应提示。"

Rules:

- Do not include unconfirmed or undeveloped functions as current operations.
- Use actual page names and button names when screenshots or system pages confirm them.
- For backend processing, write only what users see: status, result, message, or record.

## 4. Test Report

Use when the user asks for a test report or acceptance testing material.

Recommended structure:

```markdown
# [项目名称]测试报告

## 一、概述

### 1.1 编写目的
本报告用于记录[系统/项目]测试过程，总结测试情况，分析测试结果，归纳测试过程中发现的问题与遗留风险，为项目验收和后续质量保障提供依据。

### 1.2 项目背景

### 1.3 系统简介

### 1.4 术语和名词解释

### 1.5 参考资料

## 二、测试概要

### 2.1 测试用例设计
### 2.2 测试环境与配置
### 2.3 测试方法及工具

## 三、测试过程与结果

### 3.1 测试执行情况与记录
### 3.2 覆盖记录
### 3.3 软件质量测试

## 四、缺陷统计与分析

## 五、测试结论与建议
```

Stable wording patterns:

- "本次测试环境为[环境名称]，网络环境为[网络条件]。"
- "功能测试采用手工测试，结合等价类划分、边界值分析、错误推测等方法开展。"
- "测试范围覆盖[模块列表]。"
- "截至本报告形成时，[缺陷处理情况/遗留风险]。"
- "测试结果表明，[系统/模块]满足[验收/试运行]阶段的基本要求。"

Do not invent defect counts, test dates, testers, tools, or conclusions. If unknown, ask or write a neutral pending note outside the deliverable.

## 5. Implementation Plan

Use when the user asks for a project implementation plan, delivery plan, or acceptance implementation scheme.

Recommended structure:

```markdown
# [项目名称]总体实施方案

## 一、引言
### 1.1 编写目的
为指导[项目名称]有序开展，确保项目建设工作按计划保质保量完成，特编制本方案，明确项目建设目标、建设内容、组织安排、质量管理、测试管理、试运行管理和验收安排。

### 1.2 项目背景
### 1.3 项目建设目标

## 二、人员计划
## 三、进度计划
## 四、项目管理及质量控制方案
### 4.1 项目管理方案
### 4.2 资源管理
### 4.3 变更管理
### 4.4 质量管理

## 五、测试管理方案
## 六、试运行管理方案
## 七、验收方案
## 八、风险管理
```

Stable wording patterns:

- "本项目将组建[角色构成]的项目实施团队，保障需求、设计、开发、测试、部署和验收工作有序推进。"
- "项目整体实施周期为[周期]，各阶段按照[里程碑]组织实施。"
- "项目管理采用[机制]，围绕进度、质量、风险、变更和沟通开展过程控制。"
- "验收包括[初验/试运行/终验]等阶段，验收材料包括[材料清单]。"

## 6. Acceptance Summary or Report

Use when drafting acceptance application, acceptance report, preliminary acceptance summary, final acceptance summary, or rectification summary.

Recommended structure:

```markdown
# [项目名称]验收材料/验收报告/验收总结

## 一、项目概况
## 二、建设内容
## 三、完成情况
## 四、交付成果
## 五、测试与质量情况
## 六、问题整改情况
## 七、试运行情况
## 八、验收结论或申请事项
```

Stable wording patterns:

- "项目已完成[建设内容]，形成[系统/文档/测试/部署]等交付成果。"
- "交付材料包括[材料清单]，内容覆盖需求、设计、实施、测试、用户操作和验收支撑等方面。"
- "经测试验证，[系统/功能]运行状态[描述]，满足[阶段]验收条件。"
- "针对发现的问题，项目组已完成[整改动作]，并形成[记录/说明]。"

## 7. Formal Revision Response

Use when the user asks to incorporate feedback into a document.

Internal steps:

1. Convert each feedback item into a writing rule.
2. Identify affected sections.
3. Revise content directly.
4. Preserve accepted structure.
5. Provide an external summary of changes only if requested.

Reusable wording for external change summary:

- "已按反馈统一调整[范围]，重点处理[问题类型]。"
- "已删除[不应出现的内容]，并将相关表述改为正式材料口径。"
- "已将[后台/技术/草稿]表述转换为[用户可见/验收/项目交付]表述。"

Do not place change summaries inside the formal deliverable.
