🌐 [English](TLS) | [中文](TLS-zh) | [한국어](TLS-ko)

# TLS Certificate Management

The TLS page manages the node's certificates and certificate authorities (CAs): the Hysteria 2 server, the web UI, the TLS-wrapped proxies (SOCKS5, HTTP, Trojan) and the VPN servers (IKEv2, OpenVPN) pick their certificates from here.

![TLS page](images/tls.png)

## Certificate list

| Column | Content |
|--------|---------|
| Display Name | name, with the certificate ID below; an **expired** badge once past the expiry date |
| Subject | subject of the certificate |
| Issuer | issuer; a **CA** badge marks a certificate authority |
| Expires | expiry date |
| Key | **Yes** when the private key is stored |

- Expired certificates are shown dimmed.
- Click a row to open **Edit Certificate**.
- Select rows with the checkbox cell. With exactly one row selected, a green **Edit** button appears; with rows selected, **Delete** removes them.
- **New** opens **New Certificate**; its dropdown holds **New CA**.

## New certificate

| Field | Description |
|-------|-------------|
| ID | required; file name of the certificate (letters, digits, `.`, `_`, `-`) |
| Display Name | optional |
| Sign with CA | **None (manual / self-signed)**, or a CA with a stored private key |
| Common Name (CN) | with a CA selected: the subject of the new certificate, e.g. `vpn.example.com` |

With **None** selected, the certificate comes from one of two tabs:

- **Manual Input** — paste **Certificate (PEM)** and, optionally, **Private Key (PEM)**. A `.pem`, `.crt`, `.cer`, `.key`, `.pub` or `.txt` file (up to 64 KB) can be dropped onto either field.
- **File Path** — **Certificate File Path** and, optionally, **Private Key File Path** on the node, e.g. `/etc/letsencrypt/live/example.com/fullchain.pem`. The files are copied into the store; later changes to the originals are not picked up.

The **Generate self-signed certificate** button beside the tabs creates an ECDSA P-256 certificate for the ID (the ID becomes the CN and the SAN; an IP address becomes an IP SAN), valid for 10 years, and fills in the PEM fields.

### Sign with CA

Selecting a CA issues a leaf certificate from it: an RSA-2048 key, the CA's subject with the given **Common Name**, a SAN equal to the CN (an IP SAN when the CN is an IP address), server-auth usage, valid for 20 years. The certificate records its signing CA.

## New CA

**New → New CA** creates a self-signed certificate authority (new in 1.4.0).

![New CA dialog](images/tls-ca.png)

| Field | Default | Description |
|-------|---------|-------------|
| ID | — | required; must not exist yet |
| Display Name | the ID | optional |
| Common Name (CN) | `<node name> CA` | CA subject |
| Organization | — | optional |
| Validity | 10 years | 5, 10 or 20 years |
| Key type | ECDSA P-256 | ECDSA P-256, RSA 2048 or RSA 4096 |

The CA has `CA:TRUE` with path length 0 (it signs leaf certificates, not further CAs) and the key usages certificate signing and CRL signing. It appears in the list with a **CA** badge and can be selected under **Sign with CA**, and as **CA Certificate** for IKEv2 and OpenVPN.

An existing CA can be imported instead (Manual Input or File Path, with its private key).

## Editing and exporting

**Edit Certificate** shows the stored certificate and private key as PEM. The display name can be changed, and the PEM or file path replaced; the ID is fixed.

To export a certificate, copy the PEM from this dialog, or use `GET /api/tls/{id}/pem`. Install a CA on client devices from its certificate PEM (without the key).

## Deleting

> **Warning** — before deleting a certificate that a service uses (Hysteria 2, web UI, SOCKS5 / HTTP / Trojan, IKEv2, OpenVPN), point that service at a different certificate. A service whose certificate is deleted stops working until reconfigured.

## Default certificate

On first start the node generates a self-signed certificate:

- **ID** — `default`, display name `Default`
- **Algorithm** — ECDSA P-256
- **Validity** — 10 years
- **CN / SAN** — the node ID

The Hysteria 2 server uses it out of the box (**Self-signed (auto)** in Edit Local Node). Replace it any time.

## Storage

Certificates are stored under `/data/tls/`:

```
/data/tls/
├── default.crt     # certificate (PEM)
├── default.key     # private key (PEM)
├── default.name    # display name
└── vpn-leaf.ca     # signing CA ID (certificates issued with Sign with CA)
```

Server certificates minted for the VPN servers are written to `/data/vpn/`.

## Where certificates are used

| Service | Setting | Certificate |
|---------|---------|-------------|
| Hysteria 2 | [Nodes](Nodes) → Edit Local Node → TLS Certificate | default: Self-signed (auto) |
| Web UI | [Settings](Settings) → Web → HTTPS Certificate | default: Default |
| SOCKS5 / HTTP | [Proxies](Proxies) → TLS Certificate | optional; certificates with a key |
| Trojan | [Proxies](Proxies) → Trojan → TLS Certificate | default: hy2 server certificate |
| IKEv2 (EAP-MSCHAPv2) | [Proxies](Proxies) → IKEv2/IPsec → CA Certificate | a CA; required |
| OpenVPN | [Proxies](Proxies) → OpenVPN → CA Certificate | a CA; required |

### Hysteria 2

Mesh peers work with the self-signed certificate. For public Hysteria 2 or Trojan clients that verify the server, use a certificate from a public CA (for example Let's Encrypt, imported by file path) or from your own CA installed on the clients.

### VPN server certificates from a CA

IKEv2 (EAP-MSCHAPv2) and OpenVPN do not use a certificate directly; they use a CA:

1. Create a CA with **New → New CA** (or import one with its key).
2. Select it as **CA Certificate** on the IKEv2/IPsec or OpenVPN tab.
3. On each start the server signs a fresh server certificate from the CA: RSA-2048 for broad client compatibility (iOS, macOS, Windows, Android, routers), valid for 10 years. The CN is the IKEv2 **Local ID** or, for OpenVPN, the node ID; an IP address also gets an IP SAN.
4. Install the CA certificate on the IKEv2 client devices. OpenVPN profiles downloaded from the OpenVPN tab carry the CA inline.
