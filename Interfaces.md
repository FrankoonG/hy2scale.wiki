🌐 [English](Interfaces) | [中文](Interfaces-zh) | [한국어](Interfaces-ko)

# Interfaces

The Interfaces page shows the network interfaces of this node, their addresses and public IPs, and which interface this node's direct traffic leaves through (the **egress**). It is also where sub-interfaces are created: extra interfaces on a physical NIC, each with its own MAC address and its own address from the upstream network.

![Interfaces](images/interfaces.png)

## Topology and list

Like [Nodes](Nodes), the page has two views; the page title in the top bar switches between them (**Switch to list** / **Switch to topology**). The choice is remembered, and the page opens on the topology the first time.

By default only physical NICs and sub-interfaces are shown. **Show hidden networks** (with the number hidden) adds the rest: bridges, container networks, tunnels, loopback and so on. It is in the **⋯** menu of the list and in the style menu of the topology.

### List view

| Column | Content |
|--------|---------|
| **Name** | interface name, type badge, and tags: **Built-in** and **VLAN n** (sub-interfaces), **Disabled**, **Down**, **Wireless**, **WAN** / **LAN** ([UniFi OS](#unifi-os)), **Punch** ([punch interface](#punch-interface)) |
| **Address** | one line per family (IPv4, IPv6) with the primary address; `+N` when there are more; **Acquiring** while DHCP / SLAAC is still running, **Failed** when it failed. The egress badge (`v4` / `v6`) sits on the line of the family this interface is the egress for. |
| **Public IP** | the detected public address per family; **Direct** when it is an address of the interface itself (no NAT); **Unavailable** when detection failed (hover for the error); `—` for interfaces that are not checked |

- Hover an address for its prefix, source (**DHCP**, **Static**, **SLAAC**, **System**) and remaining lease. Hover `+N` for all addresses.
- Hover a public IP for the time it was last checked. Click the public IP cell to check again.
- With a GeoIP database loaded (**Settings → Storage → GeoIP Database**), public IPs carry a country flag.
- Sub-interfaces are listed under their parent NIC. Rows are ordered: NICs, other interfaces with addresses, the rest, loopback, container networks.
- Click a row to open its [details](#details).

Type badges:

| Badge | Interface |
|-------|-----------|
| **Ethernet**, **Wi-Fi** | physical NIC |
| **Sub** | sub-interface created here |
| **Bridge**, **Bond**, **VLAN**, **veth**, **macvlan**, **ipvlan**, **VXLAN**, **OVS**, **Dummy** | system virtual links |
| **TUN**, **WireGuard** | tunnels |
| **Loopback** | `lo` |
| **Virtual** | other virtual links |

### Topology view

The topology draws the path from each interface to the internet:

- **Internet** at one end, with the public IPv4 / IPv6 of the current egress (**No egress** when neither family is provided)
- gateway boxes: **IPv4 gateway** / **IPv6 gateway**, **Direct IPv4** / **Direct IPv6** for an interface that holds a public address with no gateway, or **No uplink**
- a frame titled with this node's name, holding one card per interface (addresses, public IPs and tags such as **Punch**); sub-interfaces sit under their parent, joined to it by a bracket that carries the VLAN tag
- the IPv4 and IPv6 egress paths, each in its own colour (legend: **IPv4 egress**, **IPv6 egress**)

Toolbar:

| Control | Function |
|---------|----------|
| **Fit to view** | fit the diagram into the view |
| **Zoom out** / **Zoom in** | zoom; wheel, trackpad and touch gestures also work |
| **Style** menu | **Layered (horizontal)**, **Layered (vertical)**, **By uplink** (one column per gateway, interfaces hanging from it), **Compact** (cards only); **Show hidden networks**; **Save as image** |

Click a card to select it; Ctrl / ⌘ / Shift-click adds to the selection. Double-click a card (or press Enter on it) to open its details. A blank click clears the selection. The page actions sit at the top right, as in the list.

## Egress

The egress is the interface this node's direct traffic leaves through, one per family. It covers every connection this node opens to a destination itself: its own users' direct traffic, and traffic other nodes send through this node as their exit.

- An egress is chosen per family; with none chosen, the family is not provided and connections to such addresses are refused at once. With neither family chosen, the node only relays.
- Destinations the system routes specifically — loopback, the local subnets, explicit routes — are still connected by the system; the egress replaces the default route only.
- When the chosen interface is unusable, direct connections of that family fail; there is no automatic switch to another interface.
- On first start (and after upgrading), the interfaces that hold the default routes are chosen.

To change it, select one interface and click **Set as IPv4 egress** / **Set as IPv6 egress**. **Clear IPv4 egress** / **Clear IPv6 egress** removes it after a confirmation ("This node will provide no IPv4 direct connections."). An interface can be chosen only when the family is usable on it, or while it is still waiting for an address.

The egress badge turns to a warning colour when the egress is unhealthy; hover it for the reason:

| Reason | Meaning |
|--------|---------|
| **Family off** | the family is turned off on the interface |
| **Interface down** | the interface is down |
| **No address** | no address of that family |
| **No route** | the system has no route through this interface |
| **Public IP detection failed** | no public address could be detected |

The egress public IPs are sent to the other nodes; they appear in the **Egress IP** column on their Nodes page and place the node in the [map view](Nodes#map-view). An unusable egress is also listed under **Attention** on the [Overview](Overview).

## Punch interface

The interface [hole-punched connections](Nodes#hole-punching) to this node use on this side. By default they use the default route.

- To choose one, select an interface and click **Use for punching**; **Stop using for punching** goes back to the default route. Both are shown only while **Settings → Network → Accept punched connections** is on, and only for an interface that is up and has an address. Built-in sub-interfaces can be chosen.
- The chosen interface carries a **Punch** tag in the list and the topology.
- Changing it closes the punched connections to this node; the initiators punch again through the new interface.
- It is independent of the IPv4 / IPv6 egress.

## Public IP detection

The public address of every interface that can reach the internet — the egress interfaces, the running sub-interfaces and the system's default-route interfaces — is detected per family, through that interface.

- By default it asks public services (STUN and HTTP), never other hy2scale nodes.
- It runs on the interval, when an interface's local addresses change, and when you click the public IP cell or **Refresh public IP**.
- Settings: **Settings → Network → Public IP Detection**

| Setting | Default | Description |
|---------|---------|-------------|
| **Method** | **Public services** | or **Peer-assisted + public services**: a directly connected peer reached through that interface reports the address it sees |
| **Interval** | 600 s | at least 60 s |
| **Servers** | built-in list | `stun:` and `https://` entries; empty uses the default list |

## Sub-interfaces

A sub-interface is an extra interface hy2scale runs on a physical Ethernet NIC, with its own MAC address. It gets its own addresses from the upstream network (DHCP, SLAAC or static), so one NIC can hold several upstream addresses, for example on several VLANs. In **Built-in** mode it exists only inside the hy2scale process (raw packets plus a userspace network stack); nothing is added to the system's interfaces, addresses or routes.

Requirements: host network mode and the `NET_RAW` capability. Without them **Add sub-interface** is disabled and its tooltip gives the reason (**Not on host network**, **NET_RAW capability missing**). Only physical Ethernet NICs can be parents; the environment variable `HY2SCALE_CHILD_PARENTS` (comma-separated) allows further interfaces, e.g. the uplink of an LXC container. On UniFi OS the gateway's configuration decides ([UniFi OS](#unifi-os)).

### Adding and editing

**Add sub-interface** first asks for the parent NIC (skipped when one NIC is selected, or when started from a NIC's details). A Wi-Fi parent gets a warning that it may not work.

| Field | Description |
|-------|-------------|
| **Name** | 1–15 letters, digits or `-`; unique among all interfaces. Renaming moves its references to the new name. |
| **Parent NIC** | fixed when adding; when editing, choosing another NIC moves the sub-interface there and its addresses are obtained again |
| **Mode** | **Built-in** (System mode is not available yet) |
| **Enabled** | a disabled sub-interface keeps its settings but does not run |
| **MAC** | generated when adding; **Regenerate** makes a new one |
| **VLAN** | off = untagged; on = 802.1Q tag with **VLAN ID** 1–4094 |
| **MTU** | empty = follow the parent; not above the parent's MTU; at least 1280 with IPv6 on |
| IPv4 **Method** | **Off**, **DHCP** (optional **Hostname** and **Client ID**) or **Static** (**Addresses**, **Gateway**, **DNS**) |
| IPv6 **Method** | **Off**, **Auto (SLAAC)** or **Static** (**Addresses**, **Gateway**, **DNS**) |

IPv4 and IPv6 are independent; either or both may be off. Static mode takes several addresses; the first is the primary and is the source address when the interface is the egress.

DHCP leases are kept across restarts: the sub-interface asks for the same address again with the same MAC. Disabling or deleting it releases the lease.

### Actions

With rows selected:

| Selection | Actions |
|-----------|---------|
| any | **Refresh public IP** (interfaces that are checked) |
| one interface | **Set as IPv4 egress** / **Set as IPv6 egress**, or **Clear IPv4 egress** / **Clear IPv6 egress**; **Use for punching** / **Stop using for punching** ([punch interface](#punch-interface)) |
| sub-interfaces | **Enable**, **Disable**, **Renew lease** (DHCP), **Delete**; **Edit** for a single one |
| one NIC | **Add sub-interface** goes straight to the dialog for that NIC |

Bulk actions apply to a selection of one kind (NICs or sub-interfaces). The name of a sub-interface in the list is also a link to its edit dialog.

### Deleting

The delete dialog lists the **References** to the sub-interface — the egress (`Egress · IPv4`), the punch interface (`Punch interface`) and node addresses that use it (`Node fra-1 · 203.0.113.7:5565#wan-b`) — and requires a **Replacement interface**. **Delete** stays disabled until one is chosen; every reference is then rewritten to the replacement.

## Details

Click a row (list) or double-click a card (topology):

- addresses per family with their source, **Public IPv4** / **Public IPv6**
- **MAC**, **MTU** (a sub-interface following its parent shows "Follow parent")
- for a sub-interface: **Parent NIC**, **Mode**, **VLAN** (or **Untagged**)
- **IPv4 gateway**, **IPv6 gateway**, **DNS**
- with DHCP: **Lease left**, **Hostname**, **Client ID**
- **Traffic** (bytes sent / received), **Error** if any

Buttons: for a sub-interface **Delete**, **Renew lease** (DHCP), **Enable** / **Disable**, **Edit**; for a NIC **Add sub-interface**.

## Using interfaces for node connections

On the [Nodes](Nodes) page, each address of a peer can be sent through a chosen interface or source address ([Outgoing interface per address](Nodes#outgoing-interface-per-address)). The picker lists the interfaces that are up, including sub-interfaces under their parent NIC. Hysteria 2 connections, port hopping and hole punching work through built-in sub-interfaces.

Deleting a sub-interface rewrites such node addresses to the replacement interface.

## UniFi OS

On a UniFi OS gateway the page follows the gateway's own network configuration (`/data/udapi-config/udapi-net-cfg.json`; the environment variable `HY2SCALE_UNIFI_NETCFG` sets another path) instead of the kernel's view:

- front-panel ports are **Ethernet** NICs, also where the kernel shows them as VLANs of the internal switch;
- the switch and the VLANs that only join a bridge are hidden networks;
- WANs carry a **WAN** tag, the gateway's networks (bridges) a **LAN** tag; tagged interfaces are shown without **Show hidden networks**;
- WANs and ports that are neither switch ports nor bridge members can parent sub-interfaces without `HY2SCALE_CHILD_PARENTS`; LAN bridges cannot.
