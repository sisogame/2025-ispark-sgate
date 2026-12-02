# ISPARK S-Gate UI 퍼블리싱

`ispark-sgate-2025` · 2025년 시작 · 공개 저장소.
Nuxt 3·Vue 3 기반의 로그인·업무관리·공통 UI 작업본.
원본 `box3101/ispark-sgate`에서 가져온 Fork이며, 확인 가능한 최초 Git 기록은 2025-03-20.
운영 서비스 전체 소스나 최종 납품본인지는 미확인.

## 주요 파일

- `pages/guide/index.vue`: 화면 목록과 작업 상태 안내
- `pages/login/index.vue`: 로그인·비밀번호 찾기·공지 화면
- `pages/Task/`: 업무·협업·보고서 화면
- `components/UI/`: 입력·버튼·표·모달 등 공통 요소
- `components/Layout/`, `layouts/`: 공통 헤더·메뉴·화면 틀
- `assets/`: 이미지·SCSS 스타일
- `nuxt.config.ts`: 실행·기본 경로 설정

## 로컬 미리보기

Node.js와 npm을 준비하고 프로젝트 폴더에서 실행.

```sh
npm ci
npm run dev
```

터미널에 표시되는 주소를 기준으로 `/ispark-sgate-2025/guide` 접속.
로그인 화면은 `/ispark-sgate-2025/login`. 포트 번호는 실행 환경에 따라 확인.
첫 화면은 임시 내용이므로 가이드에서 개별 화면을 확인하는 방식 권장.
실제 인증·업무 데이터 연동과 최종 기능 완성 여부는 별도 확인 필요.

## 빌드와 배포 설정

- `npm run build`: Nuxt 빌드
- `npm run generate`: 정적 파일 생성 (`.output/public`)
- 기존 GitHub Actions는 `master` Push 시 정적 파일을 생성해 `gh-pages` 브랜치에 올리는 설정
- 2026-12-02 최초 조회는 Pages 비활성으로 표시됐으나, 추가 확인에서 기존 `gh-pages` 커밋으로 생성된 공개 페이지 확인. 활성화 원인은 미확정
- 공개 페이지는 현재 소스의 새 빌드가 아님. Pages 공개 여부는 별도 결정 필요
- 이번 이름 정리 커밋에는 `[skip ci]`를 넣어 자동 배포 실행 제외
- `npm run deploy`는 기존 `dist` 폴더를 대상으로 함. 위 정적 생성 경로와 달라 배포 전 확인 필요

## 이름 변경 시 맞춘 부분

- 저장소 이름: `ispark-sgate` → `ispark-sgate-2025`
- `nuxt.config.ts`의 `app.baseURL`과 가이드의 직접 링크 8곳을 새 이름으로 변경
- 기존 디자인·컴포넌트·데이터·워크플로 파일·기본 브랜치는 유지

가이드의 일부 업무 링크는 소문자 `task`지만 실제 폴더는 `Task`임. 기존 차이이며 이번 이름 정리에서 수정하지 않음.
이번 정리에서는 경로 문자열·문서·Git 이력 보존을 검사. 패키지 설치·빌드·화면 동작·외부 배포 검사는 하지 않음.
