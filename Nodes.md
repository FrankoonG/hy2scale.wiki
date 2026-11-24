🌐 [English](Nodes) | [中文](Nodes-zh) | [한국어](Nodes-ko)

# Nodes

Nodes are the building blocks of an HY2 SCALE mesh. Each node runs a Hysteria 2 QUIC server and connects to other nodes as peers, forming a decentralised peer-to-peer topology.

## Concepts

### What is a node?

Any machine running HY2 SCALE. Each node has:

- a **node ID**, which is also the name other nodes see (e.g. `sg-home`); it is generated on first start and can be changed in **Edit Local Node**
- a Hysteria 2 QUIC server listening on 5565 by default
- an **egress** per address family: the interface its direct traffic leaves through, with its public IP (see [Interfaces](Interfaces))
- an **exit-node** flag — when set, peers may route traffic through this node to the internet

A node can be a cloud VPS with a public IP, a home server behind NAT, a NAS, or a router running iKuai v4 via the `.ipkg` bundle.

### Peer-to-peer topology

Nodes connect to each other directly via QUIC tunnels; there is no central control plane.

![Nodes — topology](images/nodes-graph.png)

The example shows a Singapore home node (`sg-home`) connected directly to remote nodes such as `tokyo-1`, `hk-1`, `la-1`, `fra-1` and `gw`; nodes further away (`osaka`, `seoul`, `fra-2`, `ams`, `gw-x`) are reached through them by nested discovery.

### Connection direction

- **Outbound** — you initiate the QUIC connection to a peer (you need their address + server password).
- **Inbound** — a peer initiates the QUIC connection to you.

Both directions are functionally equivalent once connected. Direction only determines who needs whose address.

## Topology and list

The Nodes page has two views of the same mesh. The page title in the top bar is the switch (**Switch to list** / **Switch to topology**); the choice is remembered, and the page opens on the topology the first time.

- **Topology** — a full-page canvas. A node reachable through several paths is drawn once, with one line per connection.
- **List** — a tree: every path to a node is its own row, indented under the node it is reached through.

### Topology view

Toolbar (top left):

| Control | Function |
|---------|----------|
| **Fit** | fit the whole graph into the view |
| **Zoom out** / **Zoom in** | zoom; the wheel, trackpad pinch and touch pinch also work |
| Canvas menu | the current layout (e.g. **Layered (top-down)**); see [Canvases](#canvases) |
| Globe | **Map view**; see [Map view](#map-view) |

The page actions (bulk actions, **Edit**, **+ Add Node**) sit at the top right. On narrow screens the canvas menu moves into the **⋯** menu.

Reading the graph:

- every line is one connection; the moving chevrons show its direction (from the dialling node to the dialled one) and move faster with more traffic
- line width follows the configured bandwidth of the connection (Brutal), otherwise the highest rate seen on it
- each line is labelled with the latency of that hop (green ≤ 100 ms, amber ≤ 200 ms, red above) and its current rate; labels are hidden on short lines and broken hops
- this node and nodes with three or more lines are drawn as two concentric circles
- a hole-punched connection keeps its normal colours and carries a small violet ring at its midpoint; hover the ring to see which node initiated the punch
- a key badge on a node: this browser tab can manage it right now, through relay trust on that node (**Allow password-less admin via relay**) or a sign-in in its **Remote** dialog within the last 30 minutes
- a broken hop is a red dashed line with a red × at its midpoint
- click a line to select it: it is drawn highlighted; a blank click clears it

#### Paths

Click a node to select it. The lowest-latency path from this node to it is drawn, and the path panel opens at the bottom:

- the hops of the path; each reachable hop is a link that opens remote management for that node, and hops are red from the point where routing stops
- the total latency, **Copy path** (copies e.g. `fra-1/fra-2/ams`), and **Details** (the [details dialog](#node-details))
- when the node has more than one path: **Path i / n** with **Previous path** / **Next path**, a list of every path with its latency, and **Show other paths**, which draws the other paths as dashed lines

Clicking the selected node again steps to its next path. Clicking a node further along the selected path extends that path. A blank click clears the selection.

#### Canvases

The canvas menu holds the layouts:

| Section | Entries |
|---------|---------|
| **Auto layouts** | **Layered (top-down)**, **Layered (left-right)**, **Radial**, **Ring** — computed from the graph, nothing can be moved. While the page is open a layout stays put when lines appear or go away; only a node never placed before lays the graph out again |
| **Custom canvases** | layouts you arrange yourself |
| Options | **Show grid**; **Snap to grid** (custom canvases only) |
| Actions | **Copy as custom**, **Import**, **Export** (JSON), **Save as image** (PNG of the whole graph) |
| Custom canvas only | **Rename**, **Reset to auto** (with confirmation), **Delete canvas** |

On a custom canvas:

- drag a node to move it
- select a line (click it) to show its handles — only the selected line has them, above every label; drag a handle to bend the line (up to 8 bends per line); double-click a bend, or long-press it on a touch screen, to remove it
- drag a line's label along the line; double-click the label to put it back
- lines with custom bends are tinted purple

Custom canvases are saved on the node and every open session sees changes live. A layout saved by an older version is migrated to a canvas named **Default**.

### Map view

![Nodes — map view](images/nodes-map.png)

The globe button shows the nodes on a world map, each at the location of its public IP — the IP shown in the **Egress IP** column (this node: its own egress).

- Needs an IP geolocation database on this node: **Settings → Storage → GeoIP Database** (uploaded manually, or kept up to date automatically). Without one the button is disabled ("Requires an IP geolocation database").
- A node goes to its city when the database has coordinates, otherwise to its country. A node with no location (unknown egress, private address, nothing in the database) sits at a located neighbour with a dashed outline. Nodes at the same place fan out around it, with this node in the middle.
- Entering the map zooms to this node's country; **Fit** shows the whole map height. The map wraps sideways without end, and a line takes the shorter way round the world.
- Zooming in shows state and province borders and cities. Names are in the UI language where the map data has them.
- Lines can be bent and their labels moved as on a custom canvas; nodes stay at their location. A bent line ends at the copy of its target nearest to its last bend: drag a bend across the edge of the map and the line carries on into the next copy of the world (up to 1.5 worlds long); with no bend it takes the shorter way again. The map keeps its own lines, separate from the canvases. When zoomed out, lines between dots that touch are not drawn.
- Click the globe button again to leave the map.

In the map view the canvas menu is replaced by the **Map** menu:

| Entry | Function |
|-------|----------|
| **Detail node countries only** | names, cities and state borders only in the countries that have nodes (on by default) |
| **Save as image** | PNG of one world width, cut where the fewest lines cross |
| **Reset lines** | remove every bend and label position of the map (with confirmation) |

The map is drawn from bundled Natural Earth data; only the IP lookup uses the GeoIP database.

### List view

![Nodes — list view](images/nodes-table.png)

| Column | Content |
|--------|---------|
| checkbox | selection (the whole cell is the click target) |
| **Status** | latency in ms (`∞` for this node); `offline`, `syncing`, `incompatible`, `conflict`, `unsupported`, or `—` when not measured |
| **Dir** | `LOCAL` / `IN` / `OUT` |
| **Node** | nested toggle (▶ / ▼), name, badges, and the address or `via X` |
| **Egress IP** | the node's current egress, one line per family; **Unavailable** when the family is broken, `—` when not provided, **Unknown** for nodes older than 1.3.10 |
| **Traffic** | current upload / download rate |

Columns can be sorted and hidden from the table header.

In the **Node** cell:

- the name of this node and of each top-level outbound peer is a link that opens its edit dialog; other names are plain text
- a version badge when the peer runs a different version: `↑` when it is older than 1.3.10 (no lossless failover; hover for the version to update to), `✗` when incompatible, orange in compatibility mode
- `native` — a plain Hysteria 2 server (see [Native Hysteria 2 peers](#native-hysteria-2-peers))
- `invisible` / `restricted` — node access by user (see [Node access by user](#node-access-by-user))
- a punch status badge — **Punching**, **Punched**, **Punch failed** or **Punch retry pending**; hover for each route's state and reason
- `+N` when the node has several addresses; hover for each address and its latency

With a GeoIP database loaded, public IPs carry a country flag; hover the flag for country, region, city, network, time zone and coordinates.

Click a row to open its [details](#node-details).

### Node details

Opened from a list row, or from **Details** in the path panel.

- **Path** with the total latency and **Copy path**
- **Status**, **Direction**, **Version**, **Type**, **Access**, **Nested**
- **Addresses** with the latency of each, **Via**, **Punch** routes and their state
- **Egress IP**, **Traffic**, **Bandwidth**
- history of the path: **Latency**, **Online**, **Tx peak** and **Rx peak** at 1-minute, 1-hour or 1-day resolution
- **Remote** — opens remote management for that node (not for native peers, restricted nodes, or nodes that are offline or disabled)

## Remote management

The **Remote** dialog has two tabs.

**Manage** signs in to the node and acts on it:

- Sign-in: relay trust on that node (**Allow password-less admin via relay**), else credentials. A sign-in lasts 30 minutes in this browser tab.
- Then: open its web UI, upgrade it from GitHub, push this node's binary to it, restart it.

**Remote access** (1.4.6, both nodes) reaches addresses from that node, as if from its own network. The tab is grey until you sign in.

- **Targets:**
  - A target is a web address (`http://` or `https://`) or a `host:port` with TCP, UDP or both.
  - The list is kept on the remote node, so every node that manages it sees the same targets.
  - A remote node before 1.4.6 shows a notice instead.
- **Open** starts an entry on this node; **Visit** and **Close** follow.
- **Web target:**
  - **Visit** opens it under `/scale/rweb/<id>/` on this node, with a one-use link that sets a cookie for this browser.
  - Links, redirects and cookies are rewritten to that path. A site that builds root paths in scripts may not work.
- **Port target:**
  - This node listens on a free port and forwards to the target through the remote node.
  - Only the visitor's address is let in: the browser's address, or `visitor` through the API.
  - **Settings → Web → Remote access ports** limits the ports used, e.g. `20000-20100`.
  - On the host network, a host firewall gets a rule for the visitor only, tagged `hy2scale-ra:<id>`, removed when the entry closes. Under fw4 on OpenWrt, the rule goes into fw4's input chain.
  - In a Docker bridge network, map the port range yourself.
- **Lifetime:** an entry ends after 30 minutes by default (up to 24 hours through the API). It also ends when this browser's session ends, when the sign-in on the remote node is no longer valid, or with **Close**.
- **Audit:** on the remote node, the connections are recorded with the inbound **remote**.
- **From the command line:**

```bash
hy2scale ctl call POST /api/remote-access '{"chain":["tokyo-1"],"target_id":"<id>","visitor":"203.0.113.7"}'
hy2scale ctl call POST /api/remote-access/<id>/open      # the web link of a web entry
```

## Adding a peer (outbound)

**+ Add Node** opens the dialog below. Its secondary actions open on hover, on a long press, or from the caret:

- **Import node link** — paste a `hy2scale://` [node link](#node-links) or a `hysteria2://[auth@]host[:port][?params]#name` (or `hy2://`) URL; the kind is detected and the result previewed as you type. A hysteria2 URL is parsed for host / port / password / SNI / insecure / `mport` / `up` / `down` / `fastopen` / `pinSHA256`; obfs / obfs-password are listed as ignored rather than dropped silently.
- **Import** / **Export** — the node list as an `.xlsx` file. On import, **Overwrite duplicates** replaces entries with the same name; otherwise they are skipped.

Dialog fields:

| Field | Description |
|-------|-------------|
| **Node Name** | Optional when adding; empty = the first address. Locked while the peer is connected — disable the peer first to rename it. Rejects `/`, whitespace and control characters. |
| **Addresses** | Two tabs, **Manual** and **Punch** (each title shows a count; both may be filled). **Manual**: rows of host, **Port(s)** and **Outgoing interface**; drag to reorder. The port also accepts a list or range (`5000-6000`, `5000,5001,5002`) for port hopping. **Punch**: see [Hole punching](#hole-punching). |
| **Password** | The peer's Hysteria 2 server password, or a user's password for [node access by user](#node-access-by-user). Not needed for an entry with punch routes only. |
| **Tuning** | **Fast Open** (0-RTT requests) and **Brutal** (Hysteria 2 Brutal congestion control). With Brutal on, **Upload (Mbps)** / **Download (Mbps)** appear; turning it off clears them. |
| **BBR Profile** | **Standard** / **Conservative** / **Aggressive** |
| **SNI (Server Name)** | TLS server name |
| **Skip Verify** | skip TLS certificate verification |
| **CA Certificate (PEM)** | **None (use system CA)**, a certificate from the [TLS](TLS) page, or a pasted PEM |

The collapsible **Advanced** section holds the hole-punching timers (see below) and the QUIC windows (**Init Stream Window**, **Max Stream Window**, **Init Conn Window**, **Max Conn Window**).

Click **Connect** (add) or **Save** (edit).

### Outgoing interface per address

Each manual address row has an interface picker:

| Choice | Effect |
|--------|--------|
| **Auto** (default) | the OS picks the route |
| interface name (e.g. `eth1`) | the connection leaves through that interface |
| `interface · IP` | the connection leaves through that interface with that source address |

The choice is stored as an address suffix: `host:port#iface` or `host:port#iface/src`. The same host may be listed several times with different interfaces or sources; each row is its own connection. Port-hopping addresses work too.

The picker lists the interfaces that are up (loopback excluded), with sub-interfaces under their parent, and only addresses of the host's family. These are the interfaces the process sees — in a container, the container's own. Sub-interfaces are created on the [Interfaces](Interfaces) page. On Linux kernel ≥ 5.7 the interface is bound without privileges; older kernels fall back to binding the source address.

### Hole punching

The **Punch** tab sets up a direct UDP connection to a node that is otherwise only reachable through the mesh, with either side possibly behind NAT.

| Field | Description |
|-------|-------------|
| **Signalling paths** | mesh paths that end at this node (e.g. `r1/t`), in fallback order — drag to reorder |
| **Reflectors** | nodes directly connected to the target; the target probes its own NAT mapping through them first. Optional: empty = the target uses all of its direct peers (needs 1.4.1 on this node) |
| **Address family** | IPv4 (default) or IPv6; the whole punch uses one family, and reflectors need an address of it |
| **Outgoing interface** | one or more interfaces; each is its own punched route |

An entry may have punch routes only — no manual address and no password. To start one from the topology, select a node that is reached only through the mesh and click **Punch** (see [Selecting and editing](#selecting-and-editing)). The target must enable **Settings → Network → Accept punched connections** (off by default). When the target carries the key badge, **Use its credentials** next to **Password** fills in its Hysteria 2 server password; **Skip Verify** stays on.

How it works: both ends learn their public UDP mapping from reflector nodes they already connect to; the request travels over the signalling path; both sides send opening packets and the initiator dials QUIC directly. The punched connection is one more connection to that node and is used like any address. If it drops, traffic falls back to the remaining connections without loss and the punch is retried with backoff.

Punching fails, with the reason shown, when:

| Reason | Cause |
|--------|-------|
| **Target does not accept punched connections** | the target has **Accept punched connections** off |
| **Refused by target (may not accept punched connections)** | a 1.4.0 target refused; it does not tell why, usually the same setting |
| **This node is behind a symmetric NAT** / **Target is behind a symmetric NAT** | symmetric NAT on that side (no port prediction) |
| **No reflector of this node reachable** / **No reflector of the target reachable** | no reflector of that side answered |
| **Target failed to set up the punch** | the target could not open its punch socket or server |
| **No signalling path** | no signalling path reaches the target |
| **Target does not support punching** | the target runs a version older than 1.4.0 |

**Link lost** is shown when an established punch drops, **Handshake failed (blocked by a NAT or firewall)** when the opening packets did not get through. The node details list each punched route with its state and reason. Intermediate nodes on the signalling path may run older versions. Punching works through built-in sub-interfaces, on both sides.

On the target, punched connections use the default route. To use another interface there, select it on the target's [Interfaces](Interfaces#punch-interface) page and click **Use for punching** (shown while **Accept punched connections** is on); it is independent of the IPv4 / IPv6 egress. Changing it closes the punched connections to that node, and the initiators punch again through the new interface. Changing the **Outgoing interface** of a punch route in a node entry likewise punches again.

### Advanced

| Field | Default | Description |
|-------|---------|-------------|
| **Retry min** | 5 s | first retry delay after a failed or lost punch |
| **Retry max** | 300 s | backoff ceiling |
| **Probe timeout** | 5 s | NAT-mapping probe timeout |
| **Punch window** | 5 s | how long both sides send opening packets |

## Receiving peers (inbound)

To receive inbound connections, share your node's address + server password with the peer. They add you as an outbound peer on their side.

The server password is in **Edit Local Node** (click this node's name in the list, or select it and click **Edit**), together with the node ID, the hy2 server's listen address, the share host and the TLS certificate. **Export URL** there copies a [node link](#node-links) of this node.

### Node links

A node link is `hy2scale://<base64url JSON>#name`:

| Field | Content |
|-------|---------|
| `v` | `1` |
| `name` | the node ID |
| `addrs` | `host:port` list: the **Share host** if filled, otherwise this node's public egress addresses (IPv4 / IPv6), with the listen port. Private addresses are never included, nor the browser's host (through a remote session that is the managing node). |
| `password` | the hy2 server password |
| `insecure`, `sni` | TLS options; **Skip Verify** is on by default |
| `punch.via` | only when this node accepts punched connections: the nodes it is connected to |

Export fails with "No public address or punch relay to share" when the link would have neither addresses nor `punch.via`.

**+ Add Node → Import node link** takes the link. It creates the node with all its addresses and, when `punch.via` is present, a punch route whose signalling paths go through the relays the importing node can reach (shortest first, up to 4). When none of them is reachable, the preview says so and only the addresses are imported (a link without addresses cannot be imported then).

## Selecting and editing

- Tick the checkbox cell of a row to select it; checkboxes add to the selection. In the topology, clicking a node selects it alone.
- With exactly one row selected, a green **Edit** button appears next to **+ Add Node**. It is shown for this node and for top-level outbound peers; inbound peers and nested sub-peers have no local configuration to edit.
- With exactly one node selected that is reached only through the mesh (its last hop is not a direct peer of this node), a **Punch** button appears: it opens **+ Add Node** on the Punch tab with the node's name and the selected path as signalling path.
- With one or more rows selected, bulk actions appear: **Enable**, **Disable**, **Nest**, **Unnest**, and **Delete** (top-level entries only).
- This node can be enabled or disabled like a peer but has no nested toggle and cannot be deleted.
- A blank click outside the list clears a single selection; a multi-selection stays.

## Nested discovery

Nested discovery lets you see a peer's peers — one level deeper into the mesh per hop.

Each hop is gated by the local `nested` flag on that peer:

- sg-home grants nested on `fra-1` → `fra-1`'s peers show up as children of `fra-1`
- sg-home also grants nested on `fra-1/fra-2` → `fra-2`'s peers show up as grandchildren
- turn any hop off and everything under it disappears from both the UI and the routing plane

The same name is allowed on different paths (`A/B/D` and `A/B/C/D` can coexist), but a name may not appear twice within a single path, and this node never appears below itself. If you cannot see a node in the UI, you cannot route through it either — display and routing share the same rule.

To enable, click the ▶ before the node's name in the list (it turns into ▼ and the row shows `syncing` briefly), or select rows and use **Nest** / **Unnest**. Deeper levels need nested granted on each intermediate path: expand the sub-peer's row as well. Native peers have no toggle.

The depth and size limits of nested discovery are under **Settings → Nested**.

## Multiple addresses and connections

When a peer has several addresses (e.g. two ISPs), add them all under **Addresses**. Every address — and every outgoing-interface / source choice and punched route — is a separate connection to that peer.

Which connections carry traffic is chosen where the exit is set (users, rules, proxies):

| Mode | Behaviour |
|------|-----------|
| **Direct** | one path, one connection |
| **Quality** | uses the best connection or path and fails over when it degrades |
| **Aggregate** | spreads traffic over every healthy connection or path |

Quality and Aggregate are offered for a single path when a hop on it has several connections. Failover is lossless when the nodes involved run 1.3.10 or later; older peers carry the `↑` version badge.

## Native Hysteria 2 peers

HY2 SCALE can connect to plain Hysteria 2 servers that don't speak the relay protocol. They show the `native` badge and a yellow dot, carry traffic as an exit, but cannot take part in nested discovery or remote management.

## Node access by user

A node can also be added with the credentials of a user on the other node, when that user has **Node access** enabled there (see [Users](Users)). Such a gateway shows the `invisible` badge: you are connected as one of its users and are not listed in its node list. Its line in the topology is dashed.

Nodes reached through it with restricted use show the `restricted` badge and are drawn in teal: they carry traffic only (no remote management, no punching). Both sides of node access need 1.4.0 or later.

## Topology indicators

| Badge / colour | Meaning |
|----------------|---------|
| Blue centre dot | this node |
| Two concentric circles | this node, or a node with three or more connections |
| Blue outline | selected node |
| Yellow dot, pale yellow lines | native Hysteria 2 peer |
| Teal dot and lines | reached by node access with restricted use |
| Dashed line into a gateway | node access by user |
| Light-red dot | offline / unreachable on every path |
| Red centre | incompatible peer |
| Faded dot | disabled |
| Dashed outline (map view) | no location found; placed next to a neighbour |
| Red dashed line with × | broken hop |
| Violet ring on a line | hole-punched connection (hover: who initiated it) |
| Key badge on a node | manageable from this browser tab (relay trust, or a sign-in in the last 30 min) |
| Purple-tinted line | line with custom bends |
| Dashed blue line | another path to the selected node (**Show other paths**) |
| Latency / rate labels | per-hop latency (coloured by value) and current rate |
| `LOCAL` / `IN` / `OUT` | connection direction (list) |
| Version badge | peer runs a different version (`↑` older than 1.3.10, `✗` incompatible) |
| `native`, `invisible`, `restricted` | see above |
| **Punching** / **Punched** / **Punch failed** | punch route status (list; reason on hover) |

## Exit routing

Any node with the exit-node flag set can forward traffic to the internet. Exit paths on users, rules and proxies steer traffic through a chain of nodes:

```
exit_via: "tokyo-1"              # one hop
exit_via: "fra-1/fra-2"          # two hops
exit_via: "fra-1/fra-2/ams"      # three hops
```

Autocomplete in the UI is driven by the current topology — only reachable, nested-authorised paths are suggested.

In exit cells (users, rules, proxies, WireGuard, IKEv2 default exit), a path is shown red from the hop where routing actually stops. Hover shows the reason: nested off on the previous hop, offline, disabled, or path loops.

## Metadata exchange

Peers exchange small JSON documents over the relay protocol:

- node name and ID
- version string
- exit-node flag
- egress public IP per family
- number of connections to each peer
- cached sub-peer list (for nested discovery)
- latency probes

The schema is extensible so new features can be rolled out without breaking older peers; a feature is used only when both sides announce it.

## Relay protocol streams

Some of the internal QUIC stream prefixes, for the curious:

| Stream prefix | Purpose |
|---------------|---------|
| `_relay_register_` | Node registration |
| `_relay_s2c_ctrl_` | Server-to-client control |
| `_relay_list_peers_` | Peer list exchange |
| `_relay_latency_` | Latency probing |
| `_relay_attrs_` | Node attributes such as the egress (1.3.10–1.3.12 peers use `_relay_egress_`) |
| `_relay_whoami_` | Peer-assisted public IP detection |
| `_relay_punch_` | Hole-punching signalling |
| `_relay_hello_`, `_relay_tree_` | Node access by user |
| `_relay_msess_` | Multi-path sessions (Quality / Aggregate) |
| `_relay_api_` | Remote management |
| `_relay_speed_` | Throughput test (Tools) |
| `_relay_via_*` | Route control |
| `_relay_data_*` | Data forwarding |
