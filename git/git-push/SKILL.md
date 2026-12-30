---
name: git-push
description: Git 推送——推前检查、领先/落后判定、失败处理与版本 tag 推送。Use when the user says "推送"、"push"、"推送失败"、"打 tag".
---

# git-push

定义推送的**推前检查**与**失败处理**。危险命令由 `git-guardrails` 拦截；提交由 `git-commit` 管辖。

## Leading Words

| 术语 | 定义 |
|------|------|
| **推前自检门** | 远程存在、工作区干净、分支状态明确 |
| **领先/落后检测** | ahead 有未推 commit；behind 远程有新 commit |
| **干净推送** | 只推已提交内容，不携带未提交改动 |

## 入口判定

```text
无 origin → 不输出 push 命令，改为输出「建立远端」引导 + bundle 备份命令
有 origin → 走现有流程
```

## 推前检查

### 1. 确认远程存在

`git remote -v` 为空 → 纯本地仓库，**不输出 push 命令**，改为输出：

```bash
git bundle create iotower-<date>.bundle --all   # 至少先做 bundle 备份
git remote add origin <url>                     # 建立远端后另行触发
git push -u origin main
```

### 2. 确认工作区干净

`git status` 有未提交改动 → 先按 `git-commit` 提交，或提示用户处理。

### 3. 确认分支状态

`git status -sb` 判断与 origin 的对比：

| 状态 | 动作 |
|------|------|
| ahead | `git log origin/<branch>..HEAD --oneline` 确认待推 commit |
| behind | 先 `git pull --rebase` 再推 |
| 分叉 | `git pull --rebase`，解决冲突后再推 |

### 4. 展示并确认后推送

展示将执行的命令与影响范围（推送内容、目标分支），**用户确认后**执行：

```bash
git push                    # 已有跟踪分支
git push -u origin <branch> # 首次推送，建立跟踪
```

- 完成标准：推送成功，本地与远程同步

## 推送失败处理

| 失败 | 原因 | 处理 |
|---|---|---|
| `non-fast-forward` / rejected | 远程有新 commit | `git pull --rebase` 后重推 |
| `Permission denied` | SSH key 缺失 | `ssh -T git@github.com` 测试 |
| 连接超时 | 网络/代理 | 检查代理；考虑 `ssh.github.com:443` |

## 发布 tag 推送

tag 命名空间与 `git-commit` 发布模式一致：里程碑无 `v`（`s7`），发布带 `v`（`v0.7.0`），都用 annotated tag：

```bash
git tag -a s7 2ad1ee0 -m "S7 技术文档库 F1～F16"   # 阶段锚点
git tag -a v0.7.0 HEAD -m "S7 收口"               # 版本锚点
git push origin v0.7.0
git push --tags   # 慎用，确认无脏 tag
```

发布流程：`git-commit` 提交 → `git-commit` 的 CHANGELOG 模式更新 → 发布模式切段与打 tag → 推送。tag 名与 CHANGELOG 版本号必须一致（`v0.7.0` ↔ `[0.7.0]`）；推送前后各跑一次 `git tag --list` 与 `git describe --match 'v*'`。
无 origin 时本节命令只作为「建立远端」后的引导，不直接输出可执行的 push。

## 边界

- 用户要求 `--force` → 移交 `git-guardrails`，只走审批门
- submodule 有独立 `.git`：push 必须在 submodule 目录内执行，主仓库只提交 submodule 指针
- 无远程 → 不 push

## Gotchas

- 无 origin 仍输出 `git push` → 不可执行，先给 bundle 备份 + 建立远端引导
- 工作区有未提交改动就 push → 先提交或明确告知用户"不会推这些内容"
- behind 状态直接 push → 必然 rejected，先 `pull --rebase`
- 打了 tag 却没推 → `git push` 不会自动推 tag，必须显式 `push origin vX.Y.Z`
- 用阶段号（如 `e5`）或随意命名发布 tag → 里程碑用 `s<n>`、发布用 `vX.Y.Z`，并与 CHANGELOG 版本号一致
