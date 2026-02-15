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

<h2>3. DDNS 구성</h2>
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

### 참고 링크

[WireGuard로 멋진 VPN 서버 구축하기](https://tech.devsisters.com/posts/wireguard-vpn-1/)