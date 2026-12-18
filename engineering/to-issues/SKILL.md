---
name: to-issues
description: 将 PRD 拆解为 tracer bullet 垂直切片——每个切片贯穿所有层，可独立演示和验证。Use when the user has an approved PRD and needs it broken down into implementable tasks.
---

# to-issues

PRD → 可独立验证的任务清单，写入 `开发计划.md`。采用 **tracer bullet** 模式。

## Leading Words

| 术语 | 定义 |
|------|------|
| **Tracer bullet（垂直切片）** | 每个任务贯穿数据获取→清洗→存储→测试全层，可独立演示 |
| **显式依赖** | 真实阻塞写成 `依赖:` 字段；无阻塞则省略，任务可独立认领 |

## 步骤

### 1. 读取 PRD

读取 `docs/01-Requirements/PRD-<S 阶段>[-F 功能]-<slug>.md`（按开发计划登记的 PRD 文件名定位），提取接缝列表。

- 完成标准：理解 PRD 中的所有 seam

### 2. 拆解为垂直切片

每个切片：
- 贯穿所有层（数据→业务→存储→测试）
- 可独立演示一个完整功能
- 优先切到互不阻塞；确实存在阻塞（迁移顺序、共享 schema、上游数据）时，在 Task 行末标 `依赖:`
- 完成标准：所有 seam 已映射到独立任务，阻塞关系已落到字段

### 3. 生成开发计划

写入 `docs/07-MVP/开发计划.md`，按 S → F → T 组织：

```markdown
## S1 · <阶段名>

### F1 · <功能名>
- [ ] S1-F1-T1 <描述> — Done when: <可验证判据>
- [ ] S1-F1-T2 <描述> — Done when: <可验证判据> — 依赖: S1-F1-T1
```

编号：`<S 阶段>[-F 功能]-T<任务>`

- S 必填，只增不减
- 产品阶段（S）F 必填
- 横切阶段（E/C/Q/D）F 可省略
- 存量 `<S>.<n>-T<n>` 视为 F 的等价物，不强制迁移，不得新增
- 单项目仓库不写项目码前缀

- 默认一个切片（S-F）一份切片 PRD（`PRD-<S 阶段>[-F 功能]-<slug>.md`）；同一 F 内有多个互不依赖的可验收目标与门槛时才拆功能 PRD（同模板同命名、slug 区分），并在开发计划对应 F 行登记 PRD 文件名；与 `to-prd` 的粒度边界一致
- **一个 Task = 一个 commit**；Task 内不再拆子任务
- 拆解粒度：一个 Task 可在 1–2 小时内完成、可独立演示
- `依赖:` 只写 Task ID，多个用英文逗号分隔；省略字段视为无依赖
- 依赖不得成环；跨功能、跨阶段的阻塞用完整 Task ID 表达

- 完成标准：每个 Task 有编号与 `Done when`，阻塞关系已校验无环
- 极简：任务描述 30 秒可读完

### `[~]` 关闭规范

`[~]` 允许条件（三条同时满足）：

1. 验收门槛未达，且有明确降级方案
2. 已开承接任务（新 Task 编号）或已写「接受不做」的 ADR
3. 开发计划该行记录：未达标指标 + 降级理由 + 承接编号

### 4. 触发分支规划

拆解完成后，提示调用 `git-branch`：

> 建议创建分支 `<分支名>`（产品切片 `feature/s<n>-f<n>-<slug>`；横切 `refactor/<slug>`；修复 `fix/<slug>`，完整规则见 git-branch），是否执行？

一个切片（S-F 或横切阶段）一个分支，命名见 git-branch；切片内按依赖顺序执行 Task，每个 Task 独立提交，切片完成再合并（合并前 rebase main + merge --no-ff）。

- 完成标准：用户做出分支决策

## Issue 与 S-F-T 的边界

本 skill 的「Issue」指**开发计划中的任务条目**，不是 GitHub Issue。GitHub Issue 的定位：只收 debt / feedback / decision 三类，S-F-T Task 不镜像。

分工一句话：**S-F-T 管「计划内要做的事」，Issue 管「计划外但不能忘的事」。两者不重叠、不互替。**

| 事项 | 载体 | 例子 |
|------|------|------|
| 计划内的功能 / 任务 | 开发计划 Task | `S8-F1-T3` |
| 计划内但未达标 | Task 标 `[~]` + 一条 debt 记录 | `S7-F16-T6` |
| 计划外的技术债 | debt 记录 | `_附件` 文件名仍含空格 |
| 外部反馈 | feedback 记录 | 他人报 `doc search` 越界 |
| 设计决策的讨论过程 | decision 记录 → 结论进 ADR | 检索用 BM25 还是 embedding |

**Issue 只收三类（对应三个 label）：**

| label | 收什么 | 关闭条件 |
|-------|--------|----------|
| `debt` | 跨会话的技术债、已知缺陷、`[~]` 关闭遗留 | 债被修复并验证；或明确「接受不做」并写理由 |
| `feedback` | 外部反馈、他人报的 bug、讨论 | 已回复并解决 |
| `decision` | 需要保留讨论过程的设计决策 | 结论写入 `docs/05-ADR/` 后关闭 |

**不进 Issue 的：** 所有 S-F-T Task。Task 已经在开发计划里，再镜像一次就是双轨。

**衔接规则：**

- `[~]` 关闭时**必须**产生一条 `debt` 记录，把未达标指标写清楚（与 `[~]` 关闭规范绑定）
- debt 被排期时，开发计划开新 Task，debt 记录写 `承接: S8-F1-T3`
- Task 不反向依赖 Issue；Issue 是备忘录，不是任务源
- milestone 用阶段（`S7` / `S8`）聚合，不用 label 表示时间

## 外部参考

- `references/tracer-bullet-examples.md` — 完整拆解案例：ETF 获取器（5 个 task）、Bug 修复（3 个 task）、Tracer Bullet vs 水平分层对比、任务验收标准
