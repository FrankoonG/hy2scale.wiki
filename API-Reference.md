🌐 [English](API-Reference) | [中文](API-Reference-zh) | [한국어](API-Reference-ko)

# API Reference

HY2 SCALE exposes a JSON REST API under `https://<host>:5565/scale/api/` (listen address and base path as set in **Settings → Web**). Everything the web UI does goes through this API.

- The API is served over HTTPS only. A plain HTTP request is answered with `307` to the `https://` URL (method and body kept). With the default self-signed certificate use `curl -k` (`-kL` to follow the redirect). Behind a TLS-terminating reverse proxy, send `X-Forwarded-Proto: https`.
- Every endpoint except those listed under [Unauthenticated endpoints](#unauthenticated-endpoints) needs a session token.
- Unless noted otherwise, request and response bodies are JSON, writes answer `{"status":"ok"}`, and errors are a plain-text message with a 4xx/5xx status.

## Authentication

### Login

```
POST /api/login
```

```json
{ "username": "admin", "password": "<sha256-hex-of-plaintext>" }
```

The password is **SHA-256 hashed by the client**; the server stores and compares only the hash. Response:

```json
{ "token": "hex-session-token", "force_password_change": false }
```

`force_password_change: true` means the default `admin/admin` credentials are still in use; the web UI asks for a new password before anything else.

### Using the token

```
Authorization: Bearer <token>
```

The token is also accepted as a `?token=<hex>` query parameter (for `EventSource` and WebSocket clients, which cannot set headers) and as the `hy2_session` cookie. A session expires after the **Settings → Web** session timeout (default 12 h) without activity; each request extends it.

```bash
TOKEN=$(curl -sk https://sg-home:5565/scale/api/login \
  -d "{\"username\":\"admin\",\"password\":\"$(printf %s 'my-password' | sha256sum | cut -d' ' -f1)\"}" \
  | jq -r .token)
curl -sk -H "Authorization: Bearer $TOKEN" https://sg-home:5565/scale/api/node
```

### Account

| Method | Path | Body / notes |
|--------|------|------|
| GET | `/api/me` | `{username}` of the signed-in account |
| POST | `/api/logout` | ends the session of the token sent |
| PUT | `/api/settings/password` | `{current_password, new_username?, new_password?}` (SHA-256 hex); ends all sessions |

---

## Node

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

`limited`: the process has no `NET_ADMIN`. `compat`: `NET_ADMIN` present but iptables unusable. `name` always equals `node_id`.

### PUT /api/node

Fields you include are changed: `node_id`, `exit_node`, `hy2_user_auth`, `server` (`{listen, password, tls_cert, tls_key}`; an empty `listen` and `password` turns the server off). The server password must be at least 6 characters and may not equal a user's password. Renaming the node reconnects all peers.

### GET /api/stats

```json
{ "tx_bytes": 1234567890, "rx_bytes": 9876543210, "tx_rate": 0, "rx_rate": 0, "conns": 12, "exit_clients": 3 }
```

### GET /api/peers

Connected direct peers: `[{name, exit_node, direction, nested}]`.

---

## Topology

### GET /api/topology

A flat array of top-level peers, each with a nested `children` tree of peers visible through nested discovery. Self comes first with `direction: "local"` and `is_self: true`; its `children` are the inbound peers.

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

Other fields when relevant: `addrs` and `ip_statuses` (multi-address peers), `max_rate`, `punched`, `native` (plain Hysteria 2 server), `incompatible`, `conflict`, `unsupported`, `restricted`, `invisible`.

### GET /api/paths/status

Evaluates every configured exit path the way routing does:

```json
[{ "path": "us/us-east", "ok": false, "hop": 1, "reason": "nested" }]
```

When `ok` is false, `hop` is the index of the hop where routing stops and `reason` is `nested` (nested off on the previous hop), `offline`, `disabled` or `loop`.

### Graph canvases

Custom layouts of the topology graph, stored on the node so every session sees the same ones.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/graph-canvases` | `{canvases: [{id, name, nodes, edges}]}` |
| PUT | `/api/graph-canvases/{id}` | create or replace one canvas (`{name, nodes, edges}`); `409` when the canvas limit is reached |
| DELETE | `/api/graph-canvases/{id}` | delete one canvas |
| GET | `/api/graph-canvases/stream` | SSE: the full canvas list on connect and after every change |

---

## Nodes (outbound peers)

| Method | Path |
|--------|------|
| GET | `/api/clients` (each entry also has `connected`) |
| GET | `/api/clients/{name}` |
| POST | `/api/clients` |
| PUT | `/api/clients/{name}` |
| DELETE | `/api/clients/{name}` |
| PUT | `/api/clients/{name}/disable` — `{"disabled": bool}` |

Body:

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

- An address may carry an outgoing-interface suffix: `host:port#iface` or `host:port#iface/src` (source address on that interface). The same host may appear several times with different suffixes; each is its own route. A port list or range (`5565,20000-30000`) enables port hopping.
- `max_tx` / `max_rx`: bandwidth in bytes/s (0 = unlimited). `bbr_profile`: `""`, `standard`, `conservative`, `aggressive`. QUIC windows: `init_stream_window`, `max_stream_window`, `init_conn_window`, `max_conn_window`.
- `access`: `""` = full peer (the remote's server password); `"user"` = node access with a user's credentials on the remote node.
- `punch` (optional): `signal`, mesh paths ending at this node, in fallback order; `reflectors`, nodes directly connected to the target; `binds`, local interfaces, each its own punched route; `family`, `ipv4` (default) or `ipv6`. An entry may have `punch` only (no address, no password).
- `advanced` (optional, seconds): punch retry min / max, probe timeout, punch window.

### GET /api/system/interfaces

Interfaces an address can be bound to (in a container, the container's own) plus child interfaces:

```json
[{ "name": "eth0", "up": true, "loopback": false, "addrs": ["172.17.0.2"] }]
```

Child interfaces carry `"kind": "child"` and `parent`.

### GET /api/punch/status

```json
[{ "addr": "@punch:jp#eth0", "state": "connected", "mapping": "203.0.113.7:41234", "since": 1761600000 }]
```

`state`: `punching` | `connected` | `failed` | `waiting`. `reason` (when failed): `refused`, `symmetric`, `no_reflector`, `no_path`, `lost`, `handshake`, `unsupported`.

## Peers (nested discovery)

| Method | Path | Body | Purpose |
|--------|------|------|---------|
| GET | `/api/peers/{name}/peers` | | the peer's cached sub-peer list |
| PUT | `/api/peers/{name}/nested` | `{"enabled": bool}` | nested flag of this hop |
| PUT | `/api/peers/{name}/disable` | `{"disabled": bool}` | stop using this hop for exits (the connection stays up) |

`{name}` is a direct peer name or a `/`-separated path to a sub-peer (`us/us-east`, `kr/kr-r1/kr-r1-a` …); URL-encode the slashes as `%2F`.

---

## Interfaces and egress

See [Interfaces](Interfaces).

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/interfaces` | system interfaces, child interfaces, egress, capability; `punch` (the punch interface, `""` = default route) and `punch_enabled` (this node accepts punched connections) |
| POST | `/api/interfaces` | create a child interface |
| PUT | `/api/interfaces/{name}` | update a child interface |
| DELETE | `/api/interfaces/{name}?replacement=<iface>` | delete; references are rewritten to `replacement` → `{ok, rewritten}` |
| GET | `/api/interfaces/{name}/references` | what uses the interface |
| POST | `/api/interfaces/{name}/renew` | renew the DHCP lease |
| POST | `/api/interfaces/{name}/public-ip` | re-detect the public address |
| PUT | `/api/egress` | `{ipv4, ipv6}`: interfaces direct traffic leaves through (`""` = system routing) |
| PUT | `/api/punch-interface` | `{name}`: the interface punched connections to this node use on this side, optionally with a source address (`"w2"`, `"eth1/192.0.2.5"`; `""` = default route). A change closes the punched connections to this node |
| GET / PUT | `/api/settings/public-ip` | `{method: "public" \| "peer+public", interval, servers[]}` (interval ≥ 60 s) |

Child interface body:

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

`ipv4.mode`: `off` | `dhcp` | `static`; `ipv6.mode`: `off` | `slaac` | `static`. An empty `mac` is generated.

---

## Proxies

See [Proxies](Proxies). Every server answers `GET` with its configuration and is reconfigured by `PUT` (the service restarts with the new settings).

### SOCKS5 / HTTP

| Method | Path |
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

`protocol`: `socks5` or `http`. `tls_cert`: a certificate ID to wrap the listener in TLS.

### Server endpoints

| Path | Body |
|------|------|
| `/api/ss` | `{enabled, listen, method}`; `method`: `aes-128-gcm`, `aes-256-gcm`, `chacha20-ietf-poly1305`, `none` |
| `/api/trojan` | `{enabled, listen, cert_id, fallback}`; `cert_id` empty = the Hysteria 2 server certificate; `fallback` = `host:port` that unauthenticated streams are passed to |
| `/api/l2tp` | `{enabled, pool, psk, mtu}` (defaults `192.168.25.1/24`, MTU 1280) |
| `/api/ikev2` | `{enabled, mode, pool, pool6, cert_id, psk, local_id, psk_user_mode, default_exit, default_exit_paths, default_exit_mode, default_exit_policy, mtu}` |
| `/api/openvpn` | see below |

The L2TP, IKEv2 and OpenVPN `GET` responses also carry `running` and `connected` (client count).

IKEv2: `mode` is `mschapv2` (EAP-MSCHAPv2; `cert_id` is a CA, the server certificate is signed from it) or `psk`. `local_id` defaults to the node name. `psk_user_mode`: the IKE identity names the user; otherwise `default_exit*` / `default_exit_policy` route all clients.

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

- `proto`: `udp`, `tcp` or `both` (UDP and TCP on the same port).
- `cert_id`: a CA; the server certificate is signed from it.
- `control`: `""`, `tls-crypt` or `tls-auth` (HMAC `auth`: `SHA1` default or `SHA256`). The static key is generated when needed and never returned (`GET` shows `has_key`); `rotate_key: true` replaces it. Profiles must be downloaded again afterwards.
- `full_tunnel` / `tunnel_ipv6` / `routes`: what the server pushes to clients (redirect-gateway, or the listed networks only). `dns`: pushed DNS servers (empty = the node's DNS setting).
- `shape`: pad downstream packets. `profile_extra`: lines appended to client profiles.

```
GET /api/openvpn/profile?endpoint=<host>
```

Returns a `.ovpn` client profile for clients reaching the node at `<host>` (transport and port, CA inline, `auth-user-pass`, the control channel key when set).

---

## WireGuard

See [Endpoints](Endpoints).

| Method | Path |
|--------|------|
| GET | `/api/wireguard` (server settings, `public_key`, `running`, `connected`, `peers`) |
| PUT | `/api/wireguard` — `{enabled, listen_port, private_key, address, address6, dns, mtu}` |
| POST | `/api/wireguard/peers` |
| PUT | `/api/wireguard/peers/{name}` |
| DELETE | `/api/wireguard/peers/{name}` |
| GET | `/api/wireguard/peers/{name}/config?endpoint=<host>` (text/plain WireGuard `.conf`) |
| GET | `/api/wireguard/qr?text=<url-encoded text>` (PNG QR code of the text) |
| POST | `/api/wireguard/generate-key` (returns `{private_key, public_key}`) |

Peer body: `{name, public_key, private_key, allowed_ips, keepalive, exit_via, exit_paths, exit_mode, exit_policy}`.

---

## Users

See [Users](Users).

| Method | Path |
|--------|------|
| GET | `/api/users` |
| POST | `/api/users` |
| PUT | `/api/users/{id}` |
| DELETE | `/api/users/{id}` |
| PUT | `/api/users/{id}/toggle` — `{"enabled": bool}` |
| PUT | `/api/users/{id}/reset-traffic` |
| GET | `/api/users/conflicts` (users sharing a password on password-only protocols) |

Body:

```json
{
  "username": "alice",
  "password": "<plaintext>",
  "proxy_passwords": { "ss": "<other password>" },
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

| Field | Meaning |
|---|---|
| `proxy_passwords` | per-protocol password overrides (`hy2`, `ss`, `trojan`, …) |
| `proxy_disabled` | protocols this user may not use: `hy2`, `ss`, `trojan`, `socks5`, `http`, `l2tp`, `ikev2`, `openvpn` |
| `exit_paths` / `exit_mode` | exit paths; mode `""` (first working path), `quality` or `aggregate` |
| `exit_policy` | a policy set ID; when set, the user's traffic enters that set and `exit_*` are ignored |
| `traffic_limit` | bytes, 0 = unlimited (`traffic_used` is server-managed) |
| `traffic_reset` | `""` (never), `daily`, `weekly`, `monthly`, at 00:00 node local time |
| `traffic_reset_day` | weekly: 1 (Monday) … 7 (Sunday); monthly: 1 … 31 (clamped to the month's last day) |
| `rate_up` / `rate_down` | rate limits in bytes/s from / to the user, 0 = unlimited |
| `expiry_date` | `YYYY-MM-DD`, empty = never |
| `deny_internal` | block loopback, private, link-local and the exit's own networks |
| `node_access` | other nodes and access clients may join with this user's Hysteria 2 credentials and use this node's exits |
| `node_access_mode` | `""` / `restricted` (traffic only) or `full` (also management, nested lists, punching) |

`GET /api/users` also returns `traffic_used`, `traffic_reset_at` (last reset) and `traffic_reset_next`.

### Shared users

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/users/{id}/share` | `{"chain": ["jp"], "token": "…"}`: share to the node at the end of `chain`; `token` is a session of that node (not needed with its relay trust) |
| DELETE | `/api/users/{id}` | on a shared user: leave (this node only) |
| POST | `/api/users/{id}/delete-everywhere` | delete it on every member |

A shared user in `GET /api/users` carries `shared`: `members` (`name`, `self`, `used`, `state` = `synced` / `pending` / `error` / `unreachable`, `error`), `total_used` and `period_start`; its `traffic_used` is the total. The target of a share needs `accept_shared_users` (settings) on.

## Sessions

| Method | Path |
|--------|------|
| GET | `/api/sessions` — `{devices: [{key, username, remote_ip, protocol, connect_at, duration, conn_count, tx_bytes, rx_bytes}], total}` |
| DELETE | `/api/sessions/{key}` — kick the device; it cannot reconnect for 60 s |

---

## Rules (policy)

Condition sets and policy sets; see [Rules](Rules). `/api/rules` no longer exists (old rules are migrated into a policy set on first start).

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/policy` | `{max_depth, direct, system, conditions[], policies[], migrated_notice}`; each set has `refs` (who uses it), policy sets also `warnings` |
| PUT | `/api/policy/settings` | `{max_depth?, direct?, system?}` (`direct` = the policy set of the direct entry, `""` = none) |
| POST | `/api/policy/notice/dismiss` | hide the migration notice |
| POST | `/api/policy/conditions` | create a condition set |
| PUT | `/api/policy/conditions/{id}` | replace a condition set |
| DELETE | `/api/policy/conditions/{id}` | delete (`409` with `refs` while in use) |
| POST | `/api/policy/policies` | create a policy set |
| PUT | `/api/policy/policies/{id}` | replace a policy set |
| DELETE | `/api/policy/policies/{id}` | delete (`409` with `refs` while in use) |
| POST | `/api/policy/test` | evaluate a described connection |
| GET | `/api/policy/capabilities` | what system capture, heartbeat, DNS proxy, GeoIP and the interface action can do here |
| GET | `/api/policy/interfaces` | interfaces **Forwarded traffic** can capture from |
| GET | `/api/policy/status` | state of both capture layers and the heartbeat; `repairs`, `last_repair` (unix seconds) and `last_repaired`: pieces of the capture put back after another program removed them |

Policy set body:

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

- `when`: `{type: "all"|"any", items}`, `{type: "not", item}`, `{type: "ref", ref: <condition set id>}` or `{type: "match", field, values}`. Fields: `src_kind`, `user`, `src_node`, `src_ip`, `src_port`, `in_iface`, `src_mac`, `proto`, `dst_ip`, `dst_port`, `dst_domain`, `dst_geo`, `dst_asn`.
- Policy set `then`: `exit` (`paths`, `mode`), `iface` (`iface`, `src`), `call` (`policy`), `default`, `deny` (`reject`: true = refuse, false = drop) or `flow` (nested `rules` + `default`). Condition sets end in `{type: "result", result: bool}`.
- Rule and set IDs are generated when omitted. Validation errors answer `400` with `{error, path}`.

`system` (capture): `{local: {enabled, dns, on_stop}, forward: {enabled, interfaces[], sources[], dns, on_stop}}`, `on_stop`: `open` or `block`.

`POST /api/policy/test`:

```json
{
  "start": "",
  "source": { "kind": "socks5", "user": "alice" },
  "dest": { "host": "www.netflix.com", "port": 443, "proto": "tcp" }
}
```

`start`: `""` (by source), `direct`, or a policy set ID. Response: `{chain, terminal, reason, policy, fields}`.

---

## TLS

See [TLS](TLS).

| Method | Path | Body |
|--------|------|------|
| GET | `/api/tls` | |
| POST | `/api/tls/import` | `{id, name, cert, key}` (PEM) |
| POST | `/api/tls/import-path` | `{id, name, cert_path, key_path}` (files on the node) |
| POST | `/api/tls/generate` | `{id, name, domains[], days}` self-signed (default 365 days) |
| POST | `/api/tls/ca` | `{id, name, cn, org, days, key}` new CA; `key`: `ecdsa-p256` (default), `rsa-2048`, `rsa-4096` |
| POST | `/api/tls/sign` | `{ca_id, id, name, cn, days}` certificate signed by a CA in the store |
| GET | `/api/tls/{id}/pem` | text/plain certificate PEM |
| DELETE | `/api/tls/{id}` | |

---

## Logs, audit and storage

See [Audit and Logs](Audit-and-Logs). Both are off until enabled.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/settings/storage` | `{logs: {enabled, retention_days, max_mb}, audit: {…}}` |
| PUT | `/api/settings/storage` | partial update of the same shape (days 1–3650, MB 1–102400) |
| DELETE | `/api/storage/logs` | delete stored logs |
| DELETE | `/api/storage/audit` | delete audit records |
| GET | `/api/logs` | log lines: `?after=<seq>` newer lines, `?before=<seq>` older lines (page back), `?limit` (≤ 5000) |
| GET | `/api/audit` | audit records, newest first → `{enabled, records, next_cursor, scanned, truncated}` |
| GET | `/api/audit/stats` | `{flows, up, down, top_users, top_sources, top_destinations, …}` |
| GET | `/api/audit/export?format=csv\|jsonl` | download the matching records |

Audit filters (query): `from`, `to` (unix ms), `user`, `src`, `dst`, `inbound`, `exit`, `proto`, `result`, `q` (free text), `limit`, `cursor`.

## GeoIP

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/geoip/status` | `{available, mode, databases[], auto}` |
| PUT | `/api/geoip/settings` | `{"mode": "manual" \| "auto"}` |
| POST | `/api/geoip/update` | check for new databases now (auto mode; `202`) |
| POST | `/api/geoip/upload` | upload a `.mmdb` (raw body or multipart field `file`; `.gz`, `.tar` and `.tar.gz` are accepted; manual mode) |
| DELETE | `/api/geoip/{kind}` | remove a database: `city`, `country` or `asn` (manual mode) |
| GET | `/api/geoip/lookup?ip=<ip>&lang=<lang>` | one address |
| POST | `/api/geoip/lookup` | `{ips: [...], lang}` (at most 512) → `{results: {ip: …}}` |

## Tools

See [Tools](Tools). The tests stream `application/x-ndjson` (one JSON event per line); closing the request stops the test.

| Method | Path | Query |
|--------|------|-------|
| GET | `/api/tools/info` | what this node can run (ICMP, raw sockets, terminal) |
| GET | `/api/tools/ping` | `host`, `proto` (`icmp` / `tcp`), `port` (tcp), `count`, `interval_ms`, `timeout_ms`, `size`, `family` |
| GET | `/api/tools/mtr` | `host`, `count`, `interval_ms`, `max_hops`, `family`, `dns` |
| GET | `/api/tools/speed` | `mode=node&chain=<path>&dir=down\|up` (several paths: `paths=<path>,<path>&exit_mode=quality\|aggregate`, ≤ 8) or `mode=url&url=<http(s) url>`, `seconds` (≤ 30) |
| GET | `/api/tools/terminal` | WebSocket shell on the node; `cols`, `rows` |

---

## Settings

| Method | Path | Fields |
|--------|------|--------|
| GET / PUT | `/api/settings/node` | `dns`, `path_loss_grace_s`, `max_nested_depth`, `max_response_nodes`, `max_cache_entries`, `max_response_bytes`, `max_fetch_fan_out`, `accept_punch`, `accept_shared_users`, `auto_update_enabled`, `auto_update_time` (`HH:MM`), `auto_update_from_peers`, `relay_admin_passthrough`, `dns_resolver_enabled`, `dns_resolver_cache_ttl`, `dns_resolver_negative_ttl`, `dns_resolver_cache_size`, `dns_resolver_query_timeout_ms` |
| GET / PUT | `/api/settings/web` | `listen`, `base_path` (both need a restart), `https_cert_id`, `session_timeout_h`; `force_https` is always `true` |
| GET / PUT | `/api/settings/ui` | all of the above plus `public_ip` in one object |

PUT accepts any subset of the fields and answers `{status, note}`; `note` says whether a restart is needed.

## Maintenance

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/backup` | download a tar of the data directory (without `bin/`, `geoip/`, `logs/`, `audit/`) |
| POST | `/api/restore` | upload a backup tar (≤ 50 MB) to replace the current state |
| POST | `/api/system/restart` | restart the node |
| GET | `/api/system/arch` | `{os, arch, version, binary, binary_size, in_docker, official}` |
| GET | `/api/build-info` | version, license, Go modules, native components, build signature (**Settings → About**) |
| POST | `/api/upgrade` | upload a release `.tar.gz` (≤ 200 MB); the node installs it and restarts |
| GET | `/api/upgrade/check` | compare with the latest GitHub release |
| POST | `/api/upgrade/download` | start downloading it on the node |
| GET | `/api/upgrade/status` | `{state, current, latest, asset, progress, bytes_done, bytes_total, error}` |
| GET | `/api/upgrade/events` | SSE of the same status |
| POST | `/api/upgrade/apply` | install the downloaded release and restart |
| POST | `/api/remote/push-binary` | `{chain, token, allow_unofficial}`: install this node's binary on the remote node at `chain` |

Upgrades are available in containers only (`403` otherwise). On a node running an official build, a package that is unsigned or has an invalid signature is refused with `409` `{error: "unofficial", status, reason}`; repeat with `?allow_unofficial=1` to install it anyway.

## Diagnostics

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/check-ports` | `[{port, proto, desc}]` → `{conflicts: [...]}` (ports already in use on this node) |
| GET | `/api/diag/resolve?name=<host>&exit_via=<path>` | resolve a name the way the node does |
| GET | `/api/diag/peer-health` | per-peer tunnel health |
| GET | `/api/diag/peer-latency` | recent latency samples per peer |
| GET | `/api/diag/peer-history?peer=<name>` | 1 min / 1 h / 1 day history buckets |
| GET | `/api/diag/peer-rebinds` | per-peer rebind counters |
| GET | `/api/diag/runtime` | goroutines, memory, relay object counts |

---

## Remote management

```
/remote/{peer}/{sub-peer}/.../scale/...
```

Proxies the web UI and API of a node reachable through the mesh (the chain of peers ends where a known path segment such as `scale` or `api` begins). It needs a session on this node; the remote node checks its own token unless it has relay trust on.

## Unauthenticated endpoints

| Method | Path | Notes |
|--------|------|-------|
| POST | `/api/login` | |
| GET | `/api/build-id` | `{build_id}` of the served UI; open tabs reload when it changes |
| GET | `/api/internal/peers` | peer list for reverse nested discovery (relay protocol) |
| POST | `/api/relay-passthrough-token` | token for a node arriving through the relay with relay trust on; `404` on the public listener |
| POST | `/api/shared-users/{join,sync,delete}` | shared-user exchange between nodes; relay only (join: needs relay trust or a session; sync / delete: signed) |

The relay-only endpoints are part of the inter-node protocol and are not meant for automation.
