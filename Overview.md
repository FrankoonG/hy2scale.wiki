🌐 [English](Overview) | [中文](Overview-zh) | [한국어](Overview-ko)

# Overview

The Overview is the first page after login: the state of this node, its peers, services, traffic, users, network and certificates on one screen. It refreshes by itself every few seconds.

![Overview](images/overview.png)

Card titles with a `›` open the related page; rows and values inside the cards do too.

## This Node

- the node ID (e.g. `sg-home`) and its version badge — yellow when a new version is available, red **Limited** when the node runs without the privileges some features need
- **Exit** when this node is an exit node
- **Healthy**, or **Attention · n** with the number of open items (red when any of them is red, otherwise orange)

| Row | Content |
|-----|---------|
| **Uptime** | time since the process started |
| **Memory** | Go heap in use / memory obtained from the system |
| **Goroutines** | number of goroutines |
| **Services** | enabled services / all services |
| **Mesh nodes** | online nodes in the whole visible mesh (nested ones included), excluding this node |

### Attention items

Each item links to the page where it is fixed:

| Item | Level | Opens |
|------|-------|-------|
| **Limited mode** | orange | Settings |
| **Peers offline** (count) | red | Nodes |
| **Incompatible peers** (count) | orange | Nodes |
| **<service> not running** | red | Proxies (WireGuard: Endpoints) |
| **IPv4 egress unusable** / **IPv6 egress unusable** | orange | [Interfaces](Interfaces) |
| **Expired certificates** (count) | red | TLS |
| **Certificates expiring** (count, within 30 days) | orange | TLS |
| **Users over quota** (count) | orange | Users |

## Peers

The direct peers of this node — inbound and outbound together; a peer connected both ways appears once with both `in` and `out` tags. The header shows the number of mesh nodes, and a bar shows **Online** / **Offline** / **Disabled**.

| Column | Content |
|--------|---------|
| **Name** | status dot, name, `in` / `out` tags, **Disabled** |
| **Latency** | current latency, or **Offline** |
| **24h** | one cell per hour for the last 24 full hours: green ≥ 99 % online, amber ≥ 50 %, red below, grey no data; hover a cell for its time, online share and latency. The percentage is the online share over the 24 hours. |
| **Rate** | current upload ↑ / download ↓ |

Offline peers are listed first, then incompatible ones, then online, then disabled. Up to eight peers are shown; **+n more** opens the [Nodes](Nodes) page.

## Services

The ring shows the online devices per service, in each service's colour, with the total in the middle (**Online Devices**). Beside it: **Online users** and **Services on**.

| Column | Content |
|--------|---------|
| **Service** | Hysteria 2, SOCKS5, HTTP, Shadowsocks, Trojan, L2TP, IKEv2/IPsec, WireGuard, OpenVPN |
| **Port** | listen port (IKEv2: `500/4500`) |
| **Devices** | connected devices; **Off** when the service is disabled, **Stopped** when it is enabled but not running |

A row opens the [Proxies](Proxies) page; WireGuard opens Endpoints.

## Traffic

Upload and download of this node as a chart. Hover the chart for the values at a point in time; the legend shows the current (or hovered) rates and the peak of the range.

| Range | Data |
|-------|------|
| **Live** | the node's total rate, sampled every 2 s, up to the last 6 minutes; kept while you move to other pages in the same tab |
| **1h** | per minute |
| **60h** | per hour |
| **60d** | per day |

The **1h**, **60h** and **60d** ranges come from the history the node keeps of its direct peer connections (up to 60 days): the sum of the peak rates of all direct peers in each interval. Traffic that never crosses a peer connection (a local user's direct traffic, for example) is in **Live** only.

Below the chart:

| Metric | Content |
|--------|---------|
| **Total up** / **Total down** | bytes since the node started |
| **Connections** | connections currently relayed by this node, with a sparkline |
| **Exit Clients** | peers connected inbound to this node, with a sparkline |

## Users

- ring of **Online** / **Idle** / **Disabled** users with the total in the middle
- badges when any apply: **Over quota**, **Near quota** (≥ 90 %), **Expired**, **Expires in 7d**
- **Top Usage**: the five users with the most traffic, with a bar against their limit (or against the top user when they have none)

## Network

- a bar of interfaces **Up** / **Down**
- **IPv4 egress** / **IPv6 egress**: the egress interface and its public IP; shown in the warning colour when unusable, **None** when the family is not provided
- **Policy Sets**: the number of policy sets and the **Direct** entry (or **Default route**)
- **Capture**: the capture layers that are active (**This node's traffic**, **Forwarded traffic**), or **Off**

The card opens the [Interfaces](Interfaces) page; the policy rows open [Rules](Rules).

## Certificates

A bar of **Valid** / **≤ 30 days** / **Expired** certificates, and the five that expire first with the days left (`CA` marks a CA certificate). Opens the [TLS](TLS) page.
