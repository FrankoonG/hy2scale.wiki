🌐 [English](Home) | **中文** | [한국어](Home-ko)

# HY2 SCALE

基于 Hysteria 2 QUIC 隧道构建的网状中继网络，由 Web UI 管理。

节点之间通过 QUIC 直接建立对等连接；每个节点均可作为中继、出口以及代理 / VPN 服务器（SOCKS5、HTTP、Shadowsocks、Trojan、L2TP、IKEv2、OpenVPN、WireGuard）。所有配置均在浏览器中完成，无需协调服务器。

| | |
|---|---|
| Docker Hub | `frankoong/hy2scale:latest` |
| 当前版本 | 1.4.1 |

## 快速开始

Full 模式（Host 网络 — 全部功能，包括透明接管主机自身的流量）：

```bash
docker run -d --name hy2scale \
  --network host --privileged \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

Bridge 模式（VPN + 代理，策略集对这些用户同样生效，无需额外权限）：

```bash
docker run -d --name hy2scale \
  -p 5565:5565/tcp -p 5565:5565/udp \
  -p 500:500/udp -p 4500:4500/udp -p 1194:1194/udp -p 51820:51820/udp \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

打开 `https://<主机>:5565/scale/`（默认为自签名证书）— 默认登录 `admin` / `admin`。首次登录时需要设置新密码（设置 → 账户）。

其他部署方式详见 [安装](Installation-zh)。

## 截图

以新加坡的本地节点（`sg-home`）为中心，对等节点分布在东京、大阪、首尔、香港、洛杉矶、法兰克福、阿姆斯特丹、多伦多和伦敦。

![概览](images/overview.png)

![节点 — 拓扑图](images/nodes-graph.png)

![节点 — 地图](images/nodes-map.png)

## 页面导航

- [安装](Installation-zh) — Docker 部署、compose、端口、环境变量
- [概览](Overview-zh) — 登录后的仪表盘
- [节点](Nodes-zh) — 网状网络、拓扑 / 列表 / 地图视图、嵌套发现、多地址对等节点、打洞
- [接口](Interfaces-zh) — 网络接口、子接口、逐接口的出口与公网 IP
- [规则](Rules-zh) — 条件集与策略集、域名嗅探、透明接管
- [用户](Users-zh) — 用户、按用户出口、流量限额与重置、限速、节点访问
- [代理](Proxies-zh) — Hysteria 2、SOCKS5、HTTP、Shadowsocks、Trojan、L2TP、IKEv2、OpenVPN
- [端点](Endpoints-zh) — WireGuard
- [TLS](TLS-zh) — 证书与证书颁发机构
- [工具](Tools-zh) — Ping、路由追踪、吞吐量、终端
- [审计与日志](Audit-and-Logs-zh) — 连接审计与系统日志
- [设置](Settings-zh) — 网络、DNS、存储、GeoIP、账户、升级、备份
- [路由器系统](Router-Systems-zh) — 在路由器系统上运行
- [iKuai v4 安装](iKuai-v4-Installation-zh) — 在 iKuai 固件上安装 `.ipkg`
- [API 参考](API-Reference-zh) — REST 接口

## 协议

| 协议 | 认证 | 客户端 |
|------|------|--------|
| Hysteria 2 | 共享 / 按用户 | Hysteria 2 客户端 |
| SOCKS5 | 用户名/密码（RFC 1929） | 任意 SOCKS5 客户端 |
| HTTP / HTTPS 代理 | Basic 认证 | 任意 HTTP 代理客户端 |
| Shadowsocks | 按用户 AEAD 密钥 | SS 客户端 |
| Trojan | 基于 TLS 的按用户密码 | Trojan 客户端 |
| L2TP/IPsec | MSCHAPv2 | 系统内置 VPN |
| IKEv2/IPsec | EAP-MSCHAPv2 或 PSK | 系统内置 VPN |
| OpenVPN | 用户名/密码 | OpenVPN 客户端（`.ovpn` 配置文件） |
| WireGuard | 按 Peer 公钥 | WireGuard / 二维码导入 |

L2TP、IKEv2、OpenVPN 以及六种应用层代理共享同一用户数据库；WireGuard 使用独立的按 Peer 密钥库。按用户的 `exit_via` 路径适用于第一组中的所有协议。

VPN 服务器（L2TP、IKEv2、OpenVPN、WireGuard）完全在用户态运行：无需 `--network host`、无需任何权限、无需设备、无需内核模块。
