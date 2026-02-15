## Raspberry pi OS 설정

### 1. 이미지 다운로드

Ubuntu 공식 사이트에서 Raspberry Pi 전용 서버 이미지를 다운로드한다.

[Install Ubuntu on a Raspberry Pi | Ubuntu](https://ubuntu.com/download/raspberry-pi)

- **이미지**: `ubuntu-24.04.3-preinstalled-server-arm64+raspi.img`
- Desktop 모드가 아닌 **Server 이미지**를 선택한다 (CLI 전용, 경량)

### 2. SD 카드 플래싱

SD 카드 어댑터를 통해 PC에 연결한 뒤, **Win32 Disk Imager**를 사용하여 이미지를 SD 카드에 기록한다.

1. Win32 Disk Imager 실행
2. Image File: 다운로드한 `.img` 파일 선택
3. Device: SD 카드 드라이브 선택 (예: `D:\`)
4. **Write** 클릭하여 기록
5. 완료 후 SD 카드를 라즈베리파이에 삽입하여 부팅

> Write 시 대상 드라이브의 기존 데이터가 모두 삭제된다. 드라이브 선택에 주의한다.
> 
<img width="476" height="328" alt="image" src="https://github.com/user-attachments/assets/ee2b95d1-c681-4ed4-90ae-c57b00f928d1" />