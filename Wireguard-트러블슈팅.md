<h2>트러블슈팅</h2>
<h3>1. WireGuard 관련</h3>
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

<h3>2. SSH 관련</h3>

오류 | 원인 | 해결
-- | -- | --
Authentication that can continue: publickey | 비밀번호 인증 비활성화 | PasswordAuthentication yes 설정
sshd.service not found | Ubuntu 서비스명 차이 | sudo systemctl restart ssh 사용
sshd_config 변경 미반영 | /etc/ssh/sshd_config.d/ 하위 파일이 덮어씀 | sshd_config.d/*.conf 파일도 함께 수정
외부에서 192.168.x.x 접속 불가 | LAN 내부 IP로 직접 접근 시도 | Bastion(10.0.0.1) 경유 또는 ssh -J 사용


<!-- notionvc: ee8b8638-597a-4a62-b822-4880619c80b0 -->

### 3. 연결 테스트 순서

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