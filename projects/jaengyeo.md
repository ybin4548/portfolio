[<- 포트폴리오 메인으로](../README.md)

# 포트폴리오 — 쟁여 (JaengYeo)

## 1. 프로젝트 개요

쟁여는 자취생이 식재료와 생활용품 재고를 **빠르게 등록**하고 **한눈에 관리**할 수 있는 iOS 앱입니다. **바코드, 영수증 OCR, AI 사물인식**으로 등록 과정을 간소화하고, **유통기한 임박·재고 부족 알림**으로 놓치는 물건 없이 관리할 수 있도록 설계했습니다. **App Store에 출시**하여 유저 테스트를 진행하고 **1.1 업데이트까지 배포**를 완료했습니다.

| 항목 | 내용 |
|------|------|
| 프로젝트명 | 쟁여 (JaengYeo) |
| 프로젝트 유형 | 팀 프로젝트 (iOS 개발자 2, 디자이너 1) |
| 개발 기간 | 2025.03.31 ~ 2025.05.07, 약 5주 |
| 플랫폼 | iOS 17.0+ |
| 담당 역할 | 등록 시스템, 위젯, 오프라인 동기화, Push 알림, 아키텍처 설계, 백엔드 |
| 주요 기술 | Swift, UIKit, RxSwift, SnapKit, CoreData, Supabase, WidgetKit, APNs |
| GitHub | https://github.com/JAENGYEO/JaengYeo |
| 앱스토어 링크 | https://apps.apple.com/app/%EC%9F%81%EC%97%AC/id6763179807 |

## 2. 프로젝트를 시작한 이유

자취를 하다 보면 집에 뭐가 있는지 몰라 같은 물건을 또 사거나, 냉장고 속 식재료의 유통기한을 놓쳐 버리는 일이 반복됩니다. 기존 재고 관리 앱들은 이 문제를 해결할 수 있지만, **상품을 등록하는 과정이 복잡해서** 결국 오래 쓰지 못하고 방치하게 됩니다.

**등록이 번거로우면 데이터가 쌓이지 않고, 데이터가 없으면 관리 기능과 알림이 무의미해집니다.** 결국 재고 관리 앱의 핵심은 **"등록을 얼마나 쉽게 만드느냐"** 에 달려 있다고 판단했습니다.

이 문제를 해결하기 위해 쟁여는 **바코드, 영수증, AI 사물인식** 등 카메라 중심의 빠른 등록을 제공하고, **유통기한 임박·재고 부족 알림**으로 등록된 데이터가 실제 생활에서 가치를 갖도록 하는 것을 목표로 시작했습니다.

## 3. 사용자가 겪는 문제

재고 관리 앱을 사용하는 자취생은 대부분 다음과 같은 문제를 겪습니다.

- **중복 구매**: 집에 뭐가 있는지 몰라 같은 물건을 또 사는 경험
- **유통기한 관리 실패**: 냉장고 뒤에서 상한 음식이 발견되는 문제
- **입력의 번거로움**: 상품명, 수량, 카테고리를 일일이 직접 입력해야 해서 지속 사용이 어려움
- **재고 파악의 어려움**: 식재료와 생활용품이 섞여 있어 현재 상태를 한눈에 확인하기 어려움

## 4. 해결하고자 한 방향

쟁여는 다음 방향으로 문제를 해결하고자 했습니다.

- **바코드, 영수증, AI 인식**으로 직접 입력 없이 상품을 등록할 수 있게 하기
- **식재료/생활용품 카테고리 분류**와 중분류/소분류 체계로 재고를 구조적으로 관리하기
- **유통기한 임박·재고 부족 알림**을 서버에서 자동 발송하여 앱을 켜지 않아도 놓치지 않게 하기
- **오프라인에서도 등록과 조회가 가능**하도록 로컬 우선 저장 후 네트워크 복귀 시 자동 동기화하기
- **위젯**으로 앱에 진입하지 않고도 수량 조절과 재고 확인이 가능하게 하기

## 5. 주요 기능

### 5.1 상품 등록 시스템

사용자가 직접 입력하는 시간을 줄이기 위해 **바코드 스캔, 영수증 OCR, AI 사물인식, 직접입력** 4가지 등록 경로를 제공합니다.

- **바코드 스캔**: AVCaptureMetadataOutput으로 **EAN8, EAN13**(국내 유통 상품 표준), **UPCE**(해외 수입 상품), **Code128**(물류/택배 바코드) 형식을 감지하여 국내외 대부분의 상품 바코드를 인식할 수 있도록 했습니다. 감지된 바코드는 **Edge Function (서버리스 API)** 을 통해 상품명과 제조사를 자동 입력하며, 다중 바코드는 **Swift TaskGroup**으로 병렬 조회**하여 응답 시간을 단축했습니다.
- **영수증 OCR**: Apple **Vision Framework**의 VNRecognizeTextRequest로 한국어/영어 텍스트를 추출한 뒤, AI가 상품 정보를 구조화합니다. 이미지를 직접 AI에 보내는 대신 **OCR로 텍스트를 먼저 추출**하여 input/output 토큰을 절감하고 인식 정확도를 높였습니다. AI 파싱은 **Protocol 기반 이중 구조**로 설계하여, iOS 26+ 환경에서는 **FoundationModels로 온디바이스 처리**하고 그 외에는 **GPT-4o-mini Edge Function**을 사용합니다. GPT 단독 사용 시 **API 비용과 외부 의존이 커지는 문제**를 해결하면서, Apple 공식 프레임워크 지원 시 자연스럽게 전환할 수 있도록 했습니다.
- **AI 사물인식**: 촬영한 상품 이미지를 **512px 리사이즈, 60% 품질로 압축** 후 GPT-4o-mini Vision API로 전송합니다. 원본 이미지를 그대로 보내면 **API 요청 크기가 커져 응답 시간과 비용이 증가**하기 때문에, 인식에 필요한 수준의 해상도만 유지하면서 전송 크기를 줄였습니다.
- **직접입력**: 빈 폼으로 즉시 상세 입력 화면에 진입하여 **상품명, 수량, 카테고리, 유통기한, 사진** 등을 직접 등록할 수 있습니다. AI 인식이 어려운 상품이나 소량 등록 시 활용합니다.

4가지 경로 모두 **RegisterFormData라는 단일 모델로 출력을 통일**하여 이후 검토 → 상세입력 → 저장 흐름을 공유합니다. AI가 틀릴 수 있으므로, 완전 자동이 아닌 **사용자가 검토 후 저장하는 반자동 흐름**을 선택했습니다. 빠른 등록 토글을 켜면 검토를 생략하고 즉시 저장할 수도 있습니다.

```mermaid
graph LR
    A[바코드 스캔] --> E[RegisterFormData]
    B[영수증 OCR] --> E
    C[AI 사물인식] --> E
    D[직접입력] --> E
    E --> F[검토 화면]
    F --> G[상세 입력]
    G --> H[저장]
    E -.->|빠른 등록| H
```

### 5.2 위젯

앱에 진입하지 않고도 홈 화면에서 재고 정보를 확인하고 주요 기능을 실행할 수 있도록 **5종의 위젯**을 개발했습니다.

- **수량 조절 위젯**: 위젯 레이아웃 상 **한 화면에 표시할 수 있는 상품은 5개가 적당**하다고 판단했는데, 위젯 생성 시마다 매번 상품을 선택하게 하면 번거롭고 동일한 구성을 반복해야 합니다. 이를 해결하기 위해 **앱 내부에서 프리셋**(예: "냉장식품 세트", "욕실용품")을 미리 생성해두고, 위젯에서는 **AppIntentConfiguration**으로 프리셋만 선택하는 방식을 채택했습니다. **같은 위젯을 서로 다른 프리셋으로 여러 개 생성**하면 카테고리별 재고를 한번에 관리할 수 있습니다. 수량은 **AppIntent**로 위젯 내에서 직접 증감하며, 변경 시 **syncStatus를 pendingUpload로 설정**하여 앱 실행 시 서버에 자동 반영됩니다.
- **재고 부족 / 유통기한 임박 위젯**: 알림 설정된 상품 중 **재고가 임계값 이하**이거나 **유통기한이 3일 이내**인 상품을 목록으로 표시합니다. 탭하면 **딥링크로 앱의 해당 목록 화면에 직접 진입**합니다.
- **장바구니 위젯**: 앱의 **구매 예정 목록에서 등록한 상품**을 위젯에 표시합니다. 구매 예정 목록은 기존 등록 상품을 검색해서 추가하거나 신규 항목을 직접 입력하여 관리하는 기능으로, 위젯에서 탭하면 앱의 장바구니 화면으로 이동하여 **수량 조절 및 구매 확정**까지 이어갈 수 있습니다.
- **카메라 바로가기 위젯**: 바코드, 영수증, AI인식, 직접입력 모드별 버튼을 제공하며, **탭하면 딥링크를 통해 앱이 해당 카메라 모드로 바로 진입**하여 별도의 모드 선택 없이 즉시 촬영을 시작할 수 있습니다.

위젯은 앱과 **별도 프로세스**로 실행되기 때문에 앱의 CoreData에 직접 접근할 수 없습니다. 이를 해결하기 위해 **App Group 공유 Container**로 동일한 SQLite에 접근하되, 위젯 전용 경량 접근 레이어인 **WidgetDataStore**를 별도로 구현했습니다. 앱에서 CoreData가 저장되면 **NSManagedObjectContextDidSave 옵저버**로 모든 위젯 타임라인을 자동 갱신합니다.

```mermaid
graph LR
    A[앱 CoreData 저장] -->|NSManagedObjectContextDidSave| B[WidgetCenter.reloadAllTimelines]
    B --> C[Provider.timeline 재호출]
    C --> D[WidgetDataStore.fetch]
    D --> E[위젯 UI 갱신]
    
    F[위젯 AppIntent] -->|수량 증감| G[WidgetDataStore.updateQuantity]
    G -->|syncStatus: pendingUpload| H[앱 실행 시 서버 동기화]
    G --> B
```

### 5.3 오프라인 동기화

자취생이 마트나 편의점처럼 **네트워크가 불안정한 환경에서도 등록과 조회가 가능**해야 했습니다. 서버에만 의존하면 오프라인에서 아무것도 할 수 없고, 로컬에만 저장하면 멀티디바이스 확장이 불가능합니다.

이를 해결하기 위해 **CoreData 로컬 우선 저장 + Supabase 자동 동기화** 구조를 설계했습니다. 모든 CRUD는 CoreData에 즉시 반영되어 **UI가 네트워크 상태와 무관하게 즉시 갱신**되고, 각 레코드는 **syncStatus** 3가지 상태로 관리됩니다.

- **synced**: 서버와 동기화 완료
- **pendingUpload**: 로컬에서 생성/수정되었으나 서버에 미반영
- **pendingDelete**: 로컬에서 삭제 표시되었으나 서버에 미반영

**NWPathMonitor**가 네트워크 복귀를 감지하면 **SyncManager**가 자동으로 동기화를 시작합니다. pendingUpload 항목은 Supabase에 **upsert**하고, pendingDelete 항목은 서버에서 **soft delete** 처리 후 로컬에서 **hard delete**로 정리합니다. 동기화 실패 시 상태가 유지되어 **다음 네트워크 연결에서 자동 재시도**됩니다.

```mermaid
stateDiagram-v2
    [*] --> pendingUpload: 생성/수정
    pendingUpload --> synced: 서버 upsert 성공
    synced --> pendingUpload: 수정 발생
    synced --> pendingDelete: 삭제 발생
    pendingDelete --> [*]: 서버 soft delete + 로컬 hard delete
```

### 5.4 Push 알림

사용자가 **앱을 켜지 않는 상태에서도 유통기한 임박과 재고 부족 알림**이 와야 합니다. 로컬 알림(UNUserNotificationCenter)은 앱 실행 중에만 동작하여 앱 종료 상태에서는 알림이 불가능하므로, **Supabase Edge Function + pg_cron (DB 기반 스케줄러)** 을 통한 서버 APNs 발송 방식을 채택했습니다.

**pg_cron**이 매일 3회 Edge Function을 자동 실행합니다.

| 시간 (KST) | 타입 | 내용 |
|------------|------|------|
| 19:00 | expiry_evening | **내일** 유통기한 만료 상품 알림 |
| 12:00 | expiry_noon | **오늘** 유통기한 만료 상품 알림 |
| 10:00 | low_stock | 재고 부족 상품 알림 |

- **당일 중복 방지**: **notification_logs** 테이블에서 당일 성공 발송 기록이 있으면 같은 상품에 대해 재발송하지 않습니다.
- **피보나치 백오프 (재고 부족)**: 사용자가 재고를 업데이트하지 않을 경우 **[1, 2, 3, 5, 8]일 간격**으로 최대 5회 발송 후 중단합니다. 너무 자주 보내서 피로감을 주지 않으면서도 필요한 정보는 전달하는 균형을 잡았습니다.
- **한글 조사 처리**: 유니코드 받침 판별로 "계란**이**", "우유**가**"처럼 자연스러운 알림 메시지를 생성합니다.
- **알림 탭 → 화면 진입**: 알림을 탭하면 **딥링크를 통해 해당 목록 화면으로 바로 이동**합니다.

```mermaid
graph LR
    A[pg_cron] -->|매일 3회| B[Edge Function]
    B --> C{조건 확인}
    C -->|유통기한 임박| D[APNs 발송]
    C -->|재고 부족| D
    D --> E[notification_logs 기록]
    D --> F[iOS 알림 수신]
    F -->|탭| G[딥링크로 앱 화면 진입]
```

## 6. 기술 스택

| 기술 | 선택 이유 |
|------|----------|
| **Swift + UIKit** | 재고 조회, 등록, 상세, 모달, 바텀시트 등 **다양한 화면 흐름을 세밀하게 제어**하기 위해 선택 |
| **RxSwift + RxCocoa** | **ViewModelProtocol**을 정의하여 **Input/Output/transform 패턴을 추상화**해두고, UI 이벤트부터 CoreData 변경 감지까지 **비동기 흐름을 선언적으로 일관되게 처리**할 수 있어 도입 |
| **SnapKit** | NSLayoutConstraint 대비 가독성이 높고, **비율 기반 레이아웃(multipliedBy)** 구현이 용이하여 다양한 기기 대응에 유리 |
| **CoreData** | Apple 네이티브로 **NSFetchedResultsController를 통한 실시간 변경 감지**가 가능하고, **App Group 공유**로 위젯과 동일 DB를 사용할 수 있어 선택 |
| **Supabase** | **Auth, DB, Edge Function (서버리스 API), pg_cron (DB 기반 스케줄러)** 을 하나의 플랫폼에서 제공하여 별도 서버 구축 없이 백엔드 구성 가능 |
| **WidgetKit + AppIntent** | iOS 네이티브 위젯 프레임워크로, **AppIntent를 통해 위젯 내에서 직접 수량 증감** 같은 상호작용을 구현할 수 있어 채택 |
| **APNs + pg_cron** | 앱 종료 상태에서도 알림을 발송해야 했기 때문에 **서버 기반 푸시**가 필수. pg_cron으로 매일 자동 실행하고 APNs로 발송하여 **외부 서비스(FCM 등) 의존 없이** 구현 |
| **Vision Framework** | 영수증 OCR에서 **온디바이스로 한국어/영어 텍스트를 추출**할 수 있어 개인정보 보호와 네트워크 비용 절감에 유리 |
| **FoundationModels** | iOS 26+ 환경에서 **GPT 없이 온디바이스 AI 파싱**이 가능하여, API 비용 절감과 외부 의존 제거를 위한 대체 경로로 설계 |
| **MVVM + Coordinator** | ViewController의 비대화를 방지하고, **화면 전환 책임을 Coordinator로 분리**하여 ViewModel은 비즈니스 로직에만 집중할 수 있는 구조. **Protocol 기반 의존성 주입(DIP)** 으로 결합도를 낮춤 |

## 7. 아키텍처

쟁여는 **MVVM + Coordinator + RxSwift** 구조를 기반으로 구현했습니다.

```
Coordinator
  └ ViewModel 생성 및 의존성 주입, 화면 전환
ViewController
  └ lifecycle 관리, View 주입(loadView), ViewModel 바인딩(bind)
View
  └ UI 컴포넌트 선언, SnapKit 레이아웃
ViewModel
  └ Input/Output/transform 패턴으로 비즈니스 로직 처리
Manager / Repository (Protocol)
  └ CoreData 접근, Supabase API 통신, 동기화
```

```
AppCoordinator
├── HomeCoordinator       (홈 탭)
├── RegisterCoordinator   (등록 탭)
├── StockCoordinator      (재고 탭)
└── CartCoordinator       (장바구니)
```

```mermaid
graph TD
    AC[AppCoordinator] --> HC[HomeCoordinator]
    AC --> RC[RegisterCoordinator]
    AC --> SC[StockCoordinator]
    AC --> CC[CartCoordinator]
    
    HC --> HVM[HomeViewModel]
    RC --> RVM[RegisterViewModel]
    SC --> SVM[StockViewModel]
    CC --> CVM[CartViewModel]
    
    HVM --> CDP[CoreDataManager Protocol]
    RVM --> CDP
    SVM --> CDP
    CVM --> CDP
    
    HVM --> SMP[SyncManager Protocol]
    RVM --> AMP[AuthManager Protocol]
```

**구조를 이렇게 분리한 이유**

초기에는 ViewController가 **화면 생성, 전환, 데이터 처리를 모두 담당**하면서 코드가 비대해지고, 하나를 수정하면 어디까지 영향이 미치는지 예측하기 어려운 문제가 발생했습니다.

이를 해결하기 위해 다음 기준으로 책임을 분리했습니다.

- **ViewController**: lifecycle과 바인딩만 담당. UI 코드를 직접 작성하지 않음
- **View**: UI 컴포넌트 선언과 레이아웃만 담당. XxxView.swift로 ViewController와 분리
- **ViewModel**: **ViewModelProtocol**을 준수하여 Input/Output/transform 패턴으로 비즈니스 로직 처리
- **Coordinator**: ViewModel 생성 및 의존성 주입, 화면 전환 전담. ViewController는 다음 화면을 알지 못함
- **Manager / Repository**: **Protocol로 추상화(DIP)** 하여 ViewModel이 구체 타입이 아닌 추상화에 의존

이 구조로 변경한 후, **화면 전환 로직이 Coordinator로 집중**되어 딥링크, 탭 전환, 모달 등 복잡한 네비게이션을 한 곳에서 관리할 수 있게 되었고, ViewModel은 **Protocol에만 의존**하기 때문에 구현체가 변경되어도 수정이 필요하지 않은 구조가 되었습니다.

## 8. 데이터 모델링

CoreData 엔티티 6개로 데이터를 관리합니다.

| 엔티티 | 역할 | 주요 필드 |
|--------|------|----------|
| **ProductEntity** | 상품 | id, name, quantity, mainCategory, midCategoryId, subCategoryId, purchaseDate, expiryDate, syncStatus, imageUrl, caution, brand |
| **MidCategoryEntity** | 중분류 (보관 위치) | id, name, mainCategory, iconName, syncStatus |
| **SubCategoryEntity** | 소분류 (종류) | id, name, midCategoryId, thumbnailKey, syncStatus |
| **CartItemEntity** | 장바구니 항목 | id, referenceId, name, mainCategory, quantity |
| **WidgetPresetEntity** | 위젯 프리셋 | id, name, productIDsData (JSON 인코딩된 [UUID]) |
| **RecentSearchEntity** | 최근 검색어 | id, keyword, searchedAt |

**설계에서 고려한 점**

- **syncStatus 필드**: Product, MidCategory, SubCategory에 공통으로 적용하여 **오프라인 동기화 상태를 엔티티 레벨에서 관리**합니다.
- **카테고리 3단계 분리**: 대분류(식재료/생활용품) → 중분류(보관 위치) → 소분류(종류)로 계층화하여, 사용자가 **카테고리를 커스텀 편집**할 수 있으면서도 구조적으로 관리할 수 있도록 했습니다.
- **WidgetPresetEntity의 productIDsData**: CoreData는 UUID 배열을 직접 저장할 수 없으므로, **[UUID]를 JSON으로 인코딩하여 Data 타입으로 저장**하는 방식을 선택했습니다.
- **CartItemEntity의 referenceId**: 기존 등록 상품을 장바구니에 추가할 때 **원본 상품과의 참조 관계를 유지**하면서도, 신규 항목은 referenceId 없이 독립적으로 존재할 수 있도록 Optional로 설계했습니다.

## 9. 기술적 선택

### 9.1 AI 모델 선택 — Gemini vs GPT-4o-mini

초기에는 Gemini 2.5 Flash를 사용하여 사물인식을 구현했습니다. 그러나 Gemini는 **API 호출 비용이 후불 결제 구조**로 설계되어 있어, 개발 단계에서 비용 관리가 어렵고 예상치 못한 과금이 발생할 수 있었습니다. 반면 GPT-4o-mini는 **선불 토큰 충전 방식**으로 보유 중인 토큰을 활용할 수 있어 비용을 예측 가능한 범위 내에서 관리할 수 있었습니다. 비용 구조의 차이를 고려하여 **GPT-4o-mini를 채택**했습니다.

### 9.2 영수증 파싱 이중 구조 — FoundationModels / GPT-4o-mini

영수증 텍스트를 상품 정보로 구조화하는 AI 파싱에서, GPT-4o-mini만 사용할 경우 **모든 파싱 요청이 외부 API에 의존**하게 됩니다. API 비용이 누적되고, 네트워크 없이는 파싱이 불가능하며, 외부 서비스 장애 시 기능 전체가 중단될 수 있습니다. 이를 해결하기 위해 **ReceiptProtocol**을 정의하고, iOS 26+ 환경에서 Apple Intelligence가 사용 가능한 기기에서는 **FoundationModels로 온디바이스 처리**, 그 외에는 **GPT-4o-mini Edge Function**을 사용하도록 이중 구조로 설계했습니다. Protocol 기반이므로 향후 다른 AI 모델로 전환할 때도 **구현체만 교체**하면 됩니다.

### 9.3 OCR 선처리 후 AI 전달 — 이미지 직접 전송 vs 텍스트 추출 후 전달

영수증 이미지를 AI에 보내는 방식은 두 가지가 있었습니다. **이미지를 직접 전송**하면 구현이 단순하지만, Vision API의 이미지 토큰 비용이 텍스트 대비 높고 이미지 해석 과정에서 오인식이 발생할 수 있습니다. 반면 **Vision OCR로 텍스트를 먼저 추출**한 뒤 AI에 전달하면, input 데이터가 텍스트로 변환되어 **토큰 소비가 크게 줄고**, AI는 이미지 해석 없이 텍스트 구조화에만 집중하므로 **정확도도 향상**됩니다. OCR 추출은 Apple Vision Framework로 온디바이스 처리되어 추가 비용이 없으므로, **OCR 선처리 후 AI 전달 방식**을 채택했습니다.

### 9.4 Protocol 지향 설계 (DIP)

초기에는 ViewModel이 `CoreDataManager` 같은 **구체 타입에 직접 의존**했습니다. 이 경우 저장소 구현이 변경되면 ViewModel도 함께 수정해야 하고, 단위 테스트 시 Mock 객체로 대체하기 어려웠습니다. 이를 해결하기 위해 모든 Manager/Repository를 **Protocol로 추상화**하고, ViewModel은 **추상화에만 의존**하도록 변경했습니다. Coordinator가 구체 구현체를 생성하여 ViewModel에 주입하는 방식으로, **의존성 역전 원칙(DIP)** 을 적용했습니다. 이를 통해 구현체가 변경되어도 ViewModel은 수정이 필요하지 않고, 각 객체의 책임이 **인터페이스 수준에서 명시**되어 코드 가독성도 향상되었습니다.

### 9.5 오프라인 동기화 — Server-First vs Client-Wins vs CRDTs vs Last-Write-Wins

자취생이 마트나 편의점에서 네트워크 없이도 상품을 등록하고 조회할 수 있어야 했습니다. **Server-First**는 서버에만 저장하므로 단일 데이터 소스로 관리가 단순하지만, 네트워크 없으면 모든 기능이 불가능합니다. **Client-Wins**는 항상 로컬 데이터를 우선하여 오프라인 UX는 최적이지만, 멀티디바이스 환경에서 데이터가 산재될 수 있습니다. **CRDTs**는 충돌을 자동 병합할 수 있지만, 구현 복잡도가 높아 5주 개발 기간에 적합하지 않았습니다. **Last-Write-Wins**는 `updated_at` 기준으로 최신 데이터를 우선하여, 오프라인 UX를 보장하면서도 향후 멀티디바이스 확장 시 자연스럽게 적용할 수 있습니다. MVP 단계에서 단일 사용자 기준 충돌 가능성이 극히 낮다는 점을 고려하여 **CoreData 로컬 우선 + Last-Write-Wins**를 채택했습니다.

### 9.6 위젯 데이터 공유 — 앱 코드 직접 공유 vs App Group + WidgetDataStore 분리

위젯 Extension은 앱과 별도 프로세스로 실행되어 앱의 CoreData에 직접 접근할 수 없습니다. **앱 코드 직접 공유** 방식은 CoreDataManager를 위젯 타깃에 포함시켜 단일 코드베이스로 유지보수가 편하지만, 위젯 타깃에 앱 코드 의존성이 증가하고 빌드 시간이 늘어납니다. **App Group + WidgetDataStore 분리** 방식은 App Group 공유 Container로 동일한 SQLite에 접근하되, 위젯 전용 경량 접근 레이어를 별도로 구현합니다. 위젯은 읽기와 수량 증감 정도의 단순한 작업만 수행하므로, 앱의 전체 CoreDataManager를 가져올 필요가 없었습니다. **위젯 독립성과 빌드 효율**을 위해 WidgetDataStore 분리 방식을 선택했습니다.

### 9.7 등록 플로우 설계 — 모드별 독립 화면 vs 공용 플로우 재사용

상품 등록 경로가 바코드, 영수증, AI, 직접입력 4가지입니다. **모드별 독립 ViewController**를 만들면 각 모드의 수정 범위가 좁아 독립적으로 관리할 수 있지만, 저장 로직, 유효성 검증, 상세 입력 폼이 4곳에 중복됩니다. 하나의 검증 조건을 수정하면 4곳을 모두 변경해야 합니다. **공용 플로우 재사용** 방식은 모든 경로의 출력을 RegisterFormData 단일 모델로 통일하고, 이후 검토 → 상세입력 → 저장 흐름을 공유합니다. 모드별 차이는 데이터를 어떻게 만드느냐와 안내 문구뿐입니다. 코드 중복 제거와 유지보수성을 위해 **단일 모델 통합 방식**을 채택했으며, 새로운 등록 모드가 추가되어도 캡처 부분만 구현하면 됩니다.

### 9.8 알림 발송 방식 — 로컬 알림 vs 서버 APNs

사용자가 며칠씩 앱을 켜지 않아도 유통기한 임박과 재고 부족 알림이 발송되어야 합니다. **로컬 알림(UNUserNotificationCenter)** 은 구현이 간단하지만 앱 실행 중에만 동작하여 앱 종료 상태에서는 알림이 불가능합니다. **서버 APNs** 방식은 Supabase Edge Function이 pg_cron으로 매일 자동 실행되어 앱 상태와 무관하게 알림을 발송할 수 있습니다. Firebase Cloud Messaging(FCM)도 대안이었지만, Supabase 인프라 안에서 Edge Function + pg_cron + APNs로 **외부 서비스 의존 없이** 구현할 수 있어 서버 APNs를 채택했습니다. 재고 부족 알림은 **피보나치 백오프([1, 2, 3, 5, 8]일 간격)** 로 최대 5회 발송 후 중단하여, 알림 피로도와 정보 전달 사이의 균형을 잡았습니다.

## 10. 주요 문제 해결 사례

**문제 1. APNs 토큰 타이밍 이슈**

- **문제 상황**: 앱 실행 시 APNs 토큰이 서버에 등록되지 않아 **Push 알림이 발송되지 않는 문제**가 발생했습니다.
- **원인**: `didRegisterForRemoteNotificationsWithDeviceToken`이 **Supabase 클라이언트 초기화보다 먼저 호출**되어 토큰 전송 시점에 클라이언트가 아직 없었습니다.
- **해결**: **pendingTokenData 패턴**을 적용하여, 클라이언트 미초기화 시 토큰을 보관했다가 `config(client:)` 호출 시점에 재전송하도록 했습니다.
```swift
private var pendingTokenData: Data?

func config(client: SupabaseClient) {
    self.client = client
    if let tokenData = pendingTokenData {
        syncDeviceToken(tokenData: tokenData)
        pendingTokenData = nil
    }
}

func syncDeviceToken(tokenData: Data) {
    guard let client else {
        pendingTokenData = tokenData  // 클라이언트 없으면 보관
        return
    }
    // 정상 발송
}
```
- **결과**: 앱 실행 순서와 무관하게 토큰이 안정적으로 등록됩니다.

**문제 2. CoreData 마이그레이션 데이터 손상 위험**

- **문제 상황**: App Group 도입 시 기존 SQLite를 공유 Container로 이전해야 했는데, **이전 중 크래시가 발생하면 데이터가 유실**될 수 있었습니다.
- **원인**: `FileManager.copyItem`은 **비원자적 복사**로, 복사 도중 중단되면 파일이 절반만 복사된 상태로 남습니다. SQLite의 WAL/SHM 보조 파일도 별도 처리가 필요했습니다.
- **해결**: `NSPersistentStoreCoordinator.replacePersistentStore`로 변경하여 **원자적 교체**를 적용했습니다. 실패 시 원본이 그대로 유지되고, WAL/SHM 파일도 자동 처리됩니다.
```swift
try coordinator.replacePersistentStore(
    at: sharedURL,
    withPersistentStoreFrom: oldStoreURL,
    type: .sqlite
)
```
- **결과**: 마이그레이션 중 크래시가 발생해도 데이터 안전이 보장됩니다.

**문제 3. 카메라 초기화 지연 (7~8초)**

- **문제 상황**: `AVCaptureSession`에 video input, photoOutput, metadataOutput을 한 번에 구성하면서 카메라 진입에 **7~8초가 소요**되었습니다.
- **원인**: `beginConfiguration ~ commitConfiguration` 블록 안에서 모든 output을 동시 처리하면 세션 시작이 지연됩니다.
- **해결**: **2단계로 분리**했습니다. 1단계에서 input + photoOutput만 추가하고 `startRunning()`을 호출하여 **사용자에게 카메라 화면을 즉시 노출**합니다. 2단계에서 별도 `beginConfiguration` 블록으로 metadataOutput을 백그라운드에서 추가합니다.
```swift
// 1단계: 카메라 프리뷰 즉시 표시
session.addInput(videoInput)
session.addOutput(photoOutput)
session.commitConfiguration()
session.startRunning()

// 2단계: 바코드 감지를 별도 블록에서 추가
session.beginConfiguration()
session.addOutput(metadataOutput)
session.commitConfiguration()
```
- **결과**: 카메라 화면이 즉시 노출되어 사용자 체감 대기 시간이 해소되었습니다.

**문제 4. 바코드 중복 네비게이션**

- **문제 상황**: 바코드 스캔 시 여러 API 응답이 연속 도착하면 **RegisterItemListViewController가 nav stack에 중복 push**되었습니다.
- **원인**: 두 번째 push의 `listViewModel` weak ref가 첫 번째를 덮어써서 저장 실패까지 이어졌습니다.
- **해결**: push 진입 시 **nav stack에 이미 해당 ViewController가 존재하는지 guard**를 추가했습니다.
```swift
guard !navigationController.viewControllers
    .contains(where: { $0 is RegisterItemListViewController }) else { return }
```
- **결과**: 연속 응답이 도착해도 화면이 한 번만 push되고, 데이터 정합성이 유지됩니다.

**문제 5. CoreData 동시성 위반**

- **문제 상황**: CoreData `viewContext` 접근 시 **백그라운드 스레드에서 크래시**가 여러 곳에서 발생했습니다.
- **원인**: CoreData `viewContext`는 메인 스레드 전용인데, **NWPathMonitor 콜백**(SyncManager)과 **카테고리 시드 Task**(AppCoordinator)가 백그라운드 큐에서 viewContext에 접근하여 스레드 안전성을 위반했습니다.
- **해결**: 
  - **SyncManager**: `synchronize()` 및 하위 메서드 6개에 **`@MainActor`** 를 적용하여 메인 스레드 실행을 보장했습니다.
  - **카테고리 시드**: 모든 CoreData 쓰기를 **`await MainActor.run { ... }`** 으로 감쌌습니다.
```swift
// SyncManager — @MainActor로 메인 스레드 보장
@MainActor func synchronize() async {
    guard !isSyncing else { return }
    isSyncing = true
    defer { isSyncing = false }
    await syncPendingUploadProducts()
    await syncPendingDeleteProducts()
    // ...
}

// 카테고리 시드 — MainActor.run으로 감싸기
try await MainActor.run {
    try coreDataManager.createMidCategory(dto.toPayload())
}
```
- **결과**: 백그라운드 스레드에서의 viewContext 접근 크래시가 해소되었습니다. `performBackgroundTask` 방식도 검토했지만, 동기화 빈도와 데이터량이 작아 구현 복잡도를 낮추기 위해 `@MainActor`를 선택했습니다.

**문제 6. Supabase JWT 알고리즘 호환 문제**

- **문제 상황**: Sign in with Apple 연동 후 Edge Function 호출 시 **`401 UNAUTHORIZED_UNSUPPORTED_TOKEN_ALGORITHM`** 에러가 발생했습니다.
- **원인**: Supabase 키 포맷이 `eyJ...` JWT에서 `sb_publishable_` / `sb_secret_` 형태로 변경되면서, 게이트웨이가 **ES256 알고리즘의 JWT를 검증하지 못하는** 인프라 레벨 문제였습니다.
- **해결**: Edge Function을 **`--no-verify-jwt`로 배포**하여 게이트웨이 검증을 우회하고, 함수 내부에서 직접 **`supabase.auth.getUser()`로 인증 검증**하는 방식으로 전환했습니다.
```typescript
const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    global: { headers: { Authorization: authHeader } },
});
const { data: { user }, error } = await supabase.auth.getUser();
if (error || !user) return new Response(..., { status: 401 });
```
- **결과**: 인증이 정상 동작하며, 클라이언트에서 해결 불가능한 인프라 제한을 서버 측 내부 검증으로 우회했습니다.

**문제 7. GPT 영수증 파싱 타입 불일치**

- **문제 상황**: GPT 경로로 영수증 파싱 시 **"영수증 인식 실패"** 에러가 발생했습니다. FoundationModel 경로에서는 정상 동작했습니다.
- **원인**: GPT가 `estimatedQuantity`를 `"1"` (문자열) 또는 `"1개"` 형태로 반환하여 Swift의 `Int?` 타입과 불일치 → **JSONDecoder 전체 디코딩 실패**로 이어졌습니다.
- **해결**: Edge Function 프롬프트에 "integer로 반환" 명시 + 클라이언트에서 **커스텀 디코딩**을 적용하여 문자열이 와도 숫자를 추출하도록 했습니다.
```swift
init(from decoder: Decoder) throws {
    if let intValue = try? container.decodeIfPresent(Int.self, forKey: .estimatedQuantity) {
        estimatedQuantity = intValue
    } else if let strValue = try? container.decodeIfPresent(String.self, forKey: .estimatedQuantity) {
        estimatedQuantity = Int(strValue.filter { $0.isNumber })
    } else {
        estimatedQuantity = nil
    }
}
```
- **결과**: 프롬프트 강화만으로는 GPT 응답 형식을 100% 보장할 수 없으므로, **클라이언트 방어적 디코딩**으로 안정성을 확보했습니다.

## 11. 본인이 집중한 부분

이 프로젝트에서 가장 집중한 부분은 단순한 기능 구현보다 **데이터가 어디서 만들어져서 어디로 흘러가는지를 먼저 설계**하는 것이었습니다.

등록 시스템을 만들 때 4가지 입력 경로를 각각 구현하면 빠르게 동작은 하지만, 저장 로직과 검증 로직이 4곳에 흩어지게 됩니다. 처음에는 모드별로 따로 만들다가 **코드가 반복되는 것을 느끼고**, 모든 경로의 출력을 RegisterFormData 하나로 합류시키는 구조로 전환했습니다. 이후 빠른 등록 토글이나 등록 완료 화면 같은 기능을 추가할 때 **한 곳만 수정하면 4가지 모드에 자동 반영**되는 것을 경험하면서, 데이터 모델을 먼저 정의하는 것이 화면을 먼저 만드는 것보다 결과적으로 빠르다는 것을 배웠습니다.

오프라인 동기화에서는 처음부터 syncStatus 상태 머신을 정의하고 시작했는데, 이전 프로젝트에서 네트워크 에러 처리를 화면마다 따로 작성하다가 **일관성이 깨지는 경험**을 했기 때문입니다. 상태를 먼저 정의해두니 "이 레코드가 지금 어떤 상태인가"를 코드 어디서든 판단할 수 있었고, SyncManager는 상태만 보고 동작하면 되어 **UI와 동기화 로직이 완전히 분리**되었습니다.

책임 분리 측면에서는 프로젝트 초기에 ViewController가 비대해지는 문제를 겪고 Coordinator 패턴과 Protocol 기반 DI를 도입했습니다. 그런데 프로젝트가 진행되면서 **CoreDataManager에 모든 엔티티의 CRUD가 집중**되어 1,200줄이 넘는 문제를 만났습니다. ViewController의 책임은 분리했지만 데이터 레이어에서 같은 문제가 반복된 것입니다. 이를 통해 CoreDataManager를 설계할 때도 **모든 엔티티의 데이터 처리를 하나의 객체에 집중시키는 것이 아니라 도메인별로 책임을 분리**하여 비대화를 방지하고 유지보수의 용이성을 높여야 한다는 것을 알게 되었습니다. 현재는 제너릭 Repository 패턴으로 리팩토링을 진행하며 더 나은 구조를 찾아가고 있습니다.

## 12. 배운 점

이 프로젝트를 통해 가장 크게 배운 점은 **동작하는 코드를 만드는 것과 유지 가능한 구조를 만드는 것은 다르다**는 것입니다.

초기에는 기능을 빠르게 구현하는 데 집중했지만, 등록 모드가 추가되고 위젯과 알림 기능이 붙으면서 **처음에 단순하게 만든 구조가 확장을 버티지 못하는 순간**을 여러 번 경험했습니다. 등록 플로우를 모드별로 따로 만들다가 중복 코드가 쌓인 것, CoreDataManager에 모든 CRUD를 넣다가 비대해진 것 모두 "일단 동작하게 만들자"에서 시작된 문제였습니다. 이를 겪으면서 **기능을 구현하기 전에 데이터 흐름과 책임 범위를 먼저 설계하는 습관**이 생겼습니다.

또한 iOS 클라이언트만 개발하는 것이 아니라, **Supabase Edge Function으로 서버 알림 로직을 직접 구현하고 pg_cron으로 자동 실행하는 경험**을 통해 서비스 전체 흐름을 이해하는 것의 중요성을 느꼈습니다. 서버에서 어떤 데이터를 어떤 형태로 주는지를 알아야 클라이언트 설계가 더 정확해지고, 반대로 클라이언트의 요구사항을 알아야 서버 API를 효율적으로 설계할 수 있었습니다.

## 13. 아쉬운 점과 개선 계획

**아쉬운 점**

- CoreDataManager의 **책임 분리를 프로젝트 초기부터 고려하지 못해** 후반에 리팩토링이 필요한 상황이 되었습니다. 기능 개발과 구조 설계의 균형을 잡는 판단이 부족했습니다.
- **단위 테스트를 작성하지 못했습니다.** Protocol 기반으로 Mock 주입이 가능한 구조를 만들었지만, 5주라는 개발 기간 안에 기능 구현과 앱스토어 출시를 우선해야 했기 때문에 테스트 코드까지 작성하지 못한 것이 아쉽습니다.
- 오프라인 동기화에서 **실패 시 사용자에게 동기화 상태를 알려주는 UI**가 부족합니다. 현재는 실패 시 상태를 유지하고 다음 연결에서 자동 재시도하지만, 사용자가 현재 동기화 상태를 인지할 수 없습니다.

**개선 계획**

- **CoreDataManager 제너릭 Repository 리팩토링**: 도메인별 Repository로 분리하여 책임을 명확히 하고, 새 엔티티 추가 시 보일러플레이트를 줄이는 구조로 개선 (현재 진행 중)
- **단위 테스트 작성**: Protocol 기반 구조를 활용하여 ViewModel과 Repository의 핵심 로직에 대한 테스트 추가
- **동기화 에러 처리 고도화**: 실패 원인별 재시도 전략과 사용자에게 동기화 상태를 알려주는 UI 추가
