# [DOC-099] LangTrading 经验教训集

> **最后更新**：2026-07-01 | **状态**：活跃 | **维护者**：Archivist Agent
> **关联工单**：[TICKET-001](../tickets/TICKET-001-harness-engineering-rd-process.md)

## 元数据
| 字段 | 值 |
|------|-----|
| **文档ID** | DOC-099 |
| **类型** | 业务知识（经验集） |
| **状态** | 活跃 |
| **维护者** | Archivist Agent |
| **创建日期** | 2026-07-01 |
| **最后修订** | 2026-07-01 |
| **关联系统** | LangTrading 全项目 |

---

## 正文

> 本文档是 LangTrading 项目的经验教训集。每个已关闭的标轨/快轨工单，Archivist Agent 会将其 O3 三必答中的关键条目提取到此文档。后续工单在 R1 阶段通过 `knowledge_distill` Hook 自动注入相关经验。

---

### 条目 #1 — 2026-07-01 — TICKET-001

**来源工单**：[TICKET-001: 设计 Harness Engineering 研发流程方案](../tickets/TICKET-001-harness-engineering-rd-process.md)

**做对了 (did_well)**：
- 先搭骨架再填血肉的渐进式设计方法，避免了推翻重写
- 多方案融合（AI-DLC + LangAI v13 + Karpathy Wiki）而非简单拼凑，每种融合都有明确的取舍理由
- 工单本身的创建和走流程就是对方案的实战验证

**做错了 (did_wrong)**：
- 初期方案保存在裸路径，未按知识管理规范放入 `docs/architecture/` 并分配 DOC 编号
- R1 分析结论未经过 Human 审批就直接写入工单

**下次怎么做更好 (do_better)**：
- 所有产出文档第一时间按知识管理规范放入 docs/ 目录并分配 DOC 编号
- 每个阶段推进前必须经过 Human 审批（即使阶段表中 Gate 列为"——"，也应做轻量确认）

**可复用规则**：
- 新文档创建 → 第一时间分配 DOC 编号，放入 docs/ 对应目录
- 阶段推进 → 即使无强制 Gate，也通过 AskUserQuestion 做轻量确认

---

<!-- 以下为活文档标准节 -->

## 关联工单
| 工单ID | 工单标题 | 变更类型 | 变更日期 |
|--------|----------|----------|----------|
| [TICKET-001](../tickets/TICKET-001-harness-engineering-rd-process.md) | 设计 Harness Engineering 研发流程方案 | 新增条目 | 2026-07-01 |

## 修订日志（Revision Log）

### v1.0 — 2026-07-01 — [TICKET-001](../tickets/TICKET-001-harness-engineering-rd-process.md)
**变更摘要**：初始创建，提取 TICKET-001 O3 经验沉淀中的关键条目。
**变更者**：Archivist Agent
**审批者**：Human
**变更详情**：

<ins class="diff-add" style="background-color:#d4edda;color:#155724;">
全文初始创建。新增条目 #1，来源于 TICKET-001 O3 经验沉淀。
包含：做对了什么 / 做错了什么 / 下次怎么做更好 / 可复用规则。
</ins>

**影响范围**：全文
**文档版本**：初始版本
