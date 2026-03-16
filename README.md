# ElegaiterSDK (iOS)

<p align="center">
  <img src="docs/img/elegaiter_favicon.png" width="130" alt="Elegaiter Logo" />
</p>

**ElegaiterSDK**는 iOS 앱에서 보행(걸음) 분석 및 BLE 기기 연동 기능을 제공하는 네이티브 SDK입니다.  
Swift Package Manager(SPM)를 통해 바이너리(XCFramework) 형태로 배포됩니다.

| 항목 | 내용 |
|------|------|
| **플랫폼** | iOS 13.0+ |
| **배포 방식** | Swift Package Manager (Binary Target) |
| **제공 형태** | XCFramework |

---

## 요구 사항

- **Xcode** 14.0 이상 권장
- **Swift** 5.9 이상
- **iOS Deployment Target** 13.0 이상
- **파트너 API Key** (사이클룩스 기술연구소에서 발급)

---

## 설치 (Swift Package Manager)

### 1. Xcode에서 패키지 추가

1. Xcode에서 프로젝트를 연 뒤 **File → Add Package Dependencies...** 선택
2. 우측 상단 검색창에 아래 저장소 URL 입력 후 **Add Package** 선택

   ```
   https://github.com/ggaggom/elegaiter-ios-releases
   ```

3. **Dependency Rule**에서 사용할 버전을 선택합니다.
   - **Up to Next Major Version**: 예) `1.0.0` ~ `1.x.x` (권장)
   - **Exact Version**: 특정 버전만 사용 시
4. **Add Package**로 확인 후, 대상 앱 타겟에 **ElegaiterSDK** 라이브러리를 추가

### 2. Package.swift에 의존성 추가 (패키지 기반 프로젝트)

프로젝트가 Swift Package이거나 `Package.swift`로 의존성을 관리하는 경우:

```swift
dependencies: [
    .package(url: "https://github.com/ggaggom/elegaiter-ios-releases.git", from: "1.0.0"),
],
targets: [
    .target(
        name: "YourApp",
        dependencies: ["ElegaiterSDK"]
    ),
]
```

- `from: "1.0.0"`은 1.0.0 이상 최신 1.x 버전을 사용합니다. 필요 시 `exactVersion` 등으로 고정 가능합니다.

---

## 빠른 시작

### 1. SDK 초기화

앱 실행 시(예: `AppDelegate` / `@main` 진입점) 파트너 API Key로 SDK를 한 번 초기화합니다.

```swift
import ElegaiterSDK

// 앱 시작 시 한 번 호출
Elegaiter.initialize(apiKey: "YOUR_PARTNER_API_KEY") { success, message in
    if success {
        print("ElegaiterSDK 초기화 완료")
    } else {
        print("초기화 실패: \(message ?? "")")
    }
}
```

**안정적인 초기화를 위한 팁**

- **UI 업데이트**: 콜백이 백그라운드 스레드에서 호출될 수 있으므로, 화면 전환이나 UI 변경 시 `DispatchQueue.main.async`로 감싸세요.
- **실패 시 재시도**: 네트워크 오류 등으로 실패하면 `Elegaiter.initialize`를 다시 호출해 재시도할 수 있습니다. 재시도 버튼을 제공하면 사용자 경험이 좋아집니다.
- **초기화 완료 전 접근 방지**: `Elegaiter.sdk`는 초기화가 완료된 후에만 사용 가능합니다. 콜백이 성공으로 호출되기 전에는 `nil`이므로, 메인 화면으로 전환하기 전에 초기화 완료를 기다리세요.
- **로딩 표시**: 초기화에 네트워크 요청이 포함되므로, 스플래시 또는 로딩 화면을 보여준 뒤 콜백 수신 시 메인 화면으로 전환하는 것을 권장합니다.

### 2. SDK 인스턴스 사용

초기화가 완료된 후 `Elegaiter.sdk`를 통해 4개의 Manager에 접근합니다.

> **예제 코드**: 아래는 각 Manager의 사용 흐름을 보여주는 **참고용 예시**입니다. 실제 앱에서는 에러 처리, UI 흐름, 비즈니스 로직에 맞게 구현하세요.

```swift
guard let sdk = Elegaiter.sdk else {
    // 아직 초기화되지 않음
    return
}

// 1) bleManager - BLE 기기 스캔·연결
let scanResult = await sdk.bleManager.scan()
if case .success(let devices) = scanResult, let device = devices.first {
    let connectResult = await sdk.bleManager.connect(device: device)
    // sdk.bleManager.setThreshold(level: 30)
    // sdk.bleManager.disconnect()
}

// 2) authManager - 로그인·회원가입·프로필
let loginResult = await sdk.authManager.login(id: "user", password: "pass", isAutoLogin: true)
if loginResult.isSuccess {
    let profileResult = await sdk.authManager.getUserProfile()
    // sdk.authManager.logout()
}

// 3) gaitAnalysisManager - 보행 분석 시작·중지
let exerciseInfo = ExerciseInfo(speed: 3.0, incline: 0, duration: 600, indexFoot: "left", autoSave: true)
sdk.gaitAnalysisManager.start(exerciseInfo: exerciseInfo, onExerciseFinished: {
    // 운동 종료 시 처리
}, startIndexingImmediately: true)
let metrics = sdk.gaitAnalysisManager.stop()  // 운동 종료 시 최종 메트릭 반환

// 4) gaitRecordManager - 기록 저장·조회·동기화
let recordResult = await sdk.gaitRecordManager.recordAndSyncGait(
    metrics: metrics,
    exerciseInfo: exerciseInfo,
    userId: "user",
    date: "2026-03-03",
    sessionCount: 1,
    elapsedTime: 600,
    sessionSegments: nil
)
let listResult = await sdk.gaitRecordManager.listRecords()
```

- 위 코드는 **예제**이며, 그대로 복사해 사용하기보다는 참고용으로 활용하세요.
- 각 Manager의 상세 API는 Xcode에서 `sdk.bleManager` 등에 `.` 입력 시 자동 완성으로 확인하거나, `ElegaiterSdk` 프로토콜 및 각 Manager 타입에 Option+클릭으로 문서를 참고하세요.

### 3. 초기화 여부 확인

```swift
if Elegaiter.isInitialized, let sdk = Elegaiter.sdk {
    // SDK 사용
}
```

---

## 버전 관리

- **의미적 버전(Semantic Versioning)** `MAJOR.MINOR.PATCH`를 사용합니다.
- 새 버전은 [Releases](https://github.com/ggaggom/elegaiter-ios-releases/releases)에서 확인할 수 있습니다.
- SPM에서 **Up to Next Major**로 두면 마이너/패치 업데이트를 자동으로 받을 수 있습니다. 호환성 정책은 릴리즈 노트를 참고하세요.

---

## 문서 및 지원

- **API 상세 문서**: [SDK 개발가이드_API레퍼런스](./docs/API.md) — 4개 매니저별 메소드 시그니처, 파라미터, 반환값, 데이터 타입 정의
- **문의**: SDK 사용 문의, API Key 발급, 기술 지원은 **주식회사 사이클룩스 기술연구소**로 연락해 주세요.
---

## 라이선스

본 SDK의 사용 조건 및 라이선스는 계약 및 제공 문서에 따릅니다.


