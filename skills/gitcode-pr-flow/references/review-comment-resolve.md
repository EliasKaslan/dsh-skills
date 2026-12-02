# 评审线程：回复与「已解决」的正确端点（GitCode 实测）

目标：对一条 `comment_type=diff_comment` 的意见**在线程内回复**并置为已解决。两者都能走 v5 API。

## 先拿 discussion_id

`GET /repos/{o}/{r}/pulls/{n}/comments?per_page=100` 返回的每条 diff_comment 里有 `discussion_id`（48 位 hex）。下面两个端点都用它，不用 comment `id`。

## 能用的两个端点

| 动作 | 方法与路径 | body | 结果 |
| --- | --- | --- | --- |
| 线程回复 | `POST /repos/{o}/{r}/pulls/{n}/discussions/{discussion_id}/comments` | `{"body": "…"}` | 201，`reply[]` 立刻 +1 |
| 置为已解决 | `PUT /repos/{o}/{r}/pulls/{n}/comments/{discussion_id}` | `{"resolved": true}` | 200，`resolved` → true |

均需 `Authorization: Bearer <token>`（`git credential fill` 取，host=gitcode.com）。

## 试过但失败的形状（别重复）

| 方法 | 路径 | 结果 |
| --- | --- | --- |
| PUT/POST | `/pulls/{n}/comments/{comment_id}/resolve` | 404 |
| PUT/POST | `/pulls/{n}/comments/{comment_id}/resolved` | 404 |
| PATCH | `/pulls/comments/{comment_id}` `{resolved:true}` | 400，合法字段无 `resolved` |
| PUT/PATCH | `/pulls/{n}/discussions/{did}` | 404 |
| PUT/POST | `/pulls/{n}/discussions/{did}/resolve` | 404 |
| POST | `/pulls/{n}/comments` `{"body":…, "reply_id": <comment_id>}` | 201，但落成普通 PR 评论，`reply[]` 不增（偶有延迟后才归位，不可依赖） |

结论：404/405 大多数是**把 discussion_id 写成了 comment id**，或给路径加了 `/resolved`。

## 网页端（仅作备选）

匿名 Playwright 打开 `https://gitcode.com/{o}/{r}/pulls/{n}/files`：`web-api.gitcode.com/uc/api/v1/user/account-sessions` 返 401，右上角是「登录/注册」，搜「解决」无匹配 —— 无登录态点不了。API 能搞定就不要走这条路。

## 验证闭环

改完重新 `GET /pulls/{n}/comments?per_page=100`：目标条目的 `reply[]` 有内容、`resolved` 为 true、且 `resolved_by` 是预期账号。只看到新回复但 `resolved` 仍 false，说明只做了一半。
