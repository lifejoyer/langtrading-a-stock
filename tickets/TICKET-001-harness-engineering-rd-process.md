# [TICKET-001] 设计 Harness Engineering 研发流程方案

## 元数据
| 字段 | 值 |
|------|-----|
| **工单ID** | TICKET-001 |
| **轨道** | 快轨 |
| **类型** | 架构设计 |
| **优先级** | P0-Critical |
| **状态** | 已关闭 |
| **创建人** | Human（项目发起人） |
| **执行Agent** | Planner（需求分析+方案设计） → Reviewer（对抗式校验） → Archivist（知识沉淀） |
| **关联工单** | 阻塞 TICKET-002（后续工单将基于此方案执行） |
| **创建时间** | 2026-07-01T13:21:00+08:00 |
| **目标完成** | 2026-07-01T18:00:00+08:00 |

## 需求描述
### 背景
新项目基于港大开源项目 VibeTrading 做仅针对 A 股的裁剪，交易数据获取参考 a-stock-data，增加产业链研究模块参考 Serenity-Skill。需要一套完整的 AI 驱动研发体系来管理从需求到部署的全流程。

### 目标
设计一套基于 Harness Engineering 理念的研发流程方案，覆盖问题定义、产品规划、方案设计、需求拆解、开发、测试、部署发布全生命周期。

### 范围
**做什么**：
- 设计 Harness Engineering 研发方案（含 AI-DLC/LangFlow 三阶段工作流）
- 设计工单驱动机制（快轨/标轨双轨制）
- 设计知识管理体系（活文档 + 双向映射）
- 设计 Gate 质量闸门体系
- 设计多智能体协作架构
- 设计 CI/CD 安全流水线
- 制定实施路线图

**不做什么**：
- 不涉及具体代码开发
- 不涉及产业链数据采集实现

### 验收条件
- [x] 完整的 Harness Engineering 研发方案文档产出
- [x] 工单系统设计完成（模板 + 状态机 + 双轨制）
- [x] 知识管理体系设计完成（活文档 + Karpathy Wiki 三层模型 + 四域耦合）
- [x] Gate 质量闸门体系（11 种类型 + Hook 注入）
- [x] O1→O3 完整闭环生命周期
- [x] 方案文档保存到 /workspace/harness-engineering-plan.md

## R1 问题分析结论
### 根因
LangTrading 项目启动，没有 AI 驱动的研发流程体系。靠人工管理会出现三个问题：
1. **无边界行动** — AI Agent 可能过度优化或遗漏关键变更
2. **无法追溯** — 决策依据和审批记录丢失
3. **知识流失** — 每次任务从零开始，不积累

### 范围界定
本工单（快轨）仅做方案设计文档，不涉及代码实现。产出物为 `/workspace/harness-engineering-plan.md`。

### 方案思路
参考 AWS AI-DLC（三阶段骨架）、LangAI v13（O1→O3 闭环 + Gate 体系）、Karpathy LLM Wiki（知识管理三层模型），融合为 LangFlow 工作流方案。方案在之前的对话中已逐步完善，R2 阶段将对其进行终审。

### R2 方案要点
方案产出为 DOC-100 活文档（`docs/architecture/DOC-100-langflow-harness-engineering-plan.md`，2319行），核心设计：
- **骨架**：LangFlow 三阶段 Plan → Build → Operate（继承 AI-DLC）
- **血肉**：O1→O3 完整闭环 + Gate 体系 11 种 + 容错 L1-L4 + AI 能力边界 🟢🟡🔴（借鉴 LangAI v13）
- **知识管理**：Karpathy Wiki 三层模型 + 活文档 + HTML diff 修订日志 + 四域耦合
- **工单**：快轨/标轨双轨制 + 变更项清单（R6工程契约） + 工单-Task 一对一映射
- **审批**：AskUserQuestion 交互式选项（批准/驳回/取消）
- **存储**：GitHub Packages (ghcr.io/langtrading)，CI 用 GitHub Actions

## 执行日志
| 时间 | 阶段 | Agent | 动作 | 结果 |
|------|------|-------|------|------|
| 13:21 | O1 提出 | Human | 提出需求：采用 Harness Engineering 管理 LangTrading 项目 | 工单创建，待审批 |
| 13:23 | O1 审批 | Human | O1 gate 审批 | ✅ 批准，进入 R1 |
| 13:29 | R1 分析 | Planner | 根因分析 + 范围界定 | 完成，待审批 |
| 13:34 | R1 审批 | Human | R1 gate 审批 | ✅ 批准，进入 R2 |
| 13:37 | R2 审批 | Human | R2 gate 审批 | ↩️ 驳回：方案需作为知识资产纳入 DOC 体系 |
| 13:38 | R2 修复 | Planner | 迁移方案到 DOC-100，追加活文档标准节 | 完成，重新提交 R2 |
| 13:43 | R2 审批 | Human | R2 gate 审批（重新提交） | ✅ 批准，进入 O3 |
| 13:45 | O3 沉淀 | Archivist | 三必答 + 知识条目沉淀 | 完成，待审批 |
| 13:47 | O3 补充 | Archivist | 创建 DOC-099 经验教训集，提取关键条目 | 完成，重新提交 O3 |
| 13:48 | O3 审批 | Human | O3 gate 审批（重新提交） | ✅ 批准，工单关闭 |

## 关联产出物
- 方案文档：`/workspace/harness-engineering-plan.md`（执行过程中产出）
- 本工单：`/workspace/tickets/TICKET-001-harness-engineering-rd-process.md`

## 决策记录
| 阶段 | 决策 | 理由 | 决策者 | 审批者 |
|------|------|------|--------|--------|
| — | — | — | — | — |

## O2 运营验证
- **阻塞性问题**：无
- **遗留问题**：无
- **验证结论**：待执行

## O3 经验沉淀
### 做对了什么 (did_well)
- 先搭骨架再填血肉的渐进式设计方法，避免了推翻重写
- 多方案融合（AI-DLC + LangAI v13 + Karpathy Wiki）而非简单拼凑，每种融合都有明确的取舍理由
- 工单本身的创建和走流程就是对方案的实战验证
- R2 驳回后及时将方案纳入 DOC-100 活文档管理体系，体现了知识管理铁律

### 做错了什么 (did_wrong)
- 初期方案保存在 `/workspace/harness-engineering-plan.md` 裸路径，未按知识管理规范放入 `docs/architecture/` 并分配 DOC 编号
- R1 分析结论未经过 Human 审批就直接写入了工单（后续补了审批）
- Gate 数量一开始虚高（12种），有语义重叠，应一开始就做精简

### 下次怎么做更好 (do_better)
- 所有产出文档第一时间按知识管理规范放入 docs/ 目录并分配 DOC 编号
- 每个阶段推进前必须经过 Human 审批（即使阶段表中 Gate 列为"——"，也应做轻量确认）
- 关键概念（工程契约、变更项清单、Hook）应在提出时就给具体模板，不留空壳

### 沉淀的知识条目
- [DOC-100](../docs/architecture/DOC-100-langflow-harness-engineering-plan.md) — LangFlow Harness Engineering 研发方案总纲（新增）
- [DOC-099](../docs/domain/DOC-099-lessons-learned.md) — 经验教训集（新增条目 #1）
- [docs/INDEX.md](../docs/INDEX.md) — 知识文档索引（更新）

## 知识文档变更记录
| 文档ID | 文档名称 | 变更类型 | 变更位置 | 变更日期 |
|--------|----------|----------|----------|----------|
| DOC-100 | LangFlow Harness Engineering 研发方案 | 新增 | 全文 | 2026-07-01 |
| DOC-099 | 经验教训集 | 新增 | 条目 #1 | 2026-07-01 |
→ [查看 DOC-100](../docs/architecture/DOC-100-langflow-harness-engineering-plan.md)
→ [查看 DOC-099](../docs/domain/DOC-099-lessons-learned.md)

## 审批记录
| 时间 | 审批人 | 审批节点 | 决定 | 备注 |
|------|--------|----------|------|------|
| 2026-07-01T13:21 | Human | O1 提出 | 通过 | 工单创建 |
| 2026-07-01T13:23 | Human | O1 gate | ✅ 批准 | 进入 R1 问题分析 |
| 2026-07-01T13:34 | Human | R1 gate | ✅ 批准 | 进入 R2 方案设计 |
| 2026-07-01T13:37 | Human | R2 gate | ↩️ 驳回 | 方案需纳入DOC体系 |
| 2026-07-01T13:43 | Human | R2 gate | ✅ 批准 | 进入 O3 经验沉淀 |
| 2026-07-01T13:46 | Human | O3 gate | ↩️ 补充沉淀 | 经验需独立管理 |
| 2026-07-01T13:48 | Human | O3 gate | ✅ 批准 | 工单关闭 |
