<h2>1. Bastion Host 아키텍처</h2>
<h3>1-1. 설계 원칙</h3>
<p>내부 서버에 WireGuard를 개별 설치하지 않고, 라즈베리파이 #1이 <strong>Bastion Host(배스천 호스트)</strong> 역할을 수행하여 SSH 연결을 중계한다.</p>

홈랩 구성 | 실무 대응
-- | --
WireGuard 터널 | VPN (WireGuard / IPSec)
라즈베리파이 #1 | Bastion Host
라즈베리파이 #2 | Private Subnet 내부 서버
이중 NAT | VPC / Private Network


<!-- notionvc: 122097a5-e0e4-4b28-9234-d4a842b7da2e -->

### 1-2. 접속 방법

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

<h2>2. 보안 구성</h2>
<h3>2-1. 보안 아키텍처</h3>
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
<h3>2-2. SSH 보안 설정</h3>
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
<h3>2-3. 보안 레이어 요약</h3>

레이어 | 보호 수단 | 차단 대상
-- | -- | --
네트워크 | WireGuard 암호화 터널 | 패킷 스니핑, 중간자 공격
인증 (VPN) | 공개키/비밀키 쌍 | 비인가 VPN 접속
인증 (SSH) | SSH 키 인증 | 무차별 대입 공격
아키텍처 | Bastion Host 단일 진입점 | 내부 서버 직접 노출
포트 | UDP 51820 하나만 노출 | 포트 스캔 공격 최소화


<hr>
<!-- notionvc: f43a38ae-2c2c-4b44-afb7-a6ffed2fb190 -->

<h2>3. 동작 원리</h2>
<h3>3-1. WireGuard 터널</h3>
<p>VPN 연결 시 클라이언트와 서버 사이에 암호화된 가상 터널이 생성된다.</p>
<pre><code>물리 경로:  클라이언트 → 인터넷 → Gateway(:51820) → AP(:51820) → Pi(:51820)
가상 경로:  10.0.0.2 ←────────── 터널 ──────────→ 10.0.0.1
</code></pre>
<p>터널 형성 후 두 기기는 같은 네트워크(10.0.0.x)에 있는 것처럼 통신한다. 라즈베리파이 #1은 두 개의 네트워크 인터페이스를 갖게 된다.</p>

인터페이스 | IP | 용도
-- | -- | --
eth0 | 192.168.123.10 | 물리 LAN
wg0 | 10.0.0.1 | VPN 가상 인터페이스


<h3>3-2. SSH 포트포워딩이 불필요한 이유</h3>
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
<h3>3-3. Bastion 경유 SSH 동작</h3>
<pre><code>1. 클라이언트가 Bastion(10.0.0.1)에 SSH 연결
2. Bastion에서 내부 서버(192.168.123.106)로 SSH 연결
3. 두 SSH 세션이 체인으로 연결됨
4. 클라이언트는 내부 서버와 직접 통신하는 것처럼 사용
</code></pre>
<p><code>ssh -J</code> (ProxyJump) 옵션은 이 과정을 자동화한다.</p>
<hr>
<!-- notionvc: d3660a78-4917-4263-90d6-aef577544715 -->
