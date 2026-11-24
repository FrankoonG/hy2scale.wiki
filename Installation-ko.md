🌐 [English](Installation) | [中文](Installation-zh) | **한국어**

# 설치

HY2 SCALE은 웹 UI가 내장된 단일 바이너리입니다. Docker 컨테이너(권장) 또는 네이티브 systemd 서비스로 실행합니다. 모든 설정은 웹 UI에서 하며 데이터 디렉터리에 저장됩니다.

## 요구 사항

- Linux 호스트: Docker 또는 네이티브 설치용 systemd. 네이티브 바이너리는 `amd64`, `386`, `arm64`, `armv7`, `armv6`, `armv5`, `mips64le`, `mips64`, `mipsle-softfloat`, `mips-softfloat`, `riscv64`, `loong64`, Docker 이미지와 iKuai 패키지는 `amd64`, `arm64`를 지원합니다.
- 메시 릴레이, 프록시(SOCKS5, HTTP, Shadowsocks, Trojan), VPN 서버(WireGuard, L2TP/IPsec, IKEv2, OpenVPN)는 모두 사용자 공간에서 동작합니다. 권한, `/dev/net/tun`, `/dev/ppp`, 커널 모듈이 필요 없으며 포트 매핑만 하면 됩니다.
- [규칙](Rules-ko)은 모든 모드에서 프록시와 VPN 사용자에게 적용됩니다.
- 추가 조건이 필요한 기능은 다음뿐입니다.

| 기능 | 필요 조건 |
|---|---|
| 시스템 가로채기(규칙 페이지의 **이 노드의 트래픽**, **전달 트래픽**) | `--network host` + `NET_ADMIN`, TPROXY를 지원하는 iptables |
| Hysteria 2 서버 포트 호핑(수신 포트 범위) | `NET_ADMIN`, 동작하는 iptables |
| 하위 인터페이스([인터페이스](Interfaces-ko) 페이지) | `--network host` + `NET_RAW`(Docker 기본 권한에 포함) |

## 빠른 시작

### Docker 호스트 네트워크 (모든 기능)

```bash
docker run -d --name hy2scale \
  --network host --privileged \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

`--privileged` 대신 `--cap-add NET_ADMIN`만 주어도 됩니다.

### Docker 브리지 모드 (VPN + 프록시)

```bash
docker run -d --name hy2scale \
  -p 5565:5565/tcp -p 5565:5565/udp \
  -p 500:500/udp -p 4500:4500/udp -p 1194:1194/udp -p 51820:51820/udp \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

다른 서비스를 켜면 해당 포트도 매핑하세요([포트](#포트) 참고). VPN 서버는 `--cap-drop ALL`에서도 동작합니다. 호스트 네트워크 모드에서 `--cap-drop ALL`을 쓰면 1024 미만 포트를 바인딩하는 데 `--cap-add NET_BIND_SERVICE`(또는 `net.ipv4.ip_unprivileged_port_start=0`)가 필요합니다.

### 네이티브 바이너리 (systemd)

```bash
curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sudo sh
```

설치 스크립트는 아키텍처를 감지해 릴리스 압축 파일을 내려받고, 릴리스의 `checksums-sha256.txt`로 검증한 뒤 바이너리(릴리스 서명 포함)를 `/usr/local/bin/hy2scale`에 설치하고 `hy2scale` systemd 서비스를 등록합니다(root로 실행, 데이터는 `/var/lib/hy2scale`). 다시 실행하면 제자리 업그레이드됩니다.

| 변수 | 기본값 | 설명 |
|---|---|---|
| `HY2SCALE_VERSION` | 최신 릴리스 | 설치할 릴리스 태그, 예: `v1.4.2` |
| `HY2SCALE_DATA_DIR` | `/var/lib/hy2scale` | 데이터 디렉터리 |
| `HY2SCALE_BIN` | `/usr/local/bin/hy2scale` | 바이너리 경로 |
| `HY2SCALE_PLATFORM` | `auto` | 플랫폼을 감지하지 않고 `linux`, `unifios` 또는 `openwrt`로 지정 |

제거: `curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sudo sh -s -- --uninstall`. 데이터 디렉터리는 남겨 둡니다.

### UniFi OS

UniFi OS 게이트웨이(예: UCG Fiber, UniFi OS 5.x)에서는 SSH로 root로 접속해 같은 스크립트를 실행합니다.

```bash
curl -fsSL https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sh
```

스크립트가 UniFi OS를 감지해 모든 파일을 펌웨어 업데이트 후에도 남는 `/data/hy2scale` 아래에 설치합니다.

```
/data/hy2scale/
├── hy2scale     # 바이너리 (hy2scale.sig 포함)
├── manage.sh    # status / update / uninstall
├── env          # 선택: 서비스 환경 변수
├── units/       # systemd 유닛, /etc/systemd/system에 복사
└── data/        # 데이터 디렉터리
```

- `hy2scale.service`는 `hy2scale --data /data/hy2scale/data`를 실행합니다. 게이트웨이 자체 서비스가 우선입니다: `GOMEMLIMIT=200MiB`, `MemoryHigh=400M`, `MemoryMax=600M` (hy2scale만 종료하고 다시 시작), `OOMScoreAdjust=-500`.
- `hy2scale-ensure.timer`는 부팅 2분 뒤, 이후 매시간 실행됩니다. 펌웨어 업데이트 뒤 유닛을 복구하고, 서비스가 실행 중이 아니면 시작합니다.
- 환경 변수(예: `HY2SCALE_CHILD_PARENTS=eth0.131`)는 `/data/hy2scale/env`에 한 줄에 하나씩 `NAME=value`로 적고 `systemctl restart hy2scale`을 실행합니다. 업데이트해도 이 파일은 유지됩니다.
- 웹 UI는 게이트웨이의 LAN 주소에 있습니다: `https://<LAN 주소>:5565/scale/`.
- 다른 노드가 이 노드에 연결하려면 UniFi Network의 방화벽 정책으로 UDP 5565를 허용해야 합니다. UniFi 자체 VPN이 켜져 있으면 UDP 500 / 4500을 쓰므로 hy2scale의 IKEv2와 L2TP는 꺼 두세요.

| 명령 | 기능 |
|---|---|
| `/data/hy2scale/manage.sh status` | 버전(앱 내 업그레이드 버전 포함), 서비스와 타이머 상태 |
| `/data/hy2scale/manage.sh update [vX.Y.Z]` | 설치 스크립트를 다시 실행. 기본은 최신 릴리스 |
| `/data/hy2scale/manage.sh uninstall` | 서비스와 바이너리를 제거. 데이터는 `/data/hy2scale/data`에 남음 |
| `/data/hy2scale/manage.sh uninstall --purge` | `/data/hy2scale`까지 삭제 |

인터페이스는 게이트웨이의 네트워크 설정을 따릅니다. [인터페이스](Interfaces-ko#unifi-os)를 참고하세요.

### OpenWrt

OpenWrt 21.02 이상과 이를 기반으로 한 펌웨어(ImmortalWrt, iStoreOS 등)에서 root로 실행합니다.

```bash
wget -qO- https://raw.githubusercontent.com/FrankoonG/hy2scale/main/install.sh | sh
```

시스템 패키지 관리자(opkg, OpenWrt 25.12부터는 apk)로 릴리스의 두 패키지를 설치하고 서비스를 시작합니다.

| 패키지 | 내용 |
|---|---|
| `hy2scale` | 바이너리, 서비스 `/etc/init.d/hy2scale`, 설정 `/etc/config/hy2scale` |
| `luci-app-hy2scale` | LuCI의 **서비스 → hy2scale** |

먼저 라우터의 아키텍처를 확인합니다. `opkg print-architecture`의 마지막 줄이나 `apk --print-arch`의 출력입니다.

- **`x86_64`:** 패키지는 각 버전의 [Releases](https://github.com/FrankoonG/hy2scale/releases)에 첨부되어 있습니다.
- **그 밖의 아키텍처:** 릴리스 빌드의 `openwrt-packages-all` 아티팩트를 사용합니다. 링크는 릴리스 노트에 있고, 내려받으려면 GitHub 로그인이 필요하며, 90일간 보관됩니다. 릴리스의 `openwrt-sha256.txt`에 모든 패키지의 체크섬이 있습니다.
- **폴더에서 설치:** 해당 아키텍처의 두 파일을 라우터의 디렉터리에 복사한 뒤, 아래 명령으로 설치하거나 `HY2SCALE_VERSION=vX.Y.Z HY2SCALE_PKG_DIR=<디렉터리>`로 스크립트를 실행합니다. 스크립트가 `openwrt-sha256.txt`로 파일을 검증합니다.

```bash
opkg update && opkg install ./hy2scale_*.ipk ./luci-app-hy2scale_*.ipk                     # opkg
apk update && apk add --allow-untrusted ./hy2scale-*.apk ./luci-app-hy2scale-*.apk          # apk
```

설치 후 **서비스 → hy2scale**에서 서비스를 켜거나 `uci set hy2scale.main.enabled=1; uci commit hy2scale; /etc/init.d/hy2scale start`를 실행합니다.

**서비스 → hy2scale** 페이지에는 다음이 있습니다.

- 상태: 버전, 메모리, 가동 시간, iptables와 TUN 사용 가능 여부
- 시작 / 중지 / 재시작, **웹 UI 열기**, **로그인 초기화**(웹 UI 로그인을 `admin` / `admin`으로 되돌림)
- 아래 표의 설정
- 노드가 수신 중인 포트와 **WAN에서 허용**
- 로그(`logread -e hy2scale`로도 확인 가능)

| 옵션 | 기본값 | 설명 |
|---|---|---|
| `enabled` | `0` | 서비스 실행(설치 스크립트가 `1`로 설정) |
| `data_dir` | `/etc/hy2scale` | 데이터 디렉터리 |
| `ui_port` | | 웹 UI 포트, **설정 → Web**보다 우선 |
| `base_path` | | 웹 UI 기본 경로, **설정 → Web**보다 우선 |
| `mem_limit` | | 메모리 소프트 상한(MiB, `GOMEMLIMIT`) |
| `wan_ui` | `0` | WAN에서 웹 UI 포트 허용 |
| `wan_port` | | WAN에서 허용할 포트, 예: `5565/udp`, `20000-20100/udp`, `8443/tcp`, `1194/any` |

- **방화벽:**
  - LAN 영역은 기본적으로 모두 허용합니다.
  - 인터넷의 노드와 클라이언트가 접속하려면 그 포트를 `wan_port`에 추가합니다(예: Hysteria 2 서버의 UDP 포트). 서비스가 항목마다 `hy2scale …` 이름의 방화벽 규칙을 유지합니다.
  - 원격 액세스 포트는 방문자만 허용하는 임시 규칙을 따로 만듭니다.
- **의존성:** `kmod-tun`, `iptables-nft`와 시스템 캡처, 포트 호핑에 필요한 iptables 모듈(TPROXY, connmark, ipset, nat)이 함께 설치됩니다.
- **데이터와 sysupgrade:** `/etc/hy2scale`의 설정, 노드 ID, 인증서는 sysupgrade 후에도 유지되며, 감사 로그와 기록은 유지되지 않습니다.
- **자원:**
  - 바이너리는 약 30MB입니다. 노드는 유휴 시 약 25MB의 메모리를 쓰며, 피어와 트래픽이 있으면 더 씁니다. 메모리가 256MB 이하인 장치는 `mem_limit` 설정을 권장합니다.
  - **설정 → 업그레이드**는 새 바이너리를 `<data_dir>/bin/`에 저장하므로 플래시를 약 30MB 더 사용합니다.
- **업그레이드와 제거:**
  - 스크립트를 다시 실행하거나 새 패키지를 설치하면 업그레이드됩니다.
  - 제거: `opkg remove luci-app-hy2scale hy2scale` 또는 `apk del luci-app-hy2scale hy2scale`. 데이터 디렉터리는 유지됩니다.

### iKuai v4

[Releases](https://github.com/FrankoonG/hy2scale/releases)에서 `.ipkg`를 받아 앱 스토어로 설치합니다. [iKuai v4 설치](iKuai-v4-Installation-ko)와 [라우터 시스템](Router-Systems-ko)을 참고하세요.

## 첫 로그인

`https://<호스트>:5565/scale/`을 엽니다. 웹 UI는 항상 HTTPS로 제공되며, 같은 포트로 들어온 평문 HTTP 요청은 HTTPS로 리디렉션됩니다. **설정 → 웹**에서 인증서를 선택하기 전에는 노드의 자체 서명 `default` 인증서를 쓰므로 브라우저에 인증서 경고가 표시됩니다.

기본 계정: **admin** / **admin**. 처음 로그인하면 다른 작업보다 먼저 비밀번호 변경을 요구합니다(이후에는 **설정 → 계정**에서 변경).

## Docker Compose

호스트 네트워크:

```yaml
services:
  hy2scale:
    image: frankoong/hy2scale:latest
    container_name: hy2scale
    restart: unless-stopped
    network_mode: host
    privileged: true
    volumes:
      - hy2scale-data:/data

volumes:
  hy2scale-data:
```

브리지 모드:

```yaml
services:
  hy2scale:
    image: frankoong/hy2scale:latest
    container_name: hy2scale
    restart: unless-stopped
    ports:
      - "5565:5565/tcp"
      - "5565:5565/udp"
      - "500:500/udp"
      - "4500:4500/udp"
      - "1194:1194/udp"
      - "51820:51820/udp"
    volumes:
      - hy2scale-data:/data

volumes:
  hy2scale-data:
```

재시작 정책(`always` 또는 `unless-stopped`)을 유지하세요. **설정 → 유지 관리 → 재시작**과 업그레이드는 프로세스를 종료하고 재시작 정책으로 다시 올라옵니다.

## 포트

| 포트 | 프로토콜 | 서비스 |
|------|----------|--------|
| 5565 | TCP | 웹 UI 및 API (HTTPS) |
| 5565 | UDP | Hysteria 2 서버 (메시 피어, Hysteria 2 사용자) |
| 500, 4500 | UDP | IKEv2/IPsec 및 L2TP/IPsec |
| 1194 | UDP 및/또는 TCP | OpenVPN (**전송 프로토콜**: UDP, TCP 또는 UDP + TCP) |
| 51820 | UDP | WireGuard |
| 1080 | TCP | SOCKS5 |
| 8080 | TCP | HTTP 프록시 |
| 8388 | TCP + UDP | Shadowsocks |
| 443 | TCP | Trojan (UDP는 TLS 스트림 안에서 전달) |

모든 수신 주소는 변경할 수 있으며, 위 값은 UI가 제시하는 기본값입니다. 켜 둔 서비스만 수신합니다.

- IKEv2와 L2TP/IPsec은 UDP 500 + 4500을 공유하며 동시에 실행할 수 있습니다. L2TP는 IPsec 안에서 동작하므로 UDP 1701은 쓰지 않습니다.
- Hysteria 2 수신 주소에 포트 범위를 쓰면(예: `0.0.0.0:5565,20000-30000`) 포트 호핑이 켜집니다. 추가 포트는 iptables로 첫 번째 포트에 리디렉션됩니다. 브리지 모드에서는 범위도 매핑하고(`-p 20000-30000:20000-30000/udp`) `--cap-add NET_ADMIN`을 추가하세요. iptables가 없으면 첫 번째 포트만 연결됩니다.
- `--network host`에서는 매핑 없이 모든 포트를 쓸 수 있습니다. Trojan 기본 포트 443은 같은 호스트의 웹 서버와 충돌하므로 필요하면 다른 포트를 고르세요.

## 네트워크 모드 비교

| 기능 | `--network host` + `NET_ADMIN` | 브리지 (포트 매핑) |
|---|---|---|
| 메시 릴레이, 웹 UI | ✅ | ✅ |
| SOCKS5, HTTP, Shadowsocks, Trojan | ✅ | ✅ |
| WireGuard, L2TP/IPsec, IKEv2, OpenVPN | ✅ | ✅ |
| 규칙 (프록시 / VPN 사용자) | ✅ | ✅ |
| 시스템 가로채기 (이 노드의 트래픽, 전달 트래픽) | ✅ | ❌ |
| 하위 인터페이스 | ✅ | ❌ |
| 포트 호핑 | ✅ | `NET_ADMIN` 필요 |

프로세스에 `NET_ADMIN`이 없으면 위 표에서 이 권한이 필요한 기능만 사용할 수 없으며, 각 기능은 회색으로 표시된 곳에 이유를 보여 줍니다.

## 환경 변수

| 변수 | 기본값 | 설명 |
|------|--------|------|
| `DEBUG` | 꺼짐 | `true` / `1` / `yes`: 상세 로그 (권한·iptables 감지, 출구 다이얼, 시스템 가로채기) |
| `HY2SCALE_MAX_NESTED_DEPTH` | 없음 | 중첩 발견 깊이 제한을 덮어씀 (1–10) |
| `HY2SCALE_CHILD_PARENTS` | 없음 | 하위 인터페이스의 부모로도 쓸 수 있는 인터페이스 목록, 쉼표 구분 (예: LXC 컨테이너의 veth 업링크) |
| `LOCAL_EXIT_GATEWAY` | 자동 | Docker 안에서 출구가 이 호스트로 다이얼할 때 호스트 IP 대신 쓰는 주소 (기본: 해석되면 `host.docker.internal`) |
| `HY2SCALE_PPROF` | 없음 | 이 주소에 Go pprof 리스너를 엽니다. 예: `127.0.0.1:6060` (진단용) |

그 밖의 설정은 모두 웹 UI에서 하며 `config.yaml`에 저장됩니다.

**시간대.** 사용자 트래픽의 일 / 주 / 월 단위 초기화는 노드 현지 시간 00:00에 실행됩니다. 이미지에 시간대 데이터베이스가 없어 `TZ=<시간대>`는 효과가 없습니다. 대신 호스트의 시간대 파일을 마운트하세요: `-v /etc/localtime:/etc/localtime:ro` (`TZ`는 설정하지 않음). 그렇지 않으면 컨테이너는 UTC를 씁니다.

## 데이터 디렉터리

모든 상태는 데이터 디렉터리(Docker에서는 `/data`)에 저장됩니다.

```
/data/
├── node-id          # 노드 이름 (첫 시작 시 생성)
├── config.yaml      # 설정 (원자적 쓰기)
├── history.json     # 피어별 지연 / 트래픽 이력 (60일)
├── tls/             # 인증서 저장소: <id>.crt, <id>.key, <id>.name
├── vpn/             # 선택한 CA로 서명한 IKEv2 / OpenVPN 서버 인증서
├── ifaces/          # 하위 인터페이스 상태 (DHCP 임대)
├── geoip/           # GeoIP 데이터베이스 (.mmdb)
├── logs/            # 저장된 로그 (설정 → 저장소에서 켠 경우)
├── audit/           # 감사 기록 (설정 → 저장소에서 켠 경우)
└── bin/             # 앱 내 업그레이드로 설치한 바이너리와 서명
```

- 첫 시작 시 자체 서명 인증서 `default`가 생성되며, Hysteria 2 서버와 웹 UI가 이를 사용합니다.
- 로그와 감사는 기본적으로 꺼져 있습니다. `docker logs` 출력에는 영향이 없습니다. [감사 및 로그](Audit-and-Logs-ko)를 참고하세요.
- 백업(**설정 → 유지 관리 → 백업 및 복원**)에는 `bin/`, `geoip/`, `logs/`, `audit/`를 제외한 모든 것이 들어가며, 복원할 때도 이 디렉터리는 건너뜁니다.

## 명령줄 플래그

| 플래그 | 기본값 | 설명 |
|------|---------|-------------|
| `-data` | `./hy2scale` | 데이터 디렉터리 (Docker 이미지는 `--data /data`를 전달) |
| `-api` | `0.0.0.0:5565` | 웹 UI / API 수신 주소, **설정 → 웹**보다 우선 |
| `-base-path` | `/scale` | URL 기본 경로, **설정 → 웹**보다 우선 |
| `-version` | | 버전을 출력하고 종료 |

## 업그레이드

### Docker

새 이미지를 받고 같은 옵션으로 컨테이너를 다시 만듭니다.

```bash
docker pull frankoong/hy2scale:latest
docker stop hy2scale && docker rm hy2scale
# 같은 docker run 명령으로 다시 실행
```

**설정 → 업그레이드**에서 제자리 업그레이드도 할 수 있습니다(**온라인 업데이트**로 GitHub Releases에서 받거나 **패키지 업로드 (.tar.gz)**).

- 새 바이너리는 `/data/bin/`에 저장되어 컨테이너를 다시 만들어도 유지됩니다. 시작할 때 이미지보다 새 버전이면 이미지의 바이너리가 실행을 넘겨주고, 이미지가 같은 버전이거나 더 새로워지면 저장된 바이너리는 삭제됩니다.
- 저장된 바이너리가 세 번 연속 비정상 종료(크래시)하면 버리고 이미지 버전으로 실행합니다. 정상 중지나 재시작은 세지 않습니다. 그 전에 설정을 `config.yaml.rollback-<버전>`으로 복사합니다. 이전 버전은 설정을 자기 형식으로 다시 쓰기 때문입니다. 로그와 개요에서 이 사본을 알려 주며, 복원하거나 삭제하는 것은 직접 해야 합니다.
- 릴리스는 서명되어 있습니다. 공식 빌드를 실행하는 노드는 서명이 없거나 잘못된 패키지를 설치하기 전에 경고합니다(빌드 출처는 **설정 → 정보**에 표시).
- 원격 노드는 [노드](Nodes-ko) 페이지의 **원격 관리** 대화상자에서 업그레이드할 수 있습니다.

설정과 데이터는 볼륨에 그대로 남습니다.

### 네이티브

설치 스크립트를 다시 실행합니다(필요하면 `HY2SCALE_VERSION` 지정). UniFi OS에서는 `/data/hy2scale/manage.sh update`도 됩니다.

**설정 → 업그레이드**는 systemd 서비스에서도 동작합니다. 새 바이너리는 데이터 디렉터리의 `bin/`에 저장되고, Docker와 마찬가지로 재시작할 때 실행을 넘겨받습니다. 설치된 바이너리가 같거나 더 새 버전이 되면 저장된 바이너리는 다음 시작 때 삭제됩니다.

## 소스에서 빌드

BuildKit을 지원하는 Docker가 필요합니다. Dockerfile은 Node 20으로 프런트엔드를, Go 1.27(`golang:1.27-alpine`)로 바이너리를 빌드합니다.

```bash
git clone https://github.com/FrankoonG/hy2scale.git
cd hy2scale
docker build -t hy2scale .
```

이미지 구성:

- 웹 UI와 사용자 공간 VPN 서버(veepin, MIT, 소스 포함)가 내장된 정적 링크 `hy2scale` 바이너리
- iptables(nft)와 iptables-legacy 1.8.3, ipset, iproute2, conntrack-tools: 시스템 가로채기와 포트 호핑에만 사용
- iKuai 호스트용 iptables 번들
- Alpine 3.19 기반

`--build-arg BIN=release`를 주면 소스 빌드 대신 `release/`의 서명된 릴리스 바이너리를 넣습니다.
