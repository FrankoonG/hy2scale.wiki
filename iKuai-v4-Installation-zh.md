🌐 [English](iKuai-v4-Installation) | **中文** | [한국어](iKuai-v4-Installation-ko)

# iKuai v4 安装

Hy2Scale 可以通过内置应用商店使用 `.ipkg` 包格式安装在 **iKuai v4**（企业版）上。

> **重要：** 本指南仅适用于 iKuai **v4.x**。请在 **设备设置 → 升级备份 → 版本升级** 中确认你的版本。

![iKuai v4 版本](images/ikuai-v4-system-version.png)

## 前置条件

- iKuai 免费版或企业版 **v4.0.0** 或更高版本
- IKEv2 功能需要 iKuai 企业版
- 应用商店已启用
- `.ipkg` 安装包文件 — 从 [GitHub Releases](https://github.com/FrankoonG/hy2scale/releases) 下载

## 安装

截图使用 iKuai 的英文界面（右上角用户菜单 → **语言切换**），下文在括号中注明对应的英文名称。

### 步骤 1：上传安装包

进入 **扩展服务 → 应用市场**（Extended Service → App Market），点击右上角的 **本地安装**（Local Install）。

将 `hy2scale-x.x.x.ipkg` 拖入上传区域或点击选择文件，然后点击 **确定**（OK）。

![本地安装](images/ikuai-v4-local-upload.png)

### 步骤 2：快速安装

上传完成后会弹出 **快速安装**（Quick Install）对话框。**安装说明**（Installation Instructions）标签页显示安装包的内容。

![安装说明](images/ikuai-v4-quick-install-instructions.png)

**应用配置**（App Configuration）标签页设置端口和资源限制：

| 字段 | 默认值 | 说明 |
|------|--------|------|
| 外网访问（WAN Access） | 关 | 关：端口只发布在 iKuai 内部的 Docker 网关上；开：发布在路由器的所有地址上 |
| CPU 限制 / 内存限制 | 0 | 0 表示不限制 |
| Web/API 端口（TCP） | 5565 | 管理界面和中继服务器 |
| 中继端口（UDP） | 5565 | Hysteria 2 QUIC 中继 |

![应用配置](images/ikuai-v4-quick-install-config.png)

点击 **安装并启动**（Install & Start）。

### 步骤 3：打开 Web 界面

在插件详情页（**应用市场 → 已安装 → Hy2Scale**）点击 **打开**（Open），或直接访问：

```
https://<iKuai-IP>:<Web端口>/scale/
```

默认使用自签名证书。用 `admin` / `admin` 登录，首次登录时需要设置新密码。

![插件详情](images/ikuai-v4-app-details.png)

## 升级

**使用新安装包：** 以同样方式上传更新的 `.ipkg`（**本地安装**）。iKuai 会提示「该应用已存在，是否升级」，点击 **升级** 确认。Hy2Scale 的数据（节点、用户、证书、设置）会被保留。

- 快速安装对话框会重新显示安装包的默认端口和资源限制，确认前请改回你的设置。
- 与已安装版本**相同**版本号的安装包不会升级任何内容（iKuai 会同时提示成功和失败）。
- 不要用**更低**版本的安装包覆盖安装：iKuai 会在不保留数据的情况下卸载。
- 预发布（rc）安装包使用正式版的版本号，因此 rc 之间、rc 到正式版无法用安装包升级，请改用下面的应用内升级。
- 每次升级后 iKuai 会保留旧镜像，可在 **Docker → 镜像** 中删除。

**在 Hy2Scale 内升级：** **设置 → 升级** 在 iKuai 上同样可用。自 1.4.0 起，iKuai 重启或重建应用后仍保持升级后的版本；安装了相同或更新版本的安装包后，以安装包的版本为准。从 1.3.x 升级时，请先用安装包升级一次。

## 运行方式

安装包让 Hy2Scale 运行在 iKuai 的 Docker 桥接网络（`doc_app_default`）上，并授予 `NET_ADMIN` 和 `NET_RAW`。VPN 服务器（L2TP/IPsec、IKEv2、OpenVPN）和代理都在用户态运行，策略集对这些用户同样生效。iKuai 上不使用对路由器自身或转发流量的透明接管。

## IKEv2 设置

### 导入 iKuai CA 证书

iKuai 内置的 IKEv2 客户端需要受信任的 CA 证书进行服务器认证；Hy2Scale 还需要对应的私钥，才能在启动时基于该 CA 自动签发服务器证书。

打开 **设置 → TLS → 导入证书**，粘贴下方的证书和私钥，ID 填 `ikuai`：

证书 (`ikuai.crt`)：

```
-----BEGIN CERTIFICATE-----
MIIFpTCCA42gAwIBAgIJAKEUL8FqICNlMA0GCSqGSIb3DQEBCwUAMGkxCzAJBgNV
BAYTAklLMRAwDgYDVQQIDAdiZWlqaW5nMRAwDgYDVQQHDAdiZWlqaW5nMQ4wDAYD
VQQKDAVpa3VhaTEOMAwGA1UECwwFaWt1YWkxFjAUBgNVBAMMDWlrdWFpdGVzdC5j
b20wHhcNMjIxMjI3MDE1OTU4WhcNNDIwMjI1MDE1OTU4WjBpMQswCQYDVQQGEwJJ
SzEQMA4GA1UECAwHYmVpamluZzEQMA4GA1UEBwwHYmVpamluZzEOMAwGA1UECgwF
aWt1YWkxDjAMBgNVBAsMBWlrdWFpMRYwFAYDVQQDDA1pa3VhaXRlc3QuY29tMIIC
IjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAtE42lFJmB/nMs4eIVsX3tOTB
liA9V5BdwXmTAxwlNfC72KQXJSUNtCJT20Q/u2dTR7aonLScD9EYC4iYaPyL9dsD
6/O4fYncf9qdOBRuvskExE30ARMt3an9QHlEAcjc9aWD13iDiFjopeTqprO79Jw3
R99JeAA9Cg5zyt84mlkFiZp1QvU/eioRN/Qy64FM3ske13PZnhO6zerxy2UO6nEw
3Ii5/bofRsTxrr72Xz1LKK0FZn0dpXBrXOpkCVDc+MXT6gs4xsuRGiksLu2bMeSY
Chl47IeELao5ELy/C8dZEatHqZovfk4tyRPzoy7CHRQF4gY4rQi9t+MiA+GTNigL
hnYS6T8QmCi1g03+ByySZ7+U0iH4t8V1C8qNRfFUMxen9iUsstb4cdcYh2u51Vjp
0OsyBbGfdspmkszGFHG7ZIpryTxtUZM+cdjZ2yTymbk/23wapRL4QvvyzeC8UWBf
UrJ0qPDRCeyxOKQh3iCZjaZfXR8lodo0cc9K5jFTPA3GXB60eAku2iPtxhGZFNZS
xH9lfaBeVQyDWtpOMm23hLLW6i+5pKZKkmpzFmbZPL5/U7SXh52urMtk1SQ2x24M
/PUeNzWwk7eEmBDn9+oHtvSGFkxnHWkwmvLmnVJwFU846BeJ0iUjNxYQaLovZHLK
UAn30G9z+TsVHziU4ZkCAwEAAaNQME4wHQYDVR0OBBYEFKeBnbrmY7UvE6ynLGsc
c00P2Xp+MB8GA1UdIwQYMBaAFKeBnbrmY7UvE6ynLGscc00P2Xp+MAwGA1UdEwQF
MAMBAf8wDQYJKoZIhvcNAQELBQADggIBAFhP5zlsdqLUM+ubEDDKSF36CAH6cra4
hvbm+J2GIRivuUfycpDrX6bkzTNDAf+lVkDRZgcCgpx7m523KVwbfSlSdg9MJOKu
3+n3M4w5heQbu0SJ55HsInSRHQ41ovCzOiAPbvj/aSuM9qzpC8/YkYcKoFFSRNR8
ppKMufH98os5lfUOW7UEvhcpIr3jbWYCB16EOcYTvjeqLx8XbNnm5lbz8Kb7N27M
OiqxYOjoNmvoBYVatUESlNsKOEwkGFmEXMr07cL1ZUI3gPLEGRaMhKNJP4kn7Rwv
n1Bwjgps4p7MGmuiyRj8qIDEu69b3wiB6GP/Hhl/RxfG6bVzhPCkNcsqUzLpGcV/
gewjqI0LMOyl/GT+McCkXe9QwFByRg+oBYXwsm5be2C92+hI0EuDrZlntysQtMkG
0DobdpJNWN0gFUTXzk4ztDDatIcr9Ipuf6i7xHksIQjPdvUquYqlo+/td80XIf3n
SVTcNSsv9ivjCiQ0omwVCkWYD7nZLeO85lClZDAEwqL26VSYQz8o+0VjIr05Gvg4
iP4Liaj2siLvD9xd9N3dswQ50M/Utmur2GORHsNkvuqNVeAyyVCPr/F7uVihhb2e
hFQcP2X16OVb0Q//blTBszDjEeqEUuxXm47nP/yYMcsbR0zknEcwbqBVsT7OfvUO
02E5mtp9AjU0
-----END CERTIFICATE-----
```

私钥 (`ikuai.key`)：

```
-----BEGIN RSA PRIVATE KEY-----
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
-----END RSA PRIVATE KEY-----
```

### 配置 Hy2Scale IKEv2 服务器

在 Hy2Scale **代理** 页面启用 IKEv2：
- **模式**：MSCHAPv2
- **CA 证书**：`ikuai`
- **地址池**：例如 `192.168.26.1/24`

在 **用户** 页面创建一个用户，设置用户名和密码用于 IKEv2 客户端。

### 配置 iKuai IKEv2 客户端

在 iKuai 端，进入 **虚拟专网 → IKEv2/IPsec → IKEv2/IPsec客户端**（VPN → IKEv2/IPsec → IKEv2/IPsec Client），添加新客户端：

- **拨号名称**（Dial Name）：必须以 `iked_` 开头（例如 `iked_test`）
- **服务器地址/域名**（Server Addr/Domain）：Hy2Scale 容器在 `doc_app_default` 网络上的 IP（在 **Docker → 容器 → hy2scale-… → 网络** 中查看）
- **类型**（Type）：IKEv2/IPsec MSCHAPv2
- **用户名 / 密码**：在 Hy2Scale 中创建的用户
- **本地标识**（Local ID）：用户名；**对端标识**（Peer ID）：留空
- 使用 PSK 模式时：**对端标识** 填 Hy2Scale 代理页面上 IKEv2 的 **Local ID**

连接成功后，客户端将显示绿色状态指示器和从地址池分配的本地 IP。

![IKEv2 已连接](images/ikuai-v4-ikev2-connected.png)

连不上时（Hy2Scale 日志出现 `refusing INFORMATIONAL ... in state SA_INIT_DONE`，表示 iKuai 端放弃了认证），检查：
- Hy2Scale 的 IKEv2 **Local ID**（留空时为节点名）不能与 iKuai 自身 IKEv2 服务端的本端标识相同，相同时改掉其中一个
- **本地标识** 必须与用户名完全一致
- 用户名 / 密码与 Hy2Scale 用户一致，CA 为 `ikuai`

已连接但线路显示 **线路检测失败** 时：Hy2Scale 不回应经隧道发出的 ping，所以含 PING 的检测方式总会失败，iKuai 随后会把这条线路排除在分流规则之外。把 **线路检测** 改为 **HTTP + 网关** 或 **HTTP** 即可。

## L2TP 和 OpenVPN 客户端

iKuai 自带的 L2TP 和 OpenVPN 客户端（**虚拟专网 → L2TP / OpenVPN → 客户端**）同样可以拨入 Hy2Scale，服务器地址填容器 IP。

- **L2TP**：用户名 / 密码为 Hy2Scale 用户，IPsec 预共享密钥与代理页面的设置一致。iKuai 的默认设置（AES-128、MPPE）即可使用。
- **OpenVPN**：隧道协议选 UDP 或 TCP（与 Hy2Scale OpenVPN 页签的传输协议一致），隧道类型 TUN，账号认证使用 Hy2Scale 用户；CA 从下载的 `.ovpn` 配置文件中复制。iKuai 的默认设置即可使用：加密算法会协商为 AES-256-GCM，LZO 压缩可以保持开启。

连接成功后，线路显示从 Hy2Scale 地址池分配的本地 IP：

![OpenVPN 已连接](images/ikuai-v4-openvpn-connected.png)
