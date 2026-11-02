🌐 [English](Home) | [中文](Home-zh) | **한국어**

# HY2 SCALE

Hysteria 2 QUIC 터널 기반의 메시 릴레이 네트워크, 웹 UI에서 관리됩니다.

노드는 QUIC를 통해 서로 직접 연결합니다. 각 노드는 릴레이, 출구, 프록시 / VPN 서버 (SOCKS5, HTTP, Shadowsocks, Trojan, L2TP, IKEv2, OpenVPN, WireGuard) 역할을 동시에 수행할 수 있습니다. 모든 설정은 브라우저에서 이뤄지며 조정 서버가 필요 없습니다.

| | |
|---|---|
| Docker Hub | `frankoong/hy2scale:latest` |
| 현재 버전 | 1.4.1 |

## 빠른 시작

풀 모드 (호스트 네트워크 — 호스트 자체 트래픽의 투명 캡처를 포함한 모든 기능):

```bash
docker run -d --name hy2scale \
  --network host --privileged \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

브리지 모드 (VPN + 프록시, 정책 세트가 이 사용자들에게도 적용됨, 추가 권한 불필요):

```bash
docker run -d --name hy2scale \
  -p 5565:5565/tcp -p 5565:5565/udp \
  -p 500:500/udp -p 4500:4500/udp -p 1194:1194/udp -p 51820:51820/udp \
  -v hy2scale-data:/data \
  --restart unless-stopped \
  frankoong/hy2scale:latest
```

`https://<호스트>:5565/scale/` 접속 (기본은 자체 서명 인증서) — 기본 로그인 `admin` / `admin`. 최초 로그인 시 새 비밀번호를 설정해야 합니다 (설정 → 계정).

다른 배포 방식은 [설치](Installation-ko)를 참고하세요.

## 스크린샷

싱가포르의 홈 노드(`sg-home`)를 중심으로 도쿄, 오사카, 서울, 홍콩, 로스앤젤레스, 프랑크푸르트, 암스테르담, 토론토, 런던에 피어가 있습니다.

![개요](images/overview.png)

![노드 — 토폴로지](images/nodes-graph.png)

![노드 — 지도](images/nodes-map.png)

## 페이지

- [설치](Installation-ko) — Docker 배포, compose, 포트, 환경 변수
- [개요](Overview-ko) — 로그인 후의 대시보드
- [노드](Nodes-ko) — 메시 네트워킹, 토폴로지 / 리스트 / 지도 뷰, 중첩 탐색, 다중 주소 피어, 홀 펀칭
- [인터페이스](Interfaces-ko) — 네트워크 인터페이스, 서브 인터페이스, 인터페이스별 출구와 공인 IP
- [규칙](Rules-ko) — 조건 세트와 정책 세트, 도메인 스니핑, 투명 캡처
- [사용자](Users-ko) — 사용자, 사용자별 출구, 트래픽 제한과 초기화, 속도 제한, 노드 접근
- [프록시](Proxies-ko) — Hysteria 2, SOCKS5, HTTP, Shadowsocks, Trojan, L2TP, IKEv2, OpenVPN
- [엔드포인트](Endpoints-ko) — WireGuard
- [TLS](TLS-ko) — 인증서와 인증 기관
- [도구](Tools-ko) — Ping, 경로 추적, 처리량, 터미널
- [감사와 로그](Audit-and-Logs-ko) — 연결 감사와 시스템 로그
- [설정](Settings-ko) — 네트워크, DNS, 저장소, GeoIP, 계정, 업그레이드, 백업
- [라우터 시스템](Router-Systems-ko) — 라우터 시스템에서의 실행
- [iKuai v4 설치](iKuai-v4-Installation-ko) — iKuai 펌웨어에서의 `.ipkg` 설치
- [API 레퍼런스](API-Reference-ko) — REST 엔드포인트

## 프로토콜

| 프로토콜 | 인증 | 클라이언트 |
|----------|------|--------|
| Hysteria 2 | 공유 또는 사용자별 | Hysteria 2 클라이언트 |
| SOCKS5 | 사용자명/비밀번호 (RFC 1929) | 모든 SOCKS5 클라이언트 |
| HTTP / HTTPS 프록시 | Basic auth | 모든 HTTP 프록시 클라이언트 |
| Shadowsocks | 사용자별 AEAD 키 | SS 클라이언트 |
| Trojan | TLS 위의 사용자별 비밀번호 | Trojan 클라이언트 |
| L2TP/IPsec | MSCHAPv2 | OS 내장 VPN |
| IKEv2/IPsec | EAP-MSCHAPv2 또는 PSK | OS 내장 VPN |
| OpenVPN | 사용자명/비밀번호 | OpenVPN 클라이언트 (`.ovpn` 프로필) |
| WireGuard | 피어별 공개키 | WireGuard / QR 코드 가져오기 |

L2TP, IKEv2, OpenVPN 및 여섯 가지 애플리케이션 계층 프록시는 하나의 사용자 데이터베이스를 공유합니다. WireGuard는 자체 피어별 키 저장소를 사용합니다. 사용자별 `exit_via` 경로는 첫 번째 그룹의 모든 프로토콜에 적용됩니다.

VPN 서버 (L2TP, IKEv2, OpenVPN, WireGuard)는 완전히 유저스페이스에서 실행됩니다: `--network host`, 권한 (capabilities), 장치, 커널 모듈이 모두 필요 없습니다.
