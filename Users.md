🌐 [English](Users) | [中文](Users-zh) | [한국어](Users-ko)

# Users

One user database handles authentication, exit routing, traffic quotas and rate limits for every proxy and VPN protocol on the node.

![Users page](images/users.png)

## Where user credentials work

A user added here can sign in to:

| Protocol | Credential |
|----------|------------|
| Hysteria 2 | password (per-proxy override possible) |
| Shadowsocks | password as the AEAD key (per-proxy override possible) |
| Trojan | password (per-proxy override possible) |
| SOCKS5 | username + password (RFC 1929) |
| HTTP | username + password (Basic auth) |
| L2TP/IPsec | username + password (MS-CHAPv2) |
| IKEv2/IPsec | username + password (EAP-MSCHAPv2), or the IKE identity in PSK user mode |
| OpenVPN | username + password (`auth-user-pass`) |
| Node access | the user's Hysteria 2 password, from another HY2 SCALE node (see [Node access](#node-access)) |

WireGuard peers are not users: they use public-key authentication and are managed on the [Endpoints](Endpoints) page.

## User list

| Column | Content |
|--------|---------|
| Username | link: opens the user's share links; a red alert icon marks a password conflict |
| Exit Via | exit path(s) with a **Q** (Quality) or **A** (Aggregate) badge; hops are shown red from the hop where routing stops |
| Devices | number of live devices; hover for protocol and IP |
| Traffic | used / limit with a usage bar (red above 90 %) |
| Expiry | expiry date (red once past) |

- Click a row to open the user's **Details**; click the username to open the **Proxies** tab (share links).
- Disabled users are shown dimmed.
- Select rows with the checkbox cell. With exactly one row selected, a green **Edit** button appears; with rows selected, the bulk buttons **Enable**, **Disable**, **Reset Traffic** and **Delete** appear. On narrow screens they collapse into an overflow menu.
- **+ Add User** creates a user; its dropdown holds **Import** and **Export**.

## Adding and editing a user

![User edit dialog](images/user-edit.png)

The dialog has two tabs: **General** and **Proxy Auth**.

### General

| Field | Description |
|-------|-------------|
| Username | unique login name |
| Password | required; the button beside the field generates one. Must differ from the node's Hysteria 2 server password |
| Exit Via | **Exit group** (paths, empty = direct) or **Policy set** — see [Exit via](#exit-via) |
| Traffic Limit (GB, 0=unlimited) | traffic quota in GB |
| Expiry Date | from this date on the user is refused |
| Upload Limit (0=unlimited) | rate limit from the user, with unit selector — see [Rate limits](#rate-limits) |
| Download Limit (0=unlimited) | rate limit to the user, with unit selector |
| Traffic Reset | Never / Daily / Weekly / Monthly — see [Traffic quota and reset](#traffic-quota-and-reset) |
| Reset Day | weekday (Weekly) or day of month (Monthly) |
| Node access | allow another HY2 SCALE node to use this node's nodes as exits with this user; **Restricted use** or **Full use** |
| Internal addresses | allow destinations on loopback, private networks and the exit's own networks |
| Enabled | a disabled user is refused on every protocol |

### Proxy Auth

One row per shared-auth protocol: Hysteria2, Shadowsocks, Trojan, SOCKS5, HTTP, L2TP/IPsec, IKEv2, OpenVPN. Each row has a toggle; switching it off refuses the user on that protocol only.

- Password-only protocols (Hysteria2, Shadowsocks, Trojan) identify the user by the password alone. Their row has a password field that overrides the main password for that protocol (empty = use main password).
- The other protocols show **Allowed** / **Denied**.
- Changes take effect at the next login without a service restart, and the user's open sessions are disconnected.

### Password conflicts

On password-only protocols two enabled users with the same effective password cannot be told apart. Both are refused on that protocol until one password is changed. The user list shows a red alert icon next to the username, and the details list the conflict under **Password Conflict**.

## Exit via

**Exit Via** is a choice between an exit group and a policy set.

### Exit group

One or more exit paths. A path is a `/`-separated chain of node names (or node IDs), entered with autocomplete from the live topology. Examples on the Singapore home node `sg-home`:

| User | Exit Via | Traffic flows |
|------|----------|---------------|
| — | *(empty)* | direct from `sg-home` (through the direct entry policy set when one is set on [Rules](Rules)) |
| `alice` | `tokyo-1` | `sg-home → tokyo-1 → internet` |
| `carol` | `fra-1/fra-2` | `sg-home → fra-1 → fra-2 → internet` |
| `dave` | `hk-1/seoul` | `sg-home → hk-1 → seoul → internet` |
| `grace` | `gw/gw-x` | `sg-home → gw → gw-x → internet` |
| `bob` | `la-1` + `gw`, Quality | over `la-1` or `gw`, whichever is better |

With several paths, choose a mode:

| Mode | Behaviour |
|------|-----------|
| **Direct** | the first path only |
| **Quality** | the lowest-latency path; fails over on degradation |
| **Aggregate** | spreads traffic over all paths |

**+ Add exit path** adds a path; **Complete paths** fills in every path to the same exit node. A path that cannot be routed is shown red from the blocking hop; hover for the reason (nested off on the previous hop, offline, disabled, path loops). See [Nodes → Exit routing](Nodes#exit-routing).

### Policy set

Select one policy set from [Rules](Rules), e.g. `eve` → **Smart routing**. The user's connections then enter that set only, and the exit group is ignored. The **Policy set** option is unavailable while no policy set exists.

## Rate limits

**Upload Limit** (from the user) and **Download Limit** (to the user) cap the user's throughput.

- Units: **Kbps**, **Mbps** (default), **KB/s**, **MB/s**. `0` or empty means unlimited. The API stores bytes per second (`rate_up`, `rate_down`); the dialog shows the largest unit the value divides into.
- One limit per direction is shared by all of the user's connections and devices, across every protocol (Hysteria 2, SOCKS5, HTTP, Shadowsocks, Trojan, L2TP, IKEv2, OpenVPN, node access).
- Setting, changing or removing a limit applies to open connections immediately.
- TCP streams are slowed down to the limit. Datagrams over the limit on a shared listener (Shadowsocks UDP) are dropped.
- The details show **Rate Limit** as `↑ 20 Mbps · ↓ 50 Mbps`, or **Unlimited**.

## Traffic quota and reset

Upload and download through every protocol count toward the user's traffic, including UDP through L2TP, IKEv2 and OpenVPN tunnels (counted since 1.4.0).

When the traffic reaches **Traffic Limit**, the user's open connections are closed and new ones are refused until the counter is reset or the limit is raised.

**Traffic Reset** clears the counter periodically:

| Period | Reset Day | Resets at |
|--------|-----------|-----------|
| Never | — | only manually |
| Daily | — | every day at 00:00 |
| Weekly | Monday … Sunday | that weekday at 00:00 |
| Monthly | Day 1 … Day 31 | that day at 00:00; in shorter months the last day |

- Times are in the node's local time zone.
- Setting or changing the period does not reset at once; the first reset is at the next boundary.
- After downtime that spans several boundaries, the counter is reset once at startup.
- A period also works without a limit (`0`), to count traffic per period.
- The details show the period and the next reset time.

Manual reset: select users and use **Reset Traffic**.

## Node access

With **Node access** on, another HY2 SCALE node (1.4.0 or later) can add this node with the user's Hysteria 2 password. That node then sees the nodes this node sees and can use them as exits, with every exit mode. Its traffic is counted, limited and checked as this user's traffic.

| Mode | Allows |
|------|--------|
| **Restricted use** | traffic only |
| **Full use** | traffic, plus remote management, nested node lists and hole punching through this node |

The accessing node is not added to this node's node list or topology. It appears as a device of the user with the protocol **hy2 (node access)**. Gateway `gw` in the demo topology lets `sg-home` in this way, and `sg-home` uses `gw/gw-x` as an exit.

## Internal addresses

With **Internal addresses** off, the user's connections may not reach:

- loopback, private, link-local, CGNAT and multicast ranges (IPv4 and IPv6, including ULA);
- the exit node's own addresses, its directly connected networks and the routes in its routing table.

The check happens after DNS resolution, at this node and at 1.4.0+ exits further along the path (older exits do not enforce it). It applies to all of the user's protocols. New users have it off; users created before 1.4.0 keep access.

## User details

Click a user row to open the details dialog.

**Details** tab: Status, Traffic, Traffic Reset, Rate Limit, Expiry, Exit Via, Denied Proxies, Password Conflict, and the **Active Devices** table:

| Column | Content |
|--------|---------|
| Proxy | protocol of the device |
| IP | client IP |
| Conn | open connections |
| Traffic | upload / download |
| Duration | time connected |

Devices are grouped by protocol and client IP. **Kick** disconnects the device and blocks it from reconnecting for 60 seconds.

The dialog's footer has the same actions as a single selected row: enable / disable, reset traffic, share, delete (leave for a shared user) and, for a shared user, delete everywhere.

**Proxies** tab: the user's share links for Hysteria 2 (`hysteria2://`), Shadowsocks (`ss://`), Trojan (`trojan://`), SOCKS5 and HTTP. Click a link to copy it; hover to show a QR code.

The **Edit** button in the footer opens the edit dialog.

## Import / export

**Export** and **Import** (in the **+ Add User** dropdown) use an `.xlsx` file with the columns:

`username`, `password`, `exit_via`, `exit_mode`, `traffic_limit_gb`, `rate_up`, `rate_down`, `expiry_date`, `enabled`

- `exit_via` lists several paths separated by commas; `rate_up` / `rate_down` are bytes per second.
- With **Overwrite duplicates** on, users with the same username are updated; otherwise they are skipped.
- The file contains the users' passwords. Keep it private.

## Shared users

A user can be shared with other nodes. Every node holding it (a **member**) is equal: any member can edit it, share it on and delete it. Each member keeps its own exit.

- **Share**: select one user, **Share to…**, pick a node. Every node this node can manage is listed with its state: nodes that did not turn on **Accept shared users** (Settings → Network) are marked, with a way to their remote management; nodes before 1.4.4 cannot be picked. A node without relay trust for this node asks for a sign-in: this browser's credentials are tried first, then the dialog asks for them. Only this first share needs that access.
- **Sync**: members keep each other in step over the mesh, with no relay trust needed. Edits to different fields made at the same time are all kept; for the same field the later edit wins.
- **Exit on a new member**: the last node of the sharer's first exit, through every path the new member knows to it (fastest first, quality mode); that node name alone when it knows no path yet; direct when the sharer's user is direct or uses a rule set.
- **Traffic**: each member counts its own traffic; the user's usage is the total over all members, and the limit applies to the total. Periodic resets happen at 00:00 UTC on the period boundary, the same moment on every member. A manual reset on any member resets it everywhere.
- **Leave**: deleting a shared user removes it from this node only.
- **Delete everywhere**: removes it from every member. A member that is offline at the time is told once it is back.
- The details show the members, their sync state and each member's traffic.
- Shared users never pass through node access by user: the access client cannot receive them.

## API

See [API Reference → Users](API-Reference#users) for the user endpoints, including traffic reset and session kick.
