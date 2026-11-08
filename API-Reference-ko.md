🌐 [English](API-Reference) | [中文](API-Reference-zh) | **한국어**

# API 레퍼런스

HY2 SCALE은 `https://<호스트>:5565/scale/api/` 아래에 JSON REST API를 제공합니다(수신 주소와 기본 경로는 **설정 → 웹**의 값). 웹 UI의 모든 동작이 이 API를 거칩니다.

- API는 HTTPS로만 제공됩니다. 평문 HTTP 요청에는 `https://` 주소로 `307` 리디렉션이 응답됩니다(메서드와 본문 유지). 기본 자체 서명 인증서에서는 `curl -k`(리디렉션을 따르려면 `-kL`)를 쓰세요. TLS를 종료하는 리버스 프록시 뒤에서는 `X-Forwarded-Proto: https`를 보내세요.
- [인증이 필요 없는 엔드포인트](#인증이-필요-없는-엔드포인트)를 제외한 모든 엔드포인트에 세션 토큰이 필요합니다.
- 따로 적지 않으면 요청과 응답 본문은 JSON이고, 쓰기는 `{"status":"ok"}`로 응답하며, 오류는 4xx/5xx 상태와 평문 메시지로 응답합니다.

## 인증

### 로그인

```
POST /api/login
```

```json
{ "username": "admin", "password": "<평문의 sha256 16진수>" }
```

비밀번호는 **클라이언트에서 SHA-256 해시**한 뒤 전송하며, 서버는 해시만 저장·비교합니다. 응답:

```json
{ "token": "hex-session-token", "force_password_change": false }
```

`force_password_change: true`는 기본 `admin/admin` 자격 증명을 아직 쓰고 있다는 뜻이며, 웹 UI는 다른 작업보다 먼저 비밀번호 변경을 요구합니다.

### 토큰 사용

```
Authorization: Bearer <token>
```

토큰은 `?token=<hex>` 쿼리 매개변수(헤더를 설정할 수 없는 `EventSource`·WebSocket 클라이언트용)나 `hy2_session` 쿠키로도 받습니다. 세션은 **설정 → 웹**의 세션 시간 제한(기본 12시간) 동안 활동이 없으면 만료되며, 요청마다 연장됩니다.

```bash
TOKEN=$(curl -sk https://sg-home:5565/scale/api/login \
  -d "{\"username\":\"admin\",\"password\":\"$(printf %s 'my-password' | sha256sum | cut -d' ' -f1)\"}" \
  | jq -r .token)
curl -sk -H "Authorization: Bearer $TOKEN" https://sg-home:5565/scale/api/node
```

### 계정

| 메서드 | 경로 | 본문 / 참고 |
|--------|------|------|
| GET | `/api/me` | 로그인한 계정의 `{username}` |
| POST | `/api/logout` | 보낸 토큰의 세션을 끝냄 |
| PUT | `/api/settings/password` | `{current_password, new_username?, new_password?}` (SHA-256 16진수). 모든 세션이 끝남 |

---

## 노드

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

`limited`: 프로세스에 `NET_ADMIN`이 없음. `compat`: `NET_ADMIN`은 있지만 iptables를 쓸 수 없음. `name`은 항상 `node_id`와 같습니다.

### PUT /api/node

포함한 필드만 바뀝니다: `node_id`, `exit_node`, `hy2_user_auth`, `server` (`{listen, password, tls_cert, tls_key}`. `listen`과 `password`가 모두 비면 서버를 끔). 서버 비밀번호는 6자 이상이어야 하며 사용자 비밀번호와 같을 수 없습니다. 노드 이름을 바꾸면 모든 피어가 다시 연결됩니다.

### GET /api/stats

```json
{ "tx_bytes": 1234567890, "rx_bytes": 9876543210, "tx_rate": 0, "rx_rate": 0, "conns": 12, "exit_clients": 3 }
```

### GET /api/peers

연결된 직접 피어: `[{name, exit_node, direction, nested}]`.

---

## 토폴로지

### GET /api/topology

최상위 피어의 평면 배열이며, 각 피어에는 중첩 발견으로 보이는 피어의 `children` 트리가 붙습니다. 자기 자신이 항상 첫 번째이며 `direction: "local"`, `is_self: true`이고, 그 `children`은 인바운드 피어입니다.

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

경우에 따라 나오는 필드: `addrs`와 `ip_statuses`(다중 주소 피어), `max_rate`, `punched`, `native`(일반 Hysteria 2 서버), `incompatible`, `conflict`, `unsupported`, `restricted`, `invisible`.

### GET /api/paths/status

설정된 모든 출구 경로를 라우팅과 같은 방식으로 평가합니다.

```json
[{ "path": "us/us-east", "ok": false, "hop": 1, "reason": "nested" }]
```

`ok`가 false이면 `hop`은 라우팅이 멈추는 홉의 번호이고, `reason`은 `nested`(이전 홉의 중첩 꺼짐), `offline`, `disabled`, `loop` 중 하나입니다.

### 그래프 캔버스

토폴로지 그래프의 사용자 정의 배치이며, 노드에 저장되어 모든 세션이 같은 배치를 봅니다.

| 메서드 | 경로 | 용도 |
|--------|------|---------|
| GET | `/api/graph-canvases` | `{canvases: [{id, name, nodes, edges}]}` |
| PUT | `/api/graph-canvases/{id}` | 캔버스 하나를 만들거나 교체 (`{name, nodes, edges}`). 캔버스 수 제한에 걸리면 `409` |
| DELETE | `/api/graph-canvases/{id}` | 캔버스 하나 삭제 |
| GET | `/api/graph-canvases/stream` | SSE: 연결 시와 변경 시마다 전체 캔버스 목록 |

---

## 노드 항목 (아웃바운드 피어)

| 메서드 | 경로 |
|--------|------|
| GET | `/api/clients` (각 항목에 `connected` 포함) |
| GET | `/api/clients/{name}` |
| POST | `/api/clients` |
| PUT | `/api/clients/{name}` |
| DELETE | `/api/clients/{name}` |
| PUT | `/api/clients/{name}/disable` — `{"disabled": bool}` |

본문:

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

- 주소에는 송신 인터페이스 접미사를 붙일 수 있습니다: `host:port#iface` 또는 `host:port#iface/src`(그 인터페이스의 소스 주소). 같은 호스트를 접미사만 달리해 여러 번 쓸 수 있으며 각각 별도 경로입니다. 포트 목록이나 범위(`5565,20000-30000`)를 쓰면 포트 호핑이 켜집니다.
- `max_tx` / `max_rx`: 대역폭(바이트/초, 0 = 무제한). `bbr_profile`: `""`, `standard`, `conservative`, `aggressive`. QUIC 윈도: `init_stream_window`, `max_stream_window`, `init_conn_window`, `max_conn_window`.
- `access`: `""` = 완전한 피어(상대의 서버 비밀번호), `"user"` = 상대 노드의 사용자 자격 증명으로 노드 접속.
- `punch`(선택): `signal`은 이 노드로 끝나는 메시 경로(대체 순서), `reflectors`는 대상과 직접 연결된 노드, `binds`는 로컬 인터페이스(각각 별도의 펀칭 경로), `family`는 `ipv4`(기본) 또는 `ipv6`. 항목에 `punch`만 있어도 됩니다(주소·비밀번호 없음).
- `advanced`(선택, 초): 펀칭 재시도 최소 / 최대, 프로브 시간 제한, 펀칭 창.

### GET /api/system/interfaces

주소를 바인딩할 수 있는 인터페이스(컨테이너에서는 컨테이너 자신의 것)와 하위 인터페이스:

```json
[{ "name": "eth0", "up": true, "loopback": false, "addrs": ["172.17.0.2"] }]
```

하위 인터페이스에는 `"kind": "child"`와 `parent`가 붙습니다.

### GET /api/punch/status

```json
[{ "addr": "@punch:jp#eth0", "state": "connected", "mapping": "203.0.113.7:41234", "since": 1761600000 }]
```

`state`: `punching` | `connected` | `failed` | `waiting`. `reason`(실패 시): `refused`, `symmetric`, `no_reflector`, `no_path`, `lost`, `handshake`, `unsupported`.

## 피어 (중첩 발견)

| 메서드 | 경로 | 본문 | 용도 |
|--------|------|------|---------|
| GET | `/api/peers/{name}/peers` | | 피어가 캐시한 하위 피어 목록 |
| PUT | `/api/peers/{name}/nested` | `{"enabled": bool}` | 이 홉의 중첩 플래그 |
| PUT | `/api/peers/{name}/disable` | `{"disabled": bool}` | 이 홉을 출구에 쓰지 않음 (연결은 유지) |

`{name}`은 직접 피어 이름이거나 `/`로 구분한 하위 피어 경로(`us/us-east`, `kr/kr-r1/kr-r1-a` …)입니다. 경로의 슬래시는 `%2F`로 인코딩하세요.

---

## 인터페이스와 출구 인터페이스

[인터페이스](Interfaces-ko)를 참고하세요.

| 메서드 | 경로 | 용도 |
|--------|------|---------|
| GET | `/api/interfaces` | 시스템 인터페이스, 하위 인터페이스, 출구, 지원 여부. `punch` (펀칭 인터페이스, `""` = 기본 경로)와 `punch_enabled` (이 노드가 펀칭 연결을 허용하는지) |
| POST | `/api/interfaces` | 하위 인터페이스 생성 |
| PUT | `/api/interfaces/{name}` | 하위 인터페이스 수정 |
| DELETE | `/api/interfaces/{name}?replacement=<iface>` | 삭제. 참조는 `replacement`로 바뀜 → `{ok, rewritten}` |
| GET | `/api/interfaces/{name}/references` | 인터페이스를 쓰는 곳 |
| POST | `/api/interfaces/{name}/renew` | DHCP 임대 갱신 |
| POST | `/api/interfaces/{name}/public-ip` | 공인 주소 다시 감지 |
| PUT | `/api/egress` | `{ipv4, ipv6}`: 직접 연결 트래픽이 나가는 인터페이스 (`""` = 시스템 라우팅) |
| PUT | `/api/punch-interface` | `{name}`: 이 노드로 오는 펀칭 연결이 이쪽에서 쓰는 인터페이스. 소스 주소를 붙일 수 있음 (`"w2"`, `"eth1/192.0.2.5"`, `""` = 기본 경로). 바꾸면 이 노드로의 펀칭 연결이 닫힘 |
| GET / PUT | `/api/settings/public-ip` | `{method: "public" \| "peer+public", interval, servers[]}` (interval ≥ 60초) |

하위 인터페이스 본문:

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

`ipv4.mode`: `off` | `dhcp` | `static`, `ipv6.mode`: `off` | `slaac` | `static`. `mac`을 비우면 생성됩니다.

---

## 프록시

[프록시](Proxies-ko)를 참고하세요. 각 서버는 `GET`으로 설정을 돌려주고 `PUT`으로 다시 설정됩니다(서비스가 새 설정으로 재시작).

### SOCKS5 / HTTP

| 메서드 | 경로 |
|--------|------|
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

`protocol`: `socks5` 또는 `http`. `tls_cert`: 수신 포트를 TLS로 감쌀 인증서 ID.

### 서버 엔드포인트

| 경로 | 본문 |
|------|------|
| `/api/ss` | `{enabled, listen, method}`. `method`: `aes-128-gcm`, `aes-256-gcm`, `chacha20-ietf-poly1305`, `none` |
| `/api/trojan` | `{enabled, listen, cert_id, fallback}`. `cert_id`가 비면 Hysteria 2 서버 인증서, `fallback`은 인증되지 않은 스트림을 넘길 `host:port` |
| `/api/l2tp` | `{enabled, pool, psk, mtu}` (기본 `192.168.25.1/24`, MTU 1280) |
| `/api/ikev2` | `{enabled, mode, pool, pool6, cert_id, psk, local_id, psk_user_mode, default_exit, default_exit_paths, default_exit_mode, default_exit_policy, mtu}` |
| `/api/openvpn` | 아래 참고 |

L2TP, IKEv2, OpenVPN의 `GET` 응답에는 `running`과 `connected`(클라이언트 수)도 들어 있습니다.

IKEv2: `mode`는 `mschapv2`(EAP-MSCHAPv2. `cert_id`는 CA이며 서버 인증서가 그 CA로 서명됨) 또는 `psk`. `local_id`의 기본값은 노드 이름입니다. `psk_user_mode`: IKE ID가 사용자 이름. 꺼져 있으면 모든 클라이언트가 `default_exit*` / `default_exit_policy`로 라우팅됩니다.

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

- `proto`: `udp`, `tcp` 또는 `both`(같은 포트에서 UDP와 TCP).
- `cert_id`: CA. 서버 인증서가 그 CA로 서명됩니다.
- `control`: `""`, `tls-crypt` 또는 `tls-auth`(HMAC `auth`: 기본 `SHA1` 또는 `SHA256`). 정적 키는 필요할 때 생성되며 API로 돌려주지 않습니다(`GET`에는 `has_key`). `rotate_key: true`로 교체하며, 그 뒤에는 프로필을 다시 받아야 합니다.
- `full_tunnel` / `tunnel_ipv6` / `routes`: 서버가 클라이언트에 푸시하는 경로(redirect-gateway 또는 지정한 네트워크만). `dns`: 푸시할 DNS 서버(비우면 노드의 DNS 설정).
- `shape`: 다운스트림 패킷 패딩. `profile_extra`: 클라이언트 프로필 끝에 덧붙일 줄.

```
GET /api/openvpn/profile?endpoint=<호스트>
```

`<호스트>`로 노드에 접속하는 클라이언트용 `.ovpn` 프로필을 돌려줍니다(전송 프로토콜과 포트, 인라인 CA, `auth-user-pass`, 설정된 경우 제어 채널 키).

---

## WireGuard

[엔드포인트](Endpoints-ko)를 참고하세요.

| 메서드 | 경로 |
|--------|------|
| GET | `/api/wireguard` (서버 설정, `public_key`, `running`, `connected`, `peers`) |
| PUT | `/api/wireguard` — `{enabled, listen_port, private_key, address, address6, dns, mtu}` |
| POST | `/api/wireguard/peers` |
| PUT | `/api/wireguard/peers/{name}` |
| DELETE | `/api/wireguard/peers/{name}` |
| GET | `/api/wireguard/peers/{name}/config?endpoint=<호스트>` (text/plain WireGuard `.conf`) |
| GET | `/api/wireguard/qr?text=<URL 인코딩한 텍스트>` (텍스트의 PNG QR 코드) |
| POST | `/api/wireguard/generate-key` (`{private_key, public_key}` 반환) |

피어 본문: `{name, public_key, private_key, allowed_ips, keepalive, exit_via, exit_paths, exit_mode, exit_policy}`.

---

## 사용자

[사용자](Users-ko)를 참고하세요.

| 메서드 | 경로 |
|--------|------|
| GET | `/api/users` |
| POST | `/api/users` |
| PUT | `/api/users/{id}` |
| DELETE | `/api/users/{id}` |
| PUT | `/api/users/{id}/toggle` — `{"enabled": bool}` |
| PUT | `/api/users/{id}/reset-traffic` |
| GET | `/api/users/conflicts` (비밀번호만으로 인증하는 프로토콜에서 비밀번호가 같은 사용자) |

본문:

```json
{
  "username": "alice",
  "password": "<평문>",
  "proxy_passwords": { "ss": "<다른 비밀번호>" },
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

| 필드 | 의미 |
|---|---|
| `proxy_passwords` | 프로토콜별 비밀번호 재정의 (`hy2`, `ss`, `trojan` 등) |
| `proxy_disabled` | 이 사용자가 쓸 수 없는 프로토콜: `hy2`, `ss`, `trojan`, `socks5`, `http`, `l2tp`, `ikev2`, `openvpn` |
| `exit_paths` / `exit_mode` | 출구 경로. 모드는 `""`(첫 번째로 동작하는 경로), `quality`, `aggregate` |
| `exit_policy` | 정책 세트 ID. 설정하면 사용자 트래픽이 그 세트로 들어가고 `exit_*`는 무시됨 |
| `traffic_limit` | 바이트, 0 = 무제한 (`traffic_used`는 서버가 관리) |
| `traffic_reset` | `""`(안 함), `daily`, `weekly`, `monthly`. 노드 현지 시간 00:00에 실행 |
| `traffic_reset_day` | 주간: 1(월요일) … 7(일요일), 월간: 1 … 31(그 달의 마지막 날로 맞춤) |
| `rate_up` / `rate_down` | 사용자에게서 / 사용자에게로의 속도 제한(바이트/초), 0 = 무제한 |
| `expiry_date` | `YYYY-MM-DD`, 비우면 만료 없음 |
| `deny_internal` | 루프백, 사설, 링크 로컬 주소와 출구 자신의 네트워크를 차단 |
| `node_access` | 다른 노드와 접속 클라이언트가 이 사용자의 Hysteria 2 자격 증명으로 접속해 이 노드의 출구를 쓸 수 있음 |
| `node_access_mode` | `""` / `restricted`(트래픽만) 또는 `full`(관리, 중첩 목록, 펀칭도 허용) |

`GET /api/users`는 `traffic_used`, `traffic_reset_at`(마지막 초기화), `traffic_reset_next`도 돌려줍니다.

### 공유 사용자

| 메서드 | 경로 | 용도 |
|--------|------|---------|
| POST | `/api/users/{id}/share` | `{"chain": ["jp"], "token": "…"}`: `chain` 끝의 노드에 공유. `token`은 그 노드의 세션(그 노드가 릴레이를 신뢰하면 불필요) |
| DELETE | `/api/users/{id}` | 공유 사용자: 나가기(이 노드에서만) |
| POST | `/api/users/{id}/delete-everywhere` | 모든 멤버에서 삭제 |

`GET /api/users`의 공유 사용자에는 `shared`가 있습니다: `members`(`name`, `self`, `used`, `state` = `synced` / `pending` / `error` / `unreachable`, `error`), `total_used`, `period_start`. 이때 `traffic_used`는 합계입니다. 공유 대상은 설정 `accept_shared_users`가 켜져 있어야 합니다.

## 세션

| 메서드 | 경로 |
|--------|------|
| GET | `/api/sessions` — `{devices: [{key, username, remote_ip, protocol, connect_at, duration, conn_count, tx_bytes, rx_bytes}], total}` |
| DELETE | `/api/sessions/{key}` — 장치를 끊음. 60초 동안 다시 연결할 수 없음 |

---

## 규칙 (정책)

조건 세트와 정책 세트. [규칙](Rules-ko)을 참고하세요. `/api/rules`는 더 이상 없습니다(기존 규칙은 첫 시작 시 정책 세트 하나로 이전됨).

| 메서드 | 경로 | 용도 |
|--------|------|---------|
| GET | `/api/policy` | `{max_depth, direct, system, conditions[], policies[], migrated_notice}`. 각 세트에 `refs`(사용처), 정책 세트에는 `warnings`도 |
| PUT | `/api/policy/settings` | `{max_depth?, direct?, system?}` (`direct` = 직접 연결 입구의 정책 세트, `""` = 없음) |
| POST | `/api/policy/notice/dismiss` | 이전 안내 숨기기 |
| POST | `/api/policy/conditions` | 조건 세트 생성 |
| PUT | `/api/policy/conditions/{id}` | 조건 세트 교체 |
| DELETE | `/api/policy/conditions/{id}` | 삭제 (사용 중이면 `409`와 `refs`) |
| POST | `/api/policy/policies` | 정책 세트 생성 |
| PUT | `/api/policy/policies/{id}` | 정책 세트 교체 |
| DELETE | `/api/policy/policies/{id}` | 삭제 (사용 중이면 `409`와 `refs`) |
| POST | `/api/policy/test` | 기술한 연결을 평가 |
| GET | `/api/policy/capabilities` | 이 호스트에서 시스템 가로채기, 하트비트, DNS 프록시, GeoIP, 인터페이스 동작을 쓸 수 있는지 |
| GET | `/api/policy/interfaces` | **전달 트래픽**이 가로챌 수 있는 인터페이스 |
| GET | `/api/policy/status` | 두 가로채기 계층과 하트비트의 상태. `repairs`, `last_repair` (unix 초), `last_repaired`: 다른 프로그램이 지운 뒤 다시 넣은 가로채기 구성 요소 |

정책 세트 본문:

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

- `when`: `{type: "all"|"any", items}`, `{type: "not", item}`, `{type: "ref", ref: <조건 세트 id>}` 또는 `{type: "match", field, values}`. 필드: `src_kind`, `user`, `src_node`, `src_ip`, `src_port`, `in_iface`, `src_mac`, `proto`, `dst_ip`, `dst_port`, `dst_domain`, `dst_geo`, `dst_asn`.
- 정책 세트의 `then`: `exit`(`paths`, `mode`), `iface`(`iface`, `src`), `call`(`policy`), `default`, `deny`(`reject`: true = 거부, false = 버림) 또는 `flow`(중첩 `rules` + `default`). 조건 세트는 `{type: "result", result: bool}`로 끝납니다.
- 규칙과 세트 ID는 생략하면 생성됩니다. 검증 오류는 `400`과 `{error, path}`로 응답합니다.

`system`(가로채기): `{local: {enabled, dns, on_stop}, forward: {enabled, interfaces[], sources[], dns, on_stop}}`, `on_stop`은 `open` 또는 `block`.

`POST /api/policy/test`:

```json
{
  "start": "",
  "source": { "kind": "socks5", "user": "alice" },
  "dest": { "host": "www.netflix.com", "port": 443, "proto": "tcp" }
}
```

`start`: `""`(소스에 따라), `direct` 또는 정책 세트 ID. 응답: `{chain, terminal, reason, policy, fields}`.

---

## TLS

[TLS](TLS-ko)를 참고하세요.

| 메서드 | 경로 | 본문 |
|--------|------|------|
| GET | `/api/tls` | |
| POST | `/api/tls/import` | `{id, name, cert, key}` (PEM) |
| POST | `/api/tls/import-path` | `{id, name, cert_path, key_path}` (노드의 파일) |
| POST | `/api/tls/generate` | `{id, name, domains[], days}` 자체 서명 (기본 365일) |
| POST | `/api/tls/ca` | `{id, name, cn, org, days, key}` 새 CA. `key`: `ecdsa-p256`(기본), `rsa-2048`, `rsa-4096` |
| POST | `/api/tls/sign` | `{ca_id, id, name, cn, days}` 저장소의 CA로 서명한 인증서 |
| GET | `/api/tls/{id}/pem` | text/plain 인증서 PEM |
| DELETE | `/api/tls/{id}` | |

---

## 로그, 감사, 저장소

[감사 및 로그](Audit-and-Logs-ko)를 참고하세요. 둘 다 켜기 전에는 기록하지 않습니다.

| 메서드 | 경로 | 용도 |
|--------|------|---------|
| GET | `/api/settings/storage` | `{logs: {enabled, retention_days, max_mb}, audit: {…}}` |
| PUT | `/api/settings/storage` | 같은 형태로 부분 수정 (일 1–3650, MB 1–102400) |
| DELETE | `/api/storage/logs` | 저장된 로그 삭제 |
| DELETE | `/api/storage/audit` | 감사 기록 삭제 |
| GET | `/api/logs` | 로그 줄: `?after=<seq>` 더 새로운 줄, `?before=<seq>` 이전 줄(페이지 넘김), `?limit` (≤ 5000) |
| GET | `/api/audit` | 감사 기록, 최신순 → `{enabled, records, next_cursor, scanned, truncated}` |
| GET | `/api/audit/stats` | `{flows, up, down, top_users, top_sources, top_destinations, …}` |
| GET | `/api/audit/export?format=csv\|jsonl` | 일치하는 기록 다운로드 |

감사 필터(쿼리): `from`, `to`(Unix 밀리초), `user`, `src`, `dst`, `inbound`, `exit`, `proto`, `result`, `q`(자유 텍스트), `limit`, `cursor`.

## GeoIP

| 메서드 | 경로 | 용도 |
|--------|------|---------|
| GET | `/api/geoip/status` | `{available, mode, databases[], auto}` |
| PUT | `/api/geoip/settings` | `{"mode": "manual" \| "auto"}` |
| POST | `/api/geoip/update` | 지금 새 데이터베이스 확인 (자동 모드, `202`) |
| POST | `/api/geoip/upload` | `.mmdb` 업로드 (원본 본문 또는 multipart 필드 `file`. `.gz`, `.tar`, `.tar.gz`도 가능. 수동 모드) |
| DELETE | `/api/geoip/{kind}` | 데이터베이스 삭제: `city`, `country`, `asn` (수동 모드) |
| GET | `/api/geoip/lookup?ip=<ip>&lang=<언어>` | 주소 하나 조회 |
| POST | `/api/geoip/lookup` | `{ips: [...], lang}` (최대 512개) → `{results: {ip: …}}` |

## 도구

[도구](Tools-ko)를 참고하세요. 테스트는 `application/x-ndjson`(한 줄에 JSON 이벤트 하나)으로 스트리밍되며, 요청을 끊으면 테스트가 멈춥니다.

| 메서드 | 경로 | 쿼리 |
|--------|------|-------|
| GET | `/api/tools/info` | 이 노드에서 실행할 수 있는 것 (ICMP, raw 소켓, 터미널) |
| GET | `/api/tools/ping` | `host`, `proto`(`icmp` / `tcp`), `port`(tcp), `count`, `interval_ms`, `timeout_ms`, `size`, `family` |
| GET | `/api/tools/mtr` | `host`, `count`, `interval_ms`, `max_hops`, `family`, `dns` |
| GET | `/api/tools/speed` | `mode=node&chain=<경로>&dir=down\|up` (경로 여러 개: `paths=<경로>,<경로>&exit_mode=quality\|aggregate`, ≤ 8) 또는 `mode=url&url=<http(s) 주소>`, `seconds` (≤ 30) |
| GET | `/api/tools/terminal` | 노드의 WebSocket 셸. `cols`, `rows` |

---

## 설정

| 메서드 | 경로 | 필드 |
|--------|------|--------|
| GET / PUT | `/api/settings/node` | `dns`, `path_loss_grace_s`, `max_nested_depth`, `max_response_nodes`, `max_cache_entries`, `max_response_bytes`, `max_fetch_fan_out`, `accept_punch`, `accept_shared_users`, `auto_update_enabled`, `auto_update_time` (`HH:MM`), `auto_update_from_peers`, `relay_admin_passthrough`, `dns_resolver_enabled`, `dns_resolver_cache_ttl`, `dns_resolver_negative_ttl`, `dns_resolver_cache_size`, `dns_resolver_query_timeout_ms` |
| GET / PUT | `/api/settings/web` | `listen`, `base_path`(둘 다 재시작 필요), `https_cert_id`, `session_timeout_h`. `force_https`는 항상 `true` |
| GET / PUT | `/api/settings/ui` | 위의 모든 필드와 `public_ip`를 한 객체로 |

PUT은 필드의 일부만 받아도 되며 `{status, note}`로 응답합니다. `note`는 재시작이 필요한지 알려 줍니다.

## 유지 관리

| 메서드 | 경로 | 용도 |
|--------|------|---------|
| GET | `/api/backup` | 데이터 디렉터리의 tar 다운로드 (`bin/`, `geoip/`, `logs/`, `audit/` 제외) |
| POST | `/api/restore` | 백업 tar(≤ 50 MB)를 올려 현재 상태를 교체 |
| POST | `/api/system/restart` | 노드 재시작 |
| GET | `/api/system/arch` | `{os, arch, version, binary, binary_size, in_docker, official}` |
| GET | `/api/build-info` | 버전, 라이선스, Go 모듈, 네이티브 구성요소, 빌드 서명 (**설정 → 정보**) |
| POST | `/api/upgrade` | 릴리스 `.tar.gz`(≤ 200 MB) 업로드. 설치 후 재시작 |
| GET | `/api/upgrade/check` | GitHub 최신 릴리스와 비교 |
| POST | `/api/upgrade/download` | 노드에서 다운로드 시작 |
| GET | `/api/upgrade/status` | `{state, current, latest, asset, progress, bytes_done, bytes_total, error}` |
| GET | `/api/upgrade/events` | 같은 상태의 SSE |
| POST | `/api/upgrade/apply` | 다운로드한 릴리스를 설치하고 재시작 |
| POST | `/api/remote/push-binary` | `{chain, token, allow_unofficial}`: 이 노드의 바이너리를 `chain`의 원격 노드에 설치 |

업그레이드는 컨테이너에서만 쓸 수 있습니다(그 밖에는 `403`). 공식 빌드를 실행하는 노드는 서명이 없거나 잘못된 패키지를 `409` `{error: "unofficial", status, reason}`로 거부합니다. 그래도 설치하려면 `?allow_unofficial=1`을 붙여 다시 요청하세요.

## 진단

| 메서드 | 경로 | 용도 |
|--------|------|---------|
| POST | `/api/check-ports` | `[{port, proto, desc}]` → `{conflicts: [...]}` (이 노드에서 이미 쓰이는 포트) |
| GET | `/api/diag/resolve?name=<호스트>&exit_via=<경로>` | 노드와 같은 방식으로 이름 해석 |
| GET | `/api/diag/peer-health` | 피어별 터널 상태 |
| GET | `/api/diag/peer-latency` | 피어별 최근 지연 샘플 |
| GET | `/api/diag/peer-history?peer=<이름>` | 1분 / 1시간 / 1일 단위 이력 |
| GET | `/api/diag/peer-rebinds` | 피어별 재바인딩 횟수 |
| GET | `/api/diag/runtime` | 고루틴, 메모리, 릴레이 객체 수 |

---

## 원격 관리

```
/remote/{peer}/{sub-peer}/.../scale/...
```

메시로 도달할 수 있는 노드의 웹 UI와 API를 프록시합니다(피어 체인은 `scale`, `api` 같은 알려진 경로 구간에서 끝남). 이 노드의 세션이 필요하며, 원격 노드는 릴레이 신뢰가 켜져 있지 않으면 자체 토큰을 확인합니다.

## 인증이 필요 없는 엔드포인트

| 메서드 | 경로 | 참고 |
|--------|------|-------|
| POST | `/api/login` | |
| GET | `/api/build-id` | 제공 중인 UI의 `{build_id}`. 바뀌면 열린 탭이 새로고침됨 |
| GET | `/api/internal/peers` | 역방향 중첩 발견용 피어 목록 (릴레이 프로토콜) |
| POST | `/api/relay-passthrough-token` | 릴레이로 도착한 노드에 토큰 발급(이 노드의 릴레이 신뢰가 켜진 경우). 공개 수신 포트에서는 `404` |
| POST | `/api/shared-users/{join,sync,delete}` | 노드 간 공유 사용자 교환. 릴레이 전용(join: 릴레이 신뢰 또는 세션 필요, sync / delete: 서명) |

릴레이 전용 엔드포인트는 노드 간 프로토콜의 일부이며 자동화용이 아닙니다.
