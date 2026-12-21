# 안전한 먹거리 | Product Recall Info

식품과 의약품의 회수·판매중지 정보, 해외식품 위해 공지를 한곳에서 조회하는 웹 앱입니다. 식품 영양성분을 검색하고, 선택한 음식의 열량과 영양성분 합계도 확인할 수 있습니다.

[Netlify 사이트 열기](https://productrecall.netlify.app/)

## 주요 기능

| 화면 | 기능 |
| --- | --- |
| 제품 회수 (`/`) | 식품·해외식품·의약품 탭에서 제품명으로 검색하고, 카드에서 회수 사유나 위해 정보 등 제품별 상세 내용을 확인합니다. 검색어 없이 목록을 탐색하면 스크롤할 때 다음 페이지를 불러옵니다. |
| 영양 정보 (`/Nutrients`) | 음식 이름으로 검색해 원하는 항목을 담거나 제거합니다. 선택한 음식의 열량, 탄수화물, 단백질, 지방 등 영양성분 합계를 막대 그래프로 확인할 수 있습니다. |

제품 상세 카드에서 카카오톡으로 정보를 공유할 수 있습니다. 상단 메뉴에서는 라이트 모드와 다크 모드를 전환할 수 있습니다.

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| 프런트엔드 | React 18, TypeScript, Vite 6 |
| 화면 및 라우팅 | Tailwind CSS, Framer Motion, React Router |
| 상태 관리 및 API 요청 | Zustand, Axios |
| 코드 검사 | ESLint, Prettier, GitHub Actions |

## 로컬 실행

Docker 및 CI 설정과 같은 Node.js 20 환경에서 시작합니다. CI는 Node.js 20.15.0을 사용합니다.

```bash
git clone https://github.com/asa9874/product-recall-info.git
cd product-recall-info
npm ci
```

프로젝트 루트에 `.env`를 만들고 사용할 기능의 API 키를 입력합니다.

```dotenv
VITE_FOOD_API_KEY=
VITE_FOREIGN_FOOD_API_KEY=
VITE_MEDICINE_API_KEY=
VITE_NUTRIENTS_API_KEY=
VITE_KAKAO_API_KEY=
```

| 환경 변수 | 용도 및 발급처 |
| --- | --- |
| `VITE_FOOD_API_KEY` | 식품 회수 정보(`I0490`). [식품안전나라 Open API](https://www.foodsafetykorea.go.kr/api/openApiInfo.do?menu_grp=MENU_GRP31&menu_no=661&show_cnt=10&start_idx=1&svc_no=I0490&svc_type_cd=API_TYPE06) |
| `VITE_FOREIGN_FOOD_API_KEY` | 해외 위해식품 회수정보(`I2810`). [식품안전나라 Open API](https://www.foodsafetykorea.go.kr/api/openApiInfo.do?menu_grp=MENU_GRP31&menu_no=661&show_cnt=10&start_idx=1&svc_no=I2810) |
| `VITE_MEDICINE_API_KEY` | 의약품 회수·판매중지 정보. [공공데이터포털](https://www.data.go.kr/data/15059114/openapi.do) |
| `VITE_NUTRIENTS_API_KEY` | 식품 영양성분 정보. [공공데이터포털](https://www.data.go.kr/data/15127578/openapi.do) |
| `VITE_KAKAO_API_KEY` | 카카오톡 공유에 사용하는 JavaScript 키. [카카오디벨로퍼스](https://developers.kakao.com/docs/ko/tutorial/js-share) |

공공데이터포털 키는 원본(Decoding) 값을 입력합니다. 코드는 `URLSearchParams`로 쿼리 문자열을 인코딩합니다. 의약품과 영양성분의 호출 경로는 각각 [의약품 API 코드](src/pages/RecallProducts/apis/getMedicineRecallInfoApi.ts)와 [영양성분 API 코드](src/pages/Nutrients/apis/getFoodNutrientApi.ts)에서 확인할 수 있습니다. 공공데이터포털의 현재 문서에는 두 API의 더 최신 버전이 안내되어 있습니다.

로컬에서 카카오톡 공유를 사용하려면 `http://localhost:5173`을 JavaScript SDK 도메인에 등록합니다. 공유 메시지의 링크는 Netlify 사이트를 가리키므로 해당 주소를 제품 링크의 웹 도메인에도 등록합니다. [카카오톡 공유 설정 가이드](https://developers.kakao.com/docs/ko/tutorial/js-share)

`.env`는 Git 추적에서 제외됩니다. `VITE_` 변수는 브라우저로 전달되므로 클라이언트 사용이 허용된 키를 입력합니다. [Vite 환경 변수 문서](https://vite.dev/guide/env-and-mode)

```bash
npm run dev
```

[http://localhost:5173](http://localhost:5173)에서 앱을 엽니다. Docker로 실행할 때는 같은 `.env`를 준비한 뒤 `docker compose up`을 실행합니다.

## 빌드 및 검사

| 명령어 | 설명 |
| --- | --- |
| `npm run build` | TypeScript 검사 후 `dist/`에 정적 파일을 생성합니다. |
| `npm run preview` | 빌드 결과를 로컬에서 미리 확인합니다. |
| `npm run lint` | 소스 코드에 ESLint 검사를 실행합니다. |
| `npm run format:check` | Prettier 포맷을 확인합니다. |

## 프로젝트 구조

```text
src/
├── main.tsx                 # 앱 진입점과 라우팅
├── layout/                  # 공통 헤더, 푸터, 테마 전환
├── pages/
│   ├── RecallProducts/      # 회수 제품 목록·검색·상세 보기
│   └── Nutrients/           # 음식 검색 및 영양성분 합산
└── styles/                  # 공통 스타일
```

각 페이지는 API 호출(`apis/`), 화면 컴포넌트(`components/`), Zustand 상태(`context/`), 타입 정의(`types/`)를 포함합니다.
