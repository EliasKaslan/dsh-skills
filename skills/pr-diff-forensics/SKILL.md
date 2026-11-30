---
name: pr-diff-forensics
description: 读 GitHub PR 全文改动：patch-diff 取 diff、head sha 锁文件、stub 依赖复算宣称数字
whenToUse: 需要拿到 PR 的完整 diff、按 head sha 取改后文件、或复算 PR 宣称的数字时。
---

# PR diff 取证工具链

# PR diff 取证工具链

## 何时调用

要逐条读懂一个 GitHub PR 的全部改动（而不是复述 body），或要核对 PR 里"枚举了 N 个张量 / 改了 N 个文件"这类数字是否成立。
只做交付流程 / CI 判读 → `github-pr-flow`；判断宣称有没有落盘证据的口径 → `external-repo-claim-audit`。本 skill 只放取数与复算的机械步骤。

## 取 diff：别打 github.com 的 .diff

用 `github.com/<o>/<r>/pull/<n>.diff` 会让 web_fetch 直接失败：

```
Error: cross-origin redirect to https://patch-diff.githubusercontent.com is not followed automatically; retry against that URL directly
```

改成直连：

```
https://patch-diff.githubusercontent.com/raw/<owner>/<repo>/pull/<n>.diff
```

## 取"改后"文件：用 head sha 锁死

## 取「改后」文件：先确认 head 真的变了，再用 sha 锁死

**坑**：PR 页面/API 的 `head.sha` 会滞后于刚推到 fork 的提交。只读一次 `/pulls/<n>` 就断言"PR 没更新"，会把已经改过的分支判成没改；照着旧 diff 重出一版，等于白做。

判定要三个端点交叉验证，且都带 cache-buster（`?ts=<epoch>`：GitHub 忽略未知参数，但代理会按 URL 缓存）：

```powershell
$ts=[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
$H=@{'User-Agent'='dsh';'Accept'='application/vnd.github+json';'Cache-Control'='no-cache'}
# 1) 分支指针 —— 最灵敏，push 后几乎立刻变
GET https://api.github.com/repos/<fork-owner>/<repo>/git/ref/heads/<branch>?ts=$ts   # → .object.sha
# 2) 仓库最近 push 时间 —— 判断"是不是刚刚推的"
GET https://api.github.com/repos/<fork-owner>/<repo>?ts=$ts                          # → .pushed_at
# 3) PR 本体 —— base 仓，取 head.sha / updated_at
GET https://api.github.com/repos/<base-owner>/<repo>/pulls/<n>?ts=$ts
```

三者指向同一个新 sha 才算数。1) 2) 已变、3) 仍是旧 sha，就过一会重查，别急着回"没更新"。

确认 sha 后取文件：`https://raw.githubusercontent.com/<fork>/<repo>/<head_sha>/<path>`，不要用 main（会漂）。顺带审计点：PR body 里的 "Tested revision" 若 ≠ head sha，说明 head 上有未被该次验证覆盖的提交。

下载到 scratch 目录后按行 grep（`[IO.File]::ReadAllLines($p,[Text.Encoding]::UTF8)` 配行号），只把命中行贴进上下文，比 web_fetch 整文件省一个数量级。

**要回答"这一版到底改了什么"**：把两个 sha 的同名文件各下一份，本地 `difflib.unified_diff` 出一份 v1→v2 diff。直接读新的 PR diff 会被大量未变上下文淹没；两版文件对拉，变化通常只剩几十行，且能区分"真实改动"与"文件被拆/被删"。

## 复算"宣称数字"：给重依赖造假模块

被测模块常 import 装不上的重依赖（torch / 训练 kernel）。只要目标函数是纯计算，就能把函数"借"出来跑：

```python
import sys, types
torch = types.ModuleType("torch"); nn = types.ModuleType("torch.nn")
class D:
    def __init__(self, *a, **k): pass
nn.Module = D; nn.Parameter = D; torch.nn = nn
for attr in ("Tensor", "dtype"): setattr(torch, attr, D)   # 缺一个就在 def 的注解求值处 AttributeError
sys.modules.update({"torch": torch, "torch.nn": nn, "regex": __import__("re")})
sys.path.insert(0, r"<模块所在目录>")   # 不是父目录
import target_module as m
print(len(list(m.enumerate_parameter_shapes(cfg))))
```

判据：复算 == 宣称 → 记"有落盘证据"，并给**分类算式**；不等 → 写清差异来源（早期 revision / 文件合并改名 / 漏一类张量 / 分支没走到），不要直接判造假。复算脚本留档，它本身就是复核材料。
