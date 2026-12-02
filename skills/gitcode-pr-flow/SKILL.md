---
name: "gitcode-pr-flow"
description: "GitCode PR交付、门禁与评审跟进。适用于\"GitCode提PR / 双CI怎么判 / PR冲突 / 门禁标签 / backport\"。不适用：仅核实代码是否等价 → pr-change-equivalence-audit。"
whenToUse: "处理GitCode PR交付、门禁与评审跟进，使用当前配置认证时加载；模型看不到本节，触发以description为准。"
---

# GitCode PR交付、门禁与评审跟进，使用当前配置认证

## 何时调用

**触发**：GitCode提PR / 双CI怎么判 / PR冲突了 / 门禁标签缺了 / backport怎么验。

**转交**：仅核实代码是否等价见 [pr-change-equivalence-audit](../pr-change-equivalence-audit/SKILL.md)。

**前置**：恢复当前任务目标、输入与范围；缺少必需证据时如实标明。**后继**：交付可追溯结果与未覆盖项；编写或调整skill契约见 [dsh-skill-authoring](../dsh-skill-authoring/SKILL.md)。

仓专属事实与坑：[mindspeed-ops.md](references/mindspeed-ops.md)（算子交付件/backport）、[mindspeed-agent.md](references/mindspeed-agent.md)、[lgtm/approve 名单](references/lgtm-approve-permission-source.md)、[复用坑与判据](references/maintenance-log.md)。

沿共享方法执行，但平台固定为本次GitCode实例：先发现连接器schema、账号/权限与仓库MR/PR接口；标签、compile/retry评论及双CI车道按目标仓当前规范核对。门禁绑定当前head SHA，不拿历史评论或最近一次绿代替。不继承旧仓的免确认compile、强推、合并或release权限。

完整方法读取 [github-pr-flow](../github-pr-flow/SKILL.md)。本入口保留这一具体场景，避免复制共享正文。

## GitCode API 自动化：认证、开 PR、发评论、判门禁

本仓当前可用的端点（实测 2026-11，基址 `https://gitcode.com/api/v5`）：

| 动作 | 端点 | 认证 |
| --- | --- | --- |
| 读 PR 详情/文件/提交 | `GET /repos/{owner}/{repo}/pulls/{n}`、`/files`、`/commits` | 匿名可读 |
| 读 PR 评论 | `GET …/pulls/{n}/comments` | 匿名可读（`/reviews` 端点不通） |
| 开 PR | `POST …/pulls` `{title, head, base, body}` | Bearer |
| 改 PR 标题/正文 | `PATCH …/pulls/{n}` `{title, body}` | Bearer |
| 发 PR 评论 / 触发门禁 | `POST …/pulls/{n}/comments` `{body}`，body 发 `compile` | Bearer |
| 列表/读 issue | `GET …/issues?state=all&per_page=100`、`GET …/issues/{n}/comments` | 匿名可读 |
| 发 issue 评论 / 关 issue | `POST …/issues/{n}/comments`、`PATCH …/issues/{n}` | Bearer |

**取令牌**：用本机已存的 git 凭据，别另建、别写进 URL。

```bash
git credential fill      # stdin: protocol=https / host=gitcode.com / 空行
```

返回的 `password` 即令牌（24 位串）。PS 管道喂 stdin 会注入 BOM 报 `missing protocol field`，改用 Python `subprocess.run(stdin=...)`。

**关 issue 只认 `{"state":"close"}`**：值必须 `close`/`reopen`；写 `closed` 报 `'state_event': input must in [reopen, close]`，写 `state_event` 字段报 `at least one parameter must be provided`。关闭前按 master 现状逐条核 issue 诉求（不看 PR 是否合入），关后回读 `state=closed`+`finished_at`。核查清单与错误原文见 [issue-close.md](references/issue-close.md)。

**建 PR 的关键点**：fork 源写成 `用户名:分支名`（如 `EliasKaslan:ci/master-2620-pairing`），只给分支名会被当成上游同名分支。建完回读 `title/base.sha/head.sha/files/body`，确认中文正文没变成 `?`、文件清单与本地 diff 一致。

**改 PR 标题/正文**：PATCH 必须同时带 `title` 和 `body` —— 只传 `body` 会返回 200 但**不落库**（回读才知道没改）。正文**整段重发**（先 `GET` 再拼），`ensure_ascii=False` + UTF-8 字节提交，中文才不变 `??`；只改标题/正文不清门禁标签，推新提交才清 `ci-pipeline-passed`。

**门禁判读**：
- 触发靠 PR 评论 `compile`（AtlasAccount 回评论 `CI 流水线已启动` + run 链接），标签从 `ci-pipeline-running` 翻成 `ci-pipeline-passed` / 失败态。
- `ci-pipeline-passed` 只说明流水线整体结论，**不能证明 workflow 引用的容器镜像可拉**：曾出现 head 引用镜像 404 而 PR 仍带绿标。改 `container.image` 的 PR 必须另验镜像可拉。
- `mergeable_state.reason.merged_by_user_passed` 提示 "do not have PUSH permission" 或 "protected branch, you do not have MERGE permission"，都只反映查询账号无合并权，不是 PR 的阻塞项。

## ascend-robot 自动合入的门禁集合（MindSpeed-Ops 实测 2026-11）

齐标签才合：`approved`+`lgtm`+`ci-pipeline-passed`+`ascend-cla/yes`+`docs-ci-pipeline-success`。

- 代码更新清 `ci-pipeline-passed`，须再 `compile` 重跑，不必重 `/approve`；`updated_at` 只是落地时间。
- run/job 走 **v8**，主机 `api.gitcode.com`；`gitcode.com/api/v8/…` 一律 404 `NOT_PATH`：`/api/v8/repos/{o}/{r}/actions/runs[/{run_id}[/jobs/{job_id}]]`，匿名 404 要 Bearer。见 [v8 API](references/gitcode-actions-v8-api.md)。
- 改 `container.image` 的 PR：绿标不代表镜像可拉（404 仍绿标）；registry 匿名核 manifest+blob、runner 核 job `resource.container.image`/`初始化步骤`，见 [镜像可拉性](references/image-pullability.md)。
- `Job(<a>_<b>)` 是 `exec_id` 非 run id；`步骤初始化步骤执行失败`+`start_time:null`=排队超时，`步骤run X执行失败`=脚本挂。

见[坑](references/maintenance-log.md)

## 评审意见定点取证：diff_comment 锚点与按 sha 读原文

取意见：`GET …/pulls/{n}/comments?per_page=100`（默认只回 20 条；`/pulls/{n}/reviews` 在 GitCode 是 404）。行内意见 `comment_type=diff_comment`，每条都带 `discussion_id`；锚点看 `diff_position.start_new_line`。`reply[]` 里那句 "changed this line on `<sha>`" 是平台自动生成，不等于作者解释、更不等于已修复——必须回读该 sha 的实际 diff。判"文档写法有没有实现依据"以 **PR base 那份源码**为准，别拿本地 HEAD 冒充 base。

**线程回复与「已解决」都能走 API**（此前"只能网页点"的结论已被实测推翻）：

- 回复：`POST /repos/{o}/{r}/pulls/{n}/discussions/{discussion_id}/comments`，body `{"body":"…"}` → 201，立刻出现在该 discussion 的 `reply[]`。
- 解决：`PUT /repos/{o}/{r}/pulls/{n}/comments/{discussion_id}`，body `{"resolved":true}` → 200，`resolved` 翻 true。
- 两处都用 `discussion_id`（comment JSON 里直接给），不是 comment `id`，也没有 `/resolved` 后缀——用 comment id 或加后缀一律 404/405。

不 clone 也能定点比文件：`https://raw.gitcode.com/{o}/{r}/raw/{sha}/{path}`（`blob/...` 只回 HTML 外壳）。其余细节（失败端点清单、429、网页端 401）见 [review-comment-resolve.md](references/review-comment-resolve.md)。

坑：

- 连续调 API 会 `HTTP Error 429`：匿名额度挂平台公共账号，耗尽后重试照样 429，要等小时窗口。一个脚本一次性批量取完（detail/files/comments/commits），别写轮询。
- 平台自动回复挂在评论的 `reply[]` 里而不是新增一条 comment，只按时间线读会误判成"作者没回应"。

## lgtm/approve 权限名单来源

## lgtm/approve 权限名单来源

`/lgtm` 只认 reviewers、`/approve` 只认 committers，按模块计数；名单在 `Ascend/community` 的 `MindSpeed/sigs/<仓>/sig-info.yaml`（仓库级 + `entry_configs[].path`），阈值在 `Ascend/infrastructure` 的 `config/bot-review-config.yaml`（MindSpeed-Ops：2 lgtm + 1 approve + squash）。`.gitcode/**` 无路径级审批人，与普通 PR 同门禁。未打标签先比对评论人 gitcode-id（大小写敏感，改动约 10min 生效）。见 [references/lgtm-approve-permission-source.md](references/lgtm-approve-permission-source.md)。
