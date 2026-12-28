# 셀러 정산·마진기 — 배포 가이드 (1분 배포)

외부 공개용 PC 웹 패키지입니다. 서버·백엔드·데이터베이스·빌드 과정이 없는 **정적 HTML 2개**라서 파일을 올리기만 하면 바로 열립니다.

## 들어 있는 파일

| 파일 | 역할 | 크기(참고) |
| --- | --- | --- |
| `index.html` | 랜딩페이지 (소개·비교·요금제·FAQ·CTA) | 약 55 KB |
| `app.html` | 셀러 정산·마진기 앱 (v2 기능 그대로, 외부 공개용) | 약 133 KB |
| `DEPLOY.md` | 이 배포 가이드 | 약 8 KB |

- 외부 CDN·폰트·트래킹 스크립트·서버 요청이 **0개**입니다. 두 HTML 파일은 각각 단독으로 동작하는 자체 완결 파일이에요.
- 두 파일은 상호 링크가 상대 경로(`./app.html`, `./index.html#pricing`)라서 **같은 폴더에 나란히** 두어야 합니다. 하위 폴더에 올려도(예: `https://example.com/margin/`) 그대로 동작해요.
- `seller-margin-web.zip`은 이 폴더의 `index.html`, `app.html`, `DEPLOY.md` 3개를 담은 바로 업로드용 압축 파일입니다. 압축을 풀면 3개 파일이 폴더 없이 바로 나옵니다.

---

## 방법 1. Cloudflare Pages — 드래그 앤 드롭 (가장 빠름, 무료)

1. <https://dash.cloudflare.com> 로그인 → 왼쪽 메뉴 **Workers & Pages** → **Create** → **Pages** 탭 → **Upload assets** (Direct Upload).
2. 프로젝트 이름을 입력합니다. 예: `seller-margin` → 배포 주소가 `https://seller-margin.pages.dev`가 됩니다.
3. **Create project** → `seller-margin-web` 폴더를 그대로 끌어다 놓거나(또는 `seller-margin-web.zip`을 선택) → **Deploy site**.
4. 1분 안에 `https://<프로젝트명>.pages.dev` 링크가 나옵니다. 그 링크가 랜딩페이지(`index.html`)를 열고, CTA 버튼이 `app.html`로 연결됩니다.
5. 업데이트할 때: 같은 프로젝트 → **Create new deployment** → 폴더/zip 다시 올리기 → Deploy.

- 무료 플랜: 정적 사이트는 대역폭·요청 수 제한 없이 무료, HTTPS 자동.
- 커스텀 도메인은 아래 “서브도메인 연결” 참고.

## 방법 2. Netlify Drop — 로그인 없이도 가능

1. <https://app.netlify.com/drop> 에 접속합니다.
2. `seller-margin-web` 폴더(또는 `seller-margin-web.zip`)를 드래그 앤 드롭합니다.
3. 잠시 뒤 `https://<랜덤이름>.netlify.app` 임시 주소가 발급됩니다. 사이트 이름은 **Site configuration → Change site name**에서 바꿀 수 있어요.
4. 업데이트할 때: 사이트의 **Deploys → Deploy manually**에 폴더/zip을 다시 드롭.
5. 커스텀 도메인: **Domain management → Add a domain** → `margin.herbtree.net` 입력 → 안내되는 DNS 레코드(CNAME)를 도메인 DNS에 추가.

## 방법 3. GitHub Pages

1. GitHub에 새 저장소(예: `seller-margin-web`)를 만듭니다. (Public이어야 무료 Pages 사용 가능)
2. `index.html`, `app.html`, `DEPLOY.md`를 저장소 루트에 업로드(또는 git push)합니다.
3. 저장소 **Settings → Pages** → **Build and deployment**:
   - Source: `Deploy from a branch`
   - Branch: `main` / 폴더: `/ (root)` → **Save**
4. 1~2분 뒤 `https://<계정명>.github.io/seller-margin-web/` 주소로 열립니다. 상대 경로라 하위 경로에서도 그대로 동작해요.
5. 커스텀 도메인: 같은 **Pages** 화면의 **Custom domain**에 `margin.herbtree.net` 입력 → DNS에 CNAME(`margin` → `<계정명>.github.io`) 추가 → **Enforce HTTPS** 체크.

## 방법 4. 카페24 / 기존 웹호스팅 (FTP 업로드)

1. FTP 클라이언트(FileZilla 등)로 호스팅 계정에 접속합니다.
2. 랜딩·앱을 둘 위치를 정합니다.
   - **하위 폴더 방식(가장 간단)**: 웹 루트 아래에 `margin/` 폴더를 만들고 그 안에 `index.html`, `app.html`을 업로드 → `https://<도메인>/margin/` 로 접속.
   - **서브도메인 방식**: 호스팅 관리 화면에서 서브도메인 `margin.<도메인>`을 만든 뒤, 그 서브도메인의 문서 루트(document root)에 두 파일을 업로드 → `https://margin.herbtree.net/` 로 접속.
3. 카페24라면: **나의 서비스 관리 → 도메인 관리(또는 부가서비스 → 서브도메인/도메인 연결)** 에서 서브도메인을 생성·연결하고, **FTP 계정**으로 해당 문서 루트에 업로드합니다.
4. SSL(HTTPS): 카페24 **보안인증서(SSL) 관리**에서 무료/유료 인증서를 적용하고, `http://`로 들어온 요청이 `https://`로 가도록 설정해 두세요. (Cloudflare Pages·Netlify·GitHub Pages는 HTTPS 자동)
5. 업데이트할 때: 새 파일로 덮어쓰기 업로드. `index.html`·`app.html` 두 파일만 바꾸면 됩니다.

---

## 커스텀 서브도메인 연결 체크리스트 (예: `margin.herbtree.net`)

- [ ] 호스팅 방식 결정: Cloudflare Pages / Netlify / GitHub Pages / 카페24 중 하나
- [ ] 도메인(`herbtree.net`) DNS 관리 화면에 레코드 추가
  - Cloudflare Pages라면: Pages 프로젝트 → **Custom domains → Set up a custom domain** → `margin.herbtree.net` 입력. `herbtree.net` DNS를 Cloudflare가 관리 중이면 CNAME(`margin` → `<프로젝트>.pages.dev`)이 자동 생성되고, 다른 업체 DNS라면 안내된 CNAME 값을 수동 등록. 프록시(주황 구름)는 켜도 무방.
  - Netlify: CNAME `margin` → `<사이트이름>.netlify.app`
  - GitHub Pages: CNAME `margin` → `<계정명>.github.io` + Pages Custom domain 입력 + Enforce HTTPS
  - 카페24/웹호스팅: 호스팅 관리에서 서브도메인 `margin` 생성·연결(또는 DNS에 A/CNAME 레코드를 호스팅 서버로 지정)
- [ ] DNS 전파 확인(보통 몇 분~최대 24시간). `https://margin.herbtree.net/` 열기
- [ ] `http://` → `https://` 리다이렉트 및 인증서(HTTPS) 정상 여부 확인
- [ ] 랜딩 첫 화면에서 **지금 바로 무료로 계산하기**를 눌러 `https://margin.herbtree.net/app.html`이 열리는지 확인
- [ ] 앱 상단 `← 소개 페이지로` 클릭 시 `https://margin.herbtree.net/`로 돌아오는지 확인
- [ ] 앱에서 **샘플 데이터**가 기본으로 보이는지, `.xlsx`/CSV 파일 업로드와 **정산 요약 CSV 다운로드**가 동작하는지 확인
- [ ] 모바일(아이폰)에서 랜딩·앱 레이아웃이 깨지지 않는지 확인
- [ ] 브라우저 개발자 도구 Network 탭에서 외부 도메인 요청이 0건인지 확인(내 도메인의 HTML 2개 외에 요청이 없어야 정상)

## 배포 후 확인 체크리스트 (도메인 없이 임시 URL로 먼저 해도 OK)

- [ ] `https://<배포주소>/` → 랜딩페이지가 뜨고 레이아웃이 깨지지 않음
- [ ] 랜딩의 모든 `무료로 계산하기` 버튼이 `./app.html`로 이동
- [ ] `https://<배포주소>/app.html` → 앱 첫 화면에 샘플 KPI(진짜 순이익 50,284원, 실효 마진율 18.4%, 예상 부가세 2,075원) 표시
- [ ] 앱에서 `.xlsx`·`.csv`(EUC-KR 포함)·표 붙여넣기 각각 한 번씩 테스트
- [ ] 앱 하단 “이용 안내 및 요금제” 카드와 `← 소개 페이지로` 링크 확인
- [ ] 공유 미리보기(카카오톡 등)에서 제목·설명(OG 태그)이 정상 표시되는지 확인

## 참고 · 주의

- 이 패키지에는 결제 기능, 로그인, 서버, 분석 도구가 **없습니다**. 요금제는 출시 예정 안내이며 “사전 알림 신청”은 준비 중 표시만 있습니다.
- 개인 이메일·전화번호·내부 피드백 링크는 들어 있지 않습니다. 외부에 공개해도 되는 내용만 담겨 있어요.
- 랜딩·앱 모두 `index.html` / `app.html` 파일 이름을 바꾸지 마세요. 랜딩 첫 페이지가 `index.html`이어야 배포 주소의 루트에서 바로 열립니다.
- 실제 도메인 연결·호스팅 업로드는 도메인 DNS/계정 권한이 필요하므로, 호스팅 방식을 고른 뒤 그 화면에서 진행하세요.
