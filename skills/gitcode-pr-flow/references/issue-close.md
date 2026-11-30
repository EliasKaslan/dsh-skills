# GitCode issue 批量核查与关闭

## 触发
用户说「我提的 issue，解决了的关掉」「这批 issue 还能关几个」。默认只动 `state=open` 且 `user.login` 是自己的 issue。

## 取数：一次批量，别轮询
```python
GET /repos/{o}/{r}/issues?state=all&per_page=100&page=N      # 本地按 user.login 过滤
GET /repos/{o}/{r}/issues/{n}/comments?per_page=100            # 单 issue 评论
GET /repos/{o}/{r}/pulls?state=all&per_page=100&page=N         # 全部 PR，含 merged/closed
```
- 列表里 `body` 就是模板全文；`comments` 是计数；`state`(open/closed) 与 `issue_state`(TODO/DOING/DONE) 是两套状态。
- 反查「哪个 PR 修它」：扫 PR 的 title+body 里的 `#<n>`，比逐个 issue 读评论快得多。
- `merged_at` 为空且 `state=closed` 的 PR = 被关掉、未合入，**不能算已修**。
- 429 按平台公共额度计、小时窗口；带 Bearer + 一次批量取完。

## 判定：只看 master 现状，不看 PR 是否合入
1. 开 detached worktree，别动日常 clone：
```bash
SHA=$(git -C <clone> fetch origin master -q && git -C <clone> rev-parse origin/master)
git -C <clone> worktree add <tmp>/verify_master --detach $SHA
```
2. 拿 issue body 的**每一条诉求**去仓库里找 `路径:行号` 对照，逐项 FIXED / PARTIAL / NOT FIXED。
3. 三条硬规矩：
   - PR 合入 ≠ issue 解决：issue 可能创建在所谓修复 PR 之后，缺陷还在（实测踩到）。
   - PARTIAL（三诉求只修一条、只改中文文档没改英文）不关，把已修部分写进评论。
   - 精度/编译类没实机复跑就得写「未在本轮实机验证」，并标明证据强度（PR 自报 / 复跑）。
4. 顺手记下 issue 里点名但仍残留的项（行号错、漏声明的文件清单），这些是下次回复的抓手。

## 关闭动作
```python
PATCH https://gitcode.com/api/v5/repos/{o}/{r}/issues/{n}
{"state": "close"}          # 只能是 close / reopen
```
错误原文（两条都试过，别再绕）：
- `{"state":"closed"}` → `400 {"error_code":400,"error_message":"'state_event': input must in [reopen, close]"}`（它把 state 映射到 state_event 校验）
- `{"state_event":"close"}` → `400 ... "state_event ... are missing, at least one parameter must be provided"`（JSON 与 x-www-form-urlencoded 结果一样）
回读三件套：`state=closed`、`finished_at` 非空、`issue_state=DONE`。

## 关之前先评论
`POST /issues/{n}/comments` `{body}` 写清：由哪个 PR/commit 修、改了什么、验证数字（改前/改后）、仍留下的缺口（如被 skip 的 UT），再 PATCH 关闭。
