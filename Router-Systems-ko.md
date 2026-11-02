🌐 [English](Router-Systems) | [中文](Router-Systems-zh) | **한국어**

# 라우터 시스템

HY2 SCALE은 Docker를 제공하는 라우터에서 실행할 수 있으며, 커스텀 또는 경량 커널을 쓰고 netfilter 지원이 불완전한 시스템도 포함됩니다. iKuai v4용으로는 앱 패키지가 준비되어 있습니다. [iKuai v4 설치](iKuai-v4-Installation-ko)를 참고하세요. UniFi OS 게이트웨이에서는 네이티브 바이너리를 systemd 서비스로 실행합니다. [설치](Installation-ko#unifi-os)를 참고하세요.

메시 릴레이, 프록시, VPN 서버(WireGuard, L2TP/IPsec, IKEv2, OpenVPN)는 사용자 공간에서 동작합니다. iptables, 커널 IPsec·PPP, TUN 장치, 권한을 쓰지 않으므로 라우터에서도 일반 Linux 호스트와 똑같이 동작합니다. 프록시와 VPN 사용자에 대한 [규칙](Rules-ko)도 어디서나 동작합니다.

## 라우터에 따라 달라지는 기능

| 기능 | 필요 조건 | 없을 때 |
|---|---|---|
| 메시, 프록시, VPN 서버, 그 사용자에 대한 규칙 | 없음 | 영향 없음 |
| 시스템 가로채기 (**이 노드의 트래픽**, **전달 트래픽**) | 호스트 네트워크, `NET_ADMIN`, TPROXY를 지원하는 iptables. 장애 시 개방 하트비트에는 ipset | 규칙 페이지에 원인이 표시됨 (예: **iptables 사용 불가**, **커널 TPROXY 사용 불가**) |
| Hysteria 2 서버 포트 호핑 | `NET_ADMIN`, iptables nat 테이블 | 범위의 첫 번째 포트만 연결됨 |
| 하위 인터페이스 | 호스트 네트워크, `NET_RAW` | 인터페이스 페이지에 **호스트 네트워크 아님** 또는 **NET_RAW 권한 없음** 표시 |

이미지에는 iptables(nft)와 iptables-legacy 1.8.3, iKuai용 iptables 번들이 모두 들어 있으며, 실행 중인 커널에서 동작하는 것을 골라 씁니다.

## 배포

### 고정 IP 브리지 네트워크 (권장)

```bash
docker network create --subnet 192.168.10.0/24 hy2net
docker run -d --name hy2scale \
  --network hy2net --ip 192.168.10.4 \
  -v /path/to/data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

메시, 프록시, VPN 서버에는 `--privileged`, 권한, 장치가 필요 없습니다. 사용하는 서비스의 포트에 WAN 또는 LAN 쪽에서 접근할 수 있게 하세요: TCP 5565(웹 UI), UDP 5565(Hysteria 2), UDP 500 + 4500(IKEv2, L2TP/IPsec), UDP/TCP 1194(OpenVPN), UDP 51820(WireGuard), 그리고 프록시 포트. [설치](Installation-ko#포트)를 참고하세요.

### 호스트 네트워크

라우터가 `--network host`를 허용하고 시스템 가로채기나 하위 인터페이스가 필요하면 일반 호스트처럼 `--network host --cap-add NET_ADMIN`으로 실행합니다([설치](Installation-ko#빠른-시작) 참고).

### 표준 Linux 호스트와의 주요 차이

| 항목 | 표준 Linux | 라우터 시스템 |
|--------|---------------|----------------|
| 네트워크 모드 | `--network host` 또는 브리지 | 보통 고정 IP 브리지 네트워크 |
| iptables | 정상 동작 | 없거나 불완전할 수 있음 |
| VPN 서버 | 사용자 공간 | 사용자 공간 (동일) |
| 규칙 | 프록시 / VPN 사용자 + 시스템 가로채기 | 프록시 / VPN 사용자. 시스템 가로채기는 iptables + TPROXY가 동작할 때만 |

## 라우터 내장 VPN 클라이언트

VPN 서버는 라우터에 내장된 클라이언트를 받아들입니다. iKuai 4.0에서 확인했습니다(단계별 설정은 [iKuai v4 설치](iKuai-v4-Installation-ko) 참고).

| 클라이언트 | 참고 |
|---|---|
| IKEv2, **EAP-MSCHAPv2 (인증서)** | 서버에서 **CA 인증서**를 선택하면 서버 인증서가 자동으로 그 CA로 서명됩니다. 라우터가 그 CA를 신뢰해야 합니다. 클라이언트 로컬 ID는 사용자 이름, 원격 ID는 비워 둡니다 |
| IKEv2, **사전 공유 키** | 클라이언트의 원격 ID가 서버의 **로컬 ID**(기본값: 노드 이름)와 같아야 합니다 |
| L2TP/IPsec | IKEv1, AES-CBC 128/192/256, SHA1/SHA2, MODP 1024–4096 또는 ECP 256/384/521. ESP는 AES-GCM도 지원. MPPE를 요구하는 클라이언트에는 MPPE-128을 제공 |
| OpenVPN 2.4+ | UDP 또는 TCP. LZO / 압축을 켠 클라이언트도 연결됩니다(서버는 압축하지 않고 응답). 데이터 채널은 AEAD만 지원하므로 암호를 협상하지 못하는 클라이언트(OpenVPN 2.3, `ncp-disable`)는 연결할 수 없습니다 |

같은 라우터의 IKEv2, L2TP/IPsec, OpenVPN 클라이언트를 동시에 연결할 수 있습니다.

ICMP는 VPN 터널로 전달되지 않습니다. 터널을 통해 ping으로 회선을 검사하는 라우터에서는 시간 초과로 표시되므로 HTTP 검사를 쓰세요.

### MTU

기본값(각 서버에서 변경 가능): L2TP 1280, IKEv2 1400, OpenVPN 1400, WireGuard 1420. 라우터 업링크의 MTU가 더 작으면(예: PPPoE) 낮추세요.

## 문제 해결

### 버전 배지에 "제한"이 표시됨

프로세스에 `NET_ADMIN`이 없습니다. 브리지 배포에서는 정상이며 시스템 가로채기와 포트 호핑에만 영향을 줍니다. 메시, 프록시, VPN 서버는 영향받지 않습니다.

### L2TP / IKEv2 / OpenVPN 클라이언트가 연결되지 않음

1. 서버 탭의 상태(**실행 중** / **N개 연결됨**)를 확인합니다.
2. 포트가 컨테이너까지 도달하는지 확인합니다: UDP 500 + 4500(IKEv2, L2TP), UDP 또는 TCP 1194(OpenVPN, **전송 프로토콜**에 따라).
3. 로그를 확인합니다: [로그](Audit-and-Logs-ko) 페이지(먼저 **설정 → 저장소**에서 로그를 켬) 또는 `docker logs hy2scale`. 더 자세한 정보가 필요하면 `DEBUG=true`로 컨테이너를 시작합니다.

### LAN 클라이언트가 컨테이너에 접근하지 못함

브리지 네트워크라면 다음을 확인합니다.

1. 컨테이너에 Docker 네트워크의 고정 IP가 있습니다.
2. 라우터에 Docker 네트워크로 가는 경로가 있습니다.
3. 서비스 포트의 포트 포워딩이 설정되어 있습니다.

## 라우터 재부팅 후 복구

재부팅 후 Docker 컨테이너는 다시 시작되지만 네트워크 설정을 잃을 수 있습니다. 다음을 확인하세요.

1. Docker 네트워크를 같은 서브넷으로 다시 만듭니다.
2. 컨테이너에 `--restart unless-stopped`를 씁니다.
3. 고정 IP가 Docker 네트워크 범위 안에 있습니다.

컨테이너가 시작되지 않으면 삭제하고 같은 데이터 마운트로 다시 만드세요. 설정은 유지됩니다.
