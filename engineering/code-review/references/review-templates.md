# 双轴审查模板与 Sub-Agent 分派示例

## Standards 审查模板

```markdown
# Standards 审查报告

审查范围: Task-2: 编写 Cleaner（ETF 字段映射 + 数据清洗）
审查日期: 2026-07-15

## 加载的审查 Skill
- 项目自建审查 skill（如涉金融计算、API 契约）

## 检查项

### 代码规范
| 文件 | 行号 | 问题 | 严重度 | 证据等级 |
|------|------|------|--------|---------|
| cleaners/etf_cleaner.py | 23 | 变量名 `x` 无意义 | minor | 已读代码确认 |
| cleaners/etf_cleaner.py | 45 | 重复的类型转换逻辑未提取 | medium | 已读代码确认 |

### 命名
| 文件 | 行号 | 问题 |
|------|------|------|
| fetchers/etf_fetcher.py | 12 | `get_data()` 过于笼统，建议 `fetch_etf_basic()` |

### 类型安全
| 文件 | 行号 | 问题 |
|------|------|------|
| cleaners/etf_cleaner.py | 31 | 函数缺少返回类型标注 |

### 安全/金额（如适用）
未发现违规。

## 总体评估
- 可合并 ✔
- 3 个问题：2 minor + 1 medium，不阻塞合并
```

## Spec 审查模板

```markdown
# Spec 审查报告

审查范围: Task-2: 编写 Cleaner（ETF 字段映射 + 数据清洗）
对照 PRD: PRD-S1-F1-etf-basic-fetcher.md Seam 2

## Seam 逐项验证

| Seam | 验证结果 | 证据 | 证据等级 |
|------|---------|------|---------|
| Cleaner 将原始字段映射为数据库列 | ✅ 通过 | `field_maps.py` 中注册了 `etf_basic` 字段分组，13 个字段均已映射 | 已读代码确认 |
| 空值处理符合约定 | ✅ 通过 | 规模字段 NULL → Decimal("0.00") | 已读代码确认 |
| 输出结构与 schema 一致 | ⚠️ 待确认 | schema 中多了 `management_fee` 列但 Cleaner 未映射——需补充或去掉 schema 列 | 已读代码确认 |

## 遗漏检查

- 原始 PRD 中提到"跟踪指数信息"，但 Cleaner 未处理 `track_index_code` 字段映射（已读代码确认）
- Task-1 的 Schema 中有 `management_fee` 列但 Task-2 未处理（已读代码确认）

## 总体评估
- ⚠️ 需修改：1 个遗漏（`management_fee`）+ 1 个缺失（`track_index_code`）
```

## Sub-Agent 分派

### 在 OpenCode 中的实现

OpenCode 的 sub-agent 后台执行，**跑完各自投递一条结果**，先后顺序不可预知——Spec 轴常常先返回。因此分派的关键不是「并行」，而是**收齐闸门**。

```
Grid 编码阶段 → 任务完成 → 启动 code-review

并行启动两个 sub-agent（同一轮内发起）：

Sub-agent 1（Standards 审查）:
  上下文: 当前任务涉及的全部文件 + 项目审查 skill（若项目声明了）
  指令: 按 Standards 审查模板产出报告；首行固定写 `# Standards 审查报告`；只读

Sub-agent 2（Spec 审查）:
  上下文: 当前任务涉及的全部文件 + 对应 PRD 的 seam 描述
  指令: 按 Spec 审查模板逐一验证每个 seam；首行固定写 `# Spec 审查报告`；只读

→ 收到一份：记录「已收 <轴>」，回一行状态，锁住修改动作（不核实、不改码、不给方案）
  ↳ 消息不含交卷标记 → 视为该轴中途 idle，继续等
→ 两份交卷标记齐备 → 主 agent 逐条核实（打开代码、看调用方与测试、能复现就复现）
  → 标注证据等级，丢弃推测项 → 产出合并修改清单（按文件归并）
  → 展示给用户（不合并、不重排）→ 用户决策
  → 需修改：按清单一次改完 → 改动区域增量复核 → 写 ADR
```

### 为什么必须等两轴交齐

| 提前动手的后果 | 说明 |
|---|---|
| ADR 结论失真 | 「Standards: 通过」针对的是旧代码，最终合并的版本另一轴从未看过 |
| 行号漂移 | 两轴都用 `文件:行号` 定位，先改一轮后另一轴证据全部对不上 |
| 重复返工 | Spec 要补字段、Standards 要重构同一段映射，分开改就要改两遍 |
| 错误地基 | Standards 轴管类型安全与金额计算，地基有问题时先补功能等于在错的基础上盖楼 |

## 审查产出物

审查通过后写入 ADR（必须记录被审的代码版本）：

```markdown
# ADR: Task-2 etf-cleaner 审查

- 审查日期: 2026-07-15
- 被审代码: a1b2c3d
- Standards: 通过（3 个 minor，不阻塞）
- Spec: 需修改（management_fee 映射缺失）
- 核实: 保留 5 条（已复现 1 / 已读代码 4），丢弃推测 2 条
- 决议: 补全 management_fee 映射后合并
```

单轴降级时如实标注缺轴，不得默认通过：

```markdown
- Standards: 未审查（子 agent 两次未交卷，用户选择降级）
```
