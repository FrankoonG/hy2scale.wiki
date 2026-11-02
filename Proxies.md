🌐 [English](Proxies) | [中文](Proxies-zh) | [한국어](Proxies-ko)

# Proxies

The Proxies page has one tab per inbound proxy or VPN protocol: **Hysteria 2**, **SOCKS5**, **HTTP**, **Shadowsocks**, **Trojan**, **L2TP**, **IKEv2/IPsec** and **OpenVPN**. All of them authenticate against the [Users](Users) database, and each user's traffic follows that user's exit (exit group or policy set), rate limits and traffic quota.

WireGuard moved to the [Endpoints](Endpoints) page in 1.4.0.

![Proxies — Hysteria 2 tab](images/proxies-hy2.png)

## Protocol overview

| Protocol | Default port | Auth | Client |
|----------|--------------|------|--------|
| Hysteria 2 | 5565/udp | password | Hysteria 2 client |
| SOCKS5 | 1080/tcp | username + password | any SOCKS5 client |
| HTTP | 8080/tcp | username + password (Basic) | browsers, curl, OS proxy settings |
| Shadowsocks | 8388/tcp+udp | password as AEAD key | Shadowsocks client |
| Trojan | 443/tcp | password over TLS | Trojan client (`trojan://` link) |
| L2TP/IPsec | 500 + 4500/udp | IPsec PSK + username / password | built-in OS VPN, routers |
| IKEv2/IPsec | 500 + 4500/udp | EAP-MSCHAPv2 or PSK | built-in OS VPN, routers |
| OpenVPN | 1194/udp, tcp or both | username / password | OpenVPN 2.4+ and OpenVPN Connect (`.ovpn`) |

The share links of the password-based proxies (Hysteria 2, Shadowsocks, Trojan, SOCKS5, HTTP) are in each user's details on the [Users](Users#user-details) page.

### Userspace VPN servers

L2TP/IPsec, IKEv2/IPsec and OpenVPN run entirely in userspace (based on the MIT-licensed [veepin](https://github.com/xen0bit/veepin) library, vendored and patched in-tree). They need no `NET_ADMIN`, no `/dev/ppp`, no `/dev/net/tun`, no privileged mode, no `--network host` and no kernel modules (`l2tp_ppp`, `xfrm`). Plain port mapping in bridge mode is enough, and they also run with `--cap-drop ALL`. See [Installation](Installation#bridge-mode-vpn--proxies).

- IKEv2 and L2TP/IPsec share UDP 500 + 4500 and can be enabled at the same time.
- The user's exit (exit group with Direct / Quality / Aggregate, or policy set) applies to TCP and UDP inside the tunnels. UDP inside the tunnels counts toward the user's traffic.
- Each VPN tab title shows a status badge: **Running** or **N connected**.

Single-stream throughput measured on a test VM, for reference: IKEv2 ≈ 436 Mbit/s, L2TP ≈ 410 Mbit/s, OpenVPN ≈ 439 Mbit/s.

---

## Hysteria 2

Every node runs a Hysteria 2 QUIC server (default port 5565). It carries mesh relay traffic between nodes and also serves Hysteria 2 clients.

The tab shows **Server Status** and **Listen Address** read-only; they are set in **Edit Local Node** on the [Nodes](Nodes) page, together with the TLS certificate.

| Field | Description |
|-------|-------------|
| Allow User Auth | Hysteria 2 clients sign in with a user's password; each user's traffic follows that user's exit |

- A user's Hysteria 2 password can be overridden on the **Proxy Auth** tab of the user dialog.
- The same credentials let another HY2 SCALE node connect with [node access](Users#node-access) when that is enabled for the user.

---

## SOCKS5

A SOCKS5 proxy with RFC 1929 username / password authentication.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | off | toggle |
| Listen Address | `0.0.0.0:1080` | bind address |
| TLS Certificate | No TLS (plain) | optional; wraps SOCKS5 in TLS |

- CONNECT to IPv4, IPv6 and host name targets.
- Live devices appear in each user's details on the [Users](Users) page.

---

## HTTP

An HTTP forward proxy and `CONNECT` tunnel with Basic authentication.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | off | toggle |
| Listen Address | `0.0.0.0:8080` | bind address |
| TLS Certificate | No TLS (plain) | optional; turns the listener into an HTTPS proxy |

---

## Shadowsocks

An AEAD Shadowsocks server (TCP and UDP). Each user's password is the key; the server identifies the client by trying the keys of all enabled users.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | off | toggle |
| Listen Address | `0.0.0.0:8388` | bind address |
| Encryption Method | `aes-256-gcm` | see below |

| Method | Description |
|--------|-------------|
| `aes-128-gcm` | AES-128-GCM |
| `aes-256-gcm` | AES-256-GCM |
| `chacha20-ietf-poly1305` | ChaCha20-Poly1305 |
| `none` | no encryption (testing only) |

Saving restarts the server and drops open connections.

---

## Trojan

A Trojan server over TLS (new in 1.4.0). Users are identified by their password, like Shadowsocks; the password can be overridden per user on the **Proxy Auth** tab.

![Proxies — Trojan tab](images/proxies-trojan.png)

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | off | toggle |
| Listen Address | `0.0.0.0:443` | TCP bind address |
| TLS Certificate | Default | required; a certificate from the [TLS](TLS) page (only certificates with a private key are listed) |
| Fallback Address | — | `host:port` that receives connections failing authentication, e.g. `127.0.0.1:80` |

- TCP (CONNECT) and UDP (UDP ASSOCIATE inside the TLS stream).
- Without a fallback address, connections that fail authentication are closed. With one, they are passed on unchanged, so the port answers like an ordinary TLS service.
- Share link format: `trojan://<password>@<host>:<port>?security=tls&sni=<host>&allowInsecure=1#<username>`. Use a certificate that clients trust if they should not skip verification.

---

## L2TP/IPsec

L2TP over IPsec (IKEv1) for the built-in VPN clients of Windows, macOS, iOS and Android. Only UDP 500 + 4500 are used, shared with IKEv2.

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | off | toggle |
| Address Pool (CIDR) | `192.168.25.1/24` | client addresses |
| IPsec Pre-Shared Key | — | required |
| MTU | `1280` | PPP MTU |

Users sign in with their username and password (MS-CHAPv2).

### Client

1. Enable L2TP and set the **IPsec Pre-Shared Key**.
2. Create an **L2TP/IPsec with pre-shared key** VPN connection: server = node address, account / password = the user's credentials, secret = the PSK.
3. Connect.

Router clients built on xl2tpd + pppd (iKuai, OpenWrt, Linux) also work, including those that require MPPE (128-bit, stateless or stateful). An IKEv2 client and an L2TP client on the same router can be connected at the same time.

| IPsec (IKEv1) | Accepted |
|---|---|
| Encryption | AES-CBC 128 / 192 / 256; ESP also AES-GCM-16 |
| Integrity | SHA1, SHA2-256 / 384 / 512 |
| DH groups (incl. PFS) | MODP 1024 / 2048 / 3072 / 4096, ECP 256 / 384 / 521 |

---

## IKEv2/IPsec

IKEv2 for the built-in VPN clients, with two auth modes.

![Proxies — IKEv2 tab](images/proxies-ikev2.png)

| Auth Mode | Client authenticates with | Server certificate |
|-----------|---------------------------|--------------------|
| **EAP-MSCHAPv2 (Certificate)** | username + password | signed from a CA; the client trusts the CA |
| **Pre-Shared Key** | the PSK | none |

| Field | Default | Description |
|-------|---------|-------------|
| Auth Mode | EAP-MSCHAPv2 (Certificate) | |
| Enabled | off | toggle |
| Local ID | node ID | server identity |
| Address Pool (CIDR) | `192.168.26.1/24` | client IPv4 addresses |
| IPv6 Pool (CIDR) | `fd00:10:10::1/64` | client IPv6 addresses |
| MTU | `1400` | tunnel MTU |
| CA Certificate | — | EAP-MSCHAPv2: required |
| Pre-Shared Key | — | PSK mode: required |
| User mode | off | PSK mode: the client's IKE identity is the username |
| Exit Via | — | PSK mode without user mode: exit group or policy set for all clients |

The remote ID sent by the client is ignored.

### EAP-MSCHAPv2

1. On the [TLS](TLS) page create a CA with **New → New CA** (or import one).
2. Select it under **CA Certificate**. On each start the server signs a server certificate from the CA for the **Local ID**; an IP Local ID also gets an IP SAN, so clients connecting by IP accept it.
3. Install the CA certificate on the client devices.
4. Clients sign in with their username and password; each user's traffic follows that user's exit.

### PSK mode

Clients connect with the pre-shared key. Without **User mode** all clients share the **Exit Via** set on the tab. With **User mode** the client's IKE identity names the user, and that user's exit, limits and quota apply.

### Client (iOS / macOS)

1. EAP-MSCHAPv2 only: install the CA certificate (mail / AirDrop → Settings → Profile).
2. Create an **IKEv2** VPN: server = node address, remote ID = Local ID, user = HY2 SCALE username.

---

## OpenVPN

An OpenVPN server in userspace. Users sign in with their username and password (`auth-user-pass`); no client certificate is needed.

![Proxies — OpenVPN tab](images/proxies-openvpn.png)

### Server

| Field | Default | Description |
|-------|---------|-------------|
| Enabled | off | toggle |
| Transport | UDP | **UDP**, **TCP**, or **UDP + TCP** on the same port |
| Port | `1194` | listen port |
| Listen address | All addresses | bind address |
| CA Certificate | — | required; the server certificate is signed from it ([TLS](TLS) page) |
| MTU | `1400` | tunnel MTU |
| Address Pool (CIDR) | `10.8.0.1/24` | client IPv4 addresses |
| IPv6 Pool (CIDR) | `fd00:8::1/64` | client IPv6 addresses |
| DNS servers | — | pushed to clients; empty = the node's DNS Server setting |

### Security

| Field | Description |
|-------|-------------|
| Control channel protection | **None**, **tls-crypt** or **tls-auth**. The static key is generated on save and included in downloaded profiles |
| HMAC digest | tls-auth only: **SHA1** or **SHA256** |
| New key | replaces the static key; profiles downloaded before stop working |
| Traffic shaping | pads the first downstream packets of each new flow, so handshakes inside the tunnel show no size pattern |

### Clients

| Field | Default | Description |
|-------|---------|-------------|
| All traffic through the tunnel | on | the server pushes `redirect-gateway def1` |
| Tunnel routes | — | when the option above is off: networks pushed as routes, one per line |
| IPv6 through the tunnel | on | IPv6 default route / IPv6 routes too |
| Extra profile lines | — | appended to downloaded profiles, e.g. `sndbuf 0` |

Routes, DNS and the gateway are pushed by the server, so changing them does not require a new profile.

### Client Profile

The **Client Profile** card downloads a `.ovpn` file (**Download .ovpn**) for a **Server Address**, the host name or IP that clients use to reach the node. Save the server settings first.

The profile contains the transport (with **UDP + TCP**: UDP first, then TCP), `auth-user-pass`, `remote-cert-tls server`, `cipher AES-256-GCM`, the tunnel MTU, the extra lines, the CA inline and, if enabled, the tls-crypt / tls-auth key.

### Compatibility

- OpenVPN 2.4 and later and OpenVPN Connect negotiate AES-256-GCM. CBC-only clients (no cipher negotiation) cannot connect.
- Clients configured with compression (`comp-lzo`, `compress`, `compress lz4`, `lz4-v2`) work: the server handles the compression framing and pushes `comp-lzo no`, so clients send uncompressed packets. Routers whose OpenVPN client enables LZO by default, such as iKuai, connect with default settings.
- Key renegotiation is not supported yet: after `reneg-sec` (default 3600 s) the client logs a TLS error and keeps using its current keys; traffic is not interrupted.
- A wrong password gets `AUTH_FAILED`.
