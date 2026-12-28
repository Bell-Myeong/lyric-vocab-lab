# Lyric Vocab Lab — 일본어 단어 학습 Android 앱

> 개인 프로젝트 | Java · Android · 웹 데이터 처리 · 외부 API 연동

일본어 노래를 활용한 어휘 학습을 목적으로 제작한 Android 애플리케이션입니다. 곡명과 가수명을 입력한 후 웹에서 조회한 텍스트를 형태소 단위로 분석하고, 추출된 단어의 뜻을 외부 사전 API로 확인합니다.

## 프로젝트 및 본인 역할

| 항목 | 내용 |
| --- | --- |
| 관련 과목 | 모바일컴퓨팅과응용 |
| 개발 기간 | 2025.03 ~ 2025.06 |
| 역할 | 개인 프로젝트 개발 |
| 공개 코드 | [초기 앱 커밋 (958a0ee)](https://github.com/Bell-Myeong/lyric-vocab-lab/commit/958a0ee) |

기획부터 Android 화면 구현, 웹 데이터 조회 및 파싱, 일본어 형태소 분석, 사전 API 연동까지 연결하는 개인 프로젝트입니다.

## 주요 기능

- 곡명과 가수명 입력 및 목록 추가
- 웹 페이지 검색 결과에서 대상 텍스트를 조회
- Kuromoji IPADIC을 사용해 일본어 형태소 분리
- 명사 품사 필터링 및 표기·원형·읽기 추출
- LinkedHashSet을 이용한 중복 제거
- 사전 API 조회 후 단어의 영어 뜻을 Bottom Sheet로 표시
- 검색 결과 없음, 네트워크 요청 실패 등의 오류 메시지

## 데이터 처리 흐름

```mermaid
flowchart TD
    A["MainActivity / 곡 선택"] --> B["LyricsAnalysisActivity"]
    B --> C["Jsoup / 웹 페이지 조회 및 파싱"]
    C --> D["Kuromoji / 명사 분석과 중복 제거"]
    D --> E["Intent / 단어 목록 전달"]
    E --> W["WordLearningActivity"]
    W --> J["OkHttp / Jisho API"]
    J --> G["Gson / 영어 뜻 파싱"]
    G --> UI["Bottom Sheet / 결과 표시"]
```

| 구분 | 기술 |
| --- | --- |
| 언어 | Java (source/target 11) |
| 개발 환경 | Android Studio, Gradle, Android SDK 35 |
| UI | AppCompat, Material Components, RecyclerView, ListView |
| 데이터 조회 | Jsoup, OkHttp |
| JSON 처리 | Gson |
| 형태소 분석 | Kuromoji IPADIC |
| 사전 서비스 | Jisho API |

## 구현 및 문제 대응

| 고려 사항 | 코드에서 확인한 대응 |
| --- | --- |
| 일본어 문자열 요청 | UTF-8 URL 인코딩 |
| 웹 페이지 구조 분석 | Jsoup CSS 선택자로 검색 결과 및 본문 선택 |
| 학습 목록 정리 | 명사만 선택하고 순서를 유지하면서 중복 제거 |
| 네트워크 요청 / UI 분리 | 백그라운드 Thread에서 조회 후 UI Thread에 결과 전달 |
| 외부 서비스 실패 | 결과 없음과 요청 오류를 사용자에게 안내 |

## 주요 파일

| 파일 | 기능 |
| --- | --- |
| [MainActivity.java](app/src/main/java/com/example/project/MainActivity.java) | 곡 목록, 신규 곡 입력 |
| [SongAdapter.java](app/src/main/java/com/example/project/SongAdapter.java) | 곡 목록 UI 연동 |
| [LyricsAnalysisActivity.java](app/src/main/java/com/example/project/LyricsAnalysisActivity.java) | 웹 조회 및 형태소 분석 |
| [WordLearningActivity.java](app/src/main/java/com/example/project/WordLearningActivity.java) | 사전 API 요청, 단어 뜻 표시 |
| [app/build.gradle.kts](app/build.gradle.kts) | SDK 및 라이브러리 설정 |

## 실행 방법

- Android Studio (프로젝트의 Android Gradle Plugin 8.9 / Gradle 8.11.1에 맞는 환경)
- Android SDK 35, minSdk 27 (Android 8.1 이상 기기 또는 에뮬레이터)
- Java 소스 컴파일 설정 11. Gradle 실행에는 Android Studio 호환 JDK 사용.
- 인터넷 연결

Android Studio에서 프로젝트를 열어 Gradle 동기화 후 app 구성으로 실행합니다.

Windows:

```powershell
.\gradlew.bat assembleDebug
```

macOS / Linux:

```bash
./gradlew assembleDebug
```

## 현재 한계 및 개선 방향

- 공개 코드의 곡 목록은 메모리 기반이며, 앱 재시작 후 유지되는 별도 로컬 데이터베이스는 확인되지 않습니다.
- 외부 웹서비스의 구조 변경/접근 제한 및 API 응답 변경에 영향을 받습니다.
- 현재 사전 조회는 검색 결과의 첫 항목과 첫 뜻을 사용하므로 문맥과 품사에 따른 뜻 선택을 개선할 수 있습니다.
- 향후 개선: Room 기반 단어장 저장, 중복 요청 캐시, 검색 실패 처리 개선, 네트워크 및 UI 테스트.
- 외부 웹사이트 및 데이터의 이용 조건과 저작권을 준수해야 하며 노래 가사 원문은 저장소에 수록하지 않습니다.

기존 저장소에는 별도 LICENSE 파일이 포함되어 있지 않습니다.

[GitHub 프로필](https://github.com/Bell-Myeong)
