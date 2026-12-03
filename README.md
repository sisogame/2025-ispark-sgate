# ISPARK S-Gate UI 퍼블리싱

2025년 시작 · 공개 저장소.
Nuxt 3·Vue 3 기반의 로그인·업무관리·공통 UI 작업본.
원본 box3101/ispark-sgate에서 가져온 Fork. 최초 Git 기록은 2025-03-20.
운영 서비스 전체 소스나 최종 납품본 여부는 미확인.

## 대표 화면

[![ISPARK S-Gate UI 가이드 대표 화면](.github/screenshots/sgate.png)](.github/screenshots/sgate.png)

pages/guide/index.vue의 저장된 정적 스크린샷. 이미지를 선택하면 확대 가능.
가이드에 표시된 진척도·체크리스트는 작업본 자료이며 현재 기능 검증 결과를 의미하지 않음.

## 주요 작업 파일·폴더

| 구분 | 바로가기 | 역할 |
| --- | --- | --- |
| UI 가이드 | [pages/guide/index.vue](pages/guide/index.vue) | 화면 목록과 작업 상태 안내. 처음 확인할 화면 |
| 로그인 | [pages/login/index.vue](pages/login/index.vue) | 로그인·비밀번호 찾기·공지 화면 |
| 전체 페이지 | [pages](pages) | URL에 연결되는 Vue 화면 |
| 업무 화면 | [pages/Task](pages/Task) | 업무 관련 화면 |
| 협업 | [Task/collaboration](pages/Task/collaboration) | 협업 화면 |
| 보고서 | [Task/reports](pages/Task/reports) | 보고서 화면 |
| 공통 UI | [components/UI](components/UI) | 입력·버튼·표·모달 등 |
| 버튼 | [UiButton.vue](components/UI/UiButton.vue) | 버튼 컴포넌트 |
| 모달 | [UiModal.vue](components/UI/UiModal.vue) | 모달 컴포넌트 |
| 레이아웃 요소 | [components/Layout](components/Layout) | 공통 헤더·사이드 메뉴 |
| 공통 헤더 | [TheHeader.vue](components/Layout/TheHeader.vue) | 상단 화면 요소 |
| 사이드 메뉴 | [TheSidebar.vue](components/Layout/TheSidebar.vue) | 공통 메뉴 |
| 화면 틀 | [layouts/default.vue](layouts/default.vue) · [app.vue](app.vue) | 공통 레이아웃과 앱 진입 파일 |
| 스타일 | [assets/scss](assets/scss) | 공통 SCSS·변수·스타일 |
| 이미지 | [assets/images](assets/images) | 화면 이미지 |
| 정적 자산 | [public](public) | 공개 경로에서 제공하는 정적 파일 |
| Nuxt 설정 | [nuxt.config.ts](nuxt.config.ts) | 모듈·기본 경로·공통 CSS 설정 |
| 실행 명령·의존성 | [package.json](package.json) · [package-lock.json](package-lock.json) | 기존 실행 명령과 설치 버전 기록 |

GitHub 파일 링크는 코드 확인용. 실제 페이지는 아래 로컬 실행 방법 사용.

## 로컬 실행 방법

Node.js와 npm 준비 후 진행. 현재 패키지의 실행 환경·호환성은 별도 확인 필요.

1. Code → Download ZIP 선택 후 압축 해제.
2. package.json과 package-lock.json이 있는 프로젝트 폴더를 VS Code로 열기.
3. 터미널에서 다음 명령 실행.

```sh
npm ci
npm run dev
```

4. 터미널에 표시된 주소의 호스트·포트에 /ispark-sgate-2025/guide 경로로 접속.
5. 로그인 화면은 같은 주소의 /ispark-sgate-2025/login에서 확인.

예: 터미널 주소가 http://localhost:3000이면 가이드는 http://localhost:3000/ispark-sgate-2025/guide.
포트는 예시이며 실제 실행 시 표시된 값 사용. 기본 경로가 이미 붙어 있으면 중복 추가하지 않음.

- 첫 화면은 임시 내용이 있어 UI 가이드에서 개별 화면을 확인하는 방식 권장.
- Vue 파일 더블클릭이나 Live Server 대신 Nuxt 개발 서버 사용.
- 최초 패키지 설치에는 인터넷 연결 필요. 설치 오류 시 Node.js 버전과 오류 내용부터 확인하고 잠금 파일을 임의 갱신하지 않음.
- 서버 종료는 실행 터미널에서 Ctrl + C.
- 로컬 주소는 내 컴퓨터와 서버가 실행 중일 때만 접속 가능. 공개 웹 미리보기 주소와 구분.
- 실제 인증·업무 데이터·서버 연동과 최종 기능 완성 여부는 별도 확인 필요.

## 저장소 이름과 앱 경로

- GitHub 저장소 이름: 2025-ispark-sgate.
- 기존 앱 기본 경로: /ispark-sgate-2025/. 저장소 이름과 다르며 현재 소스 값 그대로 유지.
- 저장소 이름에 맞추기 위해 nuxt.config.ts나 가이드 링크를 임의 변경하지 않음.
- 가이드의 일부 업무 링크는 소문자 task, 실제 폴더는 Task. 기존 차이로 남아 있으며 개별 링크 확인 시 주의.
- 동작·마크업은 해당 pages·components 파일, 공통 디자인은 assets/scss에서 확인.

## 공개 미리보기·배포 상태

- 저장소 자체는 공개, GitHub Pages 웹 미리보기는 비활성 상태로 유지.
- 화면 확인은 로컬 개발 서버 사용. 기존 gh-pages 브랜치의 파일·이력은 보관.
- 기존 master Push 워크플로는 정적 파일 생성 후 gh-pages에 올리는 설정. 이번 문서 커밋은 [skip ci]로 자동 실행 제외.
- 기존 워크플로·실행 설정은 수정하지 않음. 향후 코드 업로드 시 공개 배포 설정은 별도로 확인.

| 명령 | 역할·주의사항 |
| --- | --- |
| npm run build | Nuxt 빌드 |
| npm run preview | 빌드 후 결과 확인. 터미널에 표시된 주소 사용 |
| npm run generate | 정적 파일 생성. 기존 출력 경로는 .output/public |
| npm run deploy | 기존 dist 폴더를 대상으로 업로드하는 명령. 미리보기용이 아니며 이번 작업에서는 실행하지 않음 |

generate 출력 경로와 deploy 대상이 다르므로 추후 배포 작업 전 별도 검토 필요.

## 안내 정리 기록

2026-12-03: 대표 화면·주요 작업 파일 및 폴더 링크, 로컬 실행 방법과 기존 앱 경로 안내 추가.
기존 코드·패키지·워크플로·브랜치·태그·커밋 이력·공개 설정 유지. 공개 웹 미리보기 비활성 상태 유지.
이번 변경은 README와 대표 스크린샷만 포함. 패키지 설치·빌드·로그인·화면 동작 재검사는 수행하지 않음.
