🌐 [English](Tools) | [中文](Tools-zh) | [한국어](Tools-ko)

# Tools

The Tools page runs network tests from this node and opens a shell on it. Results stream live into the page; **Stop** (or leaving the page) ends a test. A tab stays loaded once opened, so a running test or an open shell survives switching tabs.

![Tools — Ping](images/tools.png)

Tests run from the node itself, not from the browser: a ping to `1.1.1.1` on `sg-home` measures the path from Singapore. When a GeoIP database is loaded ([Settings → Storage](Settings#storage)), resolved addresses show a country flag.

## Ping

| Field | Description |
|-------|-------------|
| Target | host name or IP (IPv6 accepted, also in `[ ]`) |
| Protocol | **ICMP** echo, or **TCP** connect time |
| Port | TCP only, default 443 |
| Count | 1–1000, default 10 |

Probes go out one per second; each waits up to 2 s for its reply. The card shows **Sent**, **Received**, **Loss**, **Min / Avg / Max** and, when the run finishes, **Jitter**, followed by a bar per probe and the last 200 reply lines (address, round-trip time, TTL).

TCP ping works everywhere. ICMP needs an ICMP socket: an unprivileged one where the kernel allows it (`net.ipv4.ping_group_range`), else a raw socket (root or `CAP_NET_RAW`). Without either, the tab notes *ICMP unavailable; TCP only*.

## Traceroute

An mtr-style trace: every round probes each hop with ICMP echo, up to 30 hops or until the destination answers.

| Field | Description |
|-------|-------------|
| Target | host name or IP |
| Rounds | 1–1000, default 10 |
| Resolve names | reverse DNS for hop addresses (names appear from a later round on) |

The table lists per hop: **Host**, **Loss**, **Sent**, **Last**, **Avg**, **Best**, **Worst**, **StDev**, updated after every round. Traceroute needs a raw ICMP socket (root or `CAP_NET_RAW`); otherwise the tab is marked unavailable with the reason.

## Throughput

Measures transfer speed against a node or a URL.

| Field | Description |
|-------|-------------|
| Test against | **Node** or **URL** |
| Node | one or more node paths, e.g. `tokyo-1` or `hk-1/seoul`, chosen like a user's exit; suggestions come from the reachable topology. With several paths (**+ Add exit path**, up to 8) choose **Quality** or **Aggregate** |
| URL | an `http://` or `https://` URL to download |
| Direction | node tests only: **Download** (the node sends to this one) or **Upload** (this node sends) |
| Duration | 1–30 s, default 10 |

The result shows the average rate in Mbps, **Transferred**, **Elapsed**, a progress bar while running and a rate graph.

- A node test runs over the mesh along the given path, so it measures the hops of that path. The node at the end of each path must run 1.4 or later; an older node is reported as not supporting speed tests.
- **Quality** dials every path at once and tests over the one that answers first; **Path** in the result shows which.
- **Aggregate** tests over every path at the same time. Rate and **Transferred** are the total; a table lists each path's rate and bytes, or **Failed** (hover for the error).
- A URL test downloads the URL directly from this node for the chosen duration and counts the body bytes; it does not go through an exit.

## Terminal

**Connect** opens an interactive shell on the node in the browser (xterm.js over a WebSocket). The shell is `$SHELL`, else `/bin/bash`, else `/bin/sh`, and runs with the privileges of the hy2scale process — inside the Docker image that is root in the container. The status badge shows **Connected**, **Connecting…**, **Disconnected**, *Session ended (exit N)* or *Connection failed*.

Keys: **Ctrl+C** (⌘C) copies the selected text; without a selection it goes to the shell as ^C. **Ctrl+V** (⌘V) pastes. **Ctrl+Shift+A** (⌘A) selects everything; plain Ctrl+A stays the shell's line start.

**Disconnect**, closing the page or losing the connection ends the shell. The terminal follows the browser window size. It needs `/dev/ptmx` and a shell in the image; otherwise the tab is marked unavailable.

> The terminal gives full shell access to the host or container. It is available to every logged-in admin session, like the rest of the web UI; protect the admin password accordingly.

## API

The tools are under `/api/tools` (admin login required): `GET /api/tools/info` reports what is available; `ping`, `mtr` and `speed` stream one JSON object per line (`application/x-ndjson`) until done; `terminal` is a WebSocket. See [API Reference](API-Reference).
