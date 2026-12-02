# 全流量代理与 UniVPN 共存（Windows）

## 症状
连上柚子兔/PopCat 这类 Wintun 全隧道代理后 UniVPN 隧道掉线、A5（177.x）不可用，而代理本身正常。

## 判据
- 代理接口：`Get-NetAdapter -IncludeHidden` 中 `InterfaceDescription = Wintun Userspace Tunnel`，地址形如 `172.18.0.1/30`，网关 `172.18.0.2`。
- 代理路由：`Get-NetRoute -AddressFamily IPv4` 出现 `0.0.0.0/5`、`8.0.0.0/7`、`16.0.0.0/4`、`32.0.0.0/3`、`64.0.0.0/2`、`128.0.0.0/2`、`192.0.0.0/9`、`200.0.0.0/5`、`208.0.0.0/4` 这套切片接管全 IPv4 —— VPN 网关也被送进代理，客户端日志随即报 `[SSL Connect failed][reason:ssl time out]`。

## 修法（保留代理 + 恢复 VPN）
1. 取证：
```
Get-NetRoute -DestinationPrefix 0.0.0.0/0 | Select-Object ifIndex,NextHop,RouteMetric
Find-NetRoute -RemoteIPAddress <VPN网关IP>
```
2. 给每个 VPN 网关钉绕过代理的持久化 /32（需管理员）：
```
route -p add <VPN网关IP> mask 255.255.255.255 <物理网关> metric 1 if <物理网卡ifIndex>
```
3. 业务网段不要手动加：VPN 连上后自己下发 `177.0.0.0/8`，prefix 8 胜过代理的 /2。核对：
```
Get-NetRoute -AddressFamily IPv4 | Where-Object DestinationPrefix -match '^177\.'
Find-NetRoute -RemoteIPAddress <目标机>
```

## 验证（三层都要）
- 路由：`Find-NetRoute` 的 InterfaceAlias 是 VPN 的 TAP，不是代理。
- 握手：读 SSH banner，确认是目标机（同 IP 的公网主机也会应答）。
- 登录：真登录跑一条命令；paramiko 从凭据文件读密码，密码不进命令行和脚本。

## 坑
- **端口通 ≠ 连上**：A5 的 `177.0.0.0/8` 与公网地址段重叠，VPN 断开时目标 IP 的 22 端口照样能 TCP 成功（公网同名 IP 应答）。
- UAC `ConsentPromptBehaviorAdmin=0` 时 `Start-Process -Verb RunAs` 静默提权，但 `-Wait` 可能不返回 → 放后台作业。
- 执行策略 `Restricted`：跑 `UniVPN-Multi.ps1` 必须 `powershell -NoProfile -ExecutionPolicy Bypass -File`，直接 `&` 调用报「禁止运行脚本」。
- 第二实例：`...\UniVPN\.univpn-multi\UVP002\Open-UniVPN2.cmd`（服务 `UVP002Service`，RPC 29191，TAP GUID 见 `instance-002.json`）；客户端无 CLI，只能启进程 + 人工点连接。
- 每条隧道登录要短信动态码（`AUTH_MSGCODE_LOGIN_SMSCHECK_WARNING`、`iRetValue=6`），无法自动重连，掉线只能人工补码。
- 判登录阶段读 `%APPDATA%\<Product>\log\*UI_*.log`：`Ssl login result is 1` 成功、`6` 等短信码、`SSL Connect failed` 是网络层。
