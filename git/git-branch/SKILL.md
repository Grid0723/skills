---
name: git-branch
description: Git 分支生命周期——创建策略、命名规范、基线检查、长周期分支同步与合并收尾。Use when the user says "开分支"、"建分支"、"分支怎么命名"、"长分支怎么管"、"合并分支".
---

# git-branch

分支的**创建**与**存活管理**。短命分支（理想 ≤2 天，上限 1 周）只用创建模式；准备合并 / 超过 2 天进入生命周期模式。

## Leading Words

| 术语 | 定义 |
|------|------|
| **切片分支** | 分支粒度 = 切片（S-F），不是阶段（S），也不是 Task（T）；理想 ≤2 天，上限 1 周 |
| **main 唯一长期** | `main` 永远可分发；其余分支短命，合并后删除 |
| **三层状态** | 可分发（main 每个 commit）/ 完整（S 下所有 F 收口）/ 已发布（`v*` tag） |
| **无远端条件化** | 没有 `origin` 时不输出不可执行的 `git pull/push origin`，改用本地校验与本地删除 |
| **冲突窗口** | 分支从 main 分叉后，冲突概率随 main 提交递增的时间窗口 |

## 入口判定

| 用户请求 | 模式 |
|---|---|
| 开分支 / 建分支 / 分支命名 / 首次建仓 | 创建模式 |
| 长分支怎么管 / 同步 main / 合并 / 收尾 / fix vs hotfix | 生命周期模式 |

## 分支模型

四条硬规则：

1. **`main` 是唯一长期分支**，永远可分发
2. **其余分支都是短命**，理想 ≤2 天，上限 1 周
3. **分支粒度 = 切片（S-F）**，不是阶段（S），也不是 Task（T）
4. **只有 `main` 的 commit 能打 tag**

三层状态不能混：

| 概念 | 含义 | 判定 | 谁满足 |
|---|---|---|---|
| **可分发** | 技术上能跑、验收线全绿 | 测试 + lint + 类型 + verify | `main` 的每个 commit |
| **完整** | 一个阶段的能力闭环 | S 下所有 F 收口 | 只有 tag 标记的 S 收口点 |
| **已发布** | 有版本号、CHANGELOG 段落、tag | `v*` tag | 只有发布点 |

推论：**tag 之前的一切都是 `[Unreleased]`，不可依赖**。中间状态不打 tag，只有 S 全部收口才打 `s7` + `v0.7.0`。

## 创建模式

### 1. 检查基线

- **有 origin** → `git pull origin main`
- **无 origin** → 校验工作区干净 + main 是最新本地提交（`git status -sb`；不输出 `git pull origin main`）

- 完成标准：main 已同步，或已确认无远端并完成本地校验

### 2. 确定类型与命名

| 类型 | 命名 | 从哪来 | 生命周期 | 回哪去 |
|---|---|---|---|---|
| 功能切片 | `feature/s7-f14-retrieval` | `main` | ≤1 周 | `main` |
| 修复 | `fix/doc-search-oob` | `main` | 小时级 | `main` |
| 紧急修复 | `hotfix/dispatch-timeout` | **最新 `v*` tag** | 小时级 | `main` + 补 patch tag |
| 横切治理 | `refactor/e4-filename` | `main` | ≤1 周 | `main` |
| 实验 | `exp/bm25-vs-embedding` | `main` | 可丢弃 | **不合并，直接删** |

规则：

- 小写短横线，带切片编号或具体描述；已有同名前缀分支 → 提示冲突并建议新名
- 粒度判据一句话：**这个分支做完之后，哪条验收线会从红变绿？** 说不清就说明它太大
- `hotfix` 需要至少一个 `v*` tag；在首个 `v0.7.0` 前，所有修复都是 `fix/*`
- 不建：`develop`（单人无集成分支需求）、`release/*`（无并行维护旧版本）、阶段巨分支（`feature/s7-tech-docs`，跨多个 F 活数周）、Task 级分支（Task 直接提交到切片分支）

- 完成标准：分支名已确定且合法

### 3. 建议命令并等待确认

展示建议命令（如 `git switch -c feature/s7-f14-retrieval`），**用户确认后**再执行。

- 完成标准：分支已创建

### 首次建仓（从零开始）

```text
1. git init -b main
2. 先写 .gitignore，再首次提交
3. 首次提交：chore: 初始化仓库
4. 建私有远端（或至少 git bundle 备份）
5. 首次 push + 打 v0.0.1（S1 收口后再打 v0.1.0）
6. 配置三项：
   git config pull.rebase true      # 避免 pull 造 merge commit
   git config rebase.autoStash true
   git config fetch.prune true
7. 建 docs/ 八目录骨架
8. 首个切片走 launch 模式
```

不设 `merge.ff false`：合并时显式写 `--no-ff` 即可；设成全局 false 会让将来有远端时的 `git pull` 也产生 merge commit。

## 生命周期模式

### 管理原则

| 原则 | 说明 |
|---|---|
| 保持短命 | 一个分支 ≤1 周，超长功能拆为多个切片分支 |
| 定期同步 main | 有 origin：每 1–2 天 `git pull origin main`；无 origin：定期 rebase 到本地 `main` |
| 分支要瘦 | 只含当前切片相关改动，不"顺便"修其他东西 |
| 合并前自检 | rebase + 验收线全绿才能合并 |

### fix 与 hotfix 的区分

| 分支 | 从哪来 | 修什么 | 发版方式 |
|---|---|---|---|
| `fix/*` | `main` | main 上（未发布）的 bug | 跟下一个 minor 一起发 |
| `hotfix/*` | **最新发布 tag** | 已发布版本（如 v0.7.0）的 bug | 单独发 patch（v0.7.1） |

```text
这个 bug 影响谁？
├─ 只影响 main 上还没发布的代码
│   → fix/* 从 main 拉 → 合并 → 跟下个 minor 走
│
└─ 影响已经发出去的版本
    → hotfix/* 从最新 v* tag 拉 → 修 → 在修复 commit 打 v0.7.1 → 合并回 main
```

**patch tag 落点**：`v0.7.1` 打在 hotfix 分支的修复 commit 上（从 `v0.7.0` 拉出的那条线），**不是**打在 main 上的 merge commit；否则 `v0.7.1` 会包含 main 上未发布的 S8 改动。

### 合并策略：`merge --no-ff`

切片边界显式进入历史，回滚整个切片只需 `git revert -m 1 <merge-sha>` 一次。

```bash
# 1. 在分支上跟基线（冲突在分支解决）
git switch feature/s7-f14-retrieval
git rebase main

# 2. 验收线全绿
uv run pytest -n 8 --dist loadfile -m "not slow and not perf"
uv run ruff check . && uv run mypy
uv run python scripts/verify.py --allow-skip

# 3. 合并回 main（强制保留切片边界）
git switch main
git merge --no-ff feature/s7-f14-retrieval
#    提交信息：merge: 合并 S7-F14 检索升级（T1～T7）

# 4. 切片或阶段收口时打 tag
git tag -a s7-f14-retrieval -m "S7-F14 检索升级"   # 切片可选
#    阶段收口再打 s7 + v0.7.0

# 5. 删除分支
git branch -d feature/s7-f14-retrieval
```

合并前检查清单：

```text
1. rebase main 完成，无冲突
2. 验收线全绿（测试 + lint + 类型 + verify）
3. git status 干净，无 WIP
4. CHANGELOG Unreleased 已记录本切片
5. merge --no-ff，message 带切片编号
6. 切片/阶段收口 → 打对应 tag（切片可选，阶段必打）
7. 删除分支
```

三条配套纪律：

1. **分支必须短命**（≤1 周）：分支越长，merge 时的 diff 与冲突越大
2. **merge message 必须带切片编号**：`merge: 合并 <切片> <简述>`
3. **merge 与 tag 分工**：merge 标记「一个切片进入 main」，tag 标记「一个阶段/版本收口」，不互相替代

`--no-ff` 下仍要 rebase，但它只负责「让分支基线跟到最新、把冲突提前解决」，不再用于制造线性历史。

### 收尾与无远端条件化

功能开发完毕 → 合并到 main → 删除本地分支 `git branch -d feature/xxx` → 删除远程分支 `git push origin --delete feature/xxx`。

| 位置 | 有 origin | 无 origin |
|---|---|---|
| 创建模式第 1 步 | `git pull origin main` | 校验工作区干净 + main 是最新本地提交 |
| 生命周期「定期同步」 | 每 1–2 天 `git pull origin main` | 定期 rebase 到本地 `main` |
| 收尾 | `git push origin --delete feature/xxx` | 跳过，只删本地分支 |

- 完成标准：分支已合并并清理

## 边界

- 禁止 `push --force` / `-f`（移交 `git-guardrails`）
- 删除未合并分支前必须确认内容已备份；无远端时只用 `git branch -d`（已合并才删），不碰 `-D`
- 合并冲突的解决流程见本 skill 生命周期模式；跨多个 session 的分支同步用 `wayfinder` 的 ticket 记录进展
- 不创建的长期分支：`develop`、`release/*`、阶段巨分支、Task 级分支

## Gotchas

- 在旧 main 上直接开分支 → 有 origin 先 pull，无 origin 也先校验本地 main 最新
- hotfix 从 main 或功能分支拉出 → 必须从最新 `v*` tag 拉，否则会把未发布改动带进 patch
- 无 origin 仍输出 `git pull origin main` / `git push origin --delete` → 不可执行，先条件化
- 长分支只在合并前同步一次 main → 每 1–2 天同步，冲突才会小
- patch tag 打在 main 的 merge commit → 会把 main 上未发布的 S8 带进 `v0.7.1`，必须打在 hotfix 修复 commit
