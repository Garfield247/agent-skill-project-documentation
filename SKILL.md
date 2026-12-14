---
name: project-documentation
description: >-
  当任务涉及编写或同步技术/架构文档、project_wiki/docs 维护、时序图/状态机 Mermaid 绘制、ADR 或故障复盘文档时自动激活。
  人机双重视角项目技术文档体系、分类分层目录治理、00 号标准约束与红线第一法则、
  Diátaxis 四象限架构、MADR 架构决策记录、高价值 BUG 案例与深度避坑档案 (Post-Mortems)、
  渐进式披露 (Progressive Disclosure) 与 Mermaid 图表防崩渲染生产级规范技能。
---

# 项目技术文档治理与知识工程规范 (Project Documentation Skill)

本技能定义了为软件工程编写维护技术文档、架构时序决策与工程避坑档案时的标准体系、文档与代码同频门禁与渐进式手册索引。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **人机三态正交文档治理门禁**：
   - 第一态（AI 规则态：根级 `<project>/AGENTS.md` ≤ 200 行，及高危公共底座/脚本目录局部 `<pkg>/AGENTS.md` ≤ 80 行就近门卫与 `Sync-On-Add` 同频准入登记，按需 Git 追踪）；
   - 第二态（人类演进基线 / 目标态 SSOT：`project_wiki/` 或 `docs/`，必须 Git 追踪；存量割裂时经代码交叉核验动态纠偏）；
   - 第三态（瞬态/过程报告态：**禁止 Git 追踪**，优先写入系统会话专属隔离目录或 `/tmp/`；若项目已存在被忽略的 `.scratch/` 可写入，**严禁在团队仓库擅自篡改 `.gitignore` 制造无关 diff**）。
2. 🚨 **代码-文档双向对齐与割裂自愈铁律 (Doc-Code Sync & Drift-Healing Gate)**：
   - **改前交叉核验与割裂分流**：广谱检索存量文档并与源码比对；普通滞后以现网代码为准顺带修正，核心规则/状态机反向冲突立即触发 L1 写锁请求裁决；
   - **改后自动同步与局部抚平**：改动涉及主干流转/阈值、FSM 状态机、异步/定时拓扑、API 契约或 DDL 时，测试后自动更新文档并与代码同次提交；**改动扇区内历史割裂 100% 校准自洽，扇区外零越界（仅输出 `[存量文档割裂提示]`）**。
3. 🚨 **平实工程文风（去 AI 味）与细节零丢失**：
   - 人类文档目录与 Markdown 文件优先采用中文显式编号命名（如 `02_架构设计/`）；
   - 采用平实、直白的一线工程师语言，**严禁堆砌“赋能、抓手、底座、中枢、心智、破局”等空洞黑话**；
   - 严禁以“精简”为由省略数据表 DDL 约束、枚举字典与错误码，确保核心细节 100% 保真。
4. 🚨 **Mermaid 语法防崩四大禁令与智能预览**：
   - 严禁菱形节点嵌套花括号 `{...}`；连线条件 `|...|` 必须为纯文本（禁括号/逗号）；节点 Label 显式双引号包裹；连线精确连接到节点 ID，禁连向 subgraph 容器；
   - 新建文档或纯 CLI 交互下调起 `open <filepath>` 预览；**若目标文档已在用户当前编辑器处于打开状态（Active/Open），原地静默更新，不重复执行 `open` 抢占焦点**。

---

## 2. 标准开发工作流 (Standard Workflow)

1. **前置核验**：广谱检索存量设计/状态机/字典文档，与现网源码交叉比对，识别历史割裂并按 L0/L1 分流；
2. **按需路由**：顺着 `<project>/AGENTS.md` 语义锚点指针精准切片查阅，自愈行号偏移；
3. **安全编码**：遵从规范编码并运行自动化测试取得铁证；
4. **自动同步与局部抚平**：原地更新受影响架构图、契约与 DDL，抚平改动扇区内历史失真（扇区外割裂仅预警不越界）；
5. **原子提交**：将业务代码与架构文档精准暂存（`git add <code_file> <doc_file>`）并提交闭环。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

根据具体涉及的业务场景，**按需查阅 `references/` 目录下的专门规约**，禁止一次性全量加载：

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **Diátaxis 架构与分层** | [01_diataxis_framework_and_hierarchy.md](references/01_diataxis_framework_and_hierarchy.md) | • 智能目录探测 (Folder Discovery)<br>• Diátaxis 四象限显式编号目录树规范与 00 号总纲 |
| **MADR 架构决策记录** | [02_madr_architectural_decision_records.md](references/02_madr_architectural_decision_records.md) | • MADR 标准架构决策记录结构<br>• 提议/采纳/废弃状态流转与否决权衡沉淀 |
| **故障复盘与避坑档案** | [03_post_mortems_and_immunity_cases.md](references/03_post_mortems_and_immunity_cases.md) | • 高价值案例甄选门槛 (排障抗体)<br>• 根因剖析、反例对比与永久免疫标准模版 |
| **Mermaid 防崩四大铁律** | [04_mermaid_four_zero_crash_rules.md](references/04_mermaid_four_zero_crash_rules.md) | • 菱形节点禁嵌套花括号、连线纯文本<br>• 文本双引号与精确节点 ID 安全时序图范式 |
| **三态治理与割裂自愈** | [05_three_tier_documentation_and_project_map.md](references/05_three_tier_documentation_and_project_map.md) | • 规则态/知识库态/瞬态三态模型与存量割裂自愈 SOP<br>• `<project>/AGENTS.md` 语义锚点自愈规范 |
