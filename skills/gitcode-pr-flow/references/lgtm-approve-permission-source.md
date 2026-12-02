# lgtm / approve 权限来源：sig-info.yaml（AtomGit/GitCode 昇腾仓）

实测 2026-11-19 与 2026-12-02，`Ascend/MindSpeed-Ops`。评审权限**不在仓库里**：仓内无 OWNERS/CODEOWNERS（`contents/` 均 404），`.gitcode/` 只有 workflows 与 `opensource-repo-layout.yaml`；`GET /repos/{o}/{r}/pull_request_settings` 返回的 repo 级 `approval_approvers`/`approval_testers` 本仓是空数组、`approval_required_reviewers=0`。

## 唯一来源

`Ascend/community`：`MindSpeed/sigs/<仓名>/sig-info.yaml`。匿名可读，`content` 为 base64：

```python
import json, urllib.request, base64
U = 'https://api.gitcode.com/api/v5/repos/Ascend/community/contents/MindSpeed/sigs/MindSpeed-Ops/sig-info.yaml'
d = json.load(urllib.request.urlopen(U, timeout=40))
txt = base64.b64decode(d['content']).decode('utf-8')
```

更快且不碰匿名额度（2026-12 实测 200）：

```bash
curl -s https://raw.gitcode.com/Ascend/community/raw/master/MindSpeed/sigs/MindSpeed-Ops/sig-info.yaml
```

## 结构（模块怎么划分）

```yaml
committers: []            # SIG 级，MindSpeed-Ops 为空
reviewers: []
repositories:
- repo: [Ascend/MindSpeed-Ops]
  committers: [...]       # 仓库级模块（页面/口头常叫 repo-Ascend/MindSpeed-Ops）
  reviewers: [...]
  entry_configs:
  - path: [docs]
    committers: [...]     # docs 模块，名单常是仓库级的子集
    reviewers: [...]
```

- 模块 = 仓库级 + 每个 `entry_configs[].path`；只动 `docs/` 的 PR 只用 docs 名单。
- 同时改代码与文档的 PR，两个模块各要 1 lgtm + 1 approve。
- docs 的 committers 通常比仓库级少（更严），reviewers 可能反而更多（含外部文档检视人）。
- `.gitcode/**` 没有 `entry_configs`：与仓库级同名单、同阈值，没有路径级审批人。

## 阈值与合并方式（bot-review-config.yaml）

`Ascend/infrastructure` 的 `config/bot-review-config.yaml` 按 `configs[].repos[]` 分组：

- `lgtm_need_nums`：凑够几个 `/lgtm` 才打 `lgtm` 标签
- `approve_need_nums`：凑够几个 `/approve` 才打 `approved` 标签
- `branch_configs[].merge_method`：`squash` / `merge` / `rebase`，`is_default: true` 为兜底
- `labels[]`：标签由哪个机器人打；人工加的 `lgtm`/`approved` 一律无效

```bash
curl -s https://raw.gitcode.com/Ascend/infrastructure/raw/master/config/bot-review-config.yaml
# MindSpeed-Ops 在含 MindSpeed/MindSpeed-LLM 等 50+ 仓的最大那组：lgtm 2 / approve 1 / squash
```

命令表与排障：`https://raw.gitcode.com/Ascend/infrastructure/raw/master/docs/robot/robot使用指南.md`（`/lgtm` → reviewers、`/approve` → committers 且隐含 lgtm、`/check-pr` → 任何人、`/merge` → branch_keeper）。

## 判「为什么没打上 lgtm/approved」

1. 评论人 gitcode-id 必须逐字符匹配该模块名单，大小写敏感。
2. sig-info.yaml 改动合入后约 10min 权限才生效。
3. 评论时间必须晚于 PR 最新 commit，否则无效。
4. 命令表与排障问答：`Ascend/infrastructure` 的 `docs/robot/robot使用指南.md`（`/lgtm`、`/approve`、`/check-pr`、`/merge` 及各自所需角色）。

## 实测偏差：文档口径 ≠ 实际计数

2026-12-02 PR !304：ascend-robot 进度表 `approve ✅ 王晓歆 (1/1)`，而 `wangxiaoxin-sherie` 在 sig-info.yaml 里只是 **reviewers**、不在 committers 十人内——她的 `/approve` 照样计数。故「只有 committers 能 approve」是文档口径，实际以机器人运行时校验为准；下结论前先拉一个已合 PR 的 comments 看真实计数，别只读配置就断言名单。

## 排除过的错误路径

- `GET /api/v5/repos/{o}/{r}/reviewer` → 405（只有 PUT，且是 repo 级单模块）；`/reviewers`、`/members`、`/approval_rules` → 404；`/orgs/Ascend/members` → 403（非 org admin）。
- 2026-12 起 `api.gitcode.com/api/v5/repos/{o}/{r}`、`/reviewer`、`/pull_request_settings` 匿名一律 **401**（`{"message":"401 Unauthorized,Please check whether the current request carries an invalid token..."}`）；`/pulls?state=merged`、`/pulls/{n}/comments` 仍匿名可读——查评审事件走 comments。
- `web-api.gitcode.com/api/v2/...` 从 Python 直连被 CloudWAF 拦成 **418**，浏览器上下文 `fetch` 同路径 200/404 → 探 web-api 端点走 Playwright `page.evaluate`。
- `https://gitcode.com/{o}/{r}/raw/master/...` 回 200 但只是 SPA 空壳（`<title>AtomGit</title>`）；raw 一律 `https://raw.gitcode.com/{o}/{r}/raw/{ref}/{path}`。
- workflow 里 `uses: cann/.gitcode/actions/pre-pipeline@<sha>` 的 `cann` 是**组织名**、仓是 `.gitcode`（`Ascend/cann` 不存在：`403 The project you were looking for could not be found`）。读共享 action 必须按钉住的 sha 读（`git show <sha>:actions/...`）：本仓钉的 689551d 版 `pre-pipeline` 只打 `ci-pipeline-running` 标签 + 发流水线链接，**不看评论人角色**；master 版才加了 `PERMISSION_URL=.../collaborators/{u}/permission` + `TRUSTED_ROLES=("维护者",)`。
