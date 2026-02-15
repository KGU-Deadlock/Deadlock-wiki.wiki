## 0. Raspberry pi OS 설정

### 0.1 이미지 다운로드

Ubuntu 공식 사이트에서 Raspberry Pi 전용 서버 이미지를 다운로드한다.

[[Install Ubuntu on a Raspberry Pi | Ubuntu](https://ubuntu.com/download/raspberry-pi)](https://ubuntu.com/download/raspberry-pi)

- **이미지**: `ubuntu-24.04.3-preinstalled-server-arm64+raspi.img`
- Desktop 모드가 아닌 **Server 이미지**를 선택한다 (CLI 전용, 경량)

### 0.2 SD 카드 플래싱

SD 카드 어댑터를 통해 PC에 연결한 뒤, **Win32 Disk Imager**를 사용하여 이미지를 SD 카드에 기록한다.

1. Win32 Disk Imager 실행
2. Image File: 다운로드한 `.img` 파일 선택
3. Device: SD 카드 드라이브 선택 (예: `D:\`)
4. **Write** 클릭하여 기록
5. 완료 후 SD 카드를 라즈베리파이에 삽입하여 부팅

> Write 시 대상 드라이브의 기존 데이터가 모두 삭제된다. 드라이브 선택에 주의한다.
> 
<img width="476" height="328" alt="image" src="https://github.com/user-attachments/assets/ee2b95d1-c681-4ed4-90ae-c57b00f928d1" />
<h2>1. 개요</h2>
<h3>1.1 목표</h3>
<p>외부 네트워크에서 홈서버(라즈베리파이)에 안전하게 원격 접속할 수 있는 기반 인프라를 구축한다.</p>
<h3>1.2 요구사항</h3>
<ul>
<li>외부에서 SSH를 통한 터미널 원격 제어</li>
<li>최소한의 포트 노출로 보안 확보</li>
<li>이중 NAT 환경에서의 안정적인 접속</li>
<li>다수의 내부 서버를 단일 진입점으로 관리</li>
</ul>
<h3>1.3 달성 결과</h3>

항목 | 결과
-- | --
VPN 터널 구축 | WireGuard (UDP 51820)
외부 SSH 접속 | VPN 터널 경유
Bastion Host 구성 | 단일 진입점으로 내부 서버 접근
외부 노출 포트 | UDP 51820 (1개만)
SSH 포트(22) 외부 노출 | 차단됨


<hr>
<!-- notionvc: 2a73632c-ac18-4a93-a396-ed54d32fb1c2 -->
<h2>2. 서버 스펙</h2>
<p>두 라즈베리파이 모두 동일 사양이다.</p>

항목 | 사양
-- | --
모델 | Raspberry Pi 5 Model B Rev 1.1
CPU | ARM Cortex-A76, 4코어, 최대 2.4GHz
RAM | 8GB
저장장치 | 32GB SD카드
OS | Ubuntu 24.04.4 LTS (Noble Numbat)
아키텍처 | aarch64 (64-bit ARM)
커널 | 6.8.0-1047-raspi


구분 | 호스트명 | 고정 IP | WireGuard IP | 역할
-- | -- | -- | -- | --
라즈베리파이 #1 | bastion, controller | 192.168.123.10 | 10.0.0.1 | VPN 서버, Bastion Host
라즈베리파이 #2 | compute | 192.168.123.106 | 미설치 | 내부 서버 (Bastion 경유 접속)


<!-- notionvc: 4d681bcf-de30-493f-913c-b8961a65a843 -->
<hr>
<!-- notionvc: b3c09036-818f-4bd7-83a6-e999bf0d86ec -->
<h2>3. 네트워크 아키텍처</h2>
<h3>3.1 물리 네트워크 토폴로지</h3>
<pre><code>Internet
  │
  ▼
┌─────────────────────────────────┐
│  Gateway (LG U+ 공유기)          │
│  WAN: 공인 IP (유동)              │
│  LAN: 192.168.219.0/24          │
│  DDNS: yusunghomelab.ddns.net   │
│  포트포워딩: UDP 51820 → .102      │
└──────────────┬──────────────────┘
               │ 192.168.219.102
               ▼
┌─────────────────────────────────┐
│  AP (LG U+ 공유기)               │
│  WAN: 192.168.219.102           │
│  LAN: 192.168.123.0/24          │
│  포트포워딩: UDP 51820 → .10     │
└──────┬──────────────┬───────────┘
       │               │
       ▼               ▼
┌──────────────┐ ┌──────────────┐
│ Pi #1        │ │ Pi #2        │
│ Bastion Host │ │ Compute      │
│ .123.10      │ │ .123.106     │
│ WG: 10.0.0.1 │ │ WG: 없음     │
└──────────────┘ └──────────────┘
</code></pre>
<h3>3.2 이중 NAT 구조</h3>
<p>Gateway와 AP가 각각 독립된 서브넷을 운영하는 이중 NAT 환경이다. AP에 다른 장비들이 연결되어 있어 브리지 모드 전환 없이 이중 NAT를 유지한다.</p>

계층 | 장비 | 서브넷 | 역할
-- | -- | -- | --
1차 NAT | Gateway | 192.168.219.0/24 | 인터넷 ↔ 내부 네트워크
2차 NAT | AP | 192.168.123.0/24 | 내부 장비 관리

<h3>3.3 VPN 가상 네트워크</h3>
<p>WireGuard가 생성하는 가상 네트워크는 기존 물리 네트워크와 완전히 분리된다.</p>

대역 | 용도 | 비고
-- | -- | --
192.168.219.0/24 | Gateway 네트워크 | 물리
192.168.123.0/24 | AP 네트워크 | 물리
10.0.0.0/24 | WireGuard VPN 전용 | 가상


<!-- notionvc: 7f29a0d1-1b15-41c5-af86-19e4445f99e2 -->

<h3>3.4 논리적 접속 흐름</h3>
<pre><code>┌──────────────────────────────────────────────────────────┐
│  외부 클라이언트 (휴대폰/노트북)                            │
│  WireGuard IP: 10.0.0.2                                  │
└──────────────────┬───────────────────────────────────────┘
                   │
                   │ WireGuard 터널 (UDP 51820)
                   │ Endpoint: yusunghomelab.ddns.net:51820
                   │
                   ▼
┌──────────────────────────────────────────────────────────┐
│  라즈베리파이 #1 - Bastion Host                            │
│  WireGuard IP: 10.0.0.1                                  │
│  LAN IP: 192.168.123.10                                  │
│                                                          │
│  [wg0: 10.0.0.1] ←── VPN 터널 수신                        │
│  [eth0: 192.168.123.10] ──→ 내부 LAN 통신                  │
└──────────────────┬───────────────────────────────────────┘
                   │
                   │ SSH (192.168.123.x LAN 내부 통신)
                   │
                   ▼
┌──────────────────────────────────────────────────────────┐
│  라즈베리파이 #2 - Compute                                 │
│  LAN IP: 192.168.123.106                                 │
│  외부 직접 접근 불가, Bastion 경유 필수                       │
└──────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<!-- notionvc: 4dac6a00-9359-41c6-8311-c413bb286e60 -->
<h2>4. VPN 구성 (WireGuard)</h2>
<h3>4.1 WireGuard 선택 근거</h3>
<p>라즈베리파이 환경에서 OpenVPN과 비교 시 WireGuard가 모든 면에서 우위에 있다.</p>

항목 | WireGuard | OpenVPN
-- | -- | --
동작 레벨 | 커널 레벨 | 유저스페이스
코드베이스 | ~4,000줄 | ~100,000줄
Pi 5 처리량 | 2~3배 우수 | 상대적 저하
설정 복잡도 | 키 쌍 생성만 | CA + 서버/클라이언트 인증서
네트워크 전환 복구 | 즉시 | 핸드셰이크 재수행
프로토콜 | UDP만 사용 | TCP/UDP 선택 가능


<blockquote>
<p>Private Key는 절대 외부에 노출하지 않는다. 클라이언트 추가 시 기기마다 별도 키 쌍을 생성하고 <code>[Peer]</code> 섹션을 추가한다.</p>
</blockquote>
<hr>
<!-- notionvc: db915250-56e2-4da5-9731-4f7f49550868 -->

<h3>4.2 서버 설정 (라즈베리파이 #1)</h3>
<p><strong>WireGuard 설치:</strong></p>
<pre><code class="language-bash">sudo apt update
sudo apt install wireguard -y
</code></pre>
<p><strong>키 생성:</strong></p>
<pre><code class="language-bash"># 서버 키
sudo bash -c 'wg genkey | tee /etc/wireguard/server_private.key | wg pubkey &gt; /etc/wireguard/server_public.key'
sudo chmod 600 /etc/wireguard/server_private.key
# 클라이언트 키
sudo bash -c 'wg genkey | tee /etc/wireguard/client_private.key | wg pubkey &gt; /etc/wireguard/client_public.key'
</code></pre>
<p><strong>서버 설정 파일</strong> (<code>/etc/wireguard/wg0.conf</code>):</p>
<pre><code>[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = &lt;server_private.key 값&gt;

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = &lt;client_public.key 값&gt;
AllowedIPs = 10.0.0.2/32
</code></pre>
<blockquote>
<p>키 값은 따옴표 없이 그대로 입력한다.</p>
</blockquote>
<p><strong>IP 포워딩 활성화:</strong></p>
<pre><code class="language-bash">echo &quot;net.ipv4.ip_forward=1&quot; | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
</code></pre>
<p>IP 포워딩은 라즈베리파이가 라우터 역할을 수행하도록 허용하는 커널 설정이다. 비활성화 시 VPN 접속은 되지만 패킷이 다른 네트워크로 전달되지 않는다.</p>
<p><strong>서비스 등록 및 시작:</strong></p>
<pre><code class="language-bash">sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
</code></pre>
<h3>4.3 클라이언트 설정</h3>
<p>WireGuard 앱(iOS/Android/Mac/Windows)에서 아래 설정을 입력한다.</p>
<pre><code>[Interface]
Address = 10.0.0.2/24
PrivateKey = &lt;client_private.key 값&gt;
DNS = 1.1.1.1

[Peer]
PublicKey = &lt;server_public.key 값&gt;
Endpoint = yusunghomelab.ddns.net:51820
AllowedIPs = 10.0.0.0/24
PersistentKeepalive = 25
</code></pre>
<p><strong>AllowedIPs 설정 의도:</strong></p>

설정 | 동작 | 적합한 용도
-- | -- | --
0.0.0.0/0 | 모든 트래픽 VPN 경유 | 전체 트래픽 암호화
10.0.0.0/24 | VPN 대역만 터널링 | SSH 접속 전용 (본 설정)


<p>SSH 접속만이 목적이므로 VPN 대역만 터널링하고, AP 네트워크(<code>192.168.123.0/24</code>)는 VPN에 노출하지 않는다.</p>
<!-- notionvc: ce6eb198-fac3-4978-bf42-ce65529a4a31 -->

<h3>4.4 포트포워딩 (이중 NAT)</h3>
<p>이중 NAT 환경이므로 Gateway와 AP 모두에서 포트포워딩을 설정해야 한다.</p>
<p><strong>Gateway (192.168.219.1):</strong></p>

항목 | 값
-- | --
프로토콜 | UDP
외부 포트 | 51820
내부 IP | 192.168.219.102
내부 포트 | 51820


<blockquote>
<p>Private Key는 절대 외부에 노출하지 않는다. 클라이언트 추가 시 기기마다 별도 키 쌍을 생성하고 <code>[Peer]</code> 섹션을 추가한다.</p>
</blockquote>
<!-- notionvc: 88eaf0fb-bea9-4540-9e81-75ab11f17694 -->

<h3>4.5 키 관리</h3>

키 | 저장 위치 | 사용처
-- | -- | --
server_private.key | Pi #1 /etc/wireguard/ | wg0.conf PrivateKey
server_public.key | Pi #1 /etc/wireguard/ | 클라이언트 설정 PublicKey
client_private.key | 클라이언트 기기에 복사 | 클라이언트 설정 PrivateKey
client_public.key | Pi #1 /etc/wireguard/ | wg0.conf [Peer] PublicKey


<blockquote>
<p>Private Key는 절대 외부에 노출하지 않는다. 클라이언트 추가 시 기기마다 별도 키 쌍을 생성하고 <code>[Peer]</code> 섹션을 추가한다.</p>
</blockquote>
<!-- notionvc: b274a7df-fcf7-4310-938b-7c9ab784c642 -->

<h2>5. Bastion Host 아키텍처</h2>
<h3>5.1 설계 원칙</h3>
<p>내부 서버에 WireGuard를 개별 설치하지 않고, 라즈베리파이 #1이 <strong>Bastion Host(배스천 호스트)</strong> 역할을 수행하여 SSH 연결을 중계한다.</p>

홈랩 구성 | 실무 대응
-- | --
WireGuard 터널 | VPN (WireGuard / IPSec)
라즈베리파이 #1 | Bastion Host
라즈베리파이 #2 | Private Subnet 내부 서버
이중 NAT | VPC / Private Network


<!-- notionvc: 122097a5-e0e4-4b28-9234-d4a842b7da2e -->

### 5.2 접속 방법

**Mac/Linux 터미널 (ProxyJump):**

```bash
ssh -J ubuntu@10.0.0.1 ubuntu@192.168.123.106
```

**SSH Config 설정** (`~/.ssh/config`):

```
Host bastion
    HostName 10.0.0.1
    User ubuntu

Host compute
    HostName 192.168.123.106
    User ubuntu
    ProxyJump bastion
```

설정 후 한 줄로 접속:

```bash
ssh compute
```

**Termius (무료 플랜):**

Termius 무료 플랜에서는 Chain(Jump Host) 기능이 제한된다. 대안으로 2단계 수동 접속을 사용한다.

1. Termius에서 `bastion` (10.0.0.1) 접속
2. 터미널에서 `ssh ubuntu@192.168.123.106` 입력

---

<h2>6. 보안 구성</h2>
<h3>6.1 보안 아키텍처</h3>
<pre><code>┌─ 외부 공격 표면 ─────────────────────────┐
│                                       │
│  노출 포트: UDP 51820 (WireGuard) ── 1개 │
│  SSH 포트(22): 외부 미노출                │
│  인증: WireGuard 키 없으면 접속 불가        │
│                                       │
├─ VPN 내부 ─────────────────────────────┤
│                                       │
│  Bastion(10.0.0.1)만 VPN에서 접근 가능    │
│  내부 서버: VPN에도 직접 노출 안 됨          │
│  Bastion SSH 경유 필수                  │
│                                       │
└───────────────────────────────────────┘
</code></pre>
<h3>6.2 SSH 보안 설정</h3>
<p><strong>라즈베리파이 #1 (Bastion Host)</strong> — <code>/etc/ssh/sshd_config</code>:</p>
<pre><code>ListenAddress 10.0.0.1
PasswordAuthentication no
PermitRootLogin no
</code></pre>
<ul>
<li><code>ListenAddress 10.0.0.1</code>: WireGuard 터널을 통해서만 SSH 허용</li>
<li><code>PasswordAuthentication no</code>: SSH 키 인증만 허용</li>
<li><code>PermitRootLogin no</code>: root 직접 로그인 차단</li>
</ul>
<p><strong>라즈베리파이 #2 (Compute)</strong> — <code>/etc/ssh/sshd_config</code>:</p>
<pre><code>ListenAddress 192.168.123.106
</code></pre>
<p>LAN 내부에서만 SSH를 수신하여 외부 직접 접근을 원천 차단한다.</p>
<h3>6.3 보안 레이어 요약</h3>

레이어 | 보호 수단 | 차단 대상
-- | -- | --
네트워크 | WireGuard 암호화 터널 | 패킷 스니핑, 중간자 공격
인증 (VPN) | 공개키/비밀키 쌍 | 비인가 VPN 접속
인증 (SSH) | SSH 키 인증 | 무차별 대입 공격
아키텍처 | Bastion Host 단일 진입점 | 내부 서버 직접 노출
포트 | UDP 51820 하나만 노출 | 포트 스캔 공격 최소화


<hr>
<!-- notionvc: f43a38ae-2c2c-4b44-afb7-a6ffed2fb190 -->

<h2>7. 동작 원리</h2>
<h3>7.1 WireGuard 터널</h3>
<p>VPN 연결 시 클라이언트와 서버 사이에 암호화된 가상 터널이 생성된다.</p>
<pre><code>물리 경로:  클라이언트 → 인터넷 → Gateway(:51820) → AP(:51820) → Pi(:51820)
가상 경로:  10.0.0.2 ←────────── 터널 ──────────→ 10.0.0.1
</code></pre>
<p>터널 형성 후 두 기기는 같은 네트워크(10.0.0.x)에 있는 것처럼 통신한다. 라즈베리파이 #1은 두 개의 네트워크 인터페이스를 갖게 된다.</p>

인터페이스 | IP | 용도
-- | -- | --
eth0 | 192.168.123.10 | 물리 LAN
wg0 | 10.0.0.1 | VPN 가상 인터페이스


<h3>7.2 SSH 포트포워딩이 불필요한 이유</h3>
<p>SSH 패킷이 WireGuard 터널(UDP 51820) 안에 캡슐화되어 전달된다.</p>
<pre><code>┌─────────────────────────────────────┐
│  UDP 51820 패킷 (WireGuard)          │
│  ┌─────────────────────────────┐    │
│  │  암호화된 페이로드              │    │
│  │  ┌─────────────────────┐    │    │
│  │  │  SSH 패킷 (포트 22)   │    │    │
│  │  └─────────────────────┘    │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
</code></pre>
<p>Gateway와 AP 입장에서는 UDP 51820 트래픽만 보이며, 내부에 SSH가 포함되어 있는지 식별할 수 없다. 따라서 51820 포트 하나로 SSH, HTTP 등 모든 프로토콜을 터널링할 수 있다.</p>
<h3>7.3 Bastion 경유 SSH 동작</h3>
<pre><code>1. 클라이언트가 Bastion(10.0.0.1)에 SSH 연결
2. Bastion에서 내부 서버(192.168.123.106)로 SSH 연결
3. 두 SSH 세션이 체인으로 연결됨
4. 클라이언트는 내부 서버와 직접 통신하는 것처럼 사용
</code></pre>
<p><code>ssh -J</code> (ProxyJump) 옵션은 이 과정을 자동화한다.</p>
<hr>
<!-- notionvc: d3660a78-4917-4263-90d6-aef577544715 -->

<h2>8. DDNS 구성</h2>
<p>LG U+는 유동 공인 IP를 사용하므로 DDNS를 설정하여 도메인으로 접속한다.</p>

항목 | 값
-- | --
DDNS 도메인 | yusunghomelab.ddns.net
설정 위치 | Gateway (LG U+ 공유기)
용도 | WireGuard Endpoint


<p><strong>공인 IP 확인:</strong></p>
<pre><code class="language-bash">curl ifconfig.me
</code></pre>
<hr>
<!-- notionvc: b7d31dd5-7afe-489b-a0fc-9b6534d69fca -->

---

<h2>9. 트러블슈팅</h2>
<h3>9.1 WireGuard 관련</h3>
<p><strong>상태 확인:</strong></p>
<pre><code class="language-bash">sudo systemctl status wg-quick@wg0
sudo journalctl -xeu wg-quick@wg0.service --no-pager
sudo wg show
</code></pre>
<p><strong>자주 발생하는 오류:</strong></p>

오류 | 원인 | 해결
-- | -- | --
Key is not the correct length or format | 키 값 대신 플레이스홀더 텍스트 입력 | 실제 키 값으로 교체
Permission denied | sudo 없이 키 생성 | sudo bash -c '...'으로 실행
AllowedIPs에 키 값 입력 | 설정 항목 혼동 | PublicKey / AllowedIPs 위치 확인


<!-- notionvc: 815bcef1-5672-4185-b8f3-3f71885003bf -->

<h3>9.2 SSH 관련</h3>

오류 | 원인 | 해결
-- | -- | --
Authentication that can continue: publickey | 비밀번호 인증 비활성화 | PasswordAuthentication yes 설정
sshd.service not found | Ubuntu 서비스명 차이 | sudo systemctl restart ssh 사용
sshd_config 변경 미반영 | /etc/ssh/sshd_config.d/ 하위 파일이 덮어씀 | sshd_config.d/*.conf 파일도 함께 수정
외부에서 192.168.x.x 접속 불가 | LAN 내부 IP로 직접 접근 시도 | Bastion(10.0.0.1) 경유 또는 ssh -J 사용


<!-- notionvc: ee8b8638-597a-4a62-b822-4880619c80b0 -->

### 9.3 연결 테스트 순서

```bash
# 1. WireGuard 연결 상태
sudo wg show

# 2. VPN 터널 통신
ping -c 2 10.0.0.1

# 3. Bastion SSH 접속
ssh ubuntu@10.0.0.1

# 4. Bastion → 내부 서버
ssh ubuntu@192.168.123.106

# 5. ProxyJump 접속
ssh -J ubuntu@10.0.0.1 ubuntu@192.168.123.106
```

---

## 부록: 명령어 요약

### 서버 관리

```bash
# WireGuard 상태
sudo wg show
sudo systemctl status wg-quick@wg0

# WireGuard 재시작
sudo systemctl restart wg-quick@wg0

# 서버 종료
sudo shutdown -h now

# 스펙 확인
lscpu && free -h && df -h && cat /proc/device-tree/model
```

### 원격 접속

```bash
# Bastion 직접 접속
ssh ubuntu@10.0.0.1

# 내부 서버 ProxyJump 접속
ssh -J ubuntu@10.0.0.1 ubuntu@192.168.123.106

# SSH Config 설정 시
ssh compute
```

---

### 참고 링크

[WireGuard로 멋진 VPN 서버 구축하기](https://tech.devsisters.com/posts/wireguard-vpn-1/)