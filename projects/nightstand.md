[← 포트폴리오 메인으로](../README.md)

# Nightstand — 읽는 사람의 수첩

## 1. 프로젝트 개요

전 세계 도서를 검색해 서재로 모으고, 읽으며 떠오른 구절·감상을 회차별로 남기며, 재독 시 달라진 감흥을 비교하는 독서 기록 앱.

| 항목 | 내용 |
|---|---|
| 기간 | 2026.06 ~ 진행 중 |
| 인원 | 1인 (기획/설계/개발/디자인) |
| 플랫폼 | iOS (Swift, UIKit) |
| 최소 버전 | iOS 16+ |
| GitHub | [ybin4548/Nightstand](https://github.com/ybin4548/Nightstand) |

---

## 2. 프로젝트를 시작한 이유

책을 읽고 나면 시간이 지나며 세부 내용과 감흥이 희미해진다. "그때 어느 파트가 가장 좋았는지", "다시 읽으면 느낌이 어떻게 다를지"를 붙잡고 싶었다.

기존 독서 앱들은 별점과 한 줄 메모 수준이라, **같은 책을 다시 읽었을 때 과거의 나와 현재의 나를 비교하는 기능**이 없었다.

**회차별로 감상을 쌓고, 재독 시 변화를 시각적으로 비교할 수 있는 앱**을 직접 만들기로 했다. 포트폴리오 프로젝트이므로 "동작"뿐 아니라 **설계 품질(책임 분리·테스트 용이성·아키텍처)** 자체를 산출물로 삼았다.

---

## 3. 사용자가 겪는 문제

- 책을 읽고 시간이 지나면 **어떤 구절이 좋았는지, 왜 좋았는지 기억이 흐려진다**
- 같은 책을 다시 읽었을 때 **과거에 남긴 감상과 비교할 방법이 없다**
- 읽는 도중 메모하고 싶은 순간이 있지만, **별도 앱을 열어 기록하는 과정이 번거롭다**
- 한국어 도서와 외서를 **하나의 앱에서 검색하기 어렵다**
- 기존 독서 앱은 별점+한 줄 메모 수준이라 **회차별 감상·좋았던 챕터·줄거리를 분리해서 기록할 수 없다**

---

## 4. 해결하고자 한 방향

| 문제 | 해결 방향 |
|---|---|
| 구절·감상이 흐려진다 | **읽는 중 2초 안에 캡처** — OCR/텍스트/음성 3가지 방식으로 순간을 즉시 저장 |
| 재독 시 비교할 방법이 없다 | **회차(ReadingSession) 단위로 감상을 쌓고**, 타임라인·나란히 비교·챕터 이동 시각화로 변화를 보여줌 |
| 기록 과정이 번거롭다 | **"포착"과 "정리"를 분리** — 읽는 중엔 부담 없이 던져넣고, 완독 후 한 번에 큐레이션 |
| 한국어/외서 통합 검색 | **한글→카카오, 그 외→Google Books 자동 라우팅** + 수동 전환 토글 |
| 회차별 기록 불가 | **세션마다 별점·감상평·줄거리·좋았던 챕터**를 독립 저장, 블라인드 재독으로 과거 기록 오염 방지 |

---

## 5. 주요 기능

### 5.1 도서 검색

- 검색어에 한글이 포함되면 **카카오 책 검색**, 그 외에는 **Google Books API**로 자동 라우팅
- Google/Kakao **수동 전환 토글**로 소스 선택 가능
- **ISBN 바코드 스캔** (AVFoundation) — 스캔 즉시 양쪽 API에 동시 요청, 먼저 오는 결과 채택
- ISBN 없는 책은 **수동 입력**으로 추가 (제목+저자+출판사)
- 검색 결과에 **표지 썸네일** 비동기 로드 + NSCache 캐싱

### 5.2 서재 관리

- **2열 그리드** (Cover-forward 디자인) — 표지 이미지 + 하단 상태 바 + 제목/저자/상태 dot
- **필터 칩** (All/To Read/Reading/Finished/Dropped) + **정렬** (Recent/Title/Author)
- 책 상세: **Ownership 세그먼트** (소장/위시/처분) + **ReadingStatus 세그먼트** + CTA
- **롱프레스 삭제** (축소 애니메이션 + 햅틱) + 상세 더보기(⋯) 삭제
- **Pull to Refresh** + 빈 상태에서 검색 탭 전환 유도

### 5.3 캡처 (읽는 중 기록)

- **3가지 입력 모드**: OCR (DataScannerViewController) / 텍스트 / 음성 (Speech 프레임워크)
- **Quote(구절) / Reflection(감상)** 타입 분류 + 챕터 선택
- 여러 권의 Reading 책 중 **책 전환** 가능
- 저장 시 **토스트 피드백** (연속 캡처 방해 최소화)

### 5.4 큐레이션 (완독 후 정리)

- Reading → Finish Reading → **별점 / 감상평 / 줄거리 / 좋았던 챕터** 입력
- 완료 시 ReadingSession 자동 완료 + ReadingStatus → Finished 변경
- 서재 상세에 **세션 카드** (회차·날짜·별점·감상평) 표시

### 5.5 재독 비교

- **타임라인**: 한 책의 모든 회차를 세로로, 날짜·별점·감상평 한눈에
- **Side-by-side**: 마지막 2개 완독 세션의 별점/좋았던 챕터/감상을 좌우 비교
- **챕터 이동 시각화**: 회차별 좋았던 챕터를 색상 점으로 표시, 감흥이 옮겨간 것을 시각화
- **블라인드 재독**: 과거 기록을 숨기고 읽은 뒤 완독 시 공개하여 비교

### 5.6 데이터 관리

- **CloudKit 자동 동기화** + iCloud 미로그인 시 로컬 전용 모드 안내
- **JSON 내보내기/가져오기** (ISBN 중복 병합)
- **오프라인 감지** (NWPathMonitor) — 검색 비활성 + 안내, 캡처·서재는 정상 동작

---

## 6. 기술 스택

| 기술 | 선택 이유 |
|---|---|
| **UIKit + SnapKit** | UIKit에 능숙하고 SwiftUI 대비 레이아웃 제어가 정밀. SnapKit으로 코드 기반 비율 레이아웃 구현 |
| **RxSwift + RxCocoa** | ViewModel Input/Output 패턴과 정확히 부합. 비동기 흐름을 선언적으로 처리하고, RxTest로 ViewModel 마블 테스트 가능 |
| **Core Data + CloudKit** | UIKit 주도라면 SwiftData가 아닌 Core Data가 정답. NSFetchedResultsController 지원 + CloudKit 동기화가 검증되어 안정적 |
| **MVVM-Coordinator** | ViewController의 화면 전환 책임을 Coordinator로 분리. Composition Root 역할까지 겸하여 DI 주입점 명확 |
| **Clean Architecture 3계층** | Domain 계층을 프레임워크 독립으로 유지하여 테스트·모킹 용이. Repository 프로토콜로 Data 교체가 투명 |
| **Then** | 선언적 초기화로 UI 코드 가독성 향상 |
| **AVFoundation + VisionKit** | 바코드 스캔(EAN-13) + OCR 텍스트 인식. iOS 16+ DataScannerViewController로 온디바이스 처리 |
| **Speech 프레임워크** | 한국어 온디바이스 음성 인식. 네트워크 없이 감상을 말로 기록 |
| **Maestro** | 시뮬레이터 UI 자동 테스트. 전체 사용자 흐름(검색→추가→캡처→큐레이션→비교)을 자동 검증 |

---

## 7. 아키텍처

### 전체 구조: MVVM-Coordinator + Clean Architecture 3계층

```
Presentation  →  View(UIView) / ViewController / ViewModel / Coordinator
Domain        →  Entity / UseCase / Repository 프로토콜 (순수 Swift, 프레임워크 의존 0)
Data          →  Repository 구현 / Core Data / Network / Mapper
```

### 의존 규칙

바깥(Presentation/Data)이 안(Domain)을 향한다. Domain은 UIKit, CoreData 등 어떤 프레임워크도 import하지 않는다.

### 왜 이렇게 분리했는가

**문제**: ViewController에 비즈니스 로직·화면 전환·데이터 접근이 모두 섞이면 테스트와 유지보수가 어려워진다.

**해결**:
- **View / ViewController 분리** — View(UIView 서브클래스)가 UI와 레이아웃을 담당하고, ViewController는 `loadView()`에서 커스텀 View를 할당한 뒤 ViewModel 바인딩만 수행
- **ViewModel** — `transform(input:) -> Output` 패턴으로 Input/Output을 명시. UIKit을 import하지 않아 독립 테스트 가능
- **Coordinator** — 화면 전환 로직을 소유. Composition Root 역할로 Repository → ViewModel → VC를 조립하고 의존성 주입
- **Repository 프로토콜** — Domain에 정의하고 Data에서 구현. Core Data를 직접 참조하지 않아 Mock으로 교체 가능
- **Mapper** — NSManagedObject를 Data 계층 밖으로 내보내지 않고, Repository 경계에서 순수 struct(Domain Entity)로 변환

**결과**: ViewModel은 Mock Repository로 단위 테스트 가능, Coordinator는 화면 흐름만 책임, Data 계층 교체(v1 직접 API → v1.5 프록시)가 ViewModel에 영향 없음

---

## 8. 데이터 모델링

### 핵심 구조

```
Book (판본 = ISBN 1개)
 ├── 소장 정보 (소장/위시/처분, 종이책/전자책)
 ├── 독서 상태 (읽기 전/읽는 중/완독/중단)
 └── ReadingSession[] (회차별)
       ├── 별점, 감상평, 줄거리
       ├── FavoriteChapter[] (좋았던 챕터)
       └── Capture[] (읽는 중 조각, append-only)
```

### 엔티티

| 엔티티 | 주요 필드 | 설계 의도 |
|---|---|---|
| **Book** | id(UUID), isbn13, title, author, thumbnailData, ownershipStatus, readingStatus | 소장 상태와 독서 상태를 별개 필드로 분리 — "위시리스트에 있지만 아직 안 산 책" 같은 케이스를 표현 |
| **ReadingSession** | sessionNumber, startedAt, finishedAt, rating, review, summary, isBlind | 한 책에 감상평 1개가 아니라 **회차마다** 별도 기록. 재독 비교의 전제 |
| **Capture** | type(quote/reflection), text, chapter, page, createdAt | **append-only** — 읽는 중엔 부담 없이 던져넣고, 완독 시 큐레이션 재료로 사용 |
| **FavoriteChapter** | chapter, page, quote, reason | 회차에 귀속되어 **회차마다 다를 수 있음** — 재독 비교에서 "감흥이 옮겨간 것"을 시각화하는 핵심 축 |

### 설계에서 고려한 점

- **책 동일성**: ISBN-13 정규화 우선, 없으면 내부 UUID. 판본 단위 식별 (같은 작품의 다른 판은 별도 Book)
- **CloudKit 호환**: 모든 속성 optional 또는 기본값, unique 제약 없음(앱 로직으로 처리), 관계 양방향
- **NSManagedObject 격리**: Mapper에서 순수 struct로 변환하여 Data 계층 밖으로 내보내지 않음 — 스레딩 제약이 ViewModel까지 번지는 것을 차단

---

## 9. 기술적 선택

### 9.1 UIKit + Core Data vs SwiftUI + SwiftData

SwiftUI/SwiftData 조합이 최신이지만, **UIKit 주도 프로젝트에서 SwiftData의 핵심 이점인 `@Query` 자동 갱신은 SwiftUI 전용**이다. SwiftData에는 `NSFetchedResultsController` 대응물이 없어 UIKit에서는 수동 fetch + 알림 새로고침을 직접 해야 한다. 그럴 바엔 더 성숙하고 `NSFetchedResultsController`를 갖춘 Core Data가 낫다고 판단했다.

### 9.2 순수 Rx vs async/await 혼용

가장 무거운 순차 비동기 로직(추천 그라운딩)은 **서버에서 처리**하므로, 클라이언트는 대부분 "한 번 호출 → 결과 수신" = `Single` 하나면 된다. async/await가 빛나는 복잡한 순차 파이프라인이 클라이언트에 없으므로, **패러다임을 하나로 통일(순수 Rx)하는 것이 단순하고 RxTest 일관성도 높다**고 판단했다.

### 9.3 카카오 + Google Books (알라딘·네이버 제외)

알라딘은 **영리 서비스 이용 불가** + 출처 표기 의무로 수익화 가능성과 충돌. 네이버는 **표지 이미지가 82×116으로 너무 작아** 서재 UI에 부적합. 카카오는 한국어 도서에 강하고, Google Books는 글로벌 백본으로 조합이 가장 합리적이었다.

### 9.4 CloudKit (외부 DB 제외)

v1 범위에 크로스플랫폼·소셜·서버측 연산이 없으므로 외부 DB의 값어치가 없다. CloudKit은 **백엔드 코드 0 + 비용 0 + 프라이버시(개인 iCloud DB에 저장)**로, "내 독서 기억"이라는 사적 성격에 부합한다. 외부 DB와 CloudKit을 동시에 쓰면 이중 동기화 안티패턴이 된다.

### 9.5 View / ViewController 분리

View(UIView 서브클래스)가 UI와 SnapKit 레이아웃을 담당하고, ViewController는 `loadView()`에서 할당 후 ViewModel 바인딩만 수행한다. **UI 코드와 바인딩 코드가 한 파일에 섞이지 않아** 각각의 변경이 독립적이다.

---

## 10. 트러블슈팅

### 10.1 DiffableDataSource 중복 ID 크래시

**문제**: 서재 상세에서 상태를 변경하고 뒤로 가면 `supplied item identifiers are not unique` 크래시 발생

**원인**: `saveBook`이 기존 레코드를 업데이트하지 않고 매번 새 `BookMO`를 생성하여, 같은 UUID의 Book이 Core Data에 중복 저장됨

**해결**: `updateBook` 메서드를 추가하여 id로 기존 레코드를 찾아 필드만 업데이트. 추가로 `fetchBooks`에 UUID 기반 중복 제거 가드 적용

```swift
var seen = Set<UUID>()
let books = results.compactMap { mo -> Book? in
    let book = BookMapper.toDomain(mo)
    guard seen.insert(book.id).inserted else { return nil }
    return book
}
```

**결과**: 크래시 해소 + 같은 책이 목록에 중복 표시되는 문제도 방지

### 10.2 캡처 저장 시 키보드가 Alert를 가림

**문제**: 텍스트 입력 후 "구절 저장"을 탭하면 키보드가 내려가지 않아 저장 완료 Alert가 화면 밖으로 밀림

**원인**: 개별 VC에서 키보드를 `transform`으로 올리는 방식이라, Alert 표시 시점에 view가 이동된 상태

**해결**: `BaseViewController`를 도입하여 키보드 올림/내림을 `additionalSafeAreaInsets`와 `scrollView contentInset`으로 공통 처리. Alert 대신 `ToastView`(가벼운 토스트)로 교체하여 연속 캡처 방해 최소화

**결과**: 모든 화면에서 키보드 처리가 일관되고, 캡처 저장 피드백이 자연스러워짐

### 10.3 xcconfig API 키 따옴표 문제

**문제**: `Secrets.xcconfig`에 API 키를 `"키값"` 형태로 넣었더니 검색 API 호출이 모두 실패

**원인**: xcconfig에서 따옴표는 값의 일부로 포함되어 `"AIzaSy..."` 전체가 키로 전달됨

**해결**: xcconfig 값에서 따옴표 제거. `Bundle.main.infoDictionary`로 읽어서 Endpoint에 주입

**결과**: Google Books / 카카오 검색 정상 동작

### 10.4 ReadingSession 생성 타이밍 이슈

**문제**: 책을 Reading으로 변경 후 캡처 탭으로 이동하면 activeSession이 nil이라 저장 불가

**원인**: `createReadingSession`이 background context에서 비동기로 실행되어, 캡처 탭이 viewContext에서 조회할 때 아직 반영되지 않음

**해결**: CaptureViewModel에서 저장 시 activeSession이 nil이면 자동으로 세션을 생성한 뒤 캡처 저장을 이어서 수행

```swift
let sessionSingle: Single<ReadingSession>
if let session = activeSessionRelay.value {
    sessionSingle = .just(session)
} else {
    sessionSingle = self.repository.createReadingSession(for: book.id, isBlind: false)
}
return sessionSingle.flatMap { session in
    self.repository.saveCapture(capture, sessionId: session.id)
}
```

**결과**: 세션 유무에 관계없이 캡처 저장이 항상 동작

### 10.5 GitHub Actions CI — Xcode 버전 호환 문제

**문제**: push마다 자동으로 빌드+테스트를 돌리기 위해 GitHub Actions CI를 설정했으나, 프로젝트가 Xcode 26 beta(iOS 26.5)로 생성되어 CI 환경의 Xcode 16.4(iOS 18.5)에서 deployment target 불일치로 테스트 실행 불가

**원인**: GitHub Actions의 macOS runner에 Xcode 26이 아직 제공되지 않음. deployment target을 오버라이드(16.0)하면 빌드는 되지만, iOS 26.5 전용 API를 사용하는 코드가 iOS 18.5 시뮬레이터에서 크래시

**현재 대응**: CI 설정 파일(`.github/workflows/ci.yml`)과 GitHub Secrets(API 키)는 준비 완료. Xcode 26이 정식 릴리즈되어 GitHub Actions runner에 추가되면 즉시 활성화 가능

**배운 점**: beta 버전 Xcode로 프로젝트를 시작하면 CI 환경과의 호환성 문제가 생길 수 있다. 정식 릴리즈 기준으로 deployment target을 설정하거나, self-hosted runner를 구성하는 방법을 고려해야 한다

---

## 11. 본인이 집중한 부분

### 설계 품질을 산출물로

포트폴리오 프로젝트이므로 "기능이 동작한다"에서 멈추지 않고, **코드 구조 자체가 설계 역량을 보여주도록** 집중했다. Repository 프로토콜을 Domain에 정의하고 Data에서 구현하는 패턴, ViewModel에서 UIKit import를 금지하는 규칙, NSManagedObject를 Data 밖으로 내보내지 않는 Mapper 경계 — 이런 규칙들을 처음부터 CLAUDE.md에 문서화하고 일관되게 지켰다.

### AI를 활용한 생산성 증대

이번 프로젝트에서는 **AI(Claude Code)를 적극 활용하여 개발 속도와 품질을 동시에 끌어올리는 것**에 집중했다. 설계 문서 기반으로 AI와 대화하며 코드를 작성하고, 아키텍처 규칙을 CLAUDE.md에 정의하여 AI가 프로젝트 컨벤션을 일관되게 따르도록 했다. Claude Design으로 UI 시안을 생성하고, 디자인 토큰을 코드로 옮기는 과정도 AI와 협업했다.

### 테스트 자동화 — AI + Maestro

유닛테스트(40개)는 Mock Repository + RxBlocking으로 ViewModel Input/Output을 검증했다. 실 동작 테스트는 **Maestro를 AI가 직접 시뮬레이터에서 구동**하여, 앱 설치 → 검색 → 서재 추가 → 상태 변경 → 캡처 → 인박스 확인 → 큐레이션 → 비교 탭 전체 흐름을 자동으로 검증했다. 테스트 중 발견된 버그(키보드 가림, Alert 다국어 누락)도 즉시 수정하고 재검증하는 사이클을 AI 주도로 반복했다.

### 디자인 시안 기반 구현

Claude Design으로 시안을 먼저 뽑고, 색상·폰트·컴포넌트를 `docs/spec/10-design-system.md`에 문서화한 뒤 구현했다. DSColor/DSFont 토큰으로 하드코딩 없이 관리하고, NightstandAlertController/ToastView 같은 커스텀 컴포넌트로 앱 전체 톤을 통일했다.

### 이슈 기반 개발 프로세스

GitHub Issues로 v1 전체 작업을 분할하고, 이슈 번호를 브랜치명(`feat/#2-library-list`)과 PR(`closes #2`)에 연결했다. 커밋은 파일 단위로 쪼개고, emoji prefix 컨벤션을 유지했다. 혼자 하는 프로젝트지만 **팀에서 일하는 것과 동일한 프로세스**를 적용했다.

---

## 12. 배운 점

### 아키텍처 규칙은 초기에 정해야 한다

CLAUDE.md에 금지 패턴과 계층 규칙을 먼저 문서화한 덕분에 70개 파일을 작성하면서도 구조가 흐트러지지 않았다. 규칙 없이 시작했다면 중반부터 리팩토링에 시간을 쏟았을 것이다.

### "포착"과 "정리"를 분리하면 사용자 부담이 줄어든다

읽는 중엔 최소 마찰로 저장하고, 완독 후 한 번에 큐레이션하는 설계가 데이터 흐름과 UX 양쪽에서 자연스러웠다. append-only 캡처 → 큐레이션 승격 패턴은 다른 기록형 앱에도 적용할 수 있는 구조라고 느꼈다.

### AI 협업은 "명확한 지침"이 전제다

AI에게 자유롭게 맡기면 일관성이 무너진다. 아키텍처 규칙, 커밋 컨벤션, 디자인 토큰을 문서로 정의하고 AI가 따르게 한 것이 생산성의 핵심이었다. 도구가 아닌 **프로세스를 설계하는 것**이 AI 활용의 본질이라는 걸 배웠다.

### 테스트는 빠르게 시작할수록 좋다

기능을 쌓다가 나중에 테스트를 작성하니, 이미 쌓인 코드에서 버그를 추적하기 어려웠다. 중간에 멈추고 유닛테스트를 작성한 뒤 이어서 진행한 것이 결과적으로 시간을 아꼈다.

---

## 13. 개선 계획

| 단계 | 계획 |
|---|---|
| **v1.5** | 서버리스 프록시로 API 키 은닉 + 응답 정규화, LLM 맞춤 추천, Markdown 독서 저널 내보내기 |
| **v2** | 통계 대시보드(월별 완독·별점 분포), 알림/리마인더, 위젯 빠른 캡처, 소셜(친구 서재 공유) |
| **품질** | GitHub Actions CI 활성화 (Xcode 26 정식 릴리즈 후), 다크 모드 정식 지원, 앱 아이콘 제작, 앱스토어 출시 |
