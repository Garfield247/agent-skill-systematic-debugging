---
name: systematic-debugging
description: >-
  生产级系统化 Bug 深度排查、根因定位 (Root Cause Analysis, RCA)、风险评估与原子修复工程规范技能。
  当任务涉及排查报错、修复 Bug、线上故障诊断、测试失败定位或异常行为根因分析时自动激活。
  严格遵循按确定性与破坏面分流机制 (L0 确凿单模块缺陷直接修复验证 vs L1 多方案/高危变更写锁确认)、
  完成前铁证验证门禁 (Verification Evidence Gate)、杜绝静默添加重试或默认值兜底、
  红绿灯测试先行 (Red-Green-Refactor) 与最小破坏性原子修复验证标准。
---

# 系统化 Bug 排查与根因修复工程规范 (Systematic Debugging Skill)

本技能定义了面对缺陷故障、崩溃报警与逻辑异常时的按确定性分流原则、RCA 根因剖析门禁与渐进式手册索引。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **按确定性与破坏面分流的双通道门禁**：
   - 🟢 **L0 直接闭环通道（根因确凿且改动收敛）**：Typo、配置/样式微调，以及**通过只读勘测已拿到确凿代码证据、修复收敛在单模块内、且不涉及 API 契约/表结构 DDL/核心状态机定义变更**的常规缺陷 ➔ 免除写锁停顿，直接执行“原子修复 -> 编译/测试验证 -> 回显证据”一气呵成；
   - 🔴 **L1 写锁确认通道（多方案权衡或高危变更）**：存在多种修复路径需业务裁决、涉及表结构 DDL 或公共 API 契约变更、跨微服务状态机重构、根因尚不明确、或**连续 2 次尝试修复仍未通过测试** ➔ 强制启动只读写锁，出具 RCA 三要素（故障机理、影响扇区、最小破坏性方案）获确认后再修改代码。
2. 🚨 **严禁静默重试与默认兜底 (No Silent Fallback/Retry)**：
   - 禁止擅自包裹 `try-except: return {}` 或添加自动重试；若确有必要，必须事先向用户阐明脏数据与雪崩次生风险并获授权。
3. 🚨 **最小破坏性原则 (Minimal Invasive Fix)**：
   - 严格收敛破坏扇区，禁止借排障之名大面积格式化全文件或重构历史无关逻辑。
4. 🚨 **完成前铁证验证门禁 (Verification Evidence Gate)**：
   - 严禁口头声明“已修复”；必须在终端实际执行编译与测试检验命令，提供 Exit Code = 0 与真实执行断言铁证。

---

## 2. 标准排障工作流 (Standard Workflow)

1. **并行勘测与隔离**：单轮并行抓取报错堆栈、日志与关联源码，调度对应语言排错工具定位根因；
2. **能级分流判定**：判定属于 L0（根因确凿且收敛，直接进入第 4 步）还是 L1（挂起写锁进入第 3 步）；
3. **RCA 出具（仅 L1）**：向用户提交结构化 RCA 报告（直接诱因、深层机理、备选方案对比、影响扇区），待确认后解锁；
4. **红绿测试验证**：执行最小破坏性修复，运行包级/回归测试获取 Exit Code = 0 铁证；
5. **闭环交付**：精准暂存修改文件并按 Git 门禁提交。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

根据具体涉及的业务场景，**按需查阅 `references/` 目录下的专门规约**，禁止一次性全量加载：

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **缺陷能级分流矩阵** | [01_defect_triage_matrix.md](references/01_defect_triage_matrix.md) | • L0 确凿单模块缺陷直接闭环机制<br>• L1 高危/多方案缺陷强写锁阻断与流转协议 |
| **排障五步标准流水线**| [02_sop_five_stage_pipeline.md](references/02_sop_five_stage_pipeline.md) | • 现象复现、隔离追踪、RCA 分析、方案确认、铁证验证<br>• 红绿灯测试 (Red-Green-Refactor) 规范 |
| **标准 RCA 报告模板** | [03_rca_report_template.md](references/03_rca_report_template.md) | • 故障链路、直接诱因与深层架构根因结构化表达<br>• 方案对比、风险评估与验收指令模板 |
| **跨语言排障武器库** | [04_cross_language_tooling_matrix.md](references/04_cross_language_tooling_matrix.md) | • Go (-race/pprof)、Python (ASYNCIODEBUG)<br>• MySQL (死锁三板斧)、Redis (SLOWLOG/Lua) 协同 |
