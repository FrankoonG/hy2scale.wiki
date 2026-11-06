🌐 [English](Rules) | [中文](Rules-zh) | [한국어](Rules-ko)

# Rules

The Rules page decides where a connection goes and whether it may go at all. Since 1.4 this is one model built from two kinds of sets:

- a **condition set** is a reusable yes/no test on a connection ("is the destination a streaming service?");
- a **policy set** is an ordered list of rules whose first match picks the outcome: an exit group, this node's default route, a local interface, another policy set, or deny.

Users, WireGuard peers and IKEv2 in PSK mode can choose a policy set instead of a fixed exit group, and the **direct entry** applies a policy set to everything that has no exit of its own, optionally including this host's own traffic and traffic routed through it.

![Rules page](images/rules.png)

## Concepts

| Term | Meaning |
|------|---------|
| Condition set | Rules that end in **True** or **False**. Its otherwise end is False. Used inside conditions of other sets. |
| Policy set | Rules that end in a terminal (exit group, default route, interface, hand over, deny). Its otherwise end is **Default route** unless you change it. |
| Rule | **When** (a condition; empty = always) and **Then** (an end, or a sub-flow). Rules are checked top to bottom; the first enabled rule whose condition holds decides. |
| Sub-flow | A nested list of rules inside a rule's Then, with its own otherwise end. |
| Direct entry | The policy set used for connections without an exit selection and for captured system traffic. |
| Exit policy | A policy set chosen as the **Exit Via** of a user, a WireGuard peer or IKEv2 in PSK mode. |

Condition sets and policy sets have the same structure; they differ only in the ends they allow.

## Where a connection starts

Every **Exit Via** field (the user dialog, a WireGuard peer on [Endpoints](Endpoints), IKEv2 in PSK mode on [Proxies](Proxies)) has a switch between **Exit group** and **Policy set**:

- **Exit group** — exit paths as before (see [Users → Per-user exit routing](Users)); left empty, the connection counts as having no selection.
- **Policy set** — pick one policy set; its paths and mode fields are ignored. The **Policy set** option is disabled while no policy set exists.

| Connection | Evaluation starts at |
|------------|----------------------|
| Exit Via = policy set | that policy set only; it does not pass through the direct entry (unless a rule hands over to it) |
| Exit Via = exit group with paths | the exit group directly; no policy set is evaluated |
| Exit Via empty (direct) | the direct entry if one is set, else the default route |
| Relay traffic (other nodes leaving through this one), node-access users | the direct entry if one is set, else the default route |
| This node's own traffic, forwarded traffic (when captured) | the direct entry if one is set, else the default route |

Precedence is unchanged from 1.3: an exit set on a SOCKS5 / HTTP listener (configured through the API) wins over the user's choice, and WireGuard traffic uses the peer's setting.

## The Rules page

The page shows one list, **Rule Sets**, with both kinds:

| Column | Content |
|--------|---------|
| Name | set name; the direct entry carries a **Direct entry** badge |
| Type | **Policy** or **Condition** |
| Rules | number of top-level rules |
| Used by | users, proxies, WireGuard peers, VPN settings, other sets, or the direct entry that reference this set |

Toolbar:

- **Direct** — direct entry and system traffic capture (see [Direct entry and system traffic](#direct-entry-and-system-traffic)).
- **Test** — dry-run a connection (see [Testing a connection](#testing-a-connection)).
- **+ New Policy Set** — the arrow next to it opens **New Condition Set**, **Import** and **Export** (see [Import and export](#import-and-export)).

Click a row to open the set. **Delete** is in the dialog footer; a set that is still referenced cannot be deleted and the toast lists what uses it (*In use by: …*).

### Import and export

**Export** downloads `rules.yaml` with all condition sets, all policy sets and the direct entry. Sets refer to each other by name and user conditions name users by username, so the file can be imported on another node. Unlike the Config tab, `ref` and `policy` hold set names:

```yaml
version: 1
direct: Smart routing
conditions:
  - name: Streaming
    rules:
      - id: s1
        when:
          type: match
          field: dst_domain
          values:
            - netflix.com
            - hulu.com
        then:
          type: result
          result: true
policies:
  - name: Smart routing
    rules:
      - id: r1
        when:
          type: match
          field: user
          values:
            - eve
        then:
          type: call
          policy: Strict
      - id: r2
        when:
          type: ref
          ref: Streaming
        then:
          type: exit
          paths:
            - la-1
            - gw
          mode: quality
    default:
      type: exit
      paths:
        - fra-1
  - name: Strict
    rules: []
    default:
      type: deny
      reject: true
```

**Import** (click or drop the file in the dialog):

- a set whose name already exists is skipped, or replaced with **Overwrite duplicates**;
- the direct entry is set only when the node has none yet, or with **Overwrite duplicates**;
- a set whose references cannot be resolved (a set neither in the file nor on the node) is reported and not imported;
- the result shows **Added**, **Skipped** and **Errors**.

### Rules graph

The page title switches to a graph editor. It is experimental: switching to it asks for confirmation every time, and the page always opens on the list.

- Each set is a chain of its rules: a rule's **Match** port leads right, **Else** leads down to the next rule or the otherwise end.
- Links go to ends (exit, interface, deny, default route, True / False), to another policy set (hand over) or to rules (sub-flow).
- User and proxy groups and the direct entry are sources linked to a policy set. A condition set's ref port links into a rule's condition.
- Right-click the canvas, or drop a link on empty canvas, to add a node. The side panel edits the selected node.
- **Delete** removes the selection, Ctrl+Z / Ctrl+Y undo and redo, Ctrl+S saves. **Save** writes all sets, sources and the direct entry at once; **Discard** drops unsaved changes.

## Editing a set

![Policy set dialog, Flow tab](images/rules-policy.png)

The dialog has the set's **Name**, a **Used by** line when the set is referenced, and two tabs: **Flow** (form) and **Config** (YAML). Both edit the same rules; **Save** stores the whole set, rule order included.

### Flow tab

Each rule is a card that can be dragged to reorder:

- enable toggle and an optional rule name;
- **When** — the condition editor;
- **Then** — the end, or **Sub-flow**.

The last row, **Otherwise**, is the end used when no rule matches. **+ Rule** adds a rule.

### Conditions

The condition of a rule is a group of items:

| Item | Description |
|------|-------------|
| **+ Field** | a field of the connection and a list of values; the item holds when the field equals any of the values |
| **+ Condition set** | the result (True / False) of another condition set |
| **+ Group** | a nested group; groups nest up to 4 levels |
| **NOT** | negates an item or a group |
| **All** / **Any** | shown when a group has two or more items: all must hold, or at least one |

A rule with no condition shows **Always**.

### Fields

| Field (`yaml`) | UI label | Values | Available for |
|----------------|----------|--------|---------------|
| `src_kind` | Source type | This node, Forwarded, SOCKS5, HTTP, Shadowsocks, Trojan, Hysteria 2, IKEv2, L2TP, OpenVPN, WireGuard, Node access, Relay | every connection |
| `user` | User | users picked from the list (WireGuard: the peer name) | proxy, VPN and node-access users; WireGuard peers |
| `src_node` | From node | node name | relay traffic |
| `src_ip` | Source IP | `192.168.1.20`, `192.168.1.0/24`, `10.0.0.1-10.0.0.9`, IPv6 likewise | every connection (this node's traffic: the local address) |
| `src_port` | Source port | `443`, `1024-65535` | every connection |
| `in_iface` | Inbound interface | interface name, e.g. `eth1` | forwarded traffic |
| `src_mac` | Source MAC | `aa:bb:cc:dd:ee:ff` (case-insensitive) | forwarded traffic from the same L2 network |
| `proto` | Protocol | TCP, UDP | every connection |
| `dst_ip` | Destination IP | address, CIDR or range, IPv4 / IPv6 | every connection; resolved on demand when the client asked for a host name |
| `dst_port` | Destination port | `443`, `8000-9000` | every connection |
| `dst_domain` | Domain | `example.com` (the name and its subdomains), `=example.com` (exact), `~keyword` (contains) | when a host name is known (see [Domain sniffing](#domain-sniffing)) |
| `dst_geo` | Country | ISO codes, e.g. `JP`, `KR` | needs a GeoIP database ([Settings → Storage](Settings#storage)) |
| `dst_asn` | ASN | `13335` or `AS13335` | needs an ASN database |

A condition on a field the connection does not have is false. Values typed into a text field are split on commas, spaces and new lines. Expensive fields are computed only when a condition needs them: the GeoIP lookup, name resolution of `dst_ip`, and domain sniffing.

### Ends

Policy sets:

| Then | Effect |
|------|--------|
| **Exit group** | leave through one or more exit paths, with mode Direct / Quality / Aggregate, exactly like a user's exit group. If the exit cannot be reached the connection fails; it is never sent out locally instead. |
| **Default route** | leave from this node through its normal egress (see [Interfaces](Interfaces)); no further policy processing |
| **Interface** | leave through a chosen local interface, with an optional **Source address**. Linux only; hidden where unavailable. |
| **Hand over** | continue in another policy set; that set gives the final result, including its own otherwise end |
| **Deny** | **Reject** answers actively (TCP RST, SOCKS5 / HTTP refusal reply) or **Drop** stays silent. UDP is always dropped. |
| **Sub-flow** | evaluate a nested list of rules (see below) |

Condition sets: **True** or **False**.

Every time a connection enters a policy set (including by hand over) a counter goes up; above **Max policy depth** (default 16, range 2–64, set in the Direct dialog) the connection is denied. Hand-over loops between policy sets are therefore allowed; saving one returns a warning. Condition sets that reference each other in a loop are refused on save.

### Sub-flows

Choosing **Sub-flow** as a rule's Then opens a nested rule list below it, with the same editor. Its **Otherwise** has one extra choice, **Continue**: when none of the sub-flow's rules match, evaluation returns to the outer list and continues with the next rule. Sub-flows nest up to 8 levels, and rule ids must be unique within the whole set.

Positions are written as paths: *Rule 5.1* is the first rule of the sub-flow in rule 5, *Rule 5 · Otherwise* is that sub-flow's otherwise end. Audit records use the same form as text: `Smart routing/#5.1`, `Smart routing/#5.default`, or the rule's name when it has one; a hand over appears as `A/#2 > B/#1`.

### Config tab

**Config** shows the set's rules and otherwise end as YAML (the name stays above the tabs). The editor highlights syntax, marks parse errors as you type and completes keys, `type` values, field names, set references, exit paths, interfaces and `src_kind` / `proto` / `user` values (Enter or Tab accepts a suggestion; otherwise Tab indents).

- `enabled` is written only as `enabled: false`; a rule without it is enabled.
- `ref:` (condition set) and `policy:` (hand over) take the internal set id; the set's name is added as a comment.
- Switching back to **Flow** or saving requires the text to parse. Validation errors from the node are marked on the line they refer to.

## Example: Smart routing

The demo node `sg-home` has two condition sets and one policy set.

| Condition set | Rule |
|---------------|------|
| **Streaming** | Domain is `netflix.com`, `nflxvideo.net`, `hulu.com`, `disneyplus.com` → True |
| **Private networks** | Destination IP is `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` → True |

Policy set **Smart routing**:

| # | When | Then |
|---|------|------|
| 1 | Condition set *Private networks* | Default route |
| 2 | Condition set *Streaming* | Exit group `la-1`, `gw` — Quality |
| 3 | Country `JP` | Exit group `tokyo-1` |
| 4 | Country `KR` | Exit group `hk-1/seoul` |
| 5 | Protocol UDP | Sub-flow: 5.1 Destination port `443` → Deny (Drop); Otherwise → Continue |
| Otherwise | | Exit group `fra-1` |

The same set in the Config tab:

```yaml
rules:
  - id: r1
    when:
      type: ref
      ref: cs_9f2c41d7 # Private networks
    then:
      type: default
  - id: r2
    when:
      type: ref
      ref: cs_4b81e0a2 # Streaming
    then:
      type: exit
      paths:
        - la-1
        - gw
      mode: quality
  - id: r3
    when:
      type: match
      field: dst_geo
      values:
        - JP
    then:
      type: exit
      paths:
        - tokyo-1
  - id: r4
    when:
      type: match
      field: dst_geo
      values:
        - KR
    then:
      type: exit
      paths:
        - hk-1/seoul
  - id: r5
    when:
      type: match
      field: proto
      values:
        - udp
    then:
      type: flow
      rules:
        - id: r5a
          when:
            type: match
            field: dst_port
            values:
              - "443"
          then:
            type: deny
default:
  type: exit
  paths:
    - fra-1
```

How some connections end:

| Connection | Decided by | Result |
|------------|------------|--------|
| TCP to `192.168.1.10:445` | Rule 1 | default route from `sg-home` |
| TCP to `www.netflix.com:443` | Rule 2 | `la-1`, failing over to `gw` |
| TCP to an address in Japan | Rule 3 | `tokyo-1` |
| UDP to `www.youtube.com:443` (QUIC, US address) | Rule 5.1 | dropped; the browser falls back to TCP |
| UDP to `1.1.1.1:53` | Rule 5 · Otherwise → Continue → set otherwise | `fra-1` |
| TCP to `example.org:443` (US address) | Otherwise | `fra-1` |

Order matters: private networks come first so LAN destinations never leave through an exit, and the UDP rule comes after the country rules, so QUIC to Japan or Korea still uses those exits. Dropping other QUIC makes browsers retry over TCP, where the TLS SNI can be read and the *Streaming* domains match.

To use the set, open a user (for example `eve`), set **Exit Via** to **Policy set** → *Smart routing*; or choose it as the direct entry so it applies to every connection without its own exit.

## Domain sniffing

`dst_domain` needs a host name. The node takes it from, in order:

1. the name the client asked for (a SOCKS5 / HTTP / Trojan request by host name, a node-access or relay stream with a name);
2. the DNS proxy's records, for captured system traffic (which name an answered address was handed out for);
3. sniffing: when the client connected to an IP address, the node reads the client's first bytes and takes the TLS SNI or the HTTP `Host` header.

Sniffing waits for a complete TLS record or HTTP header, at most 300 ms. A protocol where the server speaks first (SSH, SMTP, …) simply times out; after 5 such timeouts for the same `ip:port` the node stops waiting for it for 10 minutes. Local names (`.local`, `.lan`, `.internal`, `.home.arpa`, …) are ignored. QUIC is not sniffed.

For VPN (IKEv2, L2TP, OpenVPN) and WireGuard clients only IPv4 connections to ports 80, 443, 8080 and 8443 are accepted before dialling so they can be sniffed; other connections, including all IPv6, are dialled first and refused immediately if the destination is unreachable. Proxy inbounds sniff every port.

A sniffed name is also used to dial: a connection leaving through another node sends the name, and the exit resolves it (this defeats polluted DNS answers on the client side). A connection that leaves locally keeps the client's IP when it is among the local answers for the name. The name appears as **Host** in the [audit record](Audit-and-Logs).

## Testing a connection

**Test** evaluates a described connection without opening it:

| Field | Description |
|-------|-------------|
| Start at | **By source** (the user's or WireGuard peer's Exit Via, else direct), **Direct**, or a specific policy set |
| Source type | same values as the `src_kind` field |
| User | for proxy, VPN and node-access sources |
| Source IP | optional |
| Inbound interface | for **Forwarded** sources |
| From node | for **Relay** sources |
| Destination | host name or IP |
| Destination port | port and TCP / UDP |

**Run** shows each policy set passed through (depth, set name, deciding rule), the final terminal, the reason in brackets, and the field values the evaluation looked up, for example *Country: JP*. A host name destination is resolved when a condition needs `dst_ip` or the country; sniffing does not apply in a test. *No policy set* means the connection did not enter any policy set (an exit group source, or no direct entry).

## Direct entry and system traffic

**Direct** opens the dialog for the direct entry and the capture of system traffic.

| Field | Description |
|-------|-------------|
| Direct entry | the policy set for direct traffic and system traffic; **Default route** = none |
| Max policy depth | 2–64, default 16 |
| Local subnets direct | on by default: destinations in the subnets of this host's interfaces (LAN, Docker bridges, …) are never captured by either layer and are routed by the system as before. Turn it off to apply rules to such destinations |
| This node's traffic | capture layer 1 |
| Forwarded traffic | capture layer 2 |

Both layers are off by default. Each section shows its live state (**Active**, **Off**, or the reason it failed) and is greyed out with the reason when the host cannot do it.

### This node's traffic

Captures connections opened by programs on this host (outbound only). Replies to connections opened towards the host (SSH, the web UI, proxy ports) are not affected, nor is traffic to the host's own addresses. hy2scale's own sockets are marked and never captured, and mesh peers are always excluded.

| Option | Description |
|--------|-------------|
| DNS proxy | on by default: port 53 queries are answered by hy2scale with the DNS servers from [Settings → DNS](Settings#dns), and each answer is remembered so later connections to that address get a `dst_domain` |
| When stopped | **Pass** (default) or **Block** — see below |

### Forwarded traffic

Captures traffic of devices, containers and VMs routed through this host: packets that arrive on the selected interfaces and are not addressed to the host.

| Option | Description |
|--------|-------------|
| Interfaces | physical and virtual interfaces (Docker / Podman / libvirt bridges, tunnels). Loopback, bridged veths, hy2scale's own interfaces, down interfaces and interfaces without an address are not listed. None selected by default. |
| Source networks | CIDRs to limit the capture to; empty = any source |
| DNS proxy | answers forwarded port 53 queries, as above |
| When stopped | **Pass** or **Block** |

IP forwarding must be enabled on the host (`net.ipv4.ip_forward`); the dialog warns when it is off. A host firewall that drops new incoming connections (ufw, firewalld) needs no change: the captured connections are let in by hy2scale itself. Forwarded connections carry **Inbound interface** and **Source MAC** for conditions and audit.

Only TCP and UDP are captured; other protocols (ICMP, …) are forwarded by the kernel as usual.

### Stopping and crashes

| When stopped | Behaviour |
|--------------|-----------|
| **Pass** | the capture is removed on a clean stop or a crash. While running, hy2scale refreshes an ipset heartbeat every 10 s; if the process is killed the capture stops matching within about 30 s. Without `ipset` the capture is only removed on a clean stop (the dialog says so). |
| **Block** | the capture rules stay installed after hy2scale stops, so captured traffic is cut until it runs again |

At start hy2scale removes leftover rules before installing new ones.

While installed, the capture is checked on every routing policy rule change and every 10 s. A rule, route, INPUT accept or mangle hook removed by another program is put back and logged (`removed by another program; restored`); `GET /api/policy/status` reports `repairs`, `last_repair` and `last_repaired`.

systemd-networkd removes routing policy rules it did not create when it restarts (`ManageForeignRoutingPolicyRules`, e.g. after an unattended upgrade restarts it). hy2scale puts its rule back; to avoid the short gap, set this in a file under `/etc/systemd/networkd.conf.d/`:

```ini
[Network]
ManageForeignRoutingPolicyRules=no
```

### Requirements

System traffic capture needs Linux with root or `NET_ADMIN`, working iptables (legacy or nft) and kernel TPROXY. In a container use host networking; in bridge mode only the container's own traffic would be seen. Unavailable sections show one of: *Not supported on this platform*, *Requires root / NET_ADMIN*, *iptables unavailable*, *Kernel TPROXY unavailable*. The listeners are bound to `127.0.0.99` / `[::1]` (ports 12390–12393) and are not reachable from other hosts.

Policy sets for proxy, VPN, WireGuard, node-access and relay connections work everywhere, without any privilege.

## Migration from 1.3 rules

On the first start with 1.4 the old IP and domain rules are converted once:

- all rules become one policy set named `规则（迁移）` ("Rules (migrated)"), ordered by priority (high first), domain rules before IP rules at equal priority, then by target specificity — the same order the old engine used;
- each rule becomes *When Destination IP / Domain is the old targets → Then Exit group* with the old paths and mode; names and enabled state are kept, and `*.example.com` still matches subdomains only;
- this set becomes the direct entry, so users without an exit behave as before; users with an exit group still bypass it;
- system traffic capture stays **off**. In 1.3 a node with `NET_ADMIN` also captured matching traffic of the host and of routed LAN clients; in 1.4 turn on **This node's traffic** / **Forwarded traffic** under **Direct** for that. The Rules page shows a one-time notice about this.

The 1.3 JSON import / export no longer exists; rules are exported as YAML (see [Import and export](#import-and-export)).

## Notes

- Evaluation is per connection: TCP when it is set up, UDP per (source, destination) flow; an idle UDP flow is evaluated again when it restarts.
- Flows are carried at L4 (TCP / UDP). ICMP, multicast and broadcast, and connections the destination opens towards the client are not carried.
- The [Audit](Audit-and-Logs) page shows for each flow the terminal, the rule chain and how it was decided (rule, otherwise, no direct entry, own exit group, depth limit, set missing).
