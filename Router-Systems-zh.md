🌐 [English](Router-Systems) | **中文** | [한국어](Router-Systems-ko)

# 路由器系统

HY2 SCALE 可以运行在提供 Docker 的路由器上，包括使用定制或精简内核、netfilter 支持不完整的系统。iKuai v4 有现成的应用安装包，详见 [iKuai v4 安装](iKuai-v4-Installation-zh)。UniFi OS 网关以 systemd 服务运行原生二进制，详见[安装](Installation-zh#unifi-os)。

网格中继、代理和 VPN 服务器（WireGuard、L2TP/IPsec、IKEv2、OpenVPN）都在用户态运行，不使用 iptables、内核 IPsec 或 PPP、TUN 设备，也不需要任何权限，因此在路由器上的表现与普通 Linux 主机完全相同。对代理和 VPN 用户生效的[规则](Rules-zh)同样在任何环境下可用。

## 哪些功能取决于路由器

| 功能 | 要求 | 不满足时 |
|---|---|---|
| 网格、代理、VPN 服务器，以及对其用户生效的规则 | 无 | 无影响 |
| 系统拦截（**本机流量**、**转发流量**） | 宿主机网络、`NET_ADMIN`、支持 TPROXY 的 iptables；失效开放心跳另需 ipset | 规则页会显示原因（例如 **iptables 不可用**、**内核 TPROXY 不可用**） |
| Hysteria 2 服务端端口跳跃 | `NET_ADMIN`、iptables nat 表 | 只有端口范围中的第一个端口能连上 |
| 子接口 | 宿主机网络、`NET_RAW` | 接口页显示 **非宿主机网络** 或 **缺少 NET_RAW 权限** |

镜像同时带有 iptables（nft）和 iptables-legacy 1.8.3，以及 iKuai 专用的 iptables 组件包，运行时会选用在当前内核上可用的那一个。

## 部署

### 使用固定 IP 的 bridge 网络（推荐）

```bash
docker network create --subnet 192.168.10.0/24 hy2net
docker run -d --name hy2scale \
  --network hy2net --ip 192.168.10.4 \
  -v /path/to/data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

网格、代理和 VPN 服务器不需要 `--privileged`、任何权限或设备。请确保从 WAN 或 LAN 侧能访问到你所用服务的端口：TCP 5565（Web 界面）、UDP 5565（Hysteria 2）、UDP 500 + 4500（IKEv2、L2TP/IPsec）、UDP/TCP 1194（OpenVPN）、UDP 51820（WireGuard），以及代理端口。详见[安装](Installation-zh#端口)。

### 宿主机网络

如果路由器允许 `--network host`，并且需要系统拦截或子接口，可以像普通主机一样使用 `--network host --cap-add NET_ADMIN` 运行（见[安装](Installation-zh#快速开始)）。

### 与标准 Linux 主机的主要区别

| 方面 | 标准 Linux | 路由器系统 |
|------|-----------|-----------|
| 网络模式 | `--network host` 或 bridge | 通常是固定 IP 的 bridge 网络 |
| iptables | 正常工作 | 可能缺失或不完整 |
| VPN 服务器 | 用户态 | 用户态（相同） |
| 规则 | 代理 / VPN 用户 + 系统拦截 | 代理 / VPN 用户；系统拦截需要可用的 iptables + TPROXY |

## 路由器自带的 VPN 客户端

VPN 服务器可以接受路由器自带的客户端。以下已在 iKuai 4.0 上验证（逐项设置见 [iKuai v4 安装](iKuai-v4-Installation-zh)）：

| 客户端 | 说明 |
|---|---|
| IKEv2，**EAP-MSCHAPv2（证书）** | 在服务端选择 **CA 证书**，服务器证书会自动由它签发。路由器必须信任该 CA。客户端本地标识填用户名，对方标识留空 |
| IKEv2，**预共享密钥** | 客户端的对方标识必须与服务端的 **本地 ID** 一致（默认为节点名称） |
| L2TP/IPsec | IKEv1，支持 AES-CBC 128/192/256、SHA1/SHA2、MODP 1024–4096 或 ECP 256/384/521；ESP 另支持 AES-GCM。对要求加密的客户端提供 MPPE-128 |
| OpenVPN 2.4+ | UDP 或 TCP。客户端开启 LZO / 压缩也可以连接（服务端回复时不压缩）。数据通道只支持 AEAD，因此无法协商加密算法的客户端（OpenVPN 2.3、`ncp-disable`）无法连接 |

同一台路由器上的 IKEv2、L2TP/IPsec 和 OpenVPN 客户端可以同时连接。

VPN 隧道不转发 ICMP。路由器通过隧道 ping 做线路检测时会显示超时，请改用 HTTP 检测。

### MTU

默认值（可在各服务器中修改）：L2TP 1280、IKEv2 1400、OpenVPN 1400、WireGuard 1420。路由器上行 MTU 较小时（例如 PPPoE）请相应调低。

## 故障排查

### 版本标识显示“受限”

进程没有 `NET_ADMIN`。bridge 部署下这是正常的，只影响系统拦截和端口跳跃；网格、代理和 VPN 服务器不受影响。

### L2TP / IKEv2 / OpenVPN 客户端无法连接

1. 查看服务器所在标签页上的状态（**运行中** / **N 个已连接**）。
2. 确认端口能到达容器：UDP 500 + 4500（IKEv2、L2TP），UDP 或 TCP 1194（OpenVPN，取决于 **传输协议**）。
3. 查看日志：[日志](Audit-and-Logs-zh)页（需先在 **设置 → 存储** 中开启日志）或 `docker logs hy2scale`。需要更多细节时用 `DEBUG=true` 启动容器。

### LAN 客户端无法访问容器

使用 bridge 网络时，确认：

1. 容器在 Docker 网络中有固定 IP。
2. 路由器有到 Docker 网络的路由。
3. 已为各服务端口配置端口转发。

## 路由器重启后的恢复

路由器重启后 Docker 容器会重新启动，但可能丢失网络配置。请确保：

1. Docker 网络以相同的子网重新创建。
2. 容器使用 `--restart unless-stopped`。
3. 固定 IP 在 Docker 网络的地址范围内。

如果容器无法启动，删除后用相同的数据目录挂载重新创建即可，配置会保留。
