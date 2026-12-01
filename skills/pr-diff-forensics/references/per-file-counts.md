# 每文件 +/− 计数与 rebase 残留检查

已 rebase 的 PR，直接比对两版文件内容会被 base 进展淹没（一个文件凭空多几百行，全是依赖分支带进来的）。判据是 PR diff 里的每文件 +/− 计数：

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
- 某文件 +/− **变了** → 才逐 hunk 看，先确认变的是新增内容还是冲突解决残留。

两类 rebase 残留：

1. **连续重复行**（解冲突时两侧都保留）：逐行比 `lines[i] == lines[i-1]` 且非空行。典型产物是同一句赋值写两遍。
2. **被签名的 hunk**：新 base 给同名方法加了参数/类型注解时，确认 PR 的 hunk 仍是最小改动，而不是整段重写。

再核对三处状态：`mergeable`、`merge-conflicts` 标签是否仍在、commit 数是否被改写（历史重排会变），以及 PR body 首行是否标了新基线 sha。
