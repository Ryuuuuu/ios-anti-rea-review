# iOS 앱에서 AI 역공학과 기능 복제에 대응하기

2026년 12월 13일 · iOS App Store 배포 환경을 가정한 기술 검토

AI 역공학 에이전트가 앱의 핵심 동작을 재현하는 데 어떤 정보가 필요한지, 개발팀이 그 노출을 어떻게 줄일 수 있는지 살펴본다. BLA, ANTI-REA, ACODA의 구현을 비교하고, iOS 빌드와 서버 설계에 적용할 항목을 제안한다.

## 먼저 결정할 것

**핵심 기능 하나를 고르고, 배포본을 얻은 사람이 어떤 결과까지 재현하면 사업상 손실이 생기는지 정한다.** 화면 재현, 오프라인 계산식 복제, 유료 서비스 무단 이용은 필요한 방어와 성공 기준이 다르다. 예를 들어 추천 순서가 제품의 핵심이면 함수 이름을 알아냈는지보다, 비공개 입력의 순위와 동점 처리까지 재현했는지가 중요하다.

| 지킬 대상 | 먼저 적용할 조치 | 효과를 확인할 질문 |
|---|---|---|
| 오프라인 알고리즘·보정 규칙 | 규칙이 드러나는 타입, 상수표, 로그, 테스트 데이터를 함께 검토하고 좁은 범위에서 이름·문자열 노출을 줄인다. | 이전에 보지 못한 입력에서 결과를 맞히는 비율이 낮아졌나? |
| 서버로 옮길 수 있는 알고리즘 | 핵심 계산과 변경이 잦은 가중치를 서버에 두고 필요한 결과만 응답한다. 데이터 전송·지연·개인정보 비용을 먼저 검토한다. | 앱만으로 결과를 계산할 수 있나? 정상 계정으로 너무 많은 입출력 쌍을 수집할 수 있나? |
| 구독·유료 작업·사용량 | 앱의 표시 상태와 서버의 작업 허가를 분리한다. 거래와 계정 권한을 서버에서 대조한다. | 권한이 없는 테스트 계정으로 유료 작업이 완료되거나 결과물이 발급되는가? |
| API 비용·비밀값 | 서비스 비밀키를 서버에 두고, 사용자·작업별 인가와 사용량 제한을 적용한다. 필요하면 App Attest를 추가한다. | 주소와 요청 형식이 공개돼도 허용된 범위 이상으로 자원이 사용되는가? |
| 기기 내 ML 모델 | Core ML이면 Apple 모델 암호화의 적합성을 검토한다. 최초 로드와 오프라인 요구사항을 함께 확인한다. | 최초 설치 후 네트워크가 없어도 약속한 기능이 동작하는가? |

### 어떤 자료를 어디에 쓸 것인가

| 자료 | 바로 가져올 수 있는 부분 | 별도 검증하거나 보류할 부분 |
|---|---|---|
| [BLA 3.10.6](https://github.com/qybaihe/bla/tree/7e00cf9f4a629c8aa8d8802ab05d671186497295) | 빌드 산출물 점검, 소스맵 원문 확인, 검사 누락 표시 | 배포용 plist 변형, Mach-O 처리, 분석 도구의 자원 한도에 의존하는 방식 |
| [ANTI-REA 1.1.0](https://github.com/chldbwnstm/ANTI-REA/tree/0e8156352a3f5da494b15ee61f222df4d0722d23) | 핵심 함수 선정, 반복 호출부 제외, 전후 동작·성능 비교 | Swift 프런트엔드의 iOS 이식, VM 전체 도입 |
| [ACODA 공개 구현](https://github.com/security-pride/Acoda/tree/55c3047244a77e7795b9ecde99b9b672f218b744) | 여러 후보를 같은 비공개 테스트로 비교하는 방식 | Python 변환기와 모델 반응을 겨냥한 문자열 삽입 |
| [Crawford·McClure 논문](https://arxiv.org/html/2605.30677v1) | 사내 AI 분석기가 읽는 데이터의 신뢰 경계 설계 | 배포 앱에 분석기용 지시문을 넣는 방법 |
| [김동관 연구자의 글](https://0xdkay.me/posts/ai-reverse-engineering-and-binary-patching-ko/) | 기능 모방, 코드 복원, 원본 검증을 별도 과제로 평가 | 단일 도구의 실패나 원본과의 문자 유사도를 방어 성공으로 간주하는 방식 |

**근거의 범위**　세 저장소의 지정 커밋과 논문 본문을 대조했다. BLA의 읽기 전용 모듈, ANTI-REA의 대상 판정식, ACODA의 교차 함수만 작은 합성 입력으로 확인했다. 아래에서 프로젝트가 보고한 실험과 직접 확인한 결과를 구분한다. 특정 앱의 소스나 IPA를 분석하거나 iPhone과 Xcode, AI 모델을 이용한 종합 방어 시험을 수행하지 않았다.

## 1. BLA에서 가져올 기능

### 분석 비용, 실제 노출, 기능 재현을 따로 측정한다

BLA는 배포물을 검사하고, 형식별로 부가 데이터를 넣거나 일부 소스를 변환한 뒤, 구조를 확인하고 보고서를 만든다. 분석기에 서로 다른 단서를 주는 미끼, 도구가 한 번에 처리하는 양을 늘리는 장치, 관련 파일이 함께 유지되는지 확인하는 무결성 검사가 섞여 있다. 일부 기능은 JavaScript, Electron, WASM을 전제로 한다. [기능 구성](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/README.md#L148-L175) · [검사와 보고 단계](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/engine/defender.ts#L255-L291)

- **배포물 점검**　`release-hygiene-lint`는 환경 파일, 개인키 후보, 디버그 심벌 파일, 읽기 실패와 검사 중단을 구분한다. iOS에서는 실제 배포 대상인 `.app`과 포함된 확장·프레임워크를 점검한다. 내부 보관용 `.xcarchive` 전체에 같은 차단 규칙을 적용하면 정상 dSYM까지 오탐한다. [검사 코드](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/engine/release-hygiene-lint.ts#L137-L203) · [Apple의 아카이브 구성](https://developer.apple.com/documentation/xcode/building-your-app-to-include-debugging-information)
- **소스맵 검사**　`inspectReleaseExposure`는 독립 맵과 인라인 맵의 `sourcesContent`를 집계하며 외부 참조를 따라가지 않는다. 원문이나 URL 없이 개수·크기만 남기는 방식을 권한다. 이 검사의 범위는 JS·TS·CSS 관련 파일과 맵으로 한정된다. [대상·한도](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/core/release-exposure.ts#L13-L38) · [확장자 필터](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/core/release-exposure.ts#L192-L219)
- **빌드 기록**　전후 결과, 대상 해시, 누락된 검사 항목을 CI 내부에 남긴다. BLA의 선택적 매니페스트 서명은 이 기록에 관한 기능이다. iOS 코드 서명과 목적이 다르다. [매니페스트 생성](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/engine/defender.ts#L331-L377)

### Apple 지원을 판단할 때 확인한 세 가지

1. **서명된 실행 파일**　일반적인 네이티브 처리 경로에서 `LC_CODE_SIGNATURE`를 감지하면 원본 바이트를 보존한다. 상위 처리기가 별도 `.bunfs-snapshot` 파일을 쓸 수 있다. 감사기는 인식 가능한 이 파일이 있으면 원본에 변화가 없어도 `low`로 분류할 수 있다. 따라서 이 점수로 Swift 함수 보호를 판정할 수 없다. [서명 감지](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/shields/formats/native.ts#L1988-L2014) · [원본 반환](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/shields/formats/native.ts#L2143-L2165) · [별도 파일 작성](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/engine/protector.ts#L1656-L1672) · [위험도 계산](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/engine/auditor.ts#L1204-L1245)
2. **서명 전 실행 파일**　이 버전의 Mach-O 후처리는 별도의 코드 섹션을 변환하지 않는다. 컴파일할 때 C/C++·Rust·Go용 부가 코드를 포함하는 경로가 별도로 있지만 Swift 연산 자체를 재작성하는 기능으로 볼 근거가 없다. [Mach-O 처리 설명](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/shields/formats/native.ts#L2397-L2419) · [지원 헤더](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/shields/formats/headers.ts#L34-L46)
3. **plist 설명과 구현의 차이**　저장소의 Apple 문서에는 XML 파서의 거부를 유도한다고 적혀 있다. 현재 단위 테스트는 표준 DOCTYPE을 쓰며 해당 거부 플래그가 거짓이어야 통과한다. XML·바이너리 딕셔너리에 추가되는 진단 정보와 가짜 키는 실제 권한을 부여하지 않는다. 서명 후 번들 변경도 피한다. [설명](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/docs/apple-and-dotnet-defense.md) · [단위 테스트](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/tests/apple-plist-dotnet-shield.test.ts#L6-L20) · [바이너리 처리](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/shields/formats/apple-plist.ts#L299-L323) · [Apple 서명 범위](https://developer.apple.com/documentation/technotes/tn3126-inside-code-signing-hashes)

### 직접 확인한 소스맵 검사 범위

Windows, Node 22.23.5에서 [해당 모듈](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/src/core/release-exposure.ts)을 그대로 불러 각 파일을 단독으로 검사했다. 두 확장자 비교에는 인라인 원문이 있는 동일한 194바이트 텍스트를 썼다. 아래의 7개 파일 모두 검사 전후 SHA-256이 같았다.

| 합성 입력 | 반환 상태 | 검사 파일 수 | 관찰 |
|---|---|---:|---|
| `web.js` | complete | 1 | 원문 포함 탐지 |
| `main.jsbundle` | complete | 0 | 같은 텍스트여도 확장자에서 제외 |
| `web.js.map` | complete | 1 | 원문 포함 탐지 |
| 530,056바이트 `.map` | partial | 1 | 맵 해석 크기 초과 |
| 2,097,347바이트 `.js` | partial | 0 | 파일 읽기 크기 초과 |
| 외부 맵을 참조하는 `.js` | complete | 1 | 참조만 기록, 외부 원문 여부 미확인 |
| `Info.plist` | complete | 0 | 소스맵 모듈 대상 밖 |

**적용 기준**　검사 대상 목록을 빌드 결과에서 먼저 만들고 실제 검사한 목록과 대조한다. `complete`만으로 통과시키면 빈 검사도 성공으로 집계될 수 있다. 이 실험은 확장자 선택 동작을 검증했다. 실제 Hermes 바이트코드나 BLA 전체의 plist 지원을 시험한 결과로 해석하면 안 된다.

**공개 실측**　[BLA 3.6.0 커뮤니티 실험](https://github.com/qybaihe/bla/issues/319)은 5개 예제를 각각 3회 시험했다. 기본 점수 기준을 넘긴 4개에서 순입력 토큰 중앙값이 원본 대비 1.86~3.58배였다. 보호본 15회 모두에서 재구성 결과가 각 12개 동작 시험을 통과했다. 이 조건에서는 비용이 올랐고 기능 복제도 가능했다. 대상은 JS·ASAR·WASM·SQLite로, iOS의 효과를 예측하는 수치로 쓸 수 없다.

## 2. ANTI-REA에서 가져올 기능

### 핵심은 어떤 함수를 묶어 검토할지 정하는 과정이다

선택한 함수와 관련된 호출 관계를 LLVM 중간 표현(IR)에서 읽고, 핵심 데이터에 접근하는 함수와 반복 실행 경로를 분류한다. 지원하는 연산은 전용 명령 형식으로 바꾸고 Rust로 생성한 가상 머신(VM)에서 처리한다. 빌드별·함수별 표현 차이를 주는 방식이다. [분류 코드](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/antirea/ontology.py#L1080-L1115) · [Rust 런타임 생성](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/rust/crates/antirea-passes/src/lib.rs#L3957-L3998)

| 내부 기능 | iOS에 적용할 아이디어 | 제한과 판단 |
|---|---|---|
| `scope.py` 및 `ontology.py` | 진입점, 계산 함수, 호출자, 테이블, 출력 형식을 한 묶음으로 표시한다. | 자동 분류는 후보를 찾는 용도다. 한 줄짜리 판정 규칙이 수천 줄의 전처리 코드보다 중요할 수 있다. |
| 반복 호출 분석 | 함수 안에 반복문이 없어도 매 프레임·샘플·픽셀마다 호출되면 고비용 변환에서 제외한다. | 실기기 Instruments로 호출 횟수와 시간을 확인한다. 비싼 변환을 적용하면 발열·전력 비용까지 측정한다. |
| 다형성 VM, 상수·산술식 변환 | 꼭 로컬에 있어야 하는 작은 계산의 비교 후보로 한정한다. | VM에서도 입력과 출력은 관찰할 수 있다. 변환·검증·크래시 분석 비용이 발생한다. |
| 무결성·메모리 관리 | 외부에서 온 규칙 데이터는 출처와 버전을 확인하고, 민감한 데이터는 수명과 복사를 줄인다. | 저장소의 보조 체크섬은 VM 바이트코드를 검사한다. 앱 전체의 인증이나 메모리 덤프 차단을 보장하지 않는다. |
| 미끼·디버그 관련 보조 기능 | 초기 배포에서는 제외한다. | 일부는 Windows 전용이고, 미끼가 최적화 뒤 남거나 분석을 막는다는 검증이 부족하다. |
| 기능 대조·성능 평가 | 원본과 후보를 같은 입력으로 실행한다. 워밍업 후 측정 순서를 바꾸며 여러 회 반복한다. | 표본에서의 일치, 사용자 체감 성능, 타인의 기능 재현 성패는 각각 기록한다. |

근거는 [범위 분석](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/antirea/scope.py#L235-L260), [보조 기능별 지원 범위](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/docs/hardening-capabilities.md#L22-L35), [검증 단계](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/docs/hardening-capabilities.md#L90-L105), [성능 측정 방식](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/antirea/native_performance.py#L51-L71)에서 확인했다.

### Swift 지원이 바로 iOS 지원으로 이어지지 않는 이유

- **대상**　[Swift 입력 검사](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/antirea/swift_frontend.py#L135-L165)는 512 KiB 이하의 단일 Swift 소스와 1~16개 C ABI 노출 함수를 받는다. 공개 시그니처의 정수형은 `Int32`, `UInt32`, `Int64`, `UInt64`다. 선택된 연산에는 객체, 부동소수점, 포인터, 간접 호출, Swift 런타임 호출 등의 제한이 있다. [제약 목록](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/antirea/swift_frontend.py#L27-L34)
- **직접 확인**　[타깃 판정식](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/antirea/swift_frontend.py#L322-L328)만 Python 3.12에서 확인했다. `x86_64-pc-windows-msvc`는 통과했고 `arm64-apple-ios17.0` 및 `arm64-apple-ios17.0-simulator`는 거부됐다. 이 검사에서는 입력 조건만 확인했다.
- **이식 가능성**　Rust 쪽에는 [대상 지정과 정적 라이브러리 처리](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/rust/crates/antirea-validate/src/lib.rs#L621-L699)가 있다. 그러나 [Swift 앱 통합 예제](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/docs/go-swift-applications.md#L130-L155)는 Windows 실행 파일과 C 브리지를 기준으로 한다. iOS 포팅에는 별도로 Apple ABI, Swift 컴파일 결과, 정적 링크, 실기기와 시뮬레이터, 서명 및 크래시 심벌 복원을 검증해야 한다. 기존 C/C++·Rust 코어가 있다면 독립 테스트부터 시작할 여지는 있다.
- **수치 해석**　[저장소 검증 요약](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/docs/validation-status.md)의 외부 복원 0/45는 여러 대상에 걸친 개발팀 보고치다. 원시 로그는 공개 범위 밖이고 [Windows Swift 앱 연동 시험](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/docs/go-swift-applications.md#L3-L19)은 공격 저항성을 별도 미평가로 적는다. iOS 방어율로 환산할 근거가 없다.

## 3. ACODA의 여덟 가지 방법과 적용 여부

[ACODA 논문](https://arxiv.org/html/2606.11755v1)은 다음 절의 arXiv 2605.30677과 별개의 연구다. [공개 코드](https://github.com/security-pride/Acoda/blob/55c3047244a77e7795b9ecde99b9b672f218b744/main.py#L27-L43)는 Python 소스를 변환하고, 원래 테스트를 통과하는지 검사한 뒤 여러 로컬 모델의 복원 결과를 점수화한다. [변환 검증](https://github.com/security-pride/Acoda/blob/55c3047244a77e7795b9ecde99b9b672f218b744/utils.py#L169-L219) · [점수 구성](https://github.com/security-pride/Acoda/blob/55c3047244a77e7795b9ecde99b9b672f218b744/main.py#L61-L75)

| 변환 | iOS에서의 판단 |
|---|---|
| 경고 주석 삽입 | 일반적인 네이티브 빌드에서 주석이 전달될 가능성이 낮다. 제외한다. |
| 변수명 변경 | 배포본에 실제로 남는 필드와 키부터 확인한다. 소스의 지역 변수 전부를 바꿀 이유는 약하다. |
| 함수·클래스명 변경 | 내부 타입 및 메서드만 제한적으로 시험한다. 공개 API와 이름으로 연결되는 런타임 계약을 보호한다. |
| 취약해 보이는 코드 삽입 | 감사 오탐, 유지보수 혼란, 실수로 실행 경로가 생길 위험 때문에 제외한다. |
| 잘못된 요약 삽입 | 주석 의존성이 크고 팀의 코드 검토를 방해하므로 제외한다. |
| 문자열 변환 | 불필요한 문자열부터 없앤다. 남아야 하는 내부 용어만 선별한다. 클라이언트의 장기 비밀 보관에는 쓰지 않는다. |
| 예외 처리 구조 변경 | 오류 처리의 의미와 성능이 달라질 수 있어 일괄 적용하지 않는다. |
| 생성 종료 토큰 삽입 | 분석 모델·도구별 입력 처리에 영향을 받는다. 출시 기준에서 제외한다. |

**논문의 수치**　CodeNet Python 100개를 사용했다. 논문 4.3절의 7개 모델 전이 실험에서 최대 70%라는 수치는 모델의 분석 거부와 재작성 코드의 테스트 실패를 합친 값이다. 4.2절의 최적화 대상 모델 실험은 전이 실험과 구분해야 한다. CodeGemma에서는 무작위 선택 62%에서 유전 알고리즘 50%로 낮아졌다. iOS Mach-O의 기능 복제 방지율은 측정하지 않았다. [실험 설계와 결과](https://arxiv.org/html/2606.11755v1#S4)

**직접 확인한 재현성 주의점**　[교차 로직](https://github.com/security-pride/Acoda/blob/55c3047244a77e7795b9ecde99b9b672f218b744/main.py#L344-L407)과 [변환 순서 처리](https://github.com/security-pride/Acoda/blob/55c3047244a77e7795b9ecde99b9b672f218b744/main.py#L142-L162)를 분리해 실제 변환기 대신 단순히 A, B를 기록하는 모의 함수를 넣었다. 부모 A와 제공자 B의 자식은 이력에 `[A, B]`가 남았지만 원본에 B만 호출됐다. 공개 코드의 이 경로에서는 기록한 이력만으로 생성물을 재현하기 어렵다. 논문 실험의 오류까지 확인한 것은 아니다. 또한 [평가 코드](https://github.com/security-pride/Acoda/blob/55c3047244a77e7795b9ecde99b9b672f218b744/evaluator/evaluators.py#L191-L220)는 거부 여부가 애매할 때 무작위 판정을 할 수 있다. 자체 평가에서는 실제 결과물 해시와 시험 증거를 저장하고, 판정 불가를 별도 집계한다.

## 4. arXiv 2605.30677에서 배울 점

[Crawford와 McClure의 연구](https://arxiv.org/html/2605.30677v1)는 역공학 에이전트가 분석 중 접하는 간접 프롬프트 인젝션을 탐지하는 문제를 다룬다. Cline, GhidraMCP, Qwen3-8B를 중심으로 한 실험에서 정규식과 신경망 분류기를 비교했다.

- 논문 표 I에서 분류기 재현율은 1.000, 정규식은 0.600이었다. 이는 별도 시험 데이터에 대한 탐지 지표다.
- 표 II의 기본 예제에서 분류기는 문자열 목록 20개를 모두 탐지했지만, 디컴파일 함수 단위에서는 24개 중 15개를 탐지했다. 관찰 단위가 달라지면 성능도 달라진다. [결과와 한계](https://arxiv.org/html/2605.30677v1#S3)
- **앱 개발팀에 해당하는 부분**　CI에서 LLM이 의존성, 리소스, 로그를 읽는 경우 이를 신뢰할 수 없는 입력으로 취급한다. 분석 작업에 배포 서명 키나 운영 인증 정보를 제공하지 않는다. 발견한 사실은 빌드 기록, 구조화된 검사 결과, 동작 테스트와 대조한다. 앱에 분석 방해 문구를 넣는 것을 제품 방어로 채택할 근거는 부족하다.

## 5. 0xdkay 글을 제품 평가에 적용하기

[한국어 원문](https://0xdkay.me/posts/ai-reverse-engineering-and-binary-patching-ko/) · [영문판](https://0xdkay.me/posts/ai-reverse-engineering-and-binary-patching/)

글에서 유용한 구분은 원본 소스와 비슷하게 보이는 정도, 사용자가 체감하는 동작의 일치, 드문 예외 경로까지 포함한 정확성이 서로 다르다는 점이다. 글에서 인용한 [BAR 2026 논문](https://www.ndss-symposium.org/wp-content/uploads/bar2026-58.pdf#page=5)에서는 전용 VM을 사용한 CTF 문제 8개 중 6개가 풀렸다. CTF의 정답 획득과 상용 앱 복제는 범위가 달라 수치를 서로 대입할 수 없다. VM 도입만으로 평가를 끝내기 어려운 근거로 해석한다.

예를 들어 상품 순위 기능은 화면과 일반 입력의 결과만 비슷해도 경쟁사가 모방 효과를 얻을 수 있다. 개발팀이 배포본을 변경할 때는 동점, 반올림, 빈 입력, 이전 버전 데이터까지 정확해야 한다. **외부 모방 난이도와 내부 회귀 테스트의 합격선을 서로 다르게 잡는다.**

## 6. iOS에 적용하는 순서

### 1단계 · 배포본에서 불필요한 단서부터 없앤다

[REA의 Apple 인벤토리 문서](https://github.com/morluto/rea/blob/22f3292724fdc3f0011ceadfdda230f961cbdb59/docs/guides/apple/apple-application-analysis.md#L1-L18)를 보면 파일 경로, 해시, 포맷, 프레임워크 구성만으로도 앱 구조에 대한 가설을 세울 수 있다. 이 기능만으로 런타임 호출을 입증하지는 않는다. 다음은 앱 소유자의 빌드 과정에서 확인할 사항이다.

| 확인 지점 | 실행할 일 | 통과 조건 |
|---|---|---|
| Xcode Release / Archive | 실제 배포 구성에서 `DEBUG_INFORMATION_FORMAT`, `DEPLOYMENT_POSTPROCESSING`, `STRIP_INSTALLED_PRODUCT`, `STRIP_STYLE`을 확인한다. | 각 실행 파일·프레임워크의 dSYM을 UUID별로 내부 보관하고 테스트 크래시를 코드 위치까지 복원할 수 있다. |
| 앱·위젯·확장·내부 SDK | 최종 번들에서 개발 설정, 테스트용 JSON·DB, 서버 비밀키, 실사용 토큰, 소스맵 원문, 실수로 들어간 dSYM을 점검한다. | 재사용 가능한 비밀값과 불필요한 테스트 데이터가 없고, 검사 실패나 대상 누락이 따로 기록된다. |
| Swift 및 Objective-C | 제품 규칙을 드러내는 내부 타입·메서드명만 후보로 선정한다. `@objc`, selector, KVC, 스토리보드, nib, 리플렉션, `Codable`과 영속 데이터의 키는 먼저 의존성을 확인한다. | 기존 설치에서 업데이트, 저장 데이터 복원, 딥링크, 화면 로딩, 확장 통신과 API 직렬화가 정상이다. |
| 로그와 오류 | 정책식·가중치가 드러나는 디버그 문구를 배포에서 제외한다. 고객 지원용 오류 ID와 내부 원인표를 나눈다. | 사용자 안내와 내부 장애 추적이 가능하며, 앱 안에 상세 규칙과 민감한 값이 남지 않는다. |
| 서명과 심사 | 필요한 변환은 정상 빌드·서명 과정 안에서 끝낸다. 서명된 앱을 읽기 전용으로 점검한다. | 설치·업데이트·시작 테스트가 통과한다. 심사에서 설명하지 않은 동작이나 기능을 바꾸는 원격 실행 코드가 없다. |

[Apple 빌드 설정](https://developer.apple.com/documentation/xcode/build-settings-reference) · [dSYM과 UUID](https://developer.apple.com/documentation/xcode/building-your-app-to-include-debugging-information) · [OWASP의 iOS 메타데이터 주의점](https://mas.owasp.org/MASTG/knowledge/ios/MASVS-RESILIENCE/MASTG-KNOW-0089/) · [Apple 로깅](https://developer.apple.com/documentation/os/osloginterpolation) · [심사 지침 2.3.1, 2.5.1, 2.5.2](https://developer.apple.com/app-store/review/guidelines/)

심벌 정리 후에도 실행에 필요한 Swift 타입과 Objective-C 메타데이터가 남을 수 있다. 이름 변경은 원본 소스의 유지보수성을 해치지 않도록 빌드 복사본에서 시험하고 버전별 대응표를 내부에 보관한다. VM을 사용했다는 사실만으로 심사 결과를 예단하지 않는다.

### 2단계 · 보호 자산에 따라 설계를 선택한다

**서버가 있는 경우**　예를 들어 고급 추천 결과를 제공하는 기능이라면 다음과 같이 나눈다.

1. 앱은 입력 정규화와 화면 표시를 담당한다. 서버가 최종 순위와 동점 처리 규칙을 적용한다. 원시 입력 전송이 민감하면 기기에서 필요한 특징만 계산하거나 로컬 처리를 유지한다. 응답에는 화면에 필요한 결과만 포함한다.
2. 서버는 인증된 사용자, 대상 리소스, 구독 상태, 사용량을 작업마다 확인한다. 클라이언트가 보낸 `isPremium`을 권한의 근거로 삼지 않는다. 제3자 서비스의 장기 비밀은 서버에 두고 사용자에게 공개되는 식별자와 구분한다. [OWASP 인가 원칙](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [앱 내 비밀값 관리](https://mas.owasp.org/MASWE/MASVS-STORAGE/MASWE-0004/)
3. 실제 구독 기능이 있다면 검증된 StoreKit 거래와 계정의 연결을 관리한다. 환불·해지 후 잔여 유효기간·만료·복원·계정 전환을 구분한다. 서버 제공 기능에는 [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi/get-all-subscription-statuses)를, 기기에서의 권한 표시는 상품 성격에 따라 [Transaction.currentEntitlements](https://developer.apple.com/documentation/storekit/transaction/currententitlements)를 검토한다. 소모성 상품은 별도 처리한다.
4. 요청 위조·자동화로 인한 손실이 크면 App Attest를 고가치 요청에 우선 적용한다. 초기 키 증명을 서버에서 검증해 공개키를 등록한다. 이후 일회용 챌린지와 실제 요청 내용을 묶어 assertion을 만들고, 서버에서 서명·앱 식별값·챌린지·증가하는 카운터를 검증한다. 계정과 작업을 대조하고 재시도·동시 요청으로 중복 지급되지 않도록 한다. 미지원 환경과 일시 장애는 별도 정책으로 처리하고 처음에는 관측 모드로 오탐을 확인한다. [등록](https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity) · [서버 검증](https://developer.apple.com/documentation/devicecheck/validating-apps-that-connect-to-your-server) · [지원 여부](https://developer.apple.com/documentation/devicecheck/dcappattestservice/issupported)

App Attest는 서버가 요청의 출처를 판단하는 신호다. 사용자의 권한은 따로 확인해야 하며 정적 분석을 막지는 않는다. 정상 사용자도 반복 조회로 규칙을 추정할 수 있어 응답 정보량과 계정별 호출량을 함께 관리한다.

**오프라인이 필수인 경우**　먼저 기능 한 곳에서 정책 결정, 대량 연산, 출력 포맷을 나눠 본다. 예를 들어 사진 보정 앱에서 매 픽셀에 적용하는 루프는 그대로 두고 프리셋을 선택하는 드문 계산과 제품 고유 보정표가 어디에서 드러나는지 확인한다. 보정표 자체가 핵심이고 앱에 그대로 들어 있다면 함수명 변경의 효과는 작다. 모듈 분리는 측정과 범위 관리를 돕지만 그 자체로 기밀성을 보장하지 않는다.

- 서버에서 내려받는 규칙 데이터가 있다면 버전·유효기간·서명 검사를 고려한다. 서명은 변조 판단에 쓰며 규칙의 내용을 숨기지 않는다. 장기간 오프라인에서는 최신 권한 회수나 규칙 변경을 언제 반영할지 명시한다.
- Core ML 가중치가 핵심인 앱은 [Apple 모델 암호화](https://developer.apple.com/documentation/coreml/encrypting-a-model-in-your-app)를 후보로 둔다. [최초 로드 시 키 수신](https://developer.apple.com/videos/play/wwdc2020/10152/?time=1203)이 필요하므로 첫 실행부터 네트워크 없이 동작해야 한다면 먼저 확인한다.
- React Native나 웹 리소스가 있으면 별도 소스맵과 인라인 원문을 모두 검사한다. `.jsbundle`과 Hermes, Flutter의 AOT 코드, Unity의 데이터 파일은 각각 해당 빌드 체계에 맞춰 검사 범위를 선언한다. 한 형식의 점수를 다른 형식에 그대로 적용하지 않는다.

### 3단계 · 한 기능으로 효과와 비용을 비교한다

**예시 실험**　자체 소유 앱의 순위 계산을 대상으로 한다. 아래 숫자는 초기 설계 예시이며 관측 결과가 아니다.

| 비교본 | 바꾸는 항목 | 확인할 효과 |
|---|---|---|
| A | 현재 Release 기준본 | 현재 드러나는 규칙과 정상 성능 |
| B | 불필요한 리소스·로그·설정·심벌 정리 | 비용이 작은 변경만으로 줄어든 노출 |
| C | B에 핵심 모듈의 이름·문자열 선별 변경 추가 | 동작 추정이 더 어려워지는지, 호환성 비용은 얼마인지 |
| D | 서버가 가능할 때 B에서 최종 판정만 서버로 분리 | 오프라인 복제 한계와 네트워크·개인정보 비용 |

1. **내부 정상성**　일반 60개, 경계 25개, 오류·이전 버전 15개 등 비공개 사례를 준비한다. 동점·빈 값·최댓값·반올림을 포함한다. 원본과 후보의 결과를 대조하고 부동소수점 허용 오차를 먼저 정한다. 의도하지 않은 차이가 있으면 후보를 보류한다.
2. **복제 난이도**　공개 예시와 사내 평가용 비공개 사례를 분리한다. 앱 화면과 공개 입출력만 제공한 조건, 여기에 승인된 자체 배포본을 더한 조건을 비교한다. 모델·시간·도구·질문 예산을 동일하게 하고 각 조건을 독립적으로 반복한다. 서버 기능은 네트워크 접근 조건도 일치시킨다.
3. **채점**　일반 사례와 경계 사례별 결과 일치율, 상위 3개 항목의 순서 일치율, 핵심 규칙을 맞힌 수, 소요 시간과 토큰을 구분해 기록한다. 모델 거부, 도구 장애, 시간 초과, 잘못된 결과는 별도 집계한다.
4. **운영 비용**　같은 실기기와 OS에서 시작 시간, 기능 지연 중앙값·p95, 메모리, 발열, 설치 크기, 크래시 복원 여부를 비교한다. 서버 도입 시 오프라인 오류, 네트워크 지연, 정상 사용자의 거절률을 더한다.
5. **결정**　화면과 공개 입출력만으로도 재현율이 높으면 바이너리 변환의 추가 이득이 작다. 배포본을 줬을 때만 재현율이 오르면 추가로 드러나는 단서를 먼저 제거한다. 시간만 증가했다면 지연 효과로 기록한다. 보안상 중요한 권한 검사가 실패하거나 정상 동작·복구 능력이 나빠지면 해당 후보는 출시하지 않는다.

### 의존성 채택 전 확인

검토 시점 [BLA](https://github.com/qybaihe/bla/blob/7e00cf9f4a629c8aa8d8802ab05d671186497295/LICENSE)와 [ANTI-REA](https://github.com/chldbwnstm/ANTI-REA/blob/0e8156352a3f5da494b15ee61f222df4d0722d23/LICENSE)는 MIT 라이선스다. [ACODA 저장소](https://github.com/security-pride/Acoda/tree/55c3047244a77e7795b9ecde99b9b672f218b744)에서는 별도 LICENSE 파일을 확인하지 못했다. 코드 재사용 전에는 권리자의 허용 범위를 확인한다. [GitHub 라이선스 안내](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)

**권고안**　첫 변경은 B까지 진행하고, 핵심 기능의 재현에 실제로 도움이 된 단서가 남을 때 C를 비교한다. 서버의 권한 검사나 비밀키 관리에 문제가 있다면 이를 우선 해결한다. ANTI-REA의 iOS 이식은 로컬에서 반드시 실행해야 하는 중요 연산이 남고 더 단순한 대책의 한계가 확인될 때 별도 개발 과제로 판단한다.
