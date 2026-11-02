🌐 [English](Router-Systems) | [中文](Router-Systems-zh) | [한국어](Router-Systems-ko)

# Router Systems

HY2 SCALE runs on routers that provide Docker, including systems with custom or stripped-down kernels and incomplete netfilter support. For iKuai v4 there is a ready-made app package: see [iKuai v4 Installation](iKuai-v4-Installation). UniFi OS gateways run the native binary as a systemd service: see [Installation](Installation#unifi-os).

The mesh, the proxies and the VPN servers (WireGuard, L2TP/IPsec, IKEv2, OpenVPN) run in userspace. They use no iptables, no kernel IPsec or PPP, no TUN device and no capabilities, so they behave on a router exactly as on any Linux host. [Rules](Rules) for proxy and VPN users work everywhere as well.

## What Depends on the Router

| Feature | Needs | Without it |
|---|---|---|
| Mesh, proxies, VPN servers, rules for their users | — | — |
| System capture (**This node's traffic**, **Forwarded traffic**) | Host network, `NET_ADMIN`, iptables with TPROXY; ipset for the fail-open heartbeat | The Rules page shows the reason (e.g. **iptables unavailable**, **Kernel TPROXY unavailable**) |
| Hysteria 2 server port hopping | `NET_ADMIN`, iptables nat table | Only the first port of the range is reachable |
| Child interfaces | Host network, `NET_RAW` | The Interfaces page shows **Not on host network** or **NET_RAW capability missing** |

The image carries both iptables (nft) and iptables-legacy 1.8.3, and an iptables bundle for iKuai, and picks the one that works on the running kernel.

## Deployment

### Bridge network with a static IP (recommended)

```bash
docker network create --subnet 192.168.10.0/24 hy2net
docker run -d --name hy2scale \
  --network hy2net --ip 192.168.10.4 \
  -v /path/to/data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

No `--privileged`, capabilities or devices are needed for the mesh, proxies and VPN servers. Make the container reachable from the WAN or LAN side for the services you use: TCP 5565 (web UI), UDP 5565 (Hysteria 2), UDP 500 + 4500 (IKEv2, L2TP/IPsec), UDP/TCP 1194 (OpenVPN), UDP 51820 (WireGuard), plus any proxy ports. See [Installation](Installation#ports).

### Host network

When the router allows `--network host` and you need system capture or child interfaces, run with `--network host --cap-add NET_ADMIN` as on a regular host ([Installation](Installation#quick-start)).

### Key Differences from a Standard Linux Host

| Aspect | Standard Linux | Router systems |
|--------|---------------|----------------|
| Network mode | `--network host` or bridge | Usually a bridge network with a static IP |
| iptables | Works | May be missing or incomplete |
| VPN servers | Userspace | Userspace (same) |
| Rules | Proxy / VPN users + system capture | Proxy / VPN users; system capture only with working iptables + TPROXY |

## Router VPN Clients

The VPN servers accept the built-in clients of routers. Verified with iKuai 4.0 (see [iKuai v4 Installation](iKuai-v4-Installation) for the step-by-step settings):

| Client | Notes |
|---|---|
| IKEv2, **EAP-MSCHAPv2 (Certificate)** | Select a **CA Certificate** on the server; the server certificate is signed from it automatically. The router must trust that CA. Client local ID = user name, remote ID empty |
| IKEv2, **Pre-Shared Key** | The client's remote ID must equal the server's **Local ID** (default: the node name) |
| L2TP/IPsec | IKEv1 with AES-CBC 128/192/256, SHA1/SHA2, MODP 1024–4096 or ECP 256/384/521; ESP also AES-GCM. MPPE-128 is offered to clients that require it |
| OpenVPN 2.4+ | UDP or TCP. Clients with LZO / compression enabled are accepted (the server answers without compressing). The data channel is AEAD only, so clients that cannot negotiate a cipher (OpenVPN 2.3, `ncp-disable`) cannot connect |

IKEv2, L2TP/IPsec and OpenVPN clients on the same router can be connected at the same time.

ICMP is not carried through the VPN tunnels. Router line checks that ping through the tunnel report a timeout; use an HTTP check instead.

### MTU

Defaults, editable on each server: L2TP 1280, IKEv2 1400, OpenVPN 1400, WireGuard 1420. Lower them when the router's uplink has a smaller MTU (for example PPPoE).

## Troubleshooting

### The version badge shows "Limited"

The process has no `NET_ADMIN`. This is normal in a bridge deployment and only affects system capture and port hopping; the mesh, proxies and VPN servers are unaffected.

### L2TP / IKEv2 / OpenVPN clients cannot connect

1. Check the status on the server's tab (**Running** / **N connected**).
2. Check that the ports reach the container: UDP 500 + 4500 (IKEv2, L2TP), UDP or TCP 1194 (OpenVPN, by **Transport**).
3. Check the log: the [Logs](Audit-and-Logs) page (turn logs on in **Settings → Storage** first) or `docker logs hy2scale`. Start the container with `DEBUG=true` for more detail.

### LAN clients cannot reach the container

With a bridge network:

1. The container has a static IP on the Docker network.
2. The router has a route to the Docker network.
3. Port forwarding is set up for the service ports.

## Recovery After a Router Reboot

Docker containers restart after a reboot but may lose their network configuration. Ensure:

1. The Docker network is recreated with the same subnet.
2. The container uses `--restart unless-stopped`.
3. The static IP lies within the Docker network range.

If the container does not start, remove it and create it again with the same data mount; the configuration is kept.
