---
name: git-commit
description: Git 提交与 CHANGELOG 治理——提交时机、信息格式、提交前自检、破坏性标注，以及 Keep a Changelog + SemVer 格式校验。Use when the user says "提交"、"commit"、"提交信息"、"检查 CHANGELOG".
---

# git-commit

定义提交的**时机、格式与产物校验**。项目专属前缀由各项目 AGENTS.md 声明。

## Leading Words

| 术语 | 定义 |
|------|------|
| **一个 commit 只做一件事** | 单次提交只包含一个逻辑变更，方便 review 和回退 |
| **小步快跑** | 完成一个小功能点立即提交，不攒着 |
| **自检门** | 提交前必须通过检查清单——lint、测试、变更范围 |
| **产物联动** | 提交类型决定 CHANGELOG 版本号递增 |

## 入口判定

| 用户请求 | 模式 |
|---|---|
| 提交 / commit / 拟提交信息 | 提交模式 |
| 检查 CHANGELOG / 版本号 | CHANGELOG 模式 |
| 发布 / 打 tag / 发版 | 发布模式（在 CHANGELOG 模式之后） |

## 提交模式

### 1. 采集上下文

运行并读取：

```bash
git status
git diff --stat
```

- 完成标准：变更范围已明确

### 2. 单一主题检查

变更是否只属于一个逻辑主题？范围过杂 → **停下，提示用户拆分**，不要强行提交。

- 完成标准：确认单一主题，或已给出拆分建议

### 3. 判断提交类型

| 类型 | 含义 | SemVer |
|------|------|--------|
| `feat` | 新功能 | 次版本号 Y |
| `fix` | Bug 修复 | 修订号 Z |
| `refactor` | 重构（不改功能） | 无 |
| `docs` | 文档 | 无 |
| `chore` | 构建/依赖/工具 | 无 |
| `test` | 测试 | 无 |
| `style` | 格式（不影响逻辑） | 无 |
| `feat!` / 含 `BREAKING CHANGE` | 不兼容修改 | 主版本号 X |

项目专属前缀优先匹配项目 AGENTS.md（如 `feat(backend):`）；无声明则用通用类型。

- 完成标准：类型与前缀已确定

### 4. 破坏性变更标注

含不兼容修改时，提交信息**必须**用 `!` 或 `BREAKING CHANGE:` 标注，并写清影响面。

- 完成标准：破坏性变更已标注或确认不存在

### 5. 拟提交信息并等待确认

格式（有任务编号时统一用括号 scope）：

```text
<type>(<S>[-F<n>]-T<n>): <简短描述>

- 变更点 1
- 变更点 2
```

- 产品切片：`feat(S7-F14-T1): 新增检索 golden 评测`
- 横切阶段：`refactor(E1-T3): 拆分 store 模块`
- 禁止再出现 `IOT-S7-F11-T1` 这类带项目码的前缀（单项目仓库不需要）
- 存量提交不改
- 无任务编号时退回 `<type>: <简短描述>`

展示完整信息（含类型前缀与变更点），**等用户确认**后再执行。

- 完成标准：用户确认

### 6. 执行提交

```bash
git add <精确路径>
git commit
```

功能级变更（feat/fix）需同步 CHANGELOG——切换到 CHANGELOG 模式校验后再提交。

- 完成标准：提交成功，工作区与预期一致

## CHANGELOG 模式

### 标准结构

```markdown
# CHANGELOG

本格式基于 Keep a Changelog，并遵守语义化版本控制。

## [Unreleased]

### Added
- xxx

## [1.1.0] - 2026-08-17

### Fixed
- xxx

## [1.0.0] - 2026-06-01 [YANKED]
```

### 校验清单

- [ ] 文档头声明 Keep a Changelog + SemVer？
- [ ] 最上方保留 `[Unreleased]`？
- [ ] 版本标题为 `## [版本号] - YYYY-MM-DD`（ISO 8601）？
- [ ] 条目按六类分组：Added / Changed / Deprecated / Removed / Fixed / Security？
- [ ] 新版本在前、旧版本在后？
- [ ] 版本号递增符合 SemVer？
- [ ] 被撤下的版本标注 `[YANKED]`？

### 版本号递增

| 提交类型 | 递增 |
|---|---|
| `feat` | 次版本号 Y |
| `fix` | 修订号 Z |
| `feat!` / `BREAKING CHANGE` | 主版本号 X |
| `refactor` / `docs` / `chore` / `style` / `test` | 无（除非累计显著变更） |

递增示例：`1.9.1 → 1.10.0 → 2.0.0`（禁止前导零）。主版本为 0 时属开发期，递增规则见发布模式「SemVer 递增规则」：0.x 的 MAJOR 固定为 0，MINOR 与 S 阶段对齐。

### 坏实践

- 用 git log 堆砌当 CHANGELOG
- 只记部分变更
- 忽略弃用/移除条目
- 使用区域日期格式

## 发布模式

在 CHANGELOG 模式校验通过之后执行发布：打 tag + 递增版本号 + 切 CHANGELOG 段落。

### 1. tag 命名空间

| 类型 | 命名 | 示例 | 用途 |
|---|---|---|---|
| 里程碑（阶段） | 无 `v` 前缀 | `s7`、`e1`、`c1`、`q1` | 阶段锚点，**必打** |
| 里程碑（切片） | 无 `v` 前缀 | `s7-f14-retrieval` | 切片锚点，**可选** |
| 发布 | `v` 前缀 | `v0.7.0` | 版本锚点，必打 |

同一收口点默认两个 tag 打在同一 commit 上。**例外**：发布动作产生独立 commit（CHANGELOG 切段 + 版本号）时，里程碑 tag 打功能收口 commit、发布 tag 打发布 commit；两者用 `git log --decorate --oneline` 可读，`git describe --match 'v*'` 仍只取发布版本。

### 2. SemVer 递增规则（严格符合 SemVer）

| 位 | 0.x 阶段 | 1.0.0 之后 | 触发点 |
|---|---|---|---|
| MAJOR | **固定为 0，不递增** | 不兼容变更 +1 | 见下方 1.0.0 触发 |
| MINOR | S 阶段收口 +1 | 新增能力 +1 | S 收口 |
| PATCH | 已发布版本上的独立修复 +1 | 同左 | 独立 hotfix |

- **0.x 阶段** `minor` 与 S 号对齐：S7 → `0.7.0`；S 跳号时版本同跳（`0.7.0` → `0.9.0`），不连续是允许的；新项目初始化先打 `v0.0.1`，S1 收口再打 `v0.1.0`
- **1.0.0 起版本号与 S 号脱钩**，按 SemVer 语义递增（新增能力 minor +1、不兼容 major +1、修复 patch +1）
- 0.x 期间破坏性变更走 MINOR，但 CHANGELOG 必须标 `[BREAKING]`（SemVer 规范允许 0.y.z 的 minor 含 breaking）
- 横切阶段（E/C/Q/D）不产生发布 tag，变更累积到下一个 S 收口一起发布；若含 breaking，在该 S 的 CHANGELOG 标注

### 3. 发布 checklist

```text
1. 确认 S 阶段所有 Task [x] 或 [~]（[~] 需满足 to-issues 的关闭规范）
2. CHANGELOG 的 [Unreleased] 切出 ## [x.y.z] - YYYY-MM-DD
3. 破坏性变更在 ### Changed 标 [BREAKING]
4. pyproject.toml 的 version 同步为 x.y.z（uv 项目同时 uv lock 并 uv lock --check）
5. commit：chore: 发布 vX.Y.Z
6. annotated tag：git tag -a s7 <S 最后功能 commit> -m "S7 技术文档库 F1～F16"
7. annotated tag：git tag -a v0.7.0 HEAD -m "S7 收口"
8. （可选）无远端时：git bundle create <name>.bundle --all
```

### 4. 1.0.0 触发：人工设定

不设固定门槛，**以人工设定为准**：由维护者判断项目是否进入稳定期后手动打 `v1.0.0`，不按自动条件判定。

判断时可参考（非门槛）：

| 信号 | 含义 |
|---|---|
| 核心链路稳定 | 所有已立项 S 阶段收口，连续运行数天无需人工干预 |
| 契约冻结 | CLI 命令面、MCP 工具签名、DB schema 基本不再变动 |
| 验证资产齐备 | `scripts/verify.*` 全绿 |
| 数据可迁移 | 已有真实 vault / DB 数据，升级路径明确 |

## 边界

- 禁止 `git commit --amend`
- 禁止 `git push`（移交 `git-push`）
- 不擅自修改 `.gitignore` 等配置
- 危险命令由 `git-guardrails` 拦截

## Gotchas

- 用户说"提交"时直接把所有改动 `git add -A` → 先按单一主题检查，范围过杂先拆分
- 破坏性变更没标 `!` → 版本号会错误递增，发布前必须回头改
- 功能级变更提交后才想起 CHANGELOG → 提交前先切 CHANGELOG 模式校验
- 发布切段把 `[Unreleased]` 全量历史当成本版本 → 按提交记录拆分；旧条目单独归历史段，本版本只保留对应条目
