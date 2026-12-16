---
name: fanqie-novel-tracking
description: 番茄小说（fanqienovel.com）书籍连载数据取证：定位 bookId，取字数/章节/状态/更新时间，按目录时间戳统计更新频率与断更，查在读与榜位趋势，估算完结时间。
whenToUse: 用户问某本番茄小说的连载进度、更新频率、热度或何时完结时。
disable-model-invocation: true
warm-triggers: 番茄小说 连载 字数 更新频率 断更 完结 预估 fanqienovel bookId 在读 榜单
warm-reason: 低频：只在用户问某本番茄小说的连载进度或完结预估时用，与日常昇腾/DSH 任务无关。
---

# 番茄小说书籍连载数据取证

# 番茄小说书籍连载数据取证

## 何时调用

- 用户问某本番茄小说（fanqienovel.com）连载到多少字 / 多少章 / 更新频率 / 何时完结 / 热度走势。
- 需要判断"是否已完结"、统计断更、对比同类作品篇幅。
- 不适用：起点、创世等其它平台；需要正文内容时（正文有字体反爬，直接读会缺字）。

## 取数步骤

1. 定位 bookId：`web_search` 搜"书名 番茄小说"，或用 Playwright 打开 `https://www.fanqiehub.com/tag/<分类>` 后 evaluate 读 `onclick` 里的 book_id。搜索页本身是客户端渲染且会弹滑块，别硬刷。
2. 书籍页元数据：`https://fanqienovel.com/page/<bookId>`，HTML 里 `window.__INITIAL_STATE__.page` 含 `bookName / author / wordNumber / chapterTotal / creationStatus / readCount / lastPublishTime`。
3. 章节目录与发布时间：`https://fanqienovel.com/api/reader/directory/detail?bookId=<bookId>`，取 `data.chapterListWithVolume[0]`，按 `firstPassTime` 聚合日 / 月即得更新频率与断更。
4. 单章字数：`https://fanqienovel.com/reader/<itemId>` 页面上的"本章字数"。
5. 在读与榜位：`https://www.fanqiehub.com/api/book/trend?book_id=<bookId>`（近 30 天 `history`）；更长历史用 GitHub `sta5901/FanqieAllRankTracker` 的 `data/fanqie_male_read_ranks_<YYYYMMDD>.json`。

```powershell
# Windows PowerShell 5.1；每页之间 sleep 300-500 ms，失败即跳过
$ua='Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36'
$id='<bookId>'
function Get-Text($u,$ref){ $w=Invoke-WebRequest $u -UseBasicParsing -Headers @{'User-Agent'=$ua;'Referer'=$ref}; [Text.Encoding]::UTF8.GetString($w.RawContentStream.ToArray()) }
$p=Get-Text "https://fanqienovel.com/page/$id" "https://fanqienovel.com/"
foreach($k in 'bookName','author','wordNumber','chapterTotal','creationStatus','readCount','lastPublishTime'){ "{0} = {1}" -f $k,[regex]::Match($p,'"'+$k+'"\s*:\s*"?([^",}]+)').Groups[1].Value }
$j=(Get-Text "https://fanqienovel.com/api/reader/directory/detail?bookId=$id" "https://fanqienovel.com/page/$id")|ConvertFrom-Json
$ch=$j.data.chapterListWithVolume[0]          # 本身就是章节数组
$rows=$ch | ForEach-Object { [pscustomobject]@{o=[int]$_.realChapterOrder; ts=[int64]$_.firstPassTime} }
$now=[DateTimeOffset]::FromUnixTimeSeconds([int64]([int64]$j.now/1000)).ToOffset([TimeSpan]::FromHours(8))   # now 是毫秒
foreach($d in 7,30,90,365){ $n=@($rows | Where-Object {$_.ts -ge $now.AddDays(-$d).ToUnixTimeSeconds()}).Count; "last{0}d = {1} 章 ({2:N2}/天)" -f $d,$n,($n/$d) }
```

## 坑

- `chapterListWithVolume[0]` 是章节数组本身（外层是长度 1 的数组）；按 `.chapterList` 解只得到 1 条、键名变成 0..N。
- `__INITIAL_STATE__` 后面同一 `<script>` 里跟着 IIFE 收尾 `)()`，简单截到 `</script>` 会报「无效的 JSON 基元: } )()。」→ 逐字符花括号配平，或直接用正则抓字段。
- 目录接口的 `now` 是**毫秒**，直接喂 `[DateTimeOffset]::FromUnixTimeSeconds` 会报「有效值介于 -62135596800 和 253402300799 之间」→ 先除 1000。
- `$w.Content` 中文乱码（响应头无 charset）→ 一律 `[Text.Encoding]::UTF8.GetString($w.RawContentStream.ToArray())`。
- `/api/reader/full?itemId=` 返回 **HTTP 200 + 0 字节**；App 接口 `novel.snssdk.com` 返回 `{"code":1101001,"message":"参数错误"}` → 拿不到正文和作者留言，别再试。
- 网页版章节页**没有**"作者有话说"区；`https://fanqienovel.com/author/<id>` 是 404，正确地址 `/author-page/<id>`；`m.fanqienovel.com` 504。
- 判完结看 `creationStatus`（1=连载中，0=已完结）或页面 `info-label-yellow` 文案；`status` 字段连载书全是 1，判不出。
- 镜像站字数不可信（同一本书出现过 579 万 / 6825 万 / 110 万三种），标题里的"完结篇 / 大结局"是 SEO 堆词；只认官网 `wordNumber`。
- 本机代理下 Python `requests` 报 `SSLError: CERTIFICATE_VERIFY_FAILED ... self-signed certificate in certificate chain` → 改用 PowerShell `Invoke-WebRequest`。
- 榜单快照的 `reads` 与书页 `readCount` 差一天，引用时注明快照日期。

## 判据：估计"还要多久完结"

- 换算：剩余字数 ÷（章/天 × 单章字数 × 30）= 月数。先算实测节奏，再按目标总字数出区间。
- 先找作者公开表态（书籍页公告、作者主页、章节留言）；找不到就明确说是外推，不要把读者猜测当作者说法。
- 收尾信号：章节标题出现 完结 / 完本 / 大结局 / 感言 / 番外；更新从 2 章/天降到 1 章/天或连续断更；页面标签变"已完结"。
- 同类参照：同一分类阅读榜里已完结作品的最终字数分布（从榜单快照取 Top30，再逐本抓书页 `wordNumber` + `creationStatus`）。注意样本里的"已完结"多是中短篇，超长连载书的终点没有先例，结论要给区间而不是单点。
