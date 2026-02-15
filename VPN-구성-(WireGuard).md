<h2>VPN 구성 (WireGuard)</h2>
<h3>1. WireGuard 선택 근거</h3>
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

<h3>2. 서버 설정 (라즈베리파이 #1)</h3>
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
<h3>3. 클라이언트 설정</h3>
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

<h3>4. 포트포워딩 (이중 NAT)</h3>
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

<h3>5. 키 관리</h3>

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