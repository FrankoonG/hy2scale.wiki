🌐 [English](API-Reference) | **中文** | [한국어](API-Reference-ko)

# API 参考

HY2 SCALE 在 `https://<主机>:5565/scale/api/` 下提供 JSON REST API（监听地址和基础路径以 **设置 → Web** 中的配置为准）。Web 界面的所有操作都通过这套 API 完成。

- API 只通过 HTTPS 提供。明文 HTTP 请求会收到指向 `https://` 地址的 `307` 重定向（保留请求方法和请求体）。使用默认的自签名证书时，请用 `curl -k`（加 `-kL` 跟随重定向）。在终结 TLS 的反向代理后面时，带上 `X-Forwarded-Proto: https`。
- 除[无需认证的接口](#无需认证的接口)外，所有接口都需要会话令牌。
- 除非另有说明，请求和响应体均为 JSON，写操作成功时返回 `{"status":"ok"}`，出错时返回纯文本消息和 4xx/5xx 状态码。

## 认证

### 登录

```
POST /api/login
```

```json
{ "username": "admin", "password": "<明文密码的 sha256 十六进制>" }
```

密码**由客户端做 SHA-256 哈希**后再发送，服务端只保存和比对哈希值。响应：

```json
{ "token": "hex-session-token", "force_password_change": false }
```

`force_password_change: true` 表示仍在使用默认的 `admin/admin` 凭据，Web 界面会先要求修改密码。

### 使用令牌

```
Authorization: Bearer <token>
```

令牌也可以通过查询参数 `?token=<hex>` 传递（供无法设置请求头的 `EventSource` 和 WebSocket 客户端使用），或者放在 `hy2_session` Cookie 中。会话在无活动超过 **设置 → Web** 中的会话超时（默认 12 小时）后失效，每次请求都会延长有效期。

```bash
TOKEN=$(curl -sk https://sg-home:5565/scale/api/login \
  -d "{\"username\":\"admin\",\"password\":\"$(printf %s 'my-password' | sha256sum | cut -d' ' -f1)\"}" \
  | jq -r .token)
curl -sk -H "Authorization: Bearer $TOKEN" https://sg-home:5565/scale/api/node
```

### 账户

| 方法 | 路径 | 请求体 / 说明 |
|------|------|------|
| GET | `/api/me` | 当前登录账户的 `{username}` |
| POST | `/api/logout` | 结束所带令牌对应的会话 |
| PUT | `/api/settings/password` | `{current_password, new_username?, new_password?}`（SHA-256 十六进制）；会结束所有会话 |

---

## 节点

### GET /api/node

```json
{
  "node_id": "sg-home",
  "name": "sg-home",
  "exit_node": true,
  "hy2_user_auth": false,
  "limited": false,
  "compat": false,
  "server": {
    "listen": "0.0.0.0:5565",
    "password": "<hex>",
    "tls_cert": "/data/tls/default.crt",
    "tls_key": "/data/tls/default.key"
  },
  "active_paths": [],
  "lossless_min_version": "1.3.10",
  "version": "1.4.1"
}
```

`limited`：进程没有 `NET_ADMIN`。`compat`：有 `NET_ADMIN` 但 iptables 不可用。`name` 始终等于 `node_id`。

### PUT /api/node

只修改请求中包含的字段：`node_id`、`exit_node`、`hy2_user_auth`、`server`（`{listen, password, tls_cert, tls_key}`；`listen` 和 `password` 都为空时关闭服务器）。服务器密码至少 6 个字符，且不能与任何用户的密码相同。修改节点名称会让所有对端重新连接。

### GET /api/stats

```json
{ "tx_bytes": 1234567890, "rx_bytes": 9876543210, "tx_rate": 0, "rx_rate": 0, "conns": 12, "exit_clients": 3 }
```

### GET /api/peers

已连接的直连对端：`[{name, exit_node, direction, nested}]`。

---

## 拓扑

### GET /api/topology

返回顶层对端的扁平数组，每个对端带有嵌套的 `children` 树，包含通过嵌套发现看到的对端。本节点总是排在第一位，`direction: "local"`、`is_self: true`，它的 `children` 是入站对端。

```json
[
  { "name": "sg-home", "direction": "local", "connected": true, "is_self": true, "latency_ms": 0, "children": [] },
  {
    "name": "jp",
    "addr": "jp.example.com:5565",
    "direction": "outbound",
    "connected": true,
    "disabled": false,
    "nested": true,
    "exit_node": true,
    "latency_ms": 35,
    "version": "1.4.1",
    "tx_rate": 0,
    "rx_rate": 0,
    "egress": { "ipv4": { "ip": "203.0.113.7", "ok": true }, "ipv6": null },
    "children": [ { "name": "jp-r1", "direction": "outbound", "latency_ms": 73 } ]
  }
]
```

视情况出现的其他字段：`addrs` 和 `ip_statuses`（多地址对端）、`max_rate`、`punched`、`native`（普通 Hysteria 2 服务器）、`incompatible`、`conflict`、`unsupported`、`restricted`、`invisible`。

### GET /api/paths/status

按路由的判断方式检查所有已配置的出口路径：

```json
[{ "path": "us/us-east", "ok": false, "hop": 1, "reason": "nested" }]
```

`ok` 为 false 时，`hop` 是路由中断处的跳序号，`reason` 为 `nested`（上一跳未开启嵌套）、`offline`、`disabled` 或 `loop`。

### 拓扑画布

拓扑图的自定义布局保存在节点上，所有会话看到的都一样。

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/api/graph-canvases` | `{canvases: [{id, name, nodes, edges}]}` |
| PUT | `/api/graph-canvases/{id}` | 创建或替换一个画布（`{name, nodes, edges}`）；达到画布数量上限时返回 `409` |
| DELETE | `/api/graph-canvases/{id}` | 删除一个画布 |
| GET | `/api/graph-canvases/stream` | SSE：连接时以及每次变更后推送完整的画布列表 |

---

## 节点条目（出站对端）

| 方法 | 路径 |
|------|------|
| GET | `/api/clients`（每项另带 `connected`） |
| GET | `/api/clients/{name}` |
| POST | `/api/clients` |
| PUT | `/api/clients/{name}` |
| DELETE | `/api/clients/{name}` |
| PUT | `/api/clients/{name}/disable` — `{"disabled": bool}` |

请求体：

```json
{
  "name": "jp",
  "addrs": ["jp.example.com:5565", "jp2.example.com:5565,20000-30000"],
  "password": "<hy2-password>",
  "sni": "jp.example.com",
  "insecure": false,
  "ca": "",
  "max_tx": 0,
  "max_rx": 0,
  "fast_open": false,
  "bbr_profile": "",
  "access": "",
  "punch": {
    "signal": ["r1/jp"],
    "reflectors": ["r1"],
    "binds": ["eth0"],
    "family": "ipv4"
  },
  "advanced": {
    "punch_retry_min": 5,
    "punch_retry_max": 300,
    "probe_timeout": 5,
    "punch_window": 5
  }
}
```

- 地址可以带出口网卡后缀：`host:port#iface` 或 `host:port#iface/src`（该网卡上的源地址）。同一主机可以用不同后缀出现多次，每个都是独立的线路。端口写成列表或范围（`5565,20000-30000`）即启用端口跳跃。
- `max_tx` / `max_rx`：带宽，单位字节/秒（0 = 不限）。`bbr_profile`：`""`、`standard`、`conservative`、`aggressive`。QUIC 窗口：`init_stream_window`、`max_stream_window`、`init_conn_window`、`max_conn_window`。
- `access`：`""` = 完整对端（使用对方的服务器密码）；`"user"` = 用对方节点上某个用户的凭据进行节点接入。
- `punch`（可选）：`signal` 是以目标节点结尾的网格路径，按回退顺序排列；`reflectors` 是与目标直接相连的节点；`binds` 是本地网卡，每个对应一条打洞线路；`family` 为 `ipv4`（默认）或 `ipv6`。条目可以只有 `punch`（没有地址和密码）。
- `advanced`（可选，单位秒）：打洞重试最小 / 最大间隔、探测超时、打洞窗口。

### GET /api/system/interfaces

地址可以绑定的网卡（在容器内为容器自己的网卡）以及子接口：

```json
[{ "name": "eth0", "up": true, "loopback": false, "addrs": ["172.17.0.2"] }]
```

子接口带有 `"kind": "child"` 和 `parent`。

### GET /api/punch/status

```json
[{ "addr": "@punch:jp#eth0", "state": "connected", "mapping": "203.0.113.7:41234", "since": 1761600000 }]
```

`state`：`punching` | `connected` | `failed` | `waiting`。`reason`（失败时）：`refused`、`symmetric`、`no_reflector`、`no_path`、`lost`、`handshake`、`unsupported`。

## 对端（嵌套发现）

| 方法 | 路径 | 请求体 | 用途 |
|------|------|------|------|
| GET | `/api/peers/{name}/peers` | | 该对端缓存的下级对端列表 |
| PUT | `/api/peers/{name}/nested` | `{"enabled": bool}` | 这一跳的嵌套开关 |
| PUT | `/api/peers/{name}/disable` | `{"disabled": bool}` | 不再把这一跳用作出口（连接保持） |

`{name}` 可以是直连对端名，也可以是用 `/` 分隔的下级对端路径（`us/us-east`、`kr/kr-r1/kr-r1-a` …）；路径中的斜杠需要编码为 `%2F`。

---

## 接口与出口网卡

详见[接口](Interfaces-zh)。

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/api/interfaces` | 系统接口、子接口、出口网卡和能力信息；`punch`（打洞网卡，`""` = 默认路由）和 `punch_enabled`（本节点是否接受打洞连接） |
| POST | `/api/interfaces` | 创建子接口 |
| PUT | `/api/interfaces/{name}` | 修改子接口 |
| DELETE | `/api/interfaces/{name}?replacement=<iface>` | 删除；引用处改为 `replacement` → `{ok, rewritten}` |
| GET | `/api/interfaces/{name}/references` | 哪些配置引用了该接口 |
| POST | `/api/interfaces/{name}/renew` | 续租 DHCP |
| POST | `/api/interfaces/{name}/public-ip` | 重新检测公网地址 |
| PUT | `/api/egress` | `{ipv4, ipv6}`：直连流量的出口网卡（`""` = 按系统路由） |
| PUT | `/api/punch-interface` | `{name}`：到本节点的打洞连接在本机一侧使用的接口，可带源地址（`"w2"`、`"eth1/192.0.2.5"`；`""` = 默认路由）。更改会关闭到本节点的打洞连接 |
| GET / PUT | `/api/settings/public-ip` | `{method: "public" \| "peer+public", interval, servers[]}`（interval ≥ 60 秒） |

子接口请求体：

```json
{
  "name": "lan2",
  "parent": "eth0",
  "mode": "builtin",
  "mac": "",
  "vlan": { "enabled": false, "id": 0 },
  "mtu": 0,
  "enabled": true,
  "ipv4": { "mode": "dhcp", "addrs": [], "gateway": "", "dns": [], "hostname": "", "client_id": "" },
  "ipv6": { "mode": "slaac", "addrs": [], "gateway": "", "dns": [] }
}
```

`ipv4.mode`：`off` | `dhcp` | `static`；`ipv6.mode`：`off` | `slaac` | `static`。`mac` 为空时自动生成。

---

## 代理

详见[代理](Proxies-zh)。各服务器用 `GET` 读取配置，用 `PUT` 修改配置（服务会按新配置重启）。

### SOCKS5 / HTTP

| 方法 | 路径 |
|------|------|
| GET | `/api/proxies` |
| POST | `/api/proxies` |
| PUT | `/api/proxies/{id}` |
| DELETE | `/api/proxies/{id}` |

```json
{
  "id": "socks5",
  "protocol": "socks5",
  "listen": "0.0.0.0:1080",
  "enabled": true,
  "tls_cert": "",
  "exit_paths": [],
  "exit_mode": "",
  "exit_policy": ""
}
```

`protocol`：`socks5` 或 `http`。`tls_cert`：证书 ID，设置后监听端口套上 TLS。

### 服务器接口

| 路径 | 请求体 |
|------|------|
| `/api/ss` | `{enabled, listen, method}`；`method`：`aes-128-gcm`、`aes-256-gcm`、`chacha20-ietf-poly1305`、`none` |
| `/api/trojan` | `{enabled, listen, cert_id, fallback}`；`cert_id` 为空时使用 Hysteria 2 服务器的证书；`fallback` 为认证失败的连接转交的 `host:port` |
| `/api/l2tp` | `{enabled, pool, psk, mtu}`（默认 `192.168.25.1/24`，MTU 1280） |
| `/api/ikev2` | `{enabled, mode, pool, pool6, cert_id, psk, local_id, psk_user_mode, default_exit, default_exit_paths, default_exit_mode, default_exit_policy, mtu}` |
| `/api/openvpn` | 见下文 |

L2TP、IKEv2 和 OpenVPN 的 `GET` 响应还带有 `running` 和 `connected`（客户端数）。

IKEv2：`mode` 为 `mschapv2`（EAP-MSCHAPv2；`cert_id` 是一个 CA，服务器证书由它签发）或 `psk`。`local_id` 默认为节点名称。`psk_user_mode`：IKE 身份标识即用户名；未开启时，所有客户端按 `default_exit*` / `default_exit_policy` 路由。

### OpenVPN

```json
{
  "enabled": true,
  "port": 1194,
  "proto": "udp",
  "listen_ip": "",
  "pool": "10.8.0.1/24",
  "pool6": "fd00:8::1/64",
  "cert_id": "sg-ca",
  "mtu": 1400,
  "dns": [],
  "control": "",
  "auth": "",
  "shape": false,
  "full_tunnel": true,
  "tunnel_ipv6": true,
  "routes": [],
  "profile_extra": "",
  "rotate_key": false
}
```

- `proto`：`udp`、`tcp` 或 `both`（UDP 和 TCP 使用同一端口）。
- `cert_id`：一个 CA，服务器证书由它签发。
- `control`：`""`、`tls-crypt` 或 `tls-auth`（HMAC 摘要 `auth`：默认 `SHA1`，可选 `SHA256`）。静态密钥在需要时自动生成，不会通过 API 返回（`GET` 中显示 `has_key`）；`rotate_key: true` 更换密钥，之后需要重新下载客户端配置。
- `full_tunnel` / `tunnel_ipv6` / `routes`：服务端推送给客户端的路由（redirect-gateway，或只推送列出的网段）。`dns`：推送的 DNS 服务器（为空时使用节点的 DNS 设置）。
- `shape`：对下行数据包做填充。`profile_extra`：追加到客户端配置末尾的内容。

```
GET /api/openvpn/profile?endpoint=<主机>
```

返回供客户端通过 `<主机>` 连接本节点的 `.ovpn` 配置文件（含传输协议和端口、内联 CA、`auth-user-pass`，以及已设置的控制通道密钥）。

---

## WireGuard

详见[端点](Endpoints-zh)。

| 方法 | 路径 |
|------|------|
| GET | `/api/wireguard`（服务器设置、`public_key`、`running`、`connected`、`peers`） |
| PUT | `/api/wireguard` — `{enabled, listen_port, private_key, address, address6, dns, mtu}` |
| POST | `/api/wireguard/peers` |
| PUT | `/api/wireguard/peers/{name}` |
| DELETE | `/api/wireguard/peers/{name}` |
| GET | `/api/wireguard/peers/{name}/config?endpoint=<主机>`（text/plain 的 WireGuard `.conf`） |
| GET | `/api/wireguard/qr?text=<URL 编码的文本>`（该文本的 PNG 二维码） |
| POST | `/api/wireguard/generate-key`（返回 `{private_key, public_key}`） |

对端请求体：`{name, public_key, private_key, allowed_ips, keepalive, exit_via, exit_paths, exit_mode, exit_policy}`。

---

## 用户

详见[用户](Users-zh)。

| 方法 | 路径 |
|------|------|
| GET | `/api/users` |
| POST | `/api/users` |
| PUT | `/api/users/{id}` |
| DELETE | `/api/users/{id}` |
| PUT | `/api/users/{id}/toggle` — `{"enabled": bool}` |
| PUT | `/api/users/{id}/reset-traffic` |
| GET | `/api/users/conflicts`（在仅凭密码认证的协议上密码相同的用户） |

请求体：

```json
{
  "username": "alice",
  "password": "<明文>",
  "proxy_passwords": { "ss": "<另一个密码>" },
  "proxy_disabled": ["l2tp"],
  "exit_paths": ["us/us-east"],
  "exit_mode": "",
  "exit_policy": "",
  "traffic_limit": 536870912000,
  "traffic_reset": "monthly",
  "traffic_reset_day": 1,
  "rate_up": 0,
  "rate_down": 1250000,
  "expiry_date": "2026-12-31",
  "deny_internal": true,
  "node_access": false,
  "node_access_mode": "",
  "enabled": true
}
```

| 字段 | 含义 |
|---|---|
| `proxy_passwords` | 按协议覆盖密码（`hy2`、`ss`、`trojan` 等） |
| `proxy_disabled` | 该用户不能使用的协议：`hy2`、`ss`、`trojan`、`socks5`、`http`、`l2tp`、`ikev2`、`openvpn` |
| `exit_paths` / `exit_mode` | 出口路径；模式为 `""`（第一条可用路径）、`quality` 或 `aggregate` |
| `exit_policy` | 策略集 ID；设置后该用户的流量进入这个策略集，`exit_*` 被忽略 |
| `traffic_limit` | 字节，0 = 不限（`traffic_used` 由服务端维护） |
| `traffic_reset` | `""`（不重置）、`daily`、`weekly`、`monthly`，在节点本地时间 00:00 执行 |
| `traffic_reset_day` | 每周：1（周一）… 7（周日）；每月：1 … 31（超过当月天数时按最后一天） |
| `rate_up` / `rate_down` | 上行 / 下行限速，单位字节/秒，0 = 不限 |
| `expiry_date` | `YYYY-MM-DD`，为空表示永不过期 |
| `deny_internal` | 禁止访问回环、私有、链路本地地址以及出口节点自身所在的网络 |
| `node_access` | 其他节点和接入客户端可以用该用户的 Hysteria 2 凭据接入，并使用本节点的出口 |
| `node_access_mode` | `""` / `restricted`（仅流量）或 `full`（另含管理、嵌套列表和经由打洞） |

`GET /api/users` 还会返回 `traffic_used`、`traffic_reset_at`（上次重置时间）和 `traffic_reset_next`。

### 共享用户

| 方法 | 路径 | 用途 |
|--------|------|---------|
| POST | `/api/users/{id}/share` | `{"chain": ["jp"], "token": "…"}`：分享给 `chain` 末端的节点；`token` 为该节点的会话（对方开启 relay 信任时不需要） |
| DELETE | `/api/users/{id}` | 对共享用户：退出（仅本节点） |
| POST | `/api/users/{id}/delete-everywhere` | 在所有成员上删除 |

`GET /api/users` 中的共享用户带有 `shared`：`members`（`name`、`self`、`used`、`state` = `synced` / `pending` / `error` / `unreachable`、`error`）、`total_used` 和 `period_start`；其 `traffic_used` 为总用量。分享的目标需要开启设置 `accept_shared_users`。

## 会话

| 方法 | 路径 |
|------|------|
| GET | `/api/sessions` — `{devices: [{key, username, remote_ip, protocol, connect_at, duration, conn_count, tx_bytes, rx_bytes}], total}` |
| DELETE | `/api/sessions/{key}` — 踢下该设备，60 秒内无法重新连接 |

---

## 规则（策略）

条件集和策略集，详见[规则](Rules-zh)。`/api/rules` 已不存在（旧规则在首次启动时迁移为一个策略集）。

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/api/policy` | `{max_depth, direct, system, conditions[], policies[], migrated_notice}`；每个集合带 `refs`（引用方），策略集另带 `warnings` |
| PUT | `/api/policy/settings` | `{max_depth?, direct?, system?}`（`direct` = 直连入口使用的策略集，`""` = 无） |
| POST | `/api/policy/notice/dismiss` | 关闭迁移提示 |
| POST | `/api/policy/conditions` | 创建条件集 |
| PUT | `/api/policy/conditions/{id}` | 替换条件集 |
| DELETE | `/api/policy/conditions/{id}` | 删除（仍被引用时返回 `409` 和 `refs`） |
| POST | `/api/policy/policies` | 创建策略集 |
| PUT | `/api/policy/policies/{id}` | 替换策略集 |
| DELETE | `/api/policy/policies/{id}` | 删除（仍被引用时返回 `409` 和 `refs`） |
| POST | `/api/policy/test` | 对描述的连接做一次判定 |
| GET | `/api/policy/capabilities` | 本机上系统拦截、心跳、DNS 代理、GeoIP 和网卡动作的可用情况 |
| GET | `/api/policy/interfaces` | **转发流量** 可以拦截的接口 |
| GET | `/api/policy/status` | 两层拦截和心跳的当前状态；`repairs`、`last_repair`（unix 秒）和 `last_repaired`：被其他程序删除后又补回的拦截部件 |

策略集请求体：

```json
{
  "name": "Streaming",
  "rules": [
    {
      "name": "Netflix via US",
      "enabled": true,
      "when": { "type": "match", "field": "dst_domain", "values": ["netflix.com"] },
      "then": { "type": "exit", "paths": ["us"], "mode": "" }
    }
  ],
  "default": { "type": "default" }
}
```

- `when`：`{type: "all"|"any", items}`、`{type: "not", item}`、`{type: "ref", ref: <条件集 id>}` 或 `{type: "match", field, values}`。字段：`src_kind`、`user`、`src_node`、`src_ip`、`src_port`、`in_iface`、`src_mac`、`proto`、`dst_ip`、`dst_port`、`dst_domain`、`dst_geo`、`dst_asn`。
- 策略集的 `then`：`exit`（`paths`、`mode`）、`iface`（`iface`、`src`）、`call`（`policy`）、`default`、`deny`（`reject`：true = 拒绝，false = 丢弃）或 `flow`（嵌套的 `rules` + `default`）。条件集以 `{type: "result", result: bool}` 结束。
- 规则和集合的 ID 省略时自动生成。校验失败返回 `400` 和 `{error, path}`。

`system`（系统拦截）：`{local: {enabled, dns, on_stop}, forward: {enabled, interfaces[], sources[], dns, on_stop}}`，`on_stop` 为 `open` 或 `block`。

`POST /api/policy/test`：

```json
{
  "start": "",
  "source": { "kind": "socks5", "user": "alice" },
  "dest": { "host": "www.netflix.com", "port": 443, "proto": "tcp" }
}
```

`start`：`""`（按来源决定）、`direct` 或某个策略集 ID。响应：`{chain, terminal, reason, policy, fields}`。

---

## TLS

详见 [TLS](TLS-zh)。

| 方法 | 路径 | 请求体 |
|------|------|------|
| GET | `/api/tls` | |
| POST | `/api/tls/import` | `{id, name, cert, key}`（PEM） |
| POST | `/api/tls/import-path` | `{id, name, cert_path, key_path}`（节点上的文件） |
| POST | `/api/tls/generate` | `{id, name, domains[], days}` 自签名证书（默认 365 天） |
| POST | `/api/tls/ca` | `{id, name, cn, org, days, key}` 新建 CA；`key`：`ecdsa-p256`（默认）、`rsa-2048`、`rsa-4096` |
| POST | `/api/tls/sign` | `{ca_id, id, name, cn, days}` 由证书库中的 CA 签发证书 |
| GET | `/api/tls/{id}/pem` | text/plain 的证书 PEM |
| DELETE | `/api/tls/{id}` | |

---

## 日志、审计与存储

详见[审计与日志](Audit-and-Logs-zh)。两者在开启前都不记录。

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/api/settings/storage` | `{logs: {enabled, retention_days, max_mb}, audit: {…}}` |
| PUT | `/api/settings/storage` | 按同样结构部分更新（天数 1–3650，MB 1–102400） |
| DELETE | `/api/storage/logs` | 删除已保存的日志 |
| DELETE | `/api/storage/audit` | 删除审计记录 |
| GET | `/api/logs` | 日志行：`?after=<seq>` 取更新的行，`?before=<seq>` 向前翻页，`?limit`（≤ 5000） |
| GET | `/api/audit` | 审计记录，最新的在前 → `{enabled, records, next_cursor, scanned, truncated}` |
| GET | `/api/audit/stats` | `{flows, up, down, top_users, top_sources, top_destinations, …}` |
| GET | `/api/audit/export?format=csv\|jsonl` | 下载匹配的记录 |

审计过滤条件（查询参数）：`from`、`to`（Unix 毫秒）、`user`、`src`、`dst`、`inbound`、`exit`、`proto`、`result`、`q`（全文）、`limit`、`cursor`。

## GeoIP

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/api/geoip/status` | `{available, mode, databases[], auto}` |
| PUT | `/api/geoip/settings` | `{"mode": "manual" \| "auto"}` |
| POST | `/api/geoip/update` | 立即检查数据库更新（自动模式；返回 `202`） |
| POST | `/api/geoip/upload` | 上传 `.mmdb`（原始请求体或 multipart 字段 `file`；也接受 `.gz`、`.tar`、`.tar.gz`；手动模式） |
| DELETE | `/api/geoip/{kind}` | 删除数据库：`city`、`country` 或 `asn`（手动模式） |
| GET | `/api/geoip/lookup?ip=<ip>&lang=<语言>` | 查询单个地址 |
| POST | `/api/geoip/lookup` | `{ips: [...], lang}`（最多 512 个）→ `{results: {ip: …}}` |

## 工具

详见[工具](Tools-zh)。测试接口以 `application/x-ndjson` 流式返回（每行一个 JSON 事件），断开请求即停止测试。

| 方法 | 路径 | 查询参数 |
|------|------|-------|
| GET | `/api/tools/info` | 本节点能运行什么（ICMP、原始套接字、终端） |
| GET | `/api/tools/ping` | `host`、`proto`（`icmp` / `tcp`）、`port`（tcp）、`count`、`interval_ms`、`timeout_ms`、`size`、`family` |
| GET | `/api/tools/mtr` | `host`、`count`、`interval_ms`、`max_hops`、`family`、`dns` |
| GET | `/api/tools/speed` | `mode=node&chain=<路径>&dir=down\|up`（多条路径：`paths=<路径>,<路径>&exit_mode=quality\|aggregate`，≤ 8）或 `mode=url&url=<http(s) 地址>`，`seconds`（≤ 30） |
| GET | `/api/tools/terminal` | 节点上的 WebSocket 终端；`cols`、`rows` |

---

## 设置

| 方法 | 路径 | 字段 |
|------|------|------|
| GET / PUT | `/api/settings/node` | `dns`、`path_loss_grace_s`、`max_nested_depth`、`max_response_nodes`、`max_cache_entries`、`max_response_bytes`、`max_fetch_fan_out`、`accept_punch`、`accept_shared_users`、`auto_update_enabled`、`auto_update_time`（`HH:MM`）、`auto_update_from_peers`、`relay_admin_passthrough`、`dns_resolver_enabled`、`dns_resolver_cache_ttl`、`dns_resolver_negative_ttl`、`dns_resolver_cache_size`、`dns_resolver_query_timeout_ms` |
| GET / PUT | `/api/settings/web` | `listen`、`base_path`（两者需要重启）、`https_cert_id`、`session_timeout_h`；`force_https` 始终为 `true` |
| GET / PUT | `/api/settings/ui` | 以上全部字段加上 `public_ip`，合并为一个对象 |

PUT 接受任意字段子集，返回 `{status, note}`，`note` 说明是否需要重启。

## 维护

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/api/backup` | 下载数据目录的 tar 包（不含 `bin/`、`geoip/`、`logs/`、`audit/`） |
| POST | `/api/restore` | 上传备份 tar 包（≤ 50 MB）替换当前状态 |
| POST | `/api/system/restart` | 重启节点 |
| GET | `/api/system/arch` | `{os, arch, version, binary, binary_size, in_docker, official}` |
| GET | `/api/build-info` | 版本、许可、Go 模块、原生组件、构建签名（**设置 → 关于**） |
| POST | `/api/upgrade` | 上传发布版 `.tar.gz`（≤ 200 MB），节点安装后重启 |
| GET | `/api/upgrade/check` | 与 GitHub 上的最新发布版比较 |
| POST | `/api/upgrade/download` | 在节点上开始下载 |
| GET | `/api/upgrade/status` | `{state, current, latest, asset, progress, bytes_done, bytes_total, error}` |
| GET | `/api/upgrade/events` | 同一状态的 SSE |
| POST | `/api/upgrade/apply` | 安装已下载的版本并重启 |
| POST | `/api/remote/push-binary` | `{chain, token, allow_unofficial}`：把本节点的二进制安装到 `chain` 所指的远程节点 |

升级只在容器中可用（否则返回 `403`）。运行官方构建的节点收到未签名或签名无效的升级包时返回 `409` `{error: "unofficial", status, reason}`；带上 `?allow_unofficial=1` 重试即可强制安装。

## 诊断

| 方法 | 路径 | 用途 |
|------|------|------|
| POST | `/api/check-ports` | `[{port, proto, desc}]` → `{conflicts: [...]}`（本节点上已被占用的端口） |
| GET | `/api/diag/resolve?name=<主机名>&exit_via=<路径>` | 按节点的方式解析域名 |
| GET | `/api/diag/peer-health` | 各对端隧道的健康状况 |
| GET | `/api/diag/peer-latency` | 各对端最近的延迟采样 |
| GET | `/api/diag/peer-history?peer=<名称>` | 1 分钟 / 1 小时 / 1 天粒度的历史数据 |
| GET | `/api/diag/peer-rebinds` | 各对端的重绑定计数 |
| GET | `/api/diag/runtime` | goroutine、内存、中继对象数量 |

---

## 远程管理

```
/remote/{peer}/{sub-peer}/.../scale/...
```

代理经网格可达的节点的 Web 界面和 API（对端链在遇到 `scale`、`api` 等已知路径段时结束）。需要本节点的会话；远程节点会校验它自己的令牌，除非它开启了 relay 信任。

## 无需认证的接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/login` | |
| GET | `/api/build-id` | 当前界面的 `{build_id}`；变化时已打开的页面会自动刷新 |
| GET | `/api/internal/peers` | 供反向嵌套发现使用的对端列表（中继协议） |
| POST | `/api/relay-passthrough-token` | 为经中继到达、且本节点开启了 relay 信任的节点签发令牌；在公网监听端口上返回 `404` |
| POST | `/api/shared-users/{join,sync,delete}` | 节点间交换共享用户；仅限中继（join：需要 relay 信任或会话；sync / delete：签名） |

仅限中继的接口属于节点间协议的一部分，不适合用于自动化。
