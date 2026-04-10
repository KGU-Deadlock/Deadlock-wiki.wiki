## 🔗 4. 브릿지 / 외부 연동 구조

### 4-1 Web ↔ Native 구조

모바일 앱은 WebView로 웹 앱을 래핑한다. 네이티브 기능(마이크, 로그인 상태)은 **`@webview-bridge`** 라이브러리를 통해 Web에서 호출한다.

```
Web (React)                  Native (React Native)
─────────────────────────── ──────────────────────────────
window.bridge.xxx()   ─────▶  bridge/index.ts 구현체 실행
                      ◀─────  Promise 결과 반환
```

### 4-2 현재 브릿지 인터페이스

```ts
interface AppBridgeType extends Bridge {
  isLoggedIn: boolean;
  logout: () => Promise<void>;
  startRecording: () => Promise<{ status: "success" | "error"; errorMessage?: string }>;
  stopRecording: () => Promise<{ status: "success" | "error"; text?: string; errorMessage?: string }>;
}
```

| 메서드 | 설명 |
|---|---|
| `isLoggedIn` | 네이티브에서 관리하는 로그인 상태 |
| `logout()` | 네이티브 측 로그인 상태 초기화 |
| `startRecording()` | iOS/Android 마이크 권한 요청 + 녹음 시작 (expo-av) |
| `stopRecording()` | 녹음 종료 + STT 변환 후 텍스트 반환 |

### 4-3 새 네이티브 기능 추가 절차

1. `mobile/bridge/index.ts`의 `AppBridgeType` 인터페이스에 메서드 추가
2. `bridge()` 구현체 내부에 로직 작성
3. 웹에서 `window.bridge.newMethod()` 호출

### 4-4 딥링크 / 네비게이션 처리

- `webview/createHandleShouldStartLoad.ts`: `onShouldStartLoadWithRequest` 핸들러
  - `intent:` 스킴 → `browser_fallback_url` 파싱 후 `window.location` 이동
  - `kakaotalk://`, `kakaokompass://` 등 → `Linking.openURL()` 로 앱 실행
  - `kauth.kakao.com` → WebView 내 처리 (카카오 OAuth 플로우)
  - HTTP/HTTPS → WebView 처리
  - 그 외 커스텀 스킴 → 네이티브 위임

### 4-5 음성 녹음 (STT) 흐름

```
Web: window.bridge.startRecording()
       ↓
Native: 마이크 권한 요청 → expo-av 녹음 시작
       ↓ (사용자가 완료 시)
Web: window.bridge.stopRecording()
       ↓
Native: 녹음 종료 → STT 서버 전송 → 텍스트 반환
       ↓
Web: 반환된 텍스트를 단답형 입력값으로 사용
```

> ⚠️ 현재 STT 서버 전송 로직은 미구현 (mock 텍스트 반환 중). `bridge/audioRecorder.ts`의 `sendAudioToServer` 함수 구현 필요.