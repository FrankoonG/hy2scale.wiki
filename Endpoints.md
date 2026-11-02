🌐 [English](Endpoints) | [中文](Endpoints-zh) | [한국어](Endpoints-ko)

# Endpoints

The Endpoints page (sidebar group **Access**) holds endpoint types that have their own authentication instead of the [Users](Users) database. In 1.4.0 this is **WireGuard**, which moved here from the Proxies page.

---

## WireGuard

A userspace WireGuard server (wireguard-go with a gVisor netstack). It needs no kernel module and no privileges, and works in bridge mode with plain port mapping.

![Endpoints — WireGuard tab](images/endpoints-wireguard.png)

### Server

| Field | Default | Description |
|-------|---------|-------------|
| Listen Port | `51820` | UDP port |
| Enabled | off | toggle |
| Address (CIDR) | `10.0.0.1/24` | server tunnel address and IPv4 subnet |
| IPv6 Address (CIDR) | `fd00:9::1/64` | server tunnel address and IPv6 prefix |
| Private Key | generated | server private key; the button beside it generates a new key pair |
| Public Key | — | read-only, derived from the private key |
| MTU | `1420` | tunnel MTU |

The card title shows **Running** or **N connected** while the server runs.

### Peers

Each peer is one client device, authenticated by its public key.

| Column | Content |
|--------|---------|
| Name | link: opens the peer's client config |
| Exit Via | the peer's exit path(s) or policy set |
| Allowed IPs | the peer's tunnel addresses |
| KA | persistent keepalive in seconds |

**+ Add Peer** opens the peer dialog:

| Field | Description |
|-------|-------------|
| Name | unique name, e.g. `phone` |
| Public Key | required; a new peer gets a fresh key pair automatically, and the button beside the field generates another |
| Private Key | stored on the node so the client config can be downloaded; leave empty when you bring your own key pair |
| Allowed IPs | tunnel addresses of the peer, e.g. `10.0.0.2/32, fd00:9::2/128`; a new peer is offered the next free address of each server subnet |
| Exit Via | **Exit group** (paths, empty = direct) or **Policy set**, as for users — see [Users → Exit via](Users#exit-via) |
| Keepalive (seconds) | persistent keepalive; default `25`, `0` = off |

### Client config

Click a peer row or its name to open the client config: a QR code for the mobile apps, the config text, and **Download .conf**. **Edit** opens the peer's edit dialog.

The config contains:

| Section | Content |
|---------|---------|
| `[Interface]` | the peer's private key, `Address` = its allowed IPs, `DNS` (the node's DNS Server setting, default `1.1.1.1, 8.8.8.8`), `MTU` |
| `[Peer]` | the server public key, `Endpoint` = the host name used to open the web UI plus the listen port, `AllowedIPs = 0.0.0.0/0, ::/0`, `PersistentKeepalive` |

Edit `Endpoint` if clients reach the node under a different address. Without a stored private key the config has no usable `PrivateKey`; fill in the client's own key.

### Exit routing

Each peer's TCP and UDP traffic follows the peer's **Exit Via**: an exit group (Direct / Quality / Aggregate) or a policy set from [Rules](Rules). An empty exit group sends the traffic out directly from this node (through the direct entry policy set when one is set).

Peers are not users: user traffic quotas, rate limits, expiry and the internal-address restriction do not apply to them, and they do not appear in the users' device lists.

### Selecting, deleting, importing

- Select rows with the checkbox cell. With exactly one row selected, a green **Edit** button appears; with rows selected, **Delete** removes them.
- The **+ Add Peer** dropdown holds **Import** and **Export**. The `.xlsx` file has the columns `name`, `public_key`, `allowed_ips`, `exit_via`, `keepalive`. With **Overwrite duplicates** on, peers with the same name are updated.

### Applying changes

- Saving the server settings restarts WireGuard (connected peers reconnect).
- Adding, editing or removing a peer is applied without restarting the server.
