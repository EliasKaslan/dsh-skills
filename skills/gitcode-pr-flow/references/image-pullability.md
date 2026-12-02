# CI 镜像可拉性取证（评审问「这个确定能拉？」时用）

场景：PR 改了 `.gitcode/workflows/*.yml` 里的 `container.image`（或声称新镜像可用）。`ci-pipeline-passed` 不能证明镜像存在——曾出现 head 引用的 tag 404、标签照样是绿的。

## 1. registry 侧：匿名核 manifest 与逐层 blob（不用 docker）

SWR / 华为云匿名可取 token：先打 `https://<host>/v2/`，从响应头 `WWW-Authenticate` 取 `realm` 与 `service`，带 `scope=repository:<repo>:pull` 换 `token`，之后请求都带 `Authorization: Bearer`。

`Accept` 必须把 manifest list 一起列上（`application/vnd.docker.distribution.manifest.list.v2+json, application/vnd.oci.image.index.v1+json, application/vnd.docker.distribution.manifest.v2+json`），否则多架构镜像只回单个平台。

```text
GET /v2/<repo>/manifests/<tag>     -> 200 + manifest.list.v2+json   （404 见下方错误原文）
GET /v2/<repo>/manifests/<digest>  -> 200，取对应 arch 的子 manifest
GET /v2/<repo>/blobs/<digest>      -> 206（务必带 Range: bytes=0-0）
```

**坑**：blob 不要直接 GET 全量，一个 5 GiB 镜像会真把几 GB 拉下来；用 `Range: bytes=0-0`，200/206 即证明该层可拉。逐个核 config + 全部 layer，没有缺层才算「可拉」。

tag 从未推送时的错误原文：

```text
{"errors":[{"code":"MANIFEST_UNKNOWN","message":"Not Found tag"}]}
```

不用拉整个镜像也能核内容：`config` blob 是 JSON，`config.Env` + `history[].created_by` 里保留着 `yum install ...`、`pip install ...`、`ARG` 原文，CANN / torch / torch_npu / triton-ascend 版本与工具链一目了然。

## 2. runner 侧：证明容器真的被拉起来

匿名查不到 run/job，要 Bearer（`git credential fill`，host=gitcode.com）。v8 主机是 `api.gitcode.com`：

```text
GET https://api.gitcode.com/api/v8/repos/{o}/{r}/actions/runs?per_page=30  -> workflow_runs[]
GET .../actions/runs/{run_id}                                             -> stages[].jobs[]
GET .../actions/runs/{run_id}/jobs/{job_id}                               -> steps[]/resource
```

- `job.resource` 是 JSON 串，`container.image` 就是这次实际使用的镜像（逐字核对，别只看 YAML）。
- `steps[]` 首步 `初始化步骤` COMPLETED 且只花几秒 = 容器已创建（镜像已拉起）；`步骤初始化步骤执行失败` + `start_time: null` 才是拉不到镜像或排队超时。
- `/jobs/{id}/logs` 是 405，拿不到日志正文，判读靠 `message` + `steps[]`。

## 3. AscendHub 的 26.2.0 商发镜像（2026-12 实测）

```text
swr.cn-south-1.myhuaweicloud.com/ascendhub/mindspeed-ops:26.2.0-cann9.2.0-torch_npu2.10.0.post7-<chip>-<os>-py3.12
```

- chip ∈ `910b` / `a3` / `950`，os ∈ `openeuler24.03` / `ubuntu22.04`，共 6 个 tag；都是 amd64+arm64 的 manifest list，匿名可拉。
- 内含 CANN 9.2.0、Python 3.12.15、torch 2.10.0、torch_npu 2.10.0.post7、triton-ascend 3.6.0，以及 gcc / gcc-c++ / make / cmake / ninja-build / git；ATB 在 `/usr/local/Ascend/nnal/atb/set_env.sh`（UT 脚本会无条件 source）。
- MindSpeed-Ops 的 `master` 与 `26.2.0` 门禁都已指向 `-910b-openeuler24.03-py3.12` 这一条；私有仓 `mindspeed/pr-ops` 只剩 py3.11 的 `910b-openeuler24.03-py3.11-aarch64[-0820]`，是回滚目标。
- 换 branch / runner 时只换 chip 与 os 段，别自创 tag。

## 4. 落地顺序

先验可拉 → 再改 workflow 里全部 `container.image`（同一个文件里普遍有 4 处 UT job，别顺手改到扫描阶段的镜像）→ `compile` 触发一次 → 回读 v8 job 的 `container.image` 与 `初始化步骤`。顺序反了，该分支上所有 PR 的 UT 会因拉不到镜像直接失败。
