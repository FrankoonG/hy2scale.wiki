🌐 **English** | [中文](iKuai-v4-Installation-zh) | [한국어](iKuai-v4-Installation-ko)

# iKuai v4 Installation

Hy2Scale can be installed on **iKuai v4** (Enterprise Edition) through the built-in Application Store using the `.ipkg` package format.

> **Important:** This guide is for iKuai **v4.x** only. Verify your version under **Device Settings → Upgrade Backup → Version Upgrade** before proceeding.

![iKuai v4 Version](images/ikuai-v4-system-version.png)

## Prerequisites

- iKuai Free or Enterprise Edition **v4.0.0** or later
- iKev2 work on iKuai Enterprise Edition required
- Application Store enabled
- The `.ipkg` package file — download from [GitHub Releases](https://github.com/FrankoonG/hy2scale/releases)

## Installation

The screenshots show iKuai's English interface (user menu at the top right → **Language**).

### Step 1: Upload the Package

Go to **Extended Service → App Market** and click **Local Install** in the top-right corner.

Drag the `hy2scale-x.x.x.ipkg` file into the upload area, or click to select it, then click **OK**.

![Local Install](images/ikuai-v4-local-upload.png)

### Step 2: Quick Install

After the upload, the **Quick Install** dialog opens. The **Installation Instructions** tab shows what the package contains.

![Installation Instructions](images/ikuai-v4-quick-install-instructions.png)

The **App Configuration** tab sets the ports and limits:

| Field | Default | Description |
|-------|---------|-------------|
| WAN Access | off | Off: the ports are published on iKuai's internal Docker gateway only. On: on every address of the router. |
| CPU Limit / Memory Limit | 0 | 0 = no limit |
| Web/API Port (TCP) | 5565 | Management UI and relay server |
| Relay Port (UDP) | 5565 | Hysteria 2 QUIC relay |

![App Configuration](images/ikuai-v4-quick-install-config.png)

Click **Install & Start**.

### Step 3: Open the Web UI

On the plugin details page (**App Market → Installed → Hy2Scale**), click **Open**, or browse to:

```
https://<ikuai-ip>:<web-port>/scale/
```

The certificate is self-signed by default. Log in with `admin` / `admin`; a new password is required on first login.

![Plugin Details](images/ikuai-v4-app-details.png)

## Upgrading

**With a new package:** upload the newer `.ipkg` the same way (**Local installation**). iKuai asks *"The application already exists, upgrade?"*; confirm with **Upgrade**. Your Hy2Scale data (nodes, users, certificates, settings) is kept.

- The quick-installation dialog shows the package's default ports and limits again; re-enter yours before confirming.
- A package with the **same** version as the installed one does not upgrade anything (iKuai reports both success and failure).
- Do not install an **older** package over a newer one: iKuai uninstalls without keeping data.
- Release-candidate packages carry the final version number, so one cannot upgrade another or the final release; use the in-app upgrade below for those.
- iKuai keeps the previous image after each upgrade; old images can be removed under **Docker → Images**.

**From inside Hy2Scale:** **Settings → Upgrade** works on iKuai too. Since 1.4.0 the upgraded version is kept when iKuai restarts or recreates the app; once a package of the same or a newer version is installed, the package's version takes over. When coming from 1.3.x, upgrade with the package once first.

## Runtime

The package runs Hy2Scale on iKuai's Docker bridge network (`doc_app_default`) with `NET_ADMIN` and `NET_RAW`. The VPN servers (L2TP/IPsec, IKEv2, OpenVPN) and proxies run in userspace, and policy sets apply to their users. Transparent capture of the router's own or forwarded traffic is not used on iKuai.

## IKEv2 Setup

### Import iKuai CA Certificate

iKuai's built-in IKEv2 client requires a trusted CA certificate for server authentication, and Hy2Scale needs the matching private key so it can mint a server certificate signed by that CA on startup.

Open **Settings → TLS → Import Certificate** and paste both the certificate and the private key below, using ID `ikuai`:

Certificate (`ikuai.crt`):

```
-----BEGIN CERTIFICATE-----
MIIFpTCCA42gAwIBAgIJAKEUL8FqICNlMA0GCSqGSIb3DQEBCwUAMGkxCzAJBgNV
BAYTAklLMRAwDgYDVQQIDAdiZWlqaW5nMRAwDgYDVQQHDAdiZWlqaW5nMQ4wDAYD
VQQKDAVpa3VhaTEOMAwGA1UECwwFaWt1YWkxFjAUBgNVBAMMDWlrdWFpdGVzdC5j
b20wHhcNMjIxMjI3MDE1OTU4WhcNNDIwMjI1MDE1OTU4WjBpMQswCQYDVQQGEwJJ
SzEQMA4GA1UECAwHYmVpamluZzEQMA4GA1UEBwwHYmVpamluZzEOMAwGA1UECgwF
aWt1YWkxDjAMBgNVBAsMBWlrdWFpMRYwFAYDVQQDDA1pa3VhaXRlc3QuY29tMIIC
IjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAtE42lFJmB/nMs4eIVsX3tOTB
liA9V5BdwXmTAxwlNfC72KQXJSUNtCJT20Q/u2dTR7aonLScD9EYC4iYaPyL9dsD
6/O4fYncf9qdOBRuvskExE30ARMt3an9QHlEAcjc9aWD13iDiFjopeTqprO79Jw3
R99JeAA9Cg5zyt84mlkFiZp1QvU/eioRN/Qy64FM3ske13PZnhO6zerxy2UO6nEw
3Ii5/bofRsTxrr72Xz1LKK0FZn0dpXBrXOpkCVDc+MXT6gs4xsuRGiksLu2bMeSY
Chl47IeELao5ELy/C8dZEatHqZovfk4tyRPzoy7CHRQF4gY4rQi9t+MiA+GTNigL
hnYS6T8QmCi1g03+ByySZ7+U0iH4t8V1C8qNRfFUMxen9iUsstb4cdcYh2u51Vjp
0OsyBbGfdspmkszGFHG7ZIpryTxtUZM+cdjZ2yTymbk/23wapRL4QvvyzeC8UWBf
UrJ0qPDRCeyxOKQh3iCZjaZfXR8lodo0cc9K5jFTPA3GXB60eAku2iPtxhGZFNZS
xH9lfaBeVQyDWtpOMm23hLLW6i+5pKZKkmpzFmbZPL5/U7SXh52urMtk1SQ2x24M
/PUeNzWwk7eEmBDn9+oHtvSGFkxnHWkwmvLmnVJwFU846BeJ0iUjNxYQaLovZHLK
UAn30G9z+TsVHziU4ZkCAwEAAaNQME4wHQYDVR0OBBYEFKeBnbrmY7UvE6ynLGsc
c00P2Xp+MB8GA1UdIwQYMBaAFKeBnbrmY7UvE6ynLGscc00P2Xp+MAwGA1UdEwQF
MAMBAf8wDQYJKoZIhvcNAQELBQADggIBAFhP5zlsdqLUM+ubEDDKSF36CAH6cra4
hvbm+J2GIRivuUfycpDrX6bkzTNDAf+lVkDRZgcCgpx7m523KVwbfSlSdg9MJOKu
3+n3M4w5heQbu0SJ55HsInSRHQ41ovCzOiAPbvj/aSuM9qzpC8/YkYcKoFFSRNR8
ppKMufH98os5lfUOW7UEvhcpIr3jbWYCB16EOcYTvjeqLx8XbNnm5lbz8Kb7N27M
OiqxYOjoNmvoBYVatUESlNsKOEwkGFmEXMr07cL1ZUI3gPLEGRaMhKNJP4kn7Rwv
n1Bwjgps4p7MGmuiyRj8qIDEu69b3wiB6GP/Hhl/RxfG6bVzhPCkNcsqUzLpGcV/
gewjqI0LMOyl/GT+McCkXe9QwFByRg+oBYXwsm5be2C92+hI0EuDrZlntysQtMkG
0DobdpJNWN0gFUTXzk4ztDDatIcr9Ipuf6i7xHksIQjPdvUquYqlo+/td80XIf3n
SVTcNSsv9ivjCiQ0omwVCkWYD7nZLeO85lClZDAEwqL26VSYQz8o+0VjIr05Gvg4
iP4Liaj2siLvD9xd9N3dswQ50M/Utmur2GORHsNkvuqNVeAyyVCPr/F7uVihhb2e
hFQcP2X16OVb0Q//blTBszDjEeqEUuxXm47nP/yYMcsbR0zknEcwbqBVsT7OfvUO
02E5mtp9AjU0
-----END CERTIFICATE-----
```

Private key (`ikuai.key`):

```
-----BEGIN RSA PRIVATE KEY-----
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
-----END RSA PRIVATE KEY-----
```

### Configure Hy2Scale IKEv2 Server

On the Hy2Scale **Proxies** page, enable IKEv2 with:
- **Mode**: MSCHAPv2
- **CA Certificate**: `ikuai`
- **Pool**: e.g. `192.168.26.1/24`

Create a user on the **Users** page with a username and password for the IKEv2 client.

### Configure iKuai IKEv2 Client

On the iKuai side, navigate to **VPN → IKEv2/IPsec → IKEv2/IPsec Client** and add a new client:

- **Dial Name**: must start with `iked_` (e.g. `iked_test`)
- **Server Addr/Domain**: the Hy2Scale container IP on the `doc_app_default` network (shown under **Docker → Container → hy2scale-… → Network**)
- **Type**: IKEv2/IPsec MSCHAPv2
- **Username / Password**: the user created in Hy2Scale
- **Local ID**: the username; **Peer ID**: leave empty
- PSK mode instead: set **Peer ID** to the IKEv2 **Local ID** shown on the Hy2Scale Proxies page

Once connected, the client will show a green status indicator and a local IP assigned from the pool.

![IKEv2 Connected](images/ikuai-v4-ikev2-connected.png)

If it won't connect (the Hy2Scale log shows `refusing INFORMATIONAL ... in state SA_INIT_DONE`, meaning iKuai gave up authenticating), check:
- Hy2Scale's IKEv2 **Local ID** (the node name when empty) must differ from the local ID of iKuai's own IKEv2 server; change one if they match
- **Local ID** on iKuai must equal the username exactly
- Username / password match the Hy2Scale user, and the CA is `ikuai`

If the line is connected but shows **Line check failed** (线路检测失败): Hy2Scale does not answer ping through the tunnel, so any check mode that includes PING always fails, and iKuai then leaves the line out of its split rules. Set **Line Check** (线路检测) to **HTTP + Gateway** or **HTTP**.

## L2TP and OpenVPN clients

iKuai's own L2TP and OpenVPN clients (**VPN → L2TP / OpenVPN → Client**) can also dial Hy2Scale; use the container IP as the server address.

- **L2TP**: username / password of a Hy2Scale user, IPsec PSK as set on the Proxies page. iKuai's defaults (AES-128, MPPE) work.
- **OpenVPN**: tunnel protocol UDP or TCP (as set on Hy2Scale's OpenVPN tab), tunnel type TUN, account authentication with a Hy2Scale user; paste the CA from the downloaded `.ovpn` profile. iKuai's defaults work: its cipher negotiates AES-256-GCM, and LZO compression may stay on.

A connected line shows its local IP from the Hy2Scale pool:

![OpenVPN Connected](images/ikuai-v4-openvpn-connected.png)
