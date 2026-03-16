# ElegaiterSDK API 레퍼런스 (파트너 개발 가이드)

**주식회사 사이클룩스 기술연구소**

| 항목 | 내용 |
|------|------|
| **대상** | 파트너사 iOS 앱 개발자 |
| **목적** | SDK 4개 매니저의 메소드 시그니처, 설명, 사용법 |
| **참고** | [SDK 연동가이드(README)](../README.md)에서 설치 및 기본 사용법 확인 |

---

## 1. 개요

ElegaiterSDK는 `Elegaiter.sdk`를 통해 다음 4개의 Manager에 접근합니다.

| Manager | 역할 |
|---------|------|
| **BleManager** | BLE 기기 스캔·연결·Threshold 설정 |
| **AuthManager** | 로그인·회원가입·프로필·비밀번호 관리 |
| **GaitAnalysisManager** | 보행 분석 시작·중지·실시간 메트릭 |
| **GaitRecordManager** | 보행 기록 저장·조회·동기화 |

---

## 2. BleManager

BLE 연결 및 통신 관리. JAWS 센서 스캔·연결, Threshold 설정, 에러 코드 전송을 담당합니다.

### 2.1 프로퍼티

| 프로퍼티 | 타입 | 설명 |
|----------|------|------|
| `connectionState` | `AnyPublisher<BleConnectionState, Never>` | BLE 연결 상태 스트림 |
| `threshold` | `AnyPublisher<Int?, Never>` | Threshold 값 스트림 |

### 2.2 메소드

#### scan()

BLE 장치를 스캔합니다.

```swift
func scan() async -> Result<[ScannedDevice]>
```

- **반환**: `Result<[ScannedDevice]>` — 성공 시 스캔된 장치 목록, 실패 시 `Error`
- **사용 예**:
  ```swift
  let result = await sdk.bleManager.scan()
  if case .success(let devices) = result {
      // devices: [ScannedDevice]
  }
  ```

---

#### connect(device:)

BLE 장치에 연결합니다.

```swift
func connect(device: ScannedDevice) async -> Result<Void>
```

- **파라미터**: `device` — 연결할 장치 (`ScannedDevice`)
- **반환**: `Result<Void>` — 성공 시 `()`, 실패 시 `Error`

---

#### disconnect()

BLE 장치 연결을 해제합니다. 동기 함수로 즉시 실행됩니다.

```swift
func disconnect()
```

---

#### setThreshold(level:)

Threshold를 수동으로 설정합니다.

```swift
func setThreshold(level: Int) async -> Result<Void>
```

- **파라미터**: `level` — 설정할 Threshold 레벨 (정수)
- **반환**: `Result<Void>`

---

#### setAutoThreshold()

Threshold를 자동으로 설정합니다. 디바이스 프로토콜 "T0" 명령을 전송합니다.

```swift
func setAutoThreshold() async -> Result<Void>
```

- **반환**: `Result<Void>`

---

#### checkThreshold()

현재 Threshold 값을 확인합니다.

```swift
func checkThreshold() async -> Result<Void>
```

- **반환**: `Result<Void>` — 성공 시 `threshold` Publisher에 값이 반영됩니다.

---

#### sendError(errorCode:)

디바이스에 에러 코드를 전송합니다.

```swift
func sendError(errorCode: Int) async -> Result<Void>
```

- **파라미터**: `errorCode` — 전송할 에러 코드
- **반환**: `Result<Void>`

---

#### initializeBluetooth()

블루투스 권한 요청을 위한 초기화. `CBCentralManager`를 초기화하여 블루투스 권한 다이얼로그를 표시합니다. 실제 BLE 사용 전에 원하는 시점에 호출하세요.

```swift
func initializeBluetooth()
```

- **동기 함수**: `async` 없음
- **주의**: 이미 초기화된 경우 아무 작업도 하지 않습니다.
- **사용 예**:
  ```swift
  // Splash 화면에서 위치 권한 요청 후
  sdk.bleManager.initializeBluetooth()
  ```

---

## 3. AuthManager

사용자 인증 및 계정 관리. 로그인/회원가입, 프로필, 비밀번호 찾기/변경, 계정 삭제를 담당합니다.

### 3.1 프로퍼티

| 프로퍼티 | 타입 | 설명 |
|----------|------|------|
| `currentUserId` | `AnyPublisher<String?, Never>` | 현재 로그인한 사용자 ID (nil이면 미로그인) |
| `savedExerciseInfo` | `AnyPublisher<ExerciseInfo?, Never>` | 저장된 운동 설정 정보 |

### 3.2 메소드

#### checkIdAvailability(id:)

ID 사용 가능 여부를 확인합니다.

```swift
func checkIdAvailability(id: String) async -> Result<Bool>
```

- **파라미터**: `id` — 확인할 사용자 ID
- **반환**: `Result<Bool>` — 사용 가능하면 `true`, 불가능하면 `false`

---

#### register(info:)

회원가입을 수행합니다.

```swift
func register(info: NewUserInfo) async -> Result<Void>
```

- **파라미터**: `info` — 신규 사용자 정보 (`NewUserInfo`)
- **반환**: `Result<Void>`

---

#### login(id:password:isAutoLogin:)

로그인을 수행합니다.

```swift
func login(id: String, password: String, isAutoLogin: Bool) async -> Result<Void>
```

- **파라미터**:
  - `id` — 사용자 ID
  - `password` — 비밀번호
  - `isAutoLogin` — 자동 로그인 여부
- **반환**: `Result<Void>`

---

#### logout()

로그아웃합니다.

```swift
func logout() async
```

- **반환**: 없음 (비동기)

---

#### findId(name:phone:)

ID를 찾습니다.

```swift
func findId(name: String, phone: String) async -> Result<String?>
```

- **파라미터**: `name` — 이름, `phone` — 전화번호
- **반환**: `Result<String?>` — 찾은 ID (없으면 nil)

---

#### verifyPasswordHint(id:hint:answer:)

비밀번호 힌트가 일치하는지 확인합니다.

```swift
func verifyPasswordHint(id: String, hint: PasswordHint, answer: String) async -> Result<Bool>
```

- **파라미터**:
  - `id` — 사용자 ID
  - `hint` — 힌트 (`PasswordHint` enum)
  - `answer` — 답변
- **반환**: `Result<Bool>` — 일치하면 `true`, 불일치하면 `false`

---

#### resetLostPassword(id:newPassword:)

비밀번호를 재설정합니다 (분실 시).

```swift
func resetLostPassword(id: String, newPassword: String) async -> Result<Void>
```

- **파라미터**: `id` — 사용자 ID, `newPassword` — 새 비밀번호
- **반환**: `Result<Void>`

---

#### getUserProfile()

사용자 프로필을 조회합니다.

```swift
func getUserProfile() async -> Result<UserProfile>
```

- **반환**: `Result<UserProfile>` — 사용자 프로필 정보

---

#### updateUserProfile(updatedProfile:)

사용자 프로필을 업데이트합니다.

```swift
func updateUserProfile(updatedProfile: UserProfile) async -> Result<Void>
```

- **파라미터**: `updatedProfile` — 업데이트할 프로필 정보
- **반환**: `Result<Void>`

---

#### changePassword(currentPassword:newPassword:)

비밀번호를 변경합니다.

```swift
func changePassword(currentPassword: String, newPassword: String) async -> Result<Void>
```

- **파라미터**: `currentPassword` — 현재 비밀번호, `newPassword` — 새 비밀번호
- **반환**: `Result<Void>`

---

#### deleteAccount(password:)

계정을 삭제합니다.

```swift
func deleteAccount(password: String) async -> Result<Void>
```

- **파라미터**: `password` — 확인용 비밀번호
- **반환**: `Result<Void>`

---

#### saveExerciseInfo(info:)

운동 설정 정보를 저장합니다.

```swift
func saveExerciseInfo(info: ExerciseInfo) async
```

- **파라미터**: `info` — 운동 설정 정보
- **반환**: 없음 (비동기)

---

## 4. GaitAnalysisManager

보행 데이터 분석 관리. 실시간 보행 분석, 걸음 감지, 좌우 발 판별을 담당합니다.

### 4.1 프로퍼티

| 프로퍼티 | 타입 | 설명 |
|----------|------|------|
| `gaitMetrics` | `AnyPublisher<GaitMetrics, Never>` | 보행 메트릭 (실시간 업데이트) |
| `remainingTime` | `AnyPublisher<Int64, Never>` | 남은 시간 (초) |
| `elapsedTime` | `AnyPublisher<Int64, Never>` | 경과 시간 (초) |
| `indexingFailEvent` | `AnyPublisher<Void, Never>` | 좌우 발 판별 실패 이벤트 |
| `indexingSuccessEvent` | `AnyPublisher<Void, Never>` | 좌우 발 판별 성공 이벤트 |
| `rawGaitStream` | `AnyPublisher<[Float], Never>` | 원시 보행 데이터 스트림 |
| `leftStatStream` | `AnyPublisher<[Stats], Never>` | 왼발 통계 스트림 |
| `rightStatStream` | `AnyPublisher<[Stats], Never>` | 오른발 통계 스트림 |

### 4.2 메소드

#### start(exerciseInfo:onExerciseFinished:startIndexingImmediately:)

보행 분석을 시작합니다.

```swift
func start(
    exerciseInfo: ExerciseInfo,
    onExerciseFinished: @escaping () -> Void,
    startIndexingImmediately: Bool
)
```

- **파라미터**:
  - `exerciseInfo` — 운동 설정 정보
  - `onExerciseFinished` — 운동 종료 시 호출될 콜백
  - `startIndexingImmediately` — 즉시 좌우 발 판별 시작 여부 (기본값: true)
- **동기 함수**: `async` 없음, 즉시 실행
- **사용 예**:
  ```swift
  let exerciseInfo = ExerciseInfo(speed: 3.0, incline: 0, duration: 600, indexFoot: "left", autoSave: true)
  sdk.gaitAnalysisManager.start(
      exerciseInfo: exerciseInfo,
      onExerciseFinished: { /* 운동 종료 처리 */ },
      startIndexingImmediately: true
  )
  ```

---

#### startIndexing(exerciseInfo:startExerciseTimerWithDelay:)

좌우 발 판별을 시작합니다.

```swift
func startIndexing(
    exerciseInfo: ExerciseInfo,
    startExerciseTimerWithDelay: Bool
)
```

- **파라미터**:
  - `exerciseInfo` — 운동 설정 정보
  - `startExerciseTimerWithDelay` — 운동 타이머를 지연 시작할지 여부 (기본값: false)
- **동기 함수**: 즉시 실행

---

#### stop()

보행 분석을 중지하고 최종 메트릭을 반환합니다.

```swift
func stop() -> GaitMetrics
```

- **반환**: `GaitMetrics` — 최종 보행 메트릭
- **동기 함수**: 즉시 실행
- **사용 예**:
  ```swift
  let metrics = sdk.gaitAnalysisManager.stop()
  // metrics를 recordAndSyncGait 등에 전달
  ```

---

#### reset()

보행 분석 상태를 리셋합니다.

```swift
func reset()
```

- **동기 함수**: 즉시 실행

---

## 5. GaitRecordManager

보행 데이터 기록 및 동기화 관리. 로컬 저장, 서버 동기화, 기록 조회·삭제를 담당합니다.

### 5.1 메소드

#### recordAndSyncGait(metrics:exerciseInfo:userId:date:sessionCount:elapsedTime:sessionSegments:)

보행 데이터를 기록하고 서버에 동기화합니다.

```swift
func recordAndSyncGait(
    metrics: GaitMetrics,
    exerciseInfo: ExerciseInfo,
    userId: String,
    date: String,
    sessionCount: Int,
    elapsedTime: Int64,
    sessionSegments: [SessionSegment]?
) async -> Result<GaitRecordDto>
```

- **파라미터**:
  - `metrics` — 보행 메트릭 데이터 (`GaitAnalysisManager.stop()` 결과)
  - `exerciseInfo` — 운동 설정 정보
  - `userId` — 사용자 ID
  - `date` — 날짜 (YYYY-MM-DD 형식)
  - `sessionCount` — 세션 번호
  - `elapsedTime` — 경과 시간 (초)
  - `sessionSegments` — 전체 운동 세션의 모드 전환 타임라인 (선택적, nil 가능)
- **반환**: `Result<GaitRecordDto>` — 저장된 기록 메타데이터

---

#### syncPendingRecords()

대기 중인 기록을 서버에 동기화합니다.

```swift
func syncPendingRecords() async -> Result<Int>
```

- **반환**: `Result<Int>` — 동기화된 기록 수

---

#### deleteRecord(fileName:)

기록을 삭제합니다.

```swift
func deleteRecord(fileName: String) async -> Result<Void>
```

- **파라미터**: `fileName` — 삭제할 파일명
- **반환**: `Result<Void>`

---

#### listRecords()

기록 목록을 조회합니다.

```swift
func listRecords() async -> Result<[SessionInfo]>
```

- **반환**: `Result<[SessionInfo]>` — 세션 정보 목록

---

#### loadRecord(fileName:)

기록 데이터를 로드합니다.

```swift
func loadRecord(fileName: String) async -> Result<GaitMetrics?>
```

- **파라미터**: `fileName` — 파일명
- **반환**: `Result<GaitMetrics?>` — 보행 메트릭 (없으면 nil)

---

#### loadRecordMetaData(fileName:)

기록 메타데이터를 로드합니다.

```swift
func loadRecordMetaData(fileName: String) async -> Result<GaitRecordDto?>
```

- **파라미터**: `fileName` — 파일명
- **반환**: `Result<GaitRecordDto?>` — 기록 메타데이터 (없으면 nil)

---

#### getRecordStats()

기록 동기화 상태 통계를 조회합니다.

```swift
func getRecordStats() async -> Result<(syncedCount: Int, pendingCount: Int)>
```

- **반환**: `Result<(syncedCount: Int, pendingCount: Int)>` — 동기화된 레코드 개수, 펜딩 중인 레코드 개수

---

## 6. 데이터 타입 정의

### 6.1 BLE 관련

#### ScannedDevice

```swift
public struct ScannedDevice: Codable, Equatable, Hashable {
    public let name: String      // 장치 이름
    public let address: String  // 장치 주소 (MAC 또는 UUID)
}
```

#### BleConnectionState

```swift
public enum BleConnectionState: String, Codable {
    case connected = "CONNECTED"
    case disconnected = "DISCONNECTED"
    case connecting = "CONNECTING"
    case error = "ERROR"
}
```

### 6.2 운동·보행 관련

#### ExerciseInfo

```swift
public struct ExerciseInfo: Codable, Equatable {
    public var speed: Float      // 속도
    public var incline: Float   // 경사도
    public var duration: Int    // 지속 시간 (초)
    public var indexFoot: String // 기준 발 ("left" 또는 "right")
    public var autoSave: Bool   // 자동 저장 여부
    public var mood: String     // 기분/상태
}
```

#### GaitMetrics

보행 분석 결과를 담는 핵심 데이터 모델입니다.

```swift
public struct GaitMetrics: Codable, Equatable {
    public let totalSteps: Int
    public let cadence: Int                    // 분당 걸음 수
    public let overallMedian: Double
    public let overallIqr: Double
    public let stepTypeStats: StepTypeStatistics
    public let footIntensity: FootIntensityStats
    public let stepDuration: StepDurationStats
    public let strideDuration: StrideDurationStats
    public let lastStepType: StepType
    public let leftMedianData: [Float]
    public let leftIqrData: [Float]
    public let rightMedianData: [Float]
    public let rightIqrData: [Float]
    public let fullEnvelopeHistory: [Int]
}
```

#### SessionSegment

```swift
public struct SessionSegment: Codable, Equatable {
    public let startTime: Int64   // 구간 시작 시간 (밀리초)
    public var endTime: Int64?   // 구간 종료 시간 (nil이면 진행 중)
    public let mode: ExerciseMode
}

public enum ExerciseMode: String, Codable {
    case index = "INDEX"     // 인덱스 워킹
    case `static` = "STATIC" // 표준 보행 (Swift 예약어로 인해 backtick 사용)
    case game = "GAME"       // 게임
}
```

#### Stats

```swift
public struct Stats: Codable, Equatable {
    public let median: Double
    public let iqr: Double
}
```

### 6.3 사용자 관련

#### NewUserInfo

```swift
public struct NewUserInfo: Codable, Equatable {
    public let id: String
    public let pass: String
    public let pwhint: PasswordHint
    public let pwhintAns: String
    public let name: String
    public let gender: String
    public let birthday: String
    public let phone: String
    public let height: Float
    public let weight: Float
}
```

#### UserProfile

```swift
public struct UserProfile: Codable, Equatable {
    public let name: String
    public let gender: String
    public let birthday: String
    public let phone: String
    public let height: Float
    public let weight: Float
}
```

#### PasswordHint

```swift
public enum PasswordHint: String, Codable, CaseIterable {
    case favoriteColor = "HINT_FAVORITE_COLOR"
    case childhoodNickname = "HINT_CHILDHOOD_NICKNAME"
    case favoriteFood = "HINT_FAVORITE_FOOD"
    case elementarySchool = "HINT_ELEMENTARY_SCHOOL"
    case birthplace = "HINT_BIRTHPLACE"
    case memorableTrip = "HINT_MEMORABLE_TRIP"
    case fatherName = "HINT_FATHER_NAME"
}
```

### 6.4 기록 관련

#### GaitRecordDto

```swift
public struct GaitRecordDto: Codable, Equatable {
    public let fileName: String
    public let userId: String
    public let date: String
    public let session: Int
    public let elapsedTime: Int64
    public let exerciseInfo: ExerciseInfo
    public let latitude: String
    public let longitude: String
    public let metrics: GaitMetrics?
    public let syncStatus: SyncStatus?
    public let sessionSegments: String?
}

public enum SyncStatus: String, Codable {
    case pending = "PENDING"
    case synced = "SYNCED"
}
```

#### SessionInfo

```swift
public struct SessionInfo: Codable, Equatable {
    public let fileName: String
    public let displayName: String
    public let date: String
    public let session: Int
    public let elapsedTime: Int64
}
```

### 6.5 Result 타입

SDK는 Swift 표준 `Result`가 아닌 자체 `Result<Success>` 타입을 사용합니다.

```swift
public enum Result<Success> {
    case success(Success)
    case failure(Error)
    
    public var isSuccess: Bool
    public var isFailure: Bool
    public var value: Success?
    public var error: Error?
}
```

---

## 7. 전체 사용 흐름 예시

```swift
import ElegaiterSDK

// 1. 초기화
Elegaiter.initialize(apiKey: "YOUR_API_KEY") { success, message in
    guard success, let sdk = Elegaiter.sdk else { return }
    
    Task {
        // 2. BLE 스캔 및 연결
        let scanResult = await sdk.bleManager.scan()
        guard case .success(let devices) = scanResult, let device = devices.first else { return }
        
        let connectResult = await sdk.bleManager.connect(device: device)
        guard connectResult.isSuccess else { return }
        
        // 3. 로그인
        let loginResult = await sdk.authManager.login(id: "user", password: "pass", isAutoLogin: true)
        guard loginResult.isSuccess else { return }
        
        // 4. 보행 분석 시작
        let exerciseInfo = ExerciseInfo(speed: 3.0, incline: 0, duration: 600, indexFoot: "left", autoSave: true)
        sdk.gaitAnalysisManager.start(exerciseInfo: exerciseInfo, onExerciseFinished: {
            // 운동 종료 시 처리
        }, startIndexingImmediately: true)
        
        // 5. 운동 종료 후 기록 저장
        let metrics = sdk.gaitAnalysisManager.stop()
        let recordResult = await sdk.gaitRecordManager.recordAndSyncGait(
            metrics: metrics,
            exerciseInfo: exerciseInfo,
            userId: "user",
            date: "2026-03-04",
            sessionCount: 1,
            elapsedTime: 600,
            sessionSegments: nil
        )
        
        // 6. 연결 해제
        sdk.bleManager.disconnect()
    }
}
```

---

## 8. 문서 및 지원

- **설치 및 기본 사용**: [SDK 연동가이드_파트너(README).md](../README.md)
- **문의**: SDK 사용 문의, API Key 발급, 기술 지원 — **주식회사 사이클룩스 기술연구소**


