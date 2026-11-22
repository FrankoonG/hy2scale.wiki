🌐 [English](iKuai-v4-Installation) | [中文](iKuai-v4-Installation-zh) | **한국어**

# iKuai v4 설치

Hy2Scale은 `.ipkg` 패키지 포맷을 통해 내장 앱 스토어로 **iKuai v4** (엔터프라이즈 에디션)에 설치할 수 있습니다.

> **중요:** 이 가이드는 iKuai **v4.x** 전용입니다. 진행하기 전에 **Device Settings → Upgrade Backup → Version Upgrade**에서 버전을 확인하세요.

![iKuai v4 버전](images/ikuai-v4-system-version.png)

## 사전 요구 사항

- iKuai Free 또는 엔터프라이즈 에디션 **v4.0.0** 이상
- iKuai 엔터프라이즈 에디션에서 작동하는 IKEv2 필요
- 앱 스토어 활성화
- `.ipkg` 패키지 파일 — [GitHub Releases](https://github.com/FrankoonG/hy2scale/releases)에서 다운로드

## 설치

iKuai에는 한국어 인터페이스가 없으므로 아래에서는 영어 인터페이스의 이름을 사용합니다 (오른쪽 위 사용자 메뉴 → **Language**).

### 1단계: 패키지 업로드

**Extended Service → App Market**으로 이동하여 오른쪽 위의 **Local Install**을 클릭합니다.

`hy2scale-x.x.x.ipkg` 파일을 업로드 영역에 끌어 놓거나 클릭하여 선택한 뒤 **OK**를 클릭합니다.

![Local Install](images/ikuai-v4-local-upload.png)

### 2단계: Quick Install

업로드가 끝나면 **Quick Install** 대화 상자가 열립니다. **Installation Instructions** 탭에는 패키지 내용이 표시됩니다.

![Installation Instructions](images/ikuai-v4-quick-install-instructions.png)

**App Configuration** 탭에서 포트와 제한을 설정합니다:

| 필드 | 기본값 | 설명 |
|------|--------|------|
| WAN Access | 꺼짐 | 꺼짐: 포트를 iKuai 내부 Docker 게이트웨이에만 게시. 켜짐: 라우터의 모든 주소에 게시 |
| CPU Limit / Memory Limit | 0 | 0 = 제한 없음 |
| Web/API Port (TCP) | 5565 | 관리 UI 및 릴레이 서버 |
| Relay Port (UDP) | 5565 | Hysteria 2 QUIC 릴레이 |

![App Configuration](images/ikuai-v4-quick-install-config.png)

**Install & Start**를 클릭합니다.

### 3단계: 웹 UI 열기

플러그인 상세 페이지(**App Market → Installed → Hy2Scale**)에서 **Open**을 클릭하거나 다음 주소로 접속합니다:

```
https://<ikuai-ip>:<web-port>/scale/
```

기본 인증서는 자체 서명입니다. `admin` / `admin`으로 로그인하며, 최초 로그인 시 새 비밀번호를 설정해야 합니다.

![Plugin Details](images/ikuai-v4-app-details.png)

## 업그레이드

**새 패키지 사용:** 더 높은 버전의 `.ipkg`를 같은 방식(**로컬 설치**)으로 업로드합니다. iKuai가 "애플리케이션이 이미 존재합니다. 업그레이드하시겠습니까?"라고 물으면 **업그레이드**로 확인합니다. Hy2Scale 데이터(노드, 사용자, 인증서, 설정)는 유지됩니다.

- 빠른 설치 대화 상자에는 패키지 기본 포트와 리소스 제한이 다시 표시되므로, 확인 전에 기존 설정으로 바꾸세요.
- 설치된 것과 **같은** 버전의 패키지로는 아무것도 업그레이드되지 않습니다(iKuai가 성공과 실패를 함께 표시합니다).
- 더 **낮은** 버전의 패키지를 덮어 설치하지 마세요. iKuai가 데이터를 보존하지 않고 제거합니다.
- 릴리스 후보(rc) 패키지는 정식 버전 번호를 사용하므로 rc 간 또는 rc에서 정식 버전으로는 패키지로 업그레이드할 수 없습니다. 아래의 앱 내 업그레이드를 사용하세요.
- iKuai는 업그레이드할 때마다 이전 이미지를 남기며, **Docker → 이미지**에서 삭제할 수 있습니다.

**Hy2Scale 내부 업그레이드:** **설정 → 업그레이드**도 iKuai에서 동작합니다. 1.4.0부터는 iKuai가 앱을 재시작하거나 다시 생성해도 업그레이드된 버전이 유지되며, 같은 버전 이상의 패키지를 설치하면 패키지 버전이 사용됩니다. 1.3.x에서 올 때는 먼저 패키지로 한 번 업그레이드하세요.

## 실행 방식

패키지는 Hy2Scale을 iKuai의 Docker 브리지 네트워크(`doc_app_default`)에서 `NET_ADMIN`과 `NET_RAW` 권한으로 실행합니다. VPN 서버(L2TP/IPsec, IKEv2, OpenVPN)와 프록시는 사용자 공간에서 실행되며, 정책 세트는 이 사용자들에게도 적용됩니다. iKuai에서는 라우터 자체 트래픽이나 전달 트래픽의 투명 캡처를 사용하지 않습니다.

## IKEv2 설정

### iKuai CA 인증서 가져오기

iKuai의 내장 IKEv2 클라이언트는 서버 인증을 위해 신뢰되는 CA 인증서를 요구하며, Hy2Scale은 해당 CA로 서명된 서버 인증서를 시작 시 자동으로 발급하기 위해 대응하는 개인 키도 필요합니다.

**설정 → TLS → 인증서 가져오기**를 열고 아래 인증서와 개인 키를 붙여넣으세요. ID는 `ikuai`로 설정합니다:

인증서 (`ikuai.crt`):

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

개인 키 (`ikuai.key`):

```
-----BEGIN RSA PRIVATE KEY-----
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
-----END RSA PRIVATE KEY-----
```

### Hy2Scale IKEv2 서버 설정

Hy2Scale의 **프록시** 페이지에서 다음 설정으로 IKEv2를 활성화하세요:
- **모드**: MSCHAPv2
- **CA 인증서**: `ikuai`
- **Pool**: 예: `192.168.26.1/24`

IKEv2 클라이언트용 사용자명과 비밀번호로 **사용자** 페이지에서 사용자를 생성합니다.

### iKuai IKEv2 클라이언트 설정

iKuai 쪽에서는 **VPN → IKEv2/IPsec → IKEv2/IPsec Client**로 이동해 새 클라이언트를 추가합니다:

- **Dial Name**: 반드시 `iked_`로 시작 (예: `iked_test`)
- **Server Addr/Domain**: `doc_app_default` 네트워크 상의 Hy2Scale 컨테이너 IP (**Docker → Container → hy2scale-… → Network**에서 확인)
- **Type**: IKEv2/IPsec MSCHAPv2
- **Username / Password**: Hy2Scale에서 생성한 사용자
- **Local ID**: 사용자명, **Peer ID**: 비워 둠
- PSK 모드인 경우: **Peer ID**에 Hy2Scale 프록시 페이지의 IKEv2 **Local ID**를 입력

연결이 되면 클라이언트에 녹색 상태 표시자와 풀에서 할당된 로컬 IP가 보입니다.

![IKEv2 연결됨](images/ikuai-v4-ikev2-connected.png)

연결되지 않을 때(Hy2Scale 로그에 `refusing INFORMATIONAL ... in state SA_INIT_DONE`이 보이면 iKuai 쪽에서 인증을 포기한 것) 확인할 사항:
- Hy2Scale IKEv2 **Local ID**(비우면 노드 이름)가 iKuai 자체 IKEv2 서버의 로컬 ID와 같으면 안 됩니다. 같으면 둘 중 하나를 변경
- iKuai의 **Local ID**는 사용자명과 정확히 일치해야 함
- 사용자명 / 비밀번호가 Hy2Scale 사용자와 일치하고 CA가 `ikuai`인지

연결은 되었는데 회선에 **회선 검사 실패**(线路检测失败)가 표시될 때: Hy2Scale은 터널을 통한 ping에 응답하지 않으므로 PING이 포함된 검사 방식은 항상 실패하고, iKuai는 이 회선을 분류 규칙에서 제외합니다. **회선 검사**(线路检测)를 **HTTP + 게이트웨이** 또는 **HTTP**로 바꾸면 됩니다.

## L2TP 및 OpenVPN 클라이언트

iKuai의 L2TP 및 OpenVPN 클라이언트(**VPN → L2TP / OpenVPN → Client**)도 Hy2Scale에 연결할 수 있으며, 서버 주소는 컨테이너 IP를 사용합니다.

- **L2TP**: Hy2Scale 사용자의 사용자명 / 비밀번호, IPsec PSK는 프록시 페이지 설정과 동일. iKuai 기본값(AES-128, MPPE)으로 동작합니다.
- **OpenVPN**: 터널 프로토콜은 UDP 또는 TCP(Hy2Scale OpenVPN 탭의 전송 방식과 동일), 터널 유형 TUN, Hy2Scale 사용자로 계정 인증. CA는 다운로드한 `.ovpn` 프로필에서 복사합니다. iKuai 기본값으로 동작합니다: 암호는 AES-256-GCM으로 협상되며 LZO 압축은 켜 두어도 됩니다.

연결된 회선에는 Hy2Scale 주소 풀에서 할당된 로컬 IP가 표시됩니다:

![OpenVPN 연결됨](images/ikuai-v4-openvpn-connected.png)
