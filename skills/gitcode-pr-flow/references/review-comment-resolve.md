# 评审线程「已解决」的 API 可达性（GitCode 实测）

目标：把一条 `comment_type=diff_comment`、`resolved=false` 的评审意见标记为已解决。结论：**API 没有这个能力，只能在网页点**。

## 试过的端点（全部失败）

| 方法 | 路径 | 结果 |
| --- | --- | --- |
| PUT | `/repos/{o}/{r}/pulls/comments/{id}` | 405 `METHOD_NOT_ALLOWED` |
| PATCH | `/repos/{o}/{r}/pulls/comments/{id}` body `{resolved:true}` | 400，提示允许字段里无 `resolved` |
| PUT | `/repos/{o}/{r}/pulls/comments/{id}/resolved` | 404 |
| PUT | `/repos/{o}/{r}/pulls/{n}/comments/{id}/resolved` | 404 |
| POST | `/repos/{o}/{r}/pulls/comments/{id}/resolve` | 404 |
| POST | `/repos/{o}/{r}/pulls/{n}/comments/{id}/resolve` | 404 |
| PUT | `/repos/{o}/{r}/pulls/discussions/{discussion_id}/resolve` | 404 |
| PUT/POST | `/repos/{o}/{r}/pulls/{n}/discussions/{discussion_id}/resolve` | 404 |
| PUT | `/repos/{o}/{r}/pulls/{n}/discussions/{discussion_id}` | 404 `discussion not found.` |

`PATCH /pulls/comments/{id}` 的合法字段（服务端 400 里列出）：`body, severity, assignee_id, review_categories, review_modules, issue_id, issue_body, proposer_id`。

## 回复这件事

`POST /repos/{o}/{r}/pulls/{n}/comments` 带 `{"body": ..., "reply_id": <comment_id>}` 返回 201，但原评论的 `reply[]` 仍为 `0`（落库为普通 PR 评论）——想要线程内回复只能走网页。

## 所以

1. 修完代码：改文件、提交、推送、评论 `compile` 触发门禁；
2. 在 PR 评论里写清楚「改了什么、commit 号」；
3. 线程的「已解决」交给有网页会话的人点（微信/短信/密码/华为/OAuth 均为交互登录，密码框通常也不会自动填充）。

判断一条意见是否“已经闭环”，靠当前 head 的文本 + 回复内容，而不是 `resolved` 布尔。
