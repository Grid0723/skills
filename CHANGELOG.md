# CHANGELOG

本格式基于 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)，并遵守[语义化版本控制](https://semver.org/spec/v2.0.0.html)。

本文件记录 Grid0723/skills 技能集的对外发布变更。内部部署与 Vault 文档同步细节见 Vault 内 `Grid/docs/CHANGELOG.md`。

## [Unreleased]

## [2.4.3] - 2026-12-30

### Changed

- **Gotchas 回填**：`engineering/grid` 补「主会话 Plan 模式派发写入型子代理会被禁写」「任务收尾主动问是否跑 retro」；`git/git-push` 补「发布 tag 用 `vX.Y.Z` 且与 CHANGELOG 版本一致，不得用阶段号」；`knowledge/vault-lint` 补「批量归位/提炼结束后收尾先跑 vault-lint 自检」

## [2.4.2] - 2026-12-18

### Fixed

- **口径回填（编号与分支）**：同步 `engineering/to-issues`、`engineering/implement`、`engineering/README.md`、两份使用手册与 `shared/doc-architecture` 的残留旧口径——分支改为 `feature/s<n>-f<n>-<slug>` / `refactor/<slug>` / `fix/<slug>`，单项目不写项目码前缀；编号体系补「存量 `<S>.<n>-T<n>` 豁免、不得新增」；示例去掉 `CF-` 项目码
- **PRD 命名统一**：`PRD-<S 阶段>[-F 功能]-<slug>.md`；切片 = S-F，切片 PRD 默认；横切阶段可省 F；功能 PRD 同模板同命名、slug 区分；存量 PRD 不改名；同步 `to-prd`（含 prd-template）、`to-issues`、`doc-architecture`（含 PRD / 开发计划模板、templates README、功能架构视图）、`implement`、`grid`、两份使用手册、`Grid编排器设计` 与 `code-review` 审查示例

## [2.4.1] - 2026-12-17

### Fixed

- **`engineering/verification/references/verification-assets.md`**：修正 Node / Python / PowerShell 的 `--offline` 示例——skip 打印原因且不计入通过，默认退出码非 0，只有显式 `--allow-skip`（PowerShell `-AllowSkip`）才返回 0；与 §三 退出码约定和本地 CLI + DB 骨架一致

## [2.4.0] - 2026-12-17

### Added

- **`engineering/grid` 双模式 + 档位**：路由前先判 launch（从零建）/ iteration（持续迭代），新增 L1 轻量 / L2 迭代默认 / L3 重档位；Bug 修复 / 重构 / 配置变更保留为 L1/L2 内子类型；iteration 只问 Decisions（目标 / 边界 / 验收 / 不做）
- **`git/git-commit` 发布模式**：里程碑 tag 无 `v`（`s7`）/ 发布 tag 带 `v`（`v0.7.0`）命名空间；0.x 阶段 MAJOR 固定为 0、MINOR 与 S 号对齐、1.0.0 人工设定；发布 checklist；提交前缀统一 `<type>(<S>[-F<n>]-T<n>): <描述>`（单项目不带项目码）
- **`project/project-lifecycle` 定位**：`项目计划.md` = 项目管理视图（模块 / 里程碑 / 看板聚合），不是任务真源，任务真源永远是代码仓库 `docs/07-MVP/开发计划.md`
- **`engineering/verification` 本地 CLI + DB 骨架**：三条硬约束（tmp 隔离 / `--only` / skip 打印原因且默认非 0 或 `--allow-skip`）；新增验收清单模式降级（`docs/08-Testing/切片验收.md`，无退出码、不能进 CI）
- **`evals/cases.md`** — 新增 #20～#27（launch / iteration、无远端分支与 push、发布模式、审查回流、项目计划定位、编号与 Issue 边界）

### Changed

- **`engineering/to-issues`**：编号规则收敛为 `<S 阶段>[-F 功能]-T<任务>`（S 必填只增不减、产品阶段 F 必填、横切 E/C/Q/D 可省 F、存量 `<S>.<n>-T<n>` 豁免不得新增、单项目不写项目码）；新增 Issue 与 S-F-T 边界（只收 `debt` / `feedback` / `decision` 三类）；新增 `[~]` 三条允许条件；补切片 PRD 与功能 PRD 边界
- **`engineering/to-prd`**：默认一个切片一份切片 PRD，功能有独立可验收目标与门槛才拆功能 PRD（如 S7-F15/F16）
- **`engineering/code-review` + `engineering/implement`**：每 Task 双轴审查；ADR 每切片收口一次落盘（架构级决策例外）；批量模式第 3 步新增「审查发现回流」（某类 ≥3 次 → 项目 AGENTS.md 编码前自检或项目审查 skill；风格类交给 linter）
- **`git/git-branch` + `git/git-push`**：`main` 唯一长期、分支粒度=切片（≤1 周）、`fix/*` 从 main 拉 / `hotfix/*` 从最新 `v*` tag 拉、`merge --no-ff`、无远端条件化（不输出 pull/push，改 bundle 备份 + 建立远端引导）
- **使用手册**：Grid 章节补模式判定 / 档位 / 编号 / 审查回流 / 版本锚点；`skills/docs/Grid Skills 使用手册.md` 同步
- **Gotchas 回填**：`grid` / `implement` / `verification` / `git-commit` 补充防踩坑条目（`35a8ae1`）

## [2.3.2] - 2026-12-06

### Fixed

- **`engineering/code-review` 双轴收齐闸门**：sub-agent 后台执行、返回顺序不可预知，Spec 轴先到时会直接开始改代码——ADR 的「Standards 通过」变成对一份已不存在代码的背书，两轴的 `文件:行号` 证据失效，同一段代码被两轴各改一遍。新增**交卷标记**（报告首行固定标题，sub-agent 中途 idle 不算交卷）、**收齐闸门**（两份交齐前只记录与等待，不核实、不改码、不给修改方案）、**单轴异常兜底**（等待 / 重启 / 降级，降级时 ADR 如实写 `未审查`，不得默认通过）
- **`engineering/code-review` 核实阶段改为只读**：保留项归并为「合并修改清单」（按文件归并），第 4 步一次改完后再对改动区域做增量复核，避免同一处二次编辑与行号二次漂移
- **`code-review` ADR 模板新增 `被审代码: <commit sha>`**：记录审查对象版本，否则「通过」无法追溯到底审的是哪版代码

### Changed

- **`code-review/references/review-templates.md`**：Sub-Agent 分派示例改为带交卷标记与闸门时序，新增「为什么必须等两轴交齐」后果表（ADR 失真 / 行号漂移 / 重复返工 / 错误地基），ADR 模板补被审版本与降级写法
- **`evals/cases.md`** — 新增 #19（Spec 轴先返回时不得提前改码）

## [2.3.1] - 2026-11-21

### Changed

- **`engineering/grid` 路由表升级为任务手册**：每种任务类型给出「阶段序列 + 出口判据」——新功能、Bug 修复（先复现成红）、重构（基线测试绿）、配置变更（备份与回滚）、轻量改动、项目立项；路由后照手册推进，不再临场拼阶段
- **使用手册** — Grid 章节补充任务手册表；`Grid/docs` 的 `Grid编排器设计`、`部署手册`、`双脊椎Agent Skill体系设计`、`Skill体系物理布局设计`、`Grid与Matt Skills对照表` 同步到 v2.3.1 / 37 个 skill
- **`evals/cases.md`** — 新增 #18（Bug 修复先复现成红）

## [2.3.0] - 2026-11-21

### Added

- **`engineering/verification`** — 端到端验证技能：建立「功能地图 + 一键驱动脚本」两份验证资产，让 agent 自己证明改动有效。核心路径 ≤10 条、退出码判定、失败定位到功能名；与 tdd 分工（逻辑正确性 vs 可运行性），输出作为 code-review 的 `已复现` 证据；附 Node / Python / PowerShell 三种脚本骨架
- **`shared/doc-architecture`** — `08-Testing` 固定入口新增 `功能地图.md`；Grid 阶段产出表新增 verification 行
- **`evals/cases.md` / `skills.sh.json`** — 新增 #16（建立验证资产）、#17（执行 Task 时跑验证）用例，并注册 verification

### Changed

- **`engineering/implement`** — 单任务流程新增第 4 步「端到端验证」（条件）：存在验证资产时必须跑一次并记录命令/退出码/失败项；不存在时标注「未建立验证资产」不阻塞；批量模式同步为 1–7 步
- **`engineering/grid`** — 编码链路加入 `verification`（条件触发）
- **README / 使用手册** — 37 个 skill、全局 18、engineering 10

## [2.2.8] - 2026-11-21

### Added

- **开发计划 `依赖:` 字段（blocking edges）** — Task 行末可选声明 `依赖: <Task ID>`，多个用英文逗号分隔；省略视为无依赖，存量计划无需改写；依赖不得成环
- **`shared/doc-architecture`** — 开发计划格式与模板同步字段定义（`SKILL.md` + `references/templates/07-MVP/开发计划.md`）
- **`evals/cases.md`**：新增 #13（一次一问与确认门控）、#15（发现核实与证据分级）

### Changed

- **`shared/grilling` 行为护栏对齐 Matt Skills v1.1**：每轮只问一个问题（问题堆叠会降低回答质量）；新增 **Facts / Decisions** 二分，只有 Decisions 追问、Facts 自行查阅；新增**确认门控**——输出共识摘要并等待用户明确确认后才进入 PRD / 实现；3 轮不收敛改为草案驱动（用户要求深挖时不受 3 轮限制）
- **`shared/grilling/references/examples.md` 重写**：场景 1、3 改为一次一问，新增「共识确认门控」与「用户要求跳过」边界；移除一次性抛出多个问题的示范
- **`engineering/code-review` 新增第 3 步「核实发现」**：逐条打开被引用代码、查看调用方与测试、能复现就复现；标注证据等级（`已复现` / `已读代码确认` / `推测`），推测项丢弃；ADR 增加核实统计
- **`code-review/references/review-templates.md`**：两份审查模板增加证据等级列，Sub-Agent 分派流程加入主 agent 核实步骤
- **`engineering/grid` 拷问阶段**：完成标准由"用户表示可以了"改为"用户确认共识摘要"；跳过拷问须说明判定依据
- **`shared/README.md`**：grilling 一句话职责补充确认门控
- **使用手册**：修正 skill 计数（全局 17、Vault 19）与协作图悬空节点（`GLC` → `git-branch`，`PI` → `project-lifecycle` / `project-maintain`）；Vault 侧副本整体同步，移除 2.2.6 已删除的 TDX / trading-assistant 项目专属章节
- **`engineering/to-issues`** — 不再要求"无硬性依赖"：优先切到互不阻塞，真实阻塞（迁移顺序、共享 schema、上游数据）写入 `依赖:`；两个拆解示例同步
- **`engineering/implement`** — 批量模式改为读 `依赖:` 字段建图并计算 ready frontier，不再按 F 顺序推断；单任务模式校验依赖已完成；依赖缺失或成环时停下并回 `to-issues`
- **`engineering/grid` 拆 Issue 阶段** — 提示写入依赖字段
- **使用手册** — to-issues / implement 条目与编号规则同步

### Fixed

- **`grilling` 原「整个 session 不超过 2-3 个问题」与一次一问纪律冲突**：3 轮改为收敛出口（转草案驱动），不再作为问题数量上限
- **`evals/cases.md`** — #14 启用（依赖字段与 frontier 顺序）

## [2.2.7] - 2026-11-19

### Added

- **`shared/doc-architecture` 架构视图指南** — 六类架构图（系统 / 技术 / 功能 / 产品 / 信息 / ER）的取舍表与触发条件、三条通用原则（一图一问、显式剪枝、不跨图重复）、默认只画系统架构与核心数据流两张、常见误判对照；配套 `references/views/` 六份生成指令，各含可复制 Prompt、剪枝上限、反例与 4 条自检判据

### Changed

- **`doc-architecture` 固定入口与模板对齐**：SKILL.md 固定入口改为模板实际使用的 `系统架构.md` / `数据库设计.md` / `部署指南.md`（原 `架构总览.md` / `数据模型.md` / `部署.md`），初始化流程新增「先读架构视图指南」一步；PRD 模板新增可选「功能域」小节（目标 → 功能域 → 功能项，`F<nn>` 对应开发计划）；`templates/README.md` 目录树补齐 `design/`、`07-MVP/计划/`、阶段验收清单与 `09-参考资料/`
- **使用手册**：文档结构示例中的 `架构总览.md` 同步为 `系统架构.md`

## [2.2.6] - 2026-11-17

### Removed

- **项目专属 skill 包整体移出**：删除 `tdx/`（5 个：tdx-quant-docs、loguru、prisma-docs、tdx-dev-guide、tdx-test-spec）与 `trading-assistant/`（6 个：nest-generate、prisma-sync、finance-review、api-contract、doc-sync、ta-test-spec）——项目专属技能改由各项目本地维护，仓库收敛为 36 个 skill / 7 个功能域
- **连带引用清理**：README 功能域索引与 skill 数量、`skills.sh.json` 的两个项目分组、使用手册第七章「项目热插拔 Skill 速查」整章，以及安装说明、分类矩阵、协作关系图、故障排查中的项目专属条目
- **模板与示例去项目化**：`grid` 技能推荐示例、`code-review` 动态审查 skill 说明、`doc-architecture` 契约说明、`tdd` 项目测试规范说明、`grilling` 交互示例中指向已删 skill 的表述改为「项目自建 skill」的通用措辞

## [2.2.5] - 2026-11-15

### Fixed

- **`knowledge/vault-lint` 误报修正**：frontmatter 字段匹配改用 `[ \t]` 而非 `\s`，避免跨行吞掉块级 tags 列表；tags 同时支持行内数组 `[a, b]` 与块级 `- a` 列表写法；`状态` / `tags` 剥离行内 `#` 注释后再校验；重复文件仅在去掉编号后的原件确实存在时才报（`路由器(2025).md` 不再误报）；`项目` 类型不再套四态状态机，也不强制要求 `状态`

## [2.2.4] - 2026-11-15

### Changed

- **文档重组**：README 收敛为 6 节概览（是什么 / 三条脊椎 / 功能域索引 / 三步上手 / 文档地图 / 版本），路由详解与 skill 速查迁入使用手册；手册新增设计哲学、三脊椎分工、安装与更新、AGENTS.md 三份可复制配置、编号与文档结构、任务路由、三张「什么时候用 / 不用」表与 4 条排障条目

### Fixed

- **`engineering/setup-grid` 部署说明**：安装命令去掉无效的 `-a opencode` 参数，与手册「不指定 agent」的安装说明一致

## [2.2.3] - 2026-11-15

### Changed

- **写作体系与知识沉淀的边界**：`express` 新增入口判定、`fabric` 写作阶段路由补「沉淀经验 → `distill`」、`distill` 新增出口转 `express`、`writing-fragments` 新增「不适用」段；使用手册同步边界对照表——判定标准为「这篇是给自己还是给别人看」

## [2.2.2] - 2026-11-15

### Added

- **`knowledge/vault-lint`** — 笔记库体检：frontmatter 完整性、状态机合规、标签格式、重复文件、时效；只读报告 + dry-run 修复

## [2.2.1] - 2026-11-15

### Added

- **`engineering/diagnosing-bugs`** — 难 bug 与性能回归的诊断循环：红色反馈环 → mutation diff 验真 → 最小化 → 假设 → 埋点 → 修复 + 回归
- **`grid`** — Bug 修复路径接入该 skill：难 bug 先建红色反馈环，再交 `implement` 提交

### Changed

- **README / 使用手册 / engineering/README / skills.sh.json**：同步 46 个 skill、17 个全局、engineering 9 个

## [2.2.0] - 2026-11-15

### Added

- **`engineering/implement`** — 执行开发计划中的 Task：单任务模式（默认）或阶段批量模式（显式 `S<n>`）；读原文 → 确认 seam → tdd → code-review → 一个 Task 一个 commit；批量失败即停

### Changed

- **`doc-architecture` 重写为实际 8 目录模板**：固定入口文件（架构总览/实施概览/开发计划）、07-MVP 计划格式、ADR 统一编号、PRD 命名规则；移除与 Obsidian 混用的 frontmatter
- **任务编号体系统一**：`<项目码>-S<阶段>-F<功能>-T<任务>`，阶段号整数、功能与 PRD 一一对应、**一个 Task = 一个 commit**；ADR 独立为 `ADR-<3 位>`
- **`to-issues`**：按 S → F → T 生成 `07-MVP/开发计划.md`，每个 Task 带 `Done when`
- **`to-prd`**：文件名改为 `PRD-F<nn>-<功能名>.md`
- **`grid`**：拆 Issue 阶段写入 `docs/07-MVP/开发计划.md`，分支命名改为 `feature/<项目码>-S<n>-F<n>`
- **README / 使用手册 / skills.sh.json**：同步 45 个 skill、16 个全局
- **`evals/check-structure.ps1`**：references 检查放行 `templates` 与 `instances` 二级目录

## [2.1.0] - 2026-11-15

### Changed

- **git 域按工作单元合并（6 → 4）**：`git-commit-guide` + `changelog-guide` → `git-commit`；`git-branch-plan` + `git-branch-lifecycle` → `git-branch`；`git-push-guide` → `git-push`（重命名）；`git-guardrails` 保持独立
- **project 域按工作单元合并（5 → 2）**：`project-init` + `project-plan` + `project-archive` → `project-lifecycle`；`project-review` + `project-links` → `project-maintain`
- **合并后的 skill 自包含**：吸收原 OpenCode command 的入口步骤（提交/分支/推送/项目流程），用户无需自建命令
- **README / 使用手册 / skills.sh.json**：同步 44 个 skill、15 个全局、18 个知识库专属
- **升级注意**：本版移除 10 个旧 skill ID，虽按 2.1.0 发布，实质为不兼容变更——升级前须对照下方迁移映射更新引用

### Removed

- 移除 `git-commit-guide`、`changelog-guide`、`git-branch-plan`、`git-branch-lifecycle`、`git-push-guide`
- 移除 `project-init`、`project-plan`、`project-review`、`project-links`、`project-archive`

迁移映射（旧 → 新）：

| 旧名 | 新名 | 对应模式 |
|---|---|---|
| `git-commit-guide` | `git-commit` | 提交模式 |
| `changelog-guide` | `git-commit` | CHANGELOG 模式 |
| `git-branch-plan` | `git-branch` | 创建模式 |
| `git-branch-lifecycle` | `git-branch` | 生命周期模式 |
| `git-push-guide` | `git-push` | 推送模式 |
| `project-init` | `project-lifecycle` | 启动模式 |
| `project-plan` | `project-lifecycle` | 计划模式 |
| `project-archive` | `project-lifecycle` | 归档模式 |
| `project-review` | `project-maintain` | 回顾模式 |
| `project-links` | `project-maintain` | 链接模式 |

## [2.0.0] - 2026-11-15

### Added

- **`engineering/setup-grid`** — 部署一致性检查：源仓库 vs 运行副本 diff、版本号、skill 数量、AGENTS.md 注册表与权限配置；只读报告，不自动改
- **`engineering/retro`** — 会话后复盘：把失败模式写成对应 SKILL.md 的 `## Gotchas`，并建议 SemVer 递增；只改 Gotchas，不改正文
- **`evals/check-structure.ps1`** — Tier 1 结构检查：frontmatter、行数 ≤500、references 一层、Gotchas、编排器可见性
- **`evals/cases.md`** — 12 条 Tier 3 回归用例与记录模板

### Changed

- **编排器触发方式**：`fabric` / `grid` / `learn` 的 description 重写为「做什么 + 何时用 + 负向边界 + 触发词」，改由 description 触发词自动加载
- **fabric**：新增「入口判定」与「提交信息模板」；归位阶段状态改为 `已归位`，提炼完成标 `已提炼`
- **capture / organize / distill**：新增「前置与后继」声明；capture 补齐「想法分流」条目（此前仅存在于 Vault 运行副本）；organize 状态由 `已消化` 改为 `已归位`
- **`engineering/grid`**：路由表新增「轻量改动」类型——单文件、≤50 行、不改公共 API/数据模型/依赖且已有测试覆盖时直接 `tdd` → `code-review`；跳过 PRD 与拆 Issue 须说明判定依据
- **八个 skill 补 `## Gotchas`**：`grid` / `code-review` / `capture` / `connect` / `distill` / `fabric` / `organize` / `learn` 各补 4 条已知失败模式
- **README / Grid Skills 使用手册**：同步编排器可见性与排障说明（不再声称"模型不会自动调用"）；计数更新为 49 个 skill、17 个全局、34 个 reference

### Removed

- **编排器 `disable-model-invocation`**：`fabric` / `grid` / `learn` 移除该配置，改为对模型可见、由 description 触发词自动加载；原「仅由对话语义触发、模型不会自动调用」的行为不再适用

### Fixed

- **`engineering/grid` / `engineering/code-review`**：移除对不存在的 `karpathy-guidelines` 的引用——该 skill 从未安装，编排器全局约束与审查模板此前指向无法加载的 skill

## [1.0.8] - 2026-08-23

### Changed

- **`README.md`** — 叙事升级「双脊椎 → 三线编排器」：Grid/Fabric/Learn 三条工作流（含 Learn 与 Fabric 流水线接力说明）、功能域 8→9、加载层级全局 14→15/知识库 16→21、Learn 路由决策 mermaid 图、FAQ 与文档导航同步（42→47 个 skill）

## [1.0.7] - 2026-08-23

### Added

- **`learning/learn`** — Learn 编排器（第 43 个 skill，`disable-model-invocation: true`）：陌生领域学习总编排器——建图→深挖→验证→更新地图→收获，交接 Fabric。管理 Global→Local→Global 循环
- **`learning/map`** — 建图（Global）：采集→提取→聚合→标注语义关系（十类）生成领域地图→聚焦输出深挖队列
- **`learning/dig`** — 深挖（Local）：按队列逐个概念定向搜集学习，五问解答，形成关系命题
- **`learning/verify`** — 验证（质量控制）：六项交叉核查（权威来源/冲突检测/事实观点区分/定义一致性/证据检查/过度概括检查），不通过打回 dig 重挖
- **`learning/harvest`** — 收获（交接）：把领域地图与概念理解转为可沉淀笔记，写入 `00_收集箱` 交接 Fabric（第 47 个 skill）

### Changed

- **`README.md`** — 三层架构 mermaid 增加 Learn 编排器（知识库专属层 16→21 个）、功能域表/分类矩阵新增 learning 域、协作链路新增「陌生领域学习」链路（42→47 个 skill）
- **`skills.sh.json`** — 新增「Learn 脊椎」分组（learn/map/dig/verify/harvest）
- **`learning/learn`** — 入口判定加 `grilling` 分支：意图模糊（领域名/目标不明确）时先一问一答具体化领域名、学习深度、范围边界，再进入建图；边界条件同步补充

### 说明

- 方法论与设计文档：Vault `docs/领域地图式学习.md`、Vault `Grid/docs/Learn编排器设计.md`
- 部署待执行：`npx skills add Grid0723/skills` 后 learn 域进入知识库 `.agents/skills/`

## [1.0.6] - 2026-08-18

### Added

- **`engineering/grid`** — 路由表新增「项目立项（已有项目计划）」类型：检测到 Fabric `project-init`/`project-plan` 产物（`项目计划.md`/`总览.md`）时，判定为完整管道（拷问→PRD→拆Issue→编码），**禁止跳过**拷问/PRD/拆Issue；拷问阶段注明已有计划时仍须完整 grilling（计划仅作输入素材）
- **`project/project-plan`** — 新增「进入开发衔接」说明：`项目计划.md` 是项目管理维度任务清单，≠ PRD/开发计划，正式编码须在代码仓库走 Grid 完整流程

### Changed

- **`docs/Grid Skills 使用手册.md`** — §二 路由决策 mermaid 图与阶段表补充「项目立项（已有项目计划）」分支与禁止跳过说明

## [1.0.5] - 2026-08-17

### Added

- **`git/changelog-guide`** — CHANGELOG 格式校验守卫：六种变动类型、Unreleased 区块、SemVer 版本递增、ISO 8601 日期，全程自动背景校验（第 42 个 skill）

### Changed

- **`git/git-commit-guide`** — 补「提交类型 → 版本号递增」映射（feat→次版本、fix→修订号、`!`/BREAKING CHANGE→主版本）；自检门加 BREAKING 标注与 CHANGELOG 同步检查
- **`shared/doc-architecture`** — CHANGELOG 模板与撰写规范对齐 Keep a Changelog 标准：六种变动类型、Unreleased 区块、SemVer 声明
- **`git/git-push-guide`** — 补发布版本 tag 推送指引（`git tag v1.2.0` ↔ CHANGELOG `[1.2.0]` 一致性）

## [1.0.4] - 2026-08-16

### Added

- **`git/git-push-guide`** — 推送原则：推前自检门、领先/落后检测、失败处理（non-fast-forward / SSH 认证 / 连接超时）（第 41 个 skill）

### Changed

- 登记同步：`git/README.md`、`skills.sh.json` "Git 工程"组、`README.md` 分类矩阵（40→41、git(4)→git(5)）、`docs/Grid Skills 使用手册.md` §4.2 条目

## [1.0.3] - 2026-08-15

### Changed

- **`docs/Grid Skills 使用手册.md`** — 使用手册副本收录进 skills 仓库（GitHub 零断链）；修正 tdx-quant-docs 参考目录数、to-issues 产出路径与任务格式、笔误
- **`README.md`** 二轮重写 — 方法论沉淀叙事（为什么做→从哪来→能做什么→如何正确使用），含三层架构 mermaid 图、8 域分类矩阵、路由决策图
- 文档导航仅列仓库内文档，修正 reference 文件数（16→22）等出入

## [1.0.1] - 2026-07-28

### Added

- `shared/doc-architecture/references/instances/tdx.md`、`trading-assistant.md` — 项目文档实例化配置
- `writing/writing-shape/references/shape-examples.md`、`edit-article/references/edit-examples.md` — 塑形示例与编辑错误
- `project/project-plan/references/plan-template.md`、`project-review/references/review-template.md`、`project-archive/references/archive-checklist.md`

### Changed

- **`shared/writing-great-skills`** — 三处理论补充：寻找折叠机会方法论、共置 vs 复制、No-Op 逐句测试
- 极简化 `project-links`（33→15 行）、`project-archive`（42→29 行）、`edit-article`（50→28 行）
- 14 个 SKILL.md 清理 frontmatter，统一为 `name` + `description`

## [1.0.0] - 2026-07-15

### Added

- **设计文档（7 份）** — 双脊椎体系设计、Grid/Fabric 编排器设计、物理布局设计、writing-great-skills 元规范与词汇表、Grid 与 Matt 对照表
- **全局共享 primitive（4 个）** — `writing-great-skills`、`grilling`、`tdd`、`doc-architecture`
- **Git 工程工具（4 个）** — `git-guardrails`、`git-commit-guide`、`git-branch-plan`、`git-branch-lifecycle`
- **Engineering — Grid 脊椎内核（5 个）** — `grid`、`to-prd`、`to-issues`、`code-review`、`wayfinder`
- **Knowledge — Fabric 脊椎内核（7 个）** — `fabric`、`capture`、`classify`、`organize`、`distill`、`express`、`connect`
- **Writing — 写作体系（4 个）** — `writing-fragments`、`writing-beats`、`writing-shape`、`edit-article`
- **Project — 项目管理（5 个）** — `project-init`、`project-plan`、`project-review`、`project-links`、`project-archive`
- **项目热插拔（11 个）** — TDX（5 个）+ trading-assistant（6 个）

### Changed

- 从旧 `note-workflow`（171 行单体）拆解为 Fabric 编排器 + 6 knowledge skill + 5 project skill
- 从两份 325 行 `git-operations` 副本拆解为 4 个原子 git skill
- 16 个新建 skill 扩充为含 references/ 参考文件的完整体
- 9 个 README.md 按 Matt Pocock 格式重写（加粗摘要 + 描述 + 链接）