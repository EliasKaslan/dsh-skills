---
name: "vuln-scan-report-verification"
description: 漏洞扫描报告核实与修复落地对账：可达性、定级、漏报，以及对应哪个PR、是否真合入。适用于"这个高危真的吗 / 这些漏洞对应哪个PR / 真的修好了吗"。不适用：仅审文档扫描分数 → 用 `aidd-report-reader`。
whenToUse: "处理第三方漏洞扫描报告的基线、可达性、攻击输入和严重性复核时加载；模型看不到本节，触发以description为准。"
---

# 漏洞报告核验

## 何时调用

**触发**：这个高危是真的吗 / 行号对不对 / 注入能用吗 / 定级高不高 / 有没有漏报。

**转交**：仅审文档扫描分数见 [aidd-report-reader](../aidd-report-reader/SKILL.md)。

**前置**：恢复当前任务目标、输入与范围；缺少必需证据时如实标明。**后继**：交付可追溯结果与未覆盖项；编写或调整skill契约见 [dsh-skill-authoring](../dsh-skill-authoring/SKILL.md)。

固定报告原件、明确的代码SHA/依赖/部署配置、审查范围及可执行验证边界。报告只有日期时，把最近提交当候选而非已证明基线：提交时间、分支与实际部署可能不同。基线无法恢复则说明不确定性，分别审查历史候选与当前代码。

对每项还原source→验证/转换→sink→执行上下文：谁控制哪部分输入、是否跨信任/权限边界、调用与参数是否可达、现有防护实际生效、影响是否成立。grep只见定义不证明不可达，插件注册、反射、生成代码、CLI入口和外部库回调也可能调用；静态无法闭合时保持待验证。

CLI argv/本机环境变量可能来自不可信文件、CI配置或低权限用户，不能一概归为自伤。反之输入来自PR/网络也不自动高危，要看运行权限、secret暴露、交互与上游控制条件。追到具体主体和数据来源后，用任务约定的severity/CVSS版本评估；防护/攻击复杂度分别解释，避免“无hash+TLS开就低危”“TLS关就高危”的固定映射。

源码点名文件未变化不能证明漏洞未漂移：caller、验证层、依赖、构建/部署与权限也需重核。用可达性证据区分“存在危险代码”“可达缺陷”“PoC复现”“目标环境可利用”，注明未运行项。修复后同时回归攻击输入与合法功能，不接受仅改报错文本。

供应链下载核查TLS实际配置、CA/主机验证、不可变版本和制品hash。CMake需结合版本与作用域：3.31起CMAKE_TLS_VERIFY默认ON，旧版默认OFF，变量/环境/每调用参数还能覆盖。TLS验证和制品完整性目的不同；固定hash只适用于同一字节制品，不给不同分支URL一律填同一hash。参考 [CMake官方说明](https://cmake.org/cmake/help/latest/variable/CMAKE_TLS_VERIFY.html)。

在已授权源码范围内按同类sink/调用链扩展核查，记录覆盖范围，不能因抽查几处写“无漏报”。报告编号缺口可能是预留/删除/合并，先对交付manifest再判丢条目；等级前缀也以该报告命名约定为准。

报告逐项给：基线与漂移、可达路径、控制主体/前置条件、防护和剩余影响、证据等级、修复状态、未覆盖项。复现实验使用本地合成数据或授权隔离环境，不把审查扩展成对未知外部目标的利用测试。

来源：DSH vuln-scan-report-verification，2026-11-16静态审查并核对CMake一手文档；本轮没有扫描/攻击真实目标。

## 修复归属与落地核验：报告 → PR → master 三步对账

## 修复归属与落地核验：报告 → PR → master

核实完报告真伪之后，紧接着会被问"这条对应哪个 PR、到底修没修"。**不要用 PR 状态回答**——PR 合入 ≠ 你的改动落地，报告有 PR ≠ 已经修好。

### 三步对账（顺序不能反）

```powershell
# 1) 先看 master 实际代码：按符号 grep，不要按报告行号（扫描时点的行号会漂移）
git -C <repo> fetch origin master
git -C <repo> grep -n -I -E '<修复标记，如 subprocess\.run / URL_HASH / weights_only>' origin/master -- <报告给的主位置文件>

# 2) 再看是哪个提交带进来的
git -C <repo> log --since=<扫描日期> --format='%h %ad %s' --date=short origin/master -- <同一文件>

# 3) 最后才把提交对到 PR：列出候选 PR 并比对改动文件
GET /repos/<o>/<r>/pulls?state=all&per_page=100&page=N
GET /repos/<o>/<r>/pulls/<n>/files
```

判定口径：**master 上代码已变 = 已修**；只有 PR = 在途；两者都没有 = 未修无人接。

### 三个会让对账出错的坑（均实测）

1. **修复可能被折叠进不相关的 PR**。一条"收紧静态扫描排除规则"的 PR，因为收紧后会让某文件的告警现形，合入方直接把另一个 PR 里的命令注入修复一并提交了。→ 所以"这条洞有没有专门的 PR"是错问题，只能按 master 代码判。
2. **合入方常重写你的实现**。函数名、写法、甚至文件集合都可能变（本次同类改动被改成 `case` 校验、glob 排除、`getattr(torch, dtype)` 校验）。→ 核对时以上游 master 为准，别拿自己的分支当依据。
3. **同一批扫描的不同批次 ID 会撞车**。两批报告可能都有 `M-0006` 但指向完全不同的洞。→ 引用任何 ID 都必须带批次日期，否则会对错文件。

### 一条发现可能只被修了一半

报告标题里塞了两个问题时（例如"无完整性校验**且** glob 无序选取"），PR 很可能只解决其中一个。→ **读 `pulls/:n/files` 里的 patch，不要读 PR 标题**。同类信号：PR 描述只提 ID 不提子问题，通常就是部分覆盖。

### 重复 PR 的识别

同一条发现被两条 PR 同时认领时，别默认后一条更全。用无副作用的 `merge-tree` 判三方关系：

```powershell
git -C <repo> merge-tree --write-tree --name-only origin/master <branchA>   # 与主干是否冲突
git -C <repo> merge-tree --write-tree --name-only <branchA> <branchB>       # 两条 PR 之间是否冲突
```

`mergeable=false` 的那条通常**两头都冲突**：既与主干冲突、又与另一条冲突。此时只能留一条，另一条必须 rebase 或关闭——重复 PR 挂着会互相拖累门禁。

### 取 patch 的小坑

`pulls/:n/files` 返回的元素里，`patch` 字段**可能是 dict 而不是字符串**（视接口版本而定）。直接 `.split("\n")` 会抛 `AttributeError: 'dict' object has no attribute 'split'`；先判类型再取值。
