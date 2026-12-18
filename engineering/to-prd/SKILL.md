---
name: to-prd
description: 将当前对话综合为 PRD 文档——不采访用户，纯综合已有对话。Use when the user has finished discussing a feature and needs a PRD written, or when the grilling phase produces enough clarity.
---

# to-prd

综合对话内容生成 PRD 草案。**不采访用户**——只整合已讨论的内容。强调 **seam（测试接缝）** 优先。

## Leading Words

| 术语 | 定义 |
|------|------|
| **接缝优先** | PRD 中标注可独立测试的系统边界，每个 seam 对应一个可验证点 |
| **审批门** | 草案展示 → 用户确认 → 写入文件 |

## 步骤

### 1. 综合对话

回顾对话历史，提取：
- 用户的核心需求（问题描述 + 期望结果）
- 已确认的技术约束
- 已讨论的边界条件和例外
- 完成标准：整理出需求摘要

### 2. 生成 PRD 草案

按以下结构组织：

```bash
# PRD: <功能名>

## 目标
一句话描述要解决的问题。

## 范围
- 包含：...
- 不包含：...

## 接缝（可独立验证点）
- [ ] Seam 1: ...
- [ ] Seam 2: ...

## 约束
- 技术约束
- 时间约束（如有）

## 风险
```

- 完成标准：草案完备，每个 seam 可独立验证
- 极简：一个段落就够了，不写文件路径

### 3. 展示并等确认

在对话中展示草案。用户可能：
- 确认 → 写入 `docs/01-Requirements/PRD-<S 阶段>[-F 功能]-<slug>.md`
- 修改 → 根据反馈修正，重新展示
- 否决 → 返回拷问阶段
- 完成标准：用户确认内容无误

### 4. 写入文件

写入 `docs/01-Requirements/PRD-<S 阶段>[-F 功能]-<slug>.md`。

命名规则：

- 切片（S-F）PRD（默认）：`PRD-S<n>-F<n>-<slug>.md`，如 `PRD-S8-F1-<slug>.md`
- 横切阶段（E/C/Q/D，无 F）：`PRD-<阶段>-<slug>.md`，如 `PRD-E4-<slug>.md`
- 功能 PRD：同一 F 内有多个互不依赖的可验收目标时拆出，同模板同命名，用不同 slug 区分；在开发计划对应 F 行登记该 F 的全部 PRD 文件名
- 存量 PRD 不改名（如 `PRD-S8-doc-tui.md`、`PRD-F02-编辑菜单.md`）；同一仓库内新 PRD 命名必须一致
- PRD 标识必须能在开发计划中找到对应切片（S-F）或功能（F）

- 完成标准：文件已保存

## PRD 粒度：切片 PRD 与功能 PRD

「切片」= S-F（与 `git-branch` 的分支粒度一致）。默认**一个切片（S-F）一份切片 PRD**：切片有清晰边界、验收点与接缝，直接写切片 PRD。

同一 F 内有多个**互不依赖的可验收目标与门槛**时才拆功能 PRD（如 S7-F15 检索规模性能、S7-F16 检索性能达标）；其余情况由切片 PRD 承担，不额外拆功能 PRD。功能 PRD 与切片 PRD 同模板、同命名格式，以 slug 区分，并在开发计划对应 F 行登记。

规则与 `to-issues` 的 PRD 对应、编号规则 `<S 阶段>[-F 功能]-T<任务>` 保持一致。

## 外部参考

- `references/prd-template.md` — PRD 标准模板（含 ETF 示例）、Seam 标注指南、审批门流程、文件命名规范
