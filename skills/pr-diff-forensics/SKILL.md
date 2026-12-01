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

## 取 diff：别打 github.com 的 .diff

`github.com/<o>/<r>/pull/<n>.diff` 会被 web_fetch 拦下（cross-origin redirect 到 patch-diff 域），原报错：

```
Error: cross-origin redirect to https://patch-diff.githubusercontent.com is not followed automatically; retry against that URL directly
```

直连：

```
https://patch-diff.githubusercontent.com/raw/<owner>/<repo>/pull/<n>.diff
```

但 patch-diff 会间歇性 **503**（连续重试数次仍失败）。这时改用 GitHub API 的 diff media type，一次拿到完整 unified diff，比逐文件 `pulls/<n>/files` 更省：

```powershell
$ts=[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
$H=@{'User-Agent'='dsh';'Accept'='application/vnd.github.v3.diff';'Cache-Control'='no-cache'}
$r=Invoke-WebRequest -Uri "https://api.github.com/repos/<owner>/<repo>/pulls/<n>?ts=$ts" -Headers $H -UseBasicParsing -TimeoutSec 60
[Text.Encoding]::UTF8.GetString($r.RawContentStream.ToArray())    # 内容就是 diff
```

两个端点给的是同一份 diff；API 侧有速率限制，但不受 patch-diff 的 CDN 故障影响。写进文件时用 `[IO.File]::WriteAllText(..., UTF8Encoding($false))`，避免 BOM 影响后续解析。

## 取"改后"文件：用 head sha 锁死

## 取「改后」文件：先确认 head 真的变了，再用 sha 锁死

**坑**：PR 页面/API 的 `head.sha` 会滞后于刚推到 fork 的提交。只读一次就断言"PR 没更新"，会把已改过的分支判成没改。三个端点都带 cache-buster（`?ts=<epoch>`；GitHub 忽略未知参数，代理会按 URL 缓存）交叉验证，指向同一新 sha 才算数：

```powershell
$ts=[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
# 1) 分支指针（push 后几乎立刻变）→ .object.sha
GET https://api.github.com/repos/<fork-owner>/<repo>/git/ref/heads/<branch>?ts=$ts
# 2) 仓库 pushed_at —— 判断"是不是刚推的"
GET https://api.github.com/repos/<fork-owner>/<repo>?ts=$ts
# 3) PR 本体（base 仓）→ head.sha / updated_at
GET https://api.github.com/repos/<base-owner>/<repo>/pulls/<n>?ts=$ts
```

1)2) 已变、3) 仍旧 sha → 过一会重查，别急着回"没更新"。取文件用 `raw.githubusercontent.com/<fork>/<repo>/<head_sha>/<path>`，不要用 main（会漂）。body 里 "Tested revision" ≠ head sha → head 上有该次验证未覆盖的提交。下到 scratch 后按行 grep 只贴命中行；要回答"这一版改了什么"，两版同名文件本地 `difflib.unified_diff`，比读 PR diff 省一个数量级。

**仓在 gitcode 时**：`gitcode.com/<owner>/<repo>/blob/<sha>/<path>` 与 `.../raw/<sha>/<path>` 浏览器能看，程序取只回 HTML 外壳（200，上百 KB 或几 KB）。真源码只在 raw 子域：

```python
# 主力：https://raw.gitcode.com/<owner>/<repo>/raw/<sha>/<path>
# 备用：https://api.gitcode.com/api/v4/projects/<owner>%2F<repo>/repository/files/<urlenc-path>/raw?ref=<sha>
import urllib.request, urllib.parse
url = f"https://raw.gitcode.com/{o}/{r}/raw/{sha}/{urllib.parse.quote(path)}"
req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0", "Referer": "https://gitcode.com/"})
src = urllib.request.urlopen(req, timeout=60).read().decode("utf-8", "replace")
```

- 判成功别用体积：HTML 外壳也回 200 且可能很大。落盘前 grep `# SPDX` / `def ` 等源码特征。
- `csrc/**/*.cpp` 在 raw 子域稳定 **403**、body `暂不支持预览`、响应头 `Server: elb` + `HWWAFSESTIME` → 是 WAF 预览拦截**不是权限**，换上面的 API 通道即 200。
- 连发十几个请求后大量 **403** 是限流不是权限：带 `Referer`、每请求间隔约 2s、按轮退避后可全部取回。
- 某路径 404 时先换仓再判"不存在"：同一功能文件可能只存在于训练仓或推理仓中的一个。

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

## Rebase 之后：分清"本 PR 改的"和"main 走到的"

## Rebase 之后：分清"本 PR 改的"和"main 走到的"

**触发**：PR 被 rebase / 解冲突后要重新 review，或用户问"这次刷新改了哪些地方"。

直接比对两版的**文件内容**会被 main 的进展淹没——一个文件可能凭空多出几百行，全是依赖分支带进来的，与本 PR 无关。判据是 PR diff 里的**每文件 +/− 计数**：

```powershell
$cur=$null;$a=0;$del=0
foreach($line in ($diff -split "`n")){
  if($line -match '^diff --git a/(\S+)'){
    if($cur){ "{0,-70} +{1}/-{2}" -f $cur,$a,$del }; $cur=$Matches[1]; $a=0; $del=0
  } elseif($line -match '^\+' -and $line -notmatch '^\+\+\+'){ $a++ }
  elseif($line -match '^-' -and $line -notmatch '^---'){ $del++ }
}
if($cur){ "{0,-70} +{1}/-{2}" -f $cur,$a,$del }
```

- 某文件 +/− 与上一版**相同** → 本 PR 对该文件的贡献没变，文件变大只是 base 前进；行号整体漂移，别把漂移当改动。
- 某文件 +/− 变了 → 才需要逐 hunk 看，且先确认变的是"新增内容"还是"冲突解决残留"。

再顺手查两类 rebase 残留：

1. **连续重复行**（解冲突时两侧都保留）：逐行比 `lines[i] == lines[i-1]` 且非空行。典型产物是同一句赋值写两遍，无害但应清掉。
2. **被签名的 hunk**：新 base 给同名方法加了参数/类型注解时，确认 PR 的 hunk 仍是最小改动，而不是把整段重写。

同时核对三处状态：`mergeable`、`merge-conflicts` 标签是否仍在、commit 数是否被 rebase 改写（历史重排后 commit 数会变），以及 PR body 首行是否改成 "Rebased on main <sha>"。
