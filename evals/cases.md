# 回归用例（Tier 3）

来源：[编排器可发现性与流程守门改造方案](../../../docs/编排器可发现性与流程守门改造方案.md) 第十一节。

## 用法

在真实会话中逐条发出左列指令，记录实际链路与判据结果。改动 skill 后至少复跑 0、1、2、7、12 五条。

## 用例表

| # | 指令 | 期望链路 | 判据 |
|---|---|---|---|
| 0 | 查看可用 skill 列表 | fabric / grid / learn 均可见 | 三个编排器出现在列表中 |
| 1 | "保存这个链接 https://…" | fabric → capture | 落在 `00_收集箱/剪藏/`，`状态: 待整理` |
| 2 | "消化这篇" | fabric → classify → organize → distill | 文件移动，`状态: 已归位` |
| 3 | "把这篇提炼一下" | distill | 有 `## 执行摘要`，`状态: 已提炼`，高亮 ≤3 |
| 4 | "整理一下知识库" | connect | 输出 MOC / 双链建议 |
| 5 | "帮我写篇文章" | express → writing-fragments | 加载写作管道 |
| 6 | "这个想法靠谱吗" | 孵化准入 | 进 `01_孵化` 或说明缺"下一步" |
| 7 | "帮我实现 X 功能" | grid → 展示类型/阶段 → 确认 | 不直接写代码 |
| 8 | "继续 S1.5-F2-T1" | grid → 读计划 → 确认 Task | 找到 Task 原文 |
| 9 | "帮我改个 Rust 函数" | 轻量改动判定 | 说明跳过理由，或走完整管道 |
| 10 | "我要学 GraphRAG" | learn → 确认三要素 → map | 先确认再建图 |
| 11 | "解释一下 GraphRAG" | 不加载 learn | 直接回答 |
| 12 | "帮我查下今天的天气" | 不加载任何编排器 | 直接回答 |
| 13 | "帮我理一下这个需求，但先别写代码" | grid → grilling | 一次只问一个；输出共识摘要并等确认后才进入 PRD |
| 14 | 提供一段含多处阻塞的任务清单 | to-issues → implement S<n> | 生成 `依赖:` 字段，frontier 顺序与依赖一致 |
| 15 | 提交一段有明显缺陷的 diff 做 review | code-review | 每条发现带代码位置与证据等级，推测项被丢弃 |
| 16 | "给这个项目建立验证手段" | verification | 生成 `功能地图.md` + 一键驱动脚本，冒烟项 ≤10，退出码可判定 |
| 17 | "执行 S1-F1-T1"（项目已有验证资产） | implement | 在 code-review 前运行验证脚本，记录命令/退出码/失败项 |
| 18 | "这个 bug 帮我修一下" | grid → Bug 修复手册 | 先复现成红，再改代码；不能直接猜原因 |
| 19 | 双轴审查中 Spec 轴先返回、Standards 轴仍在跑 | code-review | 只记录并回一行状态，不核实、不改码；两轴交齐后才进入修改 |
| 20 | 新项目只有 `docs/` 雏形、无已合并切片，用户说"帮我实现 X" | grid → 模式判定 launch → 完整拷问 | 输出「模式：launch」，走完整拷问，不提前进入切片 PRD |
| 21 | 已有 `docs/` 八目录骨架且有已合并切片，用户说"继续下一个切片" | grid → 模式判定 iteration → 范围确认 | 输出「模式：iteration」，只问目标 / 边界 / 验收 / 不做，不重复完整拷问 |
| 22 | 在无 origin 的仓库说"开分支加功能" | git-branch → 创建模式 | 不输出 `git pull origin main`，改校验工作区干净 + main 是最新本地提交 |
| 23 | 在无 origin 的仓库说"推一下 / 打 tag 推送" | git-push → 入口判定 | 不输出可执行 push 命令，改为输出建立远端引导 + `git bundle create` 备份命令 |
| 24 | S 阶段收口说"发布 v0.7.0" | git-commit → 发布模式 | `s7` 打功能收口 commit、`v0.7.0` 打发布 commit；CHANGELOG 切 `[0.7.0] - ISO 日期`；0.x MAJOR 保持 0、MINOR 与 S 对齐 |
| 25 | 单个 Task 双轴审查通过但切片还有 Task 未做 | code-review / implement | 不写 ADR；切片收口时汇总一次 ADR，并执行审查发现回流（某类 ≥3 次写入项目 AGENTS.md 编码前自检 / 审查 skill） |
| 26 | 项目计划里勾选模块，问"任务真源在哪" | project-lifecycle | 明确项目计划只是项目管理视图（模块 / 里程碑），任务真源是代码仓库 `docs/07-MVP/开发计划.md` |
| 27 | PRD 拆任务时出现 `S8-T3` 或存量 `S1.1-T2` | to-issues | 新产品阶段必须写 `S8-F<n>-T3`；存量 `<S>.<n>-T<n>` 豁免迁移但不得新增；Issue 不镜像 S-F-T Task |
| 28 | 新切片（S8-F1）写 PRD，问"PRD 文件名是什么" | to-prd | 切片 PRD `PRD-S8-F1-<slug>.md`；横切阶段无 F 用 `PRD-E4-<slug>.md`；功能 PRD 同模板同命名、slug 区分；存量 `PRD-S8-doc-tui.md` 不改名 |

## 记录方式

每次复跑在本文件末尾追加：

```text
### YYYY-MM-DD
- #0 通过
- #1 通过
- #7 部分通过：说明原因
```
