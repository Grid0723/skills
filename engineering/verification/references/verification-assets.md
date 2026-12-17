# 验证资产模板与脚本骨架

## 一、功能地图

固定路径：`docs/08-Testing/功能地图.md`

```markdown
# 功能地图

> 用途：让 agent 用一条命令证明改动有效。冒烟项 ≤10 条。
> 驱动脚本：`scripts/verify.ps1`（按项目技术栈替换）

## 核心路径（冒烟）

| 功能 | 触达方式 | 前置数据 | 期望结果 |
|---|---|---|---|
| 应用启动 | `pnpm dev` → 访问 `http://localhost:3000` | 无 | 返回 200，首页含「登录」 |
| 用户登录 | `curl -X POST /api/login -d '{"u":"demo","p":"demo"}'` | seed 用户 demo | 200 + token 字段 |
| 创建订单 | `curl -X POST /api/orders -H "Authorization: Bearer $TOKEN" -d '{...}'` | 已登录 | 201 + orderId，库中可查 |
| 订单列表 | `curl /api/orders -H "Authorization: Bearer $TOKEN"` | 已有 1 条订单 | 200 + 数组长度 ≥1 |

## 按需路径

| 功能 | 触达方式 | 说明 |
|---|---|---|
| 导出 CSV | `curl /api/orders/export` | 数据量大时手动验证 |

## 环境前提

- 端口、数据库、种子数据的准备命令
- 不可用依赖的降级方式（见下）
```

规则：

- 「触达方式」必须可复制执行，不写「打开页面点一下」
- 「前置数据」写清如何准备（seed 命令 / fixture 路径）
- 失败项要能对应到功能名，驱动脚本的输出必须带功能名

## 二、一键驱动脚本

默认路径 `scripts/verify.<ext>`，与项目技术栈一致；不要引入新运行时。

### Node / TypeScript（`scripts/verify.mjs`）

```js
// 一键验证：按功能地图顺序跑冒烟项，任一失败即非零退出。
// 用法：node scripts/verify.mjs [--offline] [--allow-skip]
import { spawnSync } from "node:child_process";

const offline = process.argv.includes("--offline");
const allowSkip = process.argv.includes("--allow-skip");
const results = [];

// 每个冒烟项：name + 执行函数；函数返回跳过原因字符串表示 skip，不计入通过
async function check(name, fn) {
  try {
    const skipReason = await fn();
    if (skipReason) {
      results.push({ name, skipped: true });
      console.log(`[SKIP] ${name}：${skipReason}`);
      return;
    }
    results.push({ name, ok: true });
    console.log(`[PASS] ${name}`);
  } catch (err) {
    results.push({ name, ok: false, error: err.message });
    console.error(`[FAIL] ${name}: ${err.message}`);
  }
}

await check("应用启动", async () => {
  const res = await fetch("http://localhost:3000");
  if (res.status !== 200) throw new Error(`HTTP ${res.status}`);
});

await check("用户登录", async () => {
  if (offline) return "--offline";
  const res = await fetch("http://localhost:3000/api/login", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ u: "demo", p: "demo" }),
  });
  if (res.status !== 200) throw new Error(`HTTP ${res.status}`);
});

const passed = results.filter((r) => r.ok);
const skipped = results.filter((r) => r.skipped);
const failed = results.filter((r) => !r.ok && !r.skipped);
console.log(`\n${passed.length}/${results.length} 通过（跳过 ${skipped.length}）`);
// 失败优先；skip 默认非零，只有显式 --allow-skip 才放行
if (failed.length > 0) process.exit(1);
process.exit(skipped.length > 0 && !allowSkip ? 2 : 0);
```

### Python（`scripts/verify.py`）

```python
"""一键验证：按功能地图顺序跑冒烟项，任一失败即非零退出。

用法：python scripts/verify.py [--offline] [--allow-skip]
"""
import sys

import httpx

OFFLINE = "--offline" in sys.argv
ALLOW_SKIP = "--allow-skip" in sys.argv
RESULTS = []


def check(name):
    """装饰器：记录单个冒烟项的结果，失败不中断后续项。"""
    def wrap(fn):
        try:
            skip_reason = fn()
            if skip_reason:
                RESULTS.append((name, "skipped", skip_reason))
                print(f"[SKIP] {name}：{skip_reason}")
            else:
                RESULTS.append((name, "passed", ""))
                print(f"[PASS] {name}")
        except Exception as exc:  # noqa: BLE001 - 验证脚本需要收集所有失败
            RESULTS.append((name, "failed", str(exc)))
            print(f"[FAIL] {name}: {exc}")
        return fn
    return wrap


@check("应用启动")
def app_up():
    res = httpx.get("http://localhost:3000", timeout=5)
    assert res.status_code == 200, f"HTTP {res.status_code}"


@check("用户登录")
def login():
    if OFFLINE:
        return "--offline"
    res = httpx.post(
        "http://localhost:3000/api/login",
        json={"u": "demo", "p": "demo"},
        timeout=5,
    )
    assert res.status_code == 200, f"HTTP {res.status_code}"


passed = [name for name, status, _ in RESULTS if status == "passed"]
skipped = [name for name, status, _ in RESULTS if status == "skipped"]
failed = [name for name, status, _ in RESULTS if status == "failed"]
print(f"\n{len(passed)}/{len(RESULTS)} 通过（跳过 {len(skipped)}）")
if failed:
    sys.exit(1)
sys.exit(2 if skipped and not ALLOW_SKIP else 0)
```

### PowerShell（`scripts/verify.ps1`）

```powershell
# 一键验证：按功能地图顺序跑冒烟项，任一失败即非零退出。
# 用法：pwsh -File scripts/verify.ps1 [-Offline] [-AllowSkip]
param([switch]$Offline, [switch]$AllowSkip)

$ErrorActionPreference = "Stop"
$results = @()

function Test-Step {
    param([string]$Name, [scriptblock]$Action)
    try {
        # 返回非空字符串表示 skip 原因；skip 不计入通过
        $reason = & $Action
        if ($reason) {
            $script:results += @{ Name = $Name; Status = "skipped"; Reason = $reason }
            Write-Host "[SKIP] $Name：$reason"
        } else {
            $script:results += @{ Name = $Name; Status = "passed" }
            Write-Host "[PASS] $Name"
        }
    } catch {
        $script:results += @{ Name = $Name; Status = "failed"; Reason = $_.Exception.Message }
        Write-Host "[FAIL] $Name : $($_.Exception.Message)"
    }
}

Test-Step "应用启动" {
    $res = Invoke-WebRequest -Uri "http://localhost:3000" -UseBasicParsing
    if ($res.StatusCode -ne 200) { throw "HTTP $($res.StatusCode)" }
}

Test-Step "用户登录" {
    if ($Offline) { return "--offline" }
    $body = @{ u = "demo"; p = "demo" } | ConvertTo-Json
    $res = Invoke-RestMethod -Uri "http://localhost:3000/api/login" -Method Post -Body $body -ContentType "application/json"
    if (-not $res.token) { throw "响应缺少 token" }
}

$passed = @($results | Where-Object { $_.Status -eq "passed" })
$skipped = @($results | Where-Object { $_.Status -eq "skipped" })
$failed = @($results | Where-Object { $_.Status -eq "failed" })
Write-Host "`n$($passed.Count)/$($results.Count) 通过（跳过 $($skipped.Count)）"
if ($failed.Count -gt 0) { exit 1 }
if ($skipped.Count -gt 0 -and -not $AllowSkip) { exit 2 }
exit 0
```

## 三、退出码与输出约定

| 约定 | 要求 |
|---|---|
| 成功 | 退出码 0，打印 `N/N 通过` |
| 失败 | 退出码非 0，每个失败项打印 `[FAIL] <功能名>: <原因>` |
| 跳过 | 打印 `[SKIP] <功能名>：<原因>`，不计入通过；默认退出码非 0，只有显式 `--allow-skip`（PowerShell `-AllowSkip`）才返回 0，避免"静默绿" |
| 日志 | 输出到 stdout/stderr，便于 agent 截取证据片段 |

## 四、CI 接入

```yaml
# .github/workflows/verify.yml（示例）
- run: |
    <启动依赖：数据库/容器>
    <准备种子数据>
    <启动应用并等待端口就绪>
    <运行 scripts/verify.*>
```

CI 与本地共用同一个脚本，不写第二套冒烟逻辑。

## 五、降级与纯库项目

**外部依赖不可用**：

- 支持 `--offline`：跳过依赖外网的项，逐条打印 `[SKIP]` 与原因，skip 不计入通过
- skip 默认使退出码非 0，只有显式 `--allow-skip`（PowerShell `-AllowSkip`）才返回 0
- 不允许把失败改写为跳过；跳过必须显式声明

**纯库项目（无服务入口）**：

```python
# scripts/verify.py —— 通过公共 API 跑一个最小端到端示例
from mylib import Client

def check_roundtrip():
    client = Client()
    client.put("k", "v")
    assert client.get("k") == "v"

check_roundtrip()
```

功能地图的「触达方式」写示例命令（如 `python examples/roundtrip.py`），期望结果写可判断的输出。

## 六、本地 CLI + 数据库项目骨架（Python）

三条硬约束：tmp 隔离、`--only` 单跑、skip 可见（原因 + 默认非 0 / `--allow-skip`）。骨架要点：

```python
import argparse
import contextlib
import os
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

SKIP_REASONS = {"ASR": "需要 GPU 与本地模型", "LLM": "需要外部 API 凭证"}
CHECKS = {"建库": check_db_init, "入队": check_enqueue, "提取": check_extract}
ALL_CHECKS = (*CHECKS, *SKIP_REASONS)


class TmpEnv:
    """每个检查一份独立 tmp 配置 / DB / vault，teardown 时清理。"""

    def __init__(self) -> None:
        self.root = Path(tempfile.mkdtemp(prefix="verify-"))
        self.config = self.root / "iotower.toml"
        self.db = self.root / "data" / "iotower.db"
        self._write_config()  # 所有路径都写 tmp 绝对路径，绝不指向真实 data/

    def run(self, *args: str) -> subprocess.CompletedProcess[str]:
        env = {k: v for k, v in os.environ.items() if not k.upper().startswith("IOTOWER_")}
        return subprocess.run(
            [sys.executable, "-m", "iotower", *args],
            cwd=self.root, env=env, text=True, capture_output=True,
        )

    def cleanup(self) -> None:
        with contextlib.suppress(Exception):
            self.run("daemon", "stop")  # 中途失败也先停 tmp 实例
        shutil.rmtree(self.root, ignore_errors=True)


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("--only", metavar="功能名")
    parser.add_argument("--allow-skip", action="store_true")
    args = parser.parse_args(argv)
    if args.only is not None and args.only not in ALL_CHECKS:
        print("可用功能名：" + " / ".join(ALL_CHECKS), file=sys.stderr)
        return 2
    selected = (args.only,) if args.only else ALL_CHECKS
    skipped = []
    for name in selected:
        if name in SKIP_REASONS:
            print(f"[SKIP] {name}：{SKIP_REASONS[name]}")
            skipped.append(name)
            continue
        env = TmpEnv()
        try:
            CHECKS[name](env)
            print(f"[PASS] {name}")
        except Exception as exc:  # noqa: BLE001
            print(f"[FAIL] {name}：{exc}")
            return 1
        finally:
            env.cleanup()
    if skipped and not args.allow_skip:
        return 2
    return 0
```

功能地图每条另补「失败定位」与「skip 条件」两列；真实项目脚本可直接参考 IOTower 的 `scripts/verify.py`（8 条核心路径 + TUI + 4 项 skip）。

## 七、验收清单模式（降级）

纯 UI / 强外部依赖项目允许只建 `docs/08-Testing/切片验收.md`（操作步骤 + 期望），但文件头必须标注：

```text
验收模式：人工清单（无退出码，不能进 CI）
```

有可执行驱动脚本之前，不得把验收清单声称为自动验证资产。

## 八、与 implement 的接入

```text
implement 单任务：
  tdd 绿 → 检查 docs/08-Testing/功能地图.md 是否存在
    → 存在：运行 scripts/verify.*，输出作为「已复现」证据
    → 不存在：记录「未建立验证资产」，提示可运行 verification
  → code-review → commit
```

证据示例（写进 Task 收尾或实现日志）：

```text
验证：node scripts/verify.mjs
结果：4/4 通过（exit 0）
失败项：无
```
