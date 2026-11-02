🌐 [English](Installation) | **中文** | [한국어](Installation-ko)

# 安装

HY2 SCALE 是一个内置 Web 界面的单文件程序，可以作为 Docker 容器运行（推荐），也可以作为原生 systemd 服务运行。所有配置都在 Web 界面中完成，保存在数据目录里。

## 系统要求

- Linux 主机：Docker，或使用 systemd 的原生安装。原生二进制支持 `amd64`、`arm64`、`armv7`、`mips64le`、`mipsle-softfloat`；Docker 镜像和 iKuai 安装包支持 `amd64`、`arm64`。
- 网格中继、代理（SOCKS5、HTTP、Shadowsocks、Trojan）和 VPN 服务器（WireGuard、L2TP/IPsec、IKEv2、OpenVPN）都在用户态运行，不需要任何权限，不需要 `/dev/net/tun`、`/dev/ppp`，也不需要内核模块，做好端口映射即可。
- [规则](Rules-zh)在任何模式下都对代理和 VPN 用户生效。
- 只有下面这些功能有额外要求：

| 功能 | 要求 |
|---|---|
| 系统拦截（规则页的 **本机流量**、**转发流量**） | `--network host` + `NET_ADMIN`，iptables 可用且支持 TPROXY |
| Hysteria 2 服务端端口跳跃（监听端口范围） | `NET_ADMIN`，iptables 可用 |
| 子接口（[接口](Interfaces-zh)页） | `--network host` + `NET_RAW`（Docker 默认就有） |

## 快速开始

### Docker 宿主机网络（全部功能）

```bash
docker run -d --name hy2scale \
  --network host --privileged \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

`--privileged` 可以收窄为 `--cap-add NET_ADMIN`。

### Docker bridge 模式（VPN + 代理）

```bash
docker run -d --name hy2scale \
  -p 5565:5565/tcp -p 5565:5565/udp \
  -p 500:500/udp -p 4500:4500/udp -p 1194:1194/udp -p 51820:51820/udp \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

启用其他服务时，把对应端口也映射出来（见[端口](#端口)）。VPN 服务器在 `--cap-drop ALL` 下同样可以运行。宿主机网络模式下如果使用 `--cap-drop ALL`，绑定 1024 以下端口需要 `--cap-add NET_BIND_SERVICE`（或设置 `net.ipv4.ip_unprivileged_port_start=0`）。

### 原生二进制（systemd）

```bash
curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sudo sh
```

安装脚本会识别 CPU 架构，下载对应的发布包，用发布附带的 `checksums-sha256.txt` 校验，然后把二进制（连同发布签名）安装到 `/usr/local/bin/hy2scale`，并注册 `hy2scale` systemd 服务（以 root 运行，数据目录 `/var/lib/hy2scale`）。再次运行即原地升级。

| 变量 | 默认值 | 说明 |
|---|---|---|
| `HY2SCALE_VERSION` | 最新发布版 | 要安装的版本标签，例如 `v1.4.2` |
| `HY2SCALE_DATA_DIR` | `/var/lib/hy2scale` | 数据目录 |
| `HY2SCALE_BIN` | `/usr/local/bin/hy2scale` | 二进制路径 |
| `HY2SCALE_PLATFORM` | `auto` | 指定 `linux` 或 `unifios`，不自动识别平台 |

卸载：`curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sudo sh -s -- --uninstall`。数据目录会保留。

### UniFi OS

在 UniFi OS 网关上（例如 UCG Fiber，UniFi OS 5.x），通过 SSH 以 root 运行同一个脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sh
```

脚本会识别 UniFi OS，把所有文件装到 `/data/hy2scale` 下，固件升级后依然保留：

```
/data/hy2scale/
├── hy2scale     # 二进制（附 hy2scale.sig）
├── manage.sh    # status / update / uninstall
├── env          # 可选：服务的环境变量
├── units/       # systemd 单元，复制到 /etc/systemd/system
└── data/        # 数据目录
```

- `hy2scale.service` 运行 `hy2scale --data /data/hy2scale/data`。网关自身的服务优先：`GOMEMLIMIT=200MiB`、`MemoryHigh=400M`、`MemoryMax=600M`（只结束并重启 hy2scale）、`OOMScoreAdjust=-500`。
- `hy2scale-ensure.timer` 在开机 2 分钟后运行，之后每小时一次；固件升级后它会恢复这些单元，服务未运行时将其启动。
- 环境变量（例如 `HY2SCALE_CHILD_PARENTS=eth0.131`）写入 `/data/hy2scale/env`，每行一个 `NAME=value`，然后执行 `systemctl restart hy2scale`。更新时该文件会保留。
- Web 界面位于网关的局域网地址：`https://<局域网地址>:5565/scale/`。
- 其他节点要连接本节点时，需要在 UniFi Network 中用防火墙策略放行 UDP 5565。UniFi 自身的 VPN 开启时会占用 UDP 500 / 4500，此时请关闭 hy2scale 的 IKEv2 和 L2TP。

| 命令 | 作用 |
|---|---|
| `/data/hy2scale/manage.sh status` | 版本（以及应用内升级的版本）、服务和定时器状态 |
| `/data/hy2scale/manage.sh update [vX.Y.Z]` | 重新运行安装脚本，默认安装最新发布版 |
| `/data/hy2scale/manage.sh uninstall` | 移除服务和二进制，数据保留在 `/data/hy2scale/data` |
| `/data/hy2scale/manage.sh uninstall --purge` | 同时删除 `/data/hy2scale` |

接口按网关自身的网络配置显示，见[接口](Interfaces-zh#unifi-os)。

### iKuai v4

从 [Releases](https://github.com/FrankoonG/hy2scale/releases) 下载 `.ipkg`，通过应用市场安装。详见 [iKuai v4 安装](iKuai-v4-Installation-zh)和[路由器系统](Router-Systems-zh)。

## 首次登录

打开 `https://<主机IP>:5565/scale/`。Web 界面始终通过 HTTPS 提供，同一端口上的明文 HTTP 请求会被重定向到 HTTPS。在 **设置 → Web** 中选择证书之前，使用的是节点自签名的 `default` 证书，所以浏览器会提示证书警告。

默认账号：**admin** / **admin**。首次登录后界面会先要求修改密码（之后可在 **设置 → 账户** 中修改）。

## Docker Compose

宿主机网络：

```yaml
services:
  hy2scale:
    image: frankoong/hy2scale:latest
    container_name: hy2scale
    restart: unless-stopped
    network_mode: host
    privileged: true
    volumes:
      - hy2scale-data:/data

volumes:
  hy2scale-data:
```

bridge 模式：

```yaml
services:
  hy2scale:
    image: frankoong/hy2scale:latest
    container_name: hy2scale
    restart: unless-stopped
    ports:
      - "5565:5565/tcp"
      - "5565:5565/udp"
      - "500:500/udp"
      - "4500:4500/udp"
      - "1194:1194/udp"
      - "51820:51820/udp"
    volumes:
      - hy2scale-data:/data

volumes:
  hy2scale-data:
```

请保留重启策略（`always` 或 `unless-stopped`）：**设置 → 维护 → 重启** 和升级都会结束进程，依靠重启策略重新拉起。

## 端口

| 端口 | 协议 | 服务 |
|------|------|------|
| 5565 | TCP | Web 界面和 API（HTTPS） |
| 5565 | UDP | Hysteria 2 服务器（网格对端、Hysteria 2 用户） |
| 500、4500 | UDP | IKEv2/IPsec 和 L2TP/IPsec |
| 1194 | UDP 和/或 TCP | OpenVPN（取决于 **传输协议**：UDP、TCP 或 UDP + TCP） |
| 51820 | UDP | WireGuard |
| 1080 | TCP | SOCKS5 |
| 8080 | TCP | HTTP 代理 |
| 8388 | TCP + UDP | Shadowsocks |
| 443 | TCP | Trojan（UDP 在 TLS 流内传输） |

所有监听地址都可以修改，上表是界面给出的默认值。只有启用的服务才会监听。

- IKEv2 与 L2TP/IPsec 共用 UDP 500 + 4500，可以同时运行。L2TP 跑在 IPsec 内部，不使用 UDP 1701。
- Hysteria 2 的监听地址写成端口范围（例如 `0.0.0.0:5565,20000-30000`）即启用端口跳跃：额外的端口由 iptables 重定向到第一个端口。bridge 模式下还需要映射这个范围（`-p 20000-30000:20000-30000/udp`）并加上 `--cap-add NET_ADMIN`；iptables 不可用时只有第一个端口能连上。
- 使用 `--network host` 时所有端口直接可用，无需映射。Trojan 默认的 443 会和同一主机上的 Web 服务器冲突，必要时换一个端口。

## 网络模式对比

| 功能 | `--network host` + `NET_ADMIN` | bridge（端口映射） |
|---|---|---|
| 网格中继、Web 界面 | ✅ | ✅ |
| SOCKS5、HTTP、Shadowsocks、Trojan | ✅ | ✅ |
| WireGuard、L2TP/IPsec、IKEv2、OpenVPN | ✅ | ✅ |
| 规则（代理 / VPN 用户） | ✅ | ✅ |
| 系统拦截（本机流量、转发流量） | ✅ | ❌ |
| 子接口 | ✅ | ❌ |
| 端口跳跃 | ✅ | 需要 `NET_ADMIN` |

进程没有 `NET_ADMIN` 时，侧边栏 Logo 下方的版本标识会变红并显示 **受限**。它只影响上表中需要该权限的功能。

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `DEBUG` | 关闭 | `true` / `1` / `yes`：输出详细日志（权限和 iptables 检测、出口拨号、系统拦截） |
| `HY2SCALE_MAX_NESTED_DEPTH` | 未设置 | 覆盖嵌套发现的深度上限（1–10） |
| `HY2SCALE_CHILD_PARENTS` | 未设置 | 逗号分隔的接口名，这些接口也可以作为子接口的父接口（例如 LXC 容器的 veth 上联口） |
| `LOCAL_EXIT_GATEWAY` | 自动 | 在 Docker 内由出口拨号本机时，用这个地址代替本机 IP（默认在能解析时使用 `host.docker.internal`） |
| `HY2SCALE_PPROF` | 未设置 | 在该地址上开启 Go pprof 监听，例如 `127.0.0.1:6060`（用于诊断） |

其他一切都在 Web 界面中配置，保存在 `config.yaml`。

**时区。** 用户流量的按日 / 周 / 月重置在节点本地时间 00:00 执行。镜像中没有时区数据库，因此设置 `TZ=<时区>` 不起作用；请改为挂载宿主机的时区文件：`-v /etc/localtime:/etc/localtime:ro`（且不要设置 `TZ`）。否则容器使用 UTC。

## 数据目录

所有状态都保存在数据目录中（Docker 中为 `/data`）：

```
/data/
├── node-id          # 节点名称（首次启动时生成）
├── config.yaml      # 配置（原子写入）
├── history.json     # 每个对端的延迟 / 流量历史（60 天）
├── tls/             # 证书库：<id>.crt、<id>.key、<id>.name
├── vpn/             # IKEv2 / OpenVPN 服务器证书，由所选 CA 签发
├── ifaces/          # 子接口状态（DHCP 租约）
├── geoip/           # GeoIP 数据库（.mmdb）
├── logs/            # 保存的日志（在 设置 → 存储 中开启后）
├── audit/           # 审计记录（在 设置 → 存储 中开启后）
└── bin/             # 应用内升级安装的二进制及其签名
```

- 首次启动时会生成自签名证书 `default`，Hysteria 2 服务器和 Web 界面都使用它。
- 日志和审计默认关闭，不影响 `docker logs` 的输出。详见[审计与日志](Audit-and-Logs-zh)。
- 备份（**设置 → 维护 → 备份与恢复**）包含除 `bin/`、`geoip/`、`logs/`、`audit/` 以外的全部内容；恢复时同样跳过这些目录。

## 命令行参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `-data` | `./hy2scale` | 数据目录（Docker 镜像传入 `--data /data`） |
| `-api` | `0.0.0.0:5565` | Web 界面 / API 监听地址，优先于 **设置 → Web** |
| `-base-path` | `/scale` | URL 基础路径，优先于 **设置 → Web** |
| `-version` | | 打印版本号后退出 |

## 升级

### Docker

拉取新镜像，用原来的参数重新创建容器：

```bash
docker pull frankoong/hy2scale:latest
docker stop hy2scale && docker rm hy2scale
# 用同样的 docker run 命令重新运行
```

也可以在 **设置 → 升级** 中原地升级（**在线更新** 从 GitHub Releases 下载，或 **上传升级包 (.tar.gz)**）：

- 新的二进制保存在 `/data/bin/`，重建容器后依然有效。启动时，只要它比镜像中的版本新，镜像里的程序就会交给它运行；镜像版本相同或更新后，保存的二进制会被删除。
- 保存的二进制连续三次启动失败时会被放弃，改为运行镜像中的版本。
- 发布版本带有签名。运行官方构建的节点在安装未签名或签名无效的升级包前会给出警告（构建来源见 **设置 → 关于**）。
- 远程节点可以在[节点](Nodes-zh)页的 **远程管理** 对话框中升级。

配置和数据保存在卷中，不受影响。

### 原生安装

重新运行安装脚本（可配合 `HY2SCALE_VERSION`），在 UniFi OS 上也可以执行 `/data/hy2scale/manage.sh update`。

**设置 → 升级** 同样适用于 systemd 服务：新的二进制保存在数据目录的 `bin/` 中，重启时接管运行，与 Docker 相同。安装的二进制版本相同或更新后，保存的二进制会在下次启动时被删除。

## 从源码构建

需要支持 BuildKit 的 Docker。Dockerfile 使用 Node 20 构建前端，使用 Go 1.27（`golang:1.27-alpine`）构建二进制。

```bash
git clone https://github.com/FrankoonG/hy2scale.git
cd hy2scale
docker build -t hy2scale .
```

镜像包含：

- 静态链接的 `hy2scale` 二进制，内置 Web 界面和用户态 VPN 服务器（veepin，MIT 许可，已内置源码）
- iptables（nft）和 iptables-legacy 1.8.3、ipset、iproute2、conntrack-tools，仅供系统拦截和端口跳跃使用
- 用于 iKuai 主机的 iptables 组件包
- Alpine 3.19 基础镜像

`--build-arg BIN=release` 会打包 `release/` 中已签名的发布二进制，而不是从源码构建。
