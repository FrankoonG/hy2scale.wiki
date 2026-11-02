🌐 [English](Audit-and-Logs) | [中文](Audit-and-Logs-zh) | [한국어](Audit-and-Logs-ko)

# Audit and Logs

Two pages near the bottom of the sidebar show what the node keeps on disk:

- **Audit** — a record of every flow through this node: who, where to, which policy decided, which exit, how many bytes, and the result.
- **Logs** — the node's log lines, with filters and search.

Both are **off by default**. While a feature is off its sidebar item is greyed out, and opening the page shows *Audit is not kept on this node.* (or *Logs are not kept on this node.*) with a **Storage Settings** button.

## Turning them on

Enable them in [Settings → Storage](Settings#storage) with **Keep on this node**.

| | Logs | Audit |
|---|------|-------|
| Retention (default) | 7 days | 30 days |
| Size limit (default) | 100 MB | 512 MB |
| Stored in | `/data/logs/` | `/data/audit/` |

- Retention is 1–3650 days. Files older than the retention are deleted first, then the oldest files until the total is under the size limit; this runs at start, about once a minute and on every save.
- Changes apply immediately, without a restart. Turning a feature off stops recording but keeps what was stored; **Clear** deletes it. The card header shows the space used.
- Data is stored as JSON lines (one object per line), readable with `grep` or `jq` on the host.
- Kept logs and audit records are not part of [backups](Settings#maintenance).
- `docker logs` (the process's standard output) is not affected by these settings.

## Audit

![Audit page](images/audit.png)

### What is recorded

One record per flow: a TCP connection, or a UDP flow / session. The record is written when the flow ends. A flow that is still open gets an interim record every 10 minutes with the bytes so far (shown with `…` after the duration, and *ongoing* in the details), and open flows are written once more when the node shuts down cleanly.

| Inbound | Flows |
|---------|-------|
| This node, Forwarded | system traffic captured under [Rules → Direct](Rules#direct-entry-and-system-traffic) |
| SOCKS5, HTTP, Shadowsocks, Trojan, Hysteria 2 | proxy users |
| IKEv2, L2TP, OpenVPN | VPN users |
| WireGuard | WireGuard peers (the peer name is shown as the user) |
| Node access | node-access users |
| Relay | flows other nodes send through this node, as exit or as a middle hop |

Notes:

- Relay records carry the node the flow came from (**From node**), not a user: the user is known only on the node where it logged in.
- For a flow that leaves through another node, **Exit** shows the path actually used (the winning path in Quality / Aggregate mode). **Connected IP** stays empty because the exit resolves the name. A middle hop records its own view: the rest of the path.
- Not recorded: access to the web UI and remote management, probes and control streams, and connections hy2scale itself opens (public IP detection, updates).

### Summary

The card at the top covers the selected time range: **Flows**, **Upload**, **Download**, and the five largest entries by bytes of **Top users**, **Top sources** (the source node, else the client IP) and **Top destinations** (the host name, else the address). Interim and final records of one flow are counted once.

### Filters and search

| Control | Description |
|---------|-------------|
| Time range | **1 hour**, **24 hours** (default), **7 days**, **30 days**, **All**; a record matches if its time span overlaps the range |
| Search | full-text search over all text fields |
| Source | user, address, source node, inbound interface or MAC (substring) |
| Destination | requested destination, host name or connected IP (substring) |
| Inbound | one inbound type |
| Exit | **Direct**, **Via node**, **Blocked** |
| Protocol | TCP, UDP |
| Result | **OK**, **Error**, **Refused**, **Blocked** |
| Auto refresh | reloads every 10 s |

Filtering runs on the node, newest first, 200 records per page; **Load more** fetches the next page. One request scans at most about 200,000 records or 2 s; when it stops early the list says *Partial result; load more to continue the search.*

### Columns

| Column | Content |
|--------|---------|
| Time | start of the flow |
| Duration | `…` = still open |
| Protocol | TCP / UDP |
| Inbound | see the table above |
| Source | user (bold), client address, source node and inbound interface |
| Destination | requested host and port; the connected IP below it when different |
| Policy | terminal badge (**Exit group**, **Default route**, **Interface**, **Deny**) and the rule chain, e.g. `Smart routing/#2`; hover for how it was decided |
| Inbound interface | interface · MAC of forwarded traffic (hidden by default) |
| Exit | **Direct**, the node path with its mode, or **Blocked** |
| Local egress | local interface and source address of a direct flow (hidden by default) |
| ↑ / ↓ | bytes client → destination / destination → client |
| Result | see below; hover for the error text |

Columns can be shown, hidden and sorted from the table's column menu.

| Result | Meaning |
|--------|---------|
| **OK** | the flow was set up |
| **Error** | setting it up failed: dial error, timeout, unreachable exit |
| **Refused** | authentication failed, or the user is disabled, expired or over quota |
| **Blocked** | denied by a policy set, or by the user's internal-address restriction |

**Decided by** in the details is one of: **Rule**, **Otherwise** (a set's otherwise end), **No direct entry**, **Own exit group** (the source has a fixed exit group), **Depth limit**, **Set missing**. See [Rules](Rules).

### Flow details

Click a row to open **Flow**: start and end, duration, protocol, inbound, user, source address, from node, inbound interface, source MAC, requested destination, host name, connected IP, policy, decided by, exit, local egress, bytes and result with the error text.

When a GeoIP database is loaded ([Settings → Storage](Settings#storage)), the dialog also shows the location of the source and of the destination address: country, region, city, network (ASN and organisation), time zone and coordinates, as far as the database knows them. Private addresses have no location. Flags appear next to addresses in the list and in the top sources.

### Export

**Export CSV** downloads the records matching the current filters, newest first, up to 100,000 records. The API also offers JSON lines (`GET /api/audit/export?format=jsonl`); see [API Reference](API-Reference).

### Load

Records are queued and written by a background writer; a flow never waits for the audit. If the queue overflows under heavy load, records are dropped and **Settings → Storage → Audit** shows *N records were dropped under load.* With audit on, the cost per flow is one small record and a counter update per read/write; throughput measured with audit on and off was within noise.

## Logs

The Logs page shows the node's log lines, newest at the bottom, polling for new lines every 2 s.

| Control | Description |
|---------|-------------|
| Level | **All**, **Warnings**, **Errors**, each with a count |
| Source | **All sources** or one tag (the `[tag]` prefix of a line, shown as its own column) |
| Search | filters lines and highlights matches |
| Refresh | reloads now |
| Download | saves the shown lines as `<node>-<time>.log` |
| Wrap lines | in the view options menu |

The page holds the latest 5000 lines, paged 100, 200, 500 or 1000 per page. The newest page follows new lines; when you have scrolled away, a **N new** button jumps back to **Latest**. *Earlier lines are no longer kept* marks the start of what the page holds. Older lines stay on disk for the retention period: in `/data/logs/` on the host, or through `GET /api/logs?before=<seq>`. After a restart the line numbering continues where it left off.

Set `DEBUG=true` on the container for verbose logging (see [Settings → Debug mode](Settings#debug-mode)).
