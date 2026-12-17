# jihyunpark 검색엔진 등록 안내

이 안내는 Google과 네이버의 공식 도움말을 확인해 2026년 12월 17일 작성했습니다. 화면의 메뉴 이름은 계정이나 화면 언어에 따라 조금 다를 수 있습니다. 한 단계씩 진행하고, 막히면 현재 화면에 적힌 문구를 채팅으로 알려주세요.

## 설정한 내용

- 홈페이지 제목: jihyunpark | 박지현 공식 포트폴리오
- 홈페이지 설명: 박지현의 공식 포트폴리오. 예술, 디자인, AI 미디어 아트 작업과 전시·연구·교육 활동을 소개합니다.
- 대표 주소: https://www.jihyunpark.art/
- 사이트맵: https://www.jihyunpark.art/sitemap.xml
- 검색로봇 안내: https://www.jihyunpark.art/robots.txt
- 홈페이지의 WebSite 구조화 데이터와 Open Graph·Twitter 공유 정보
- GitHub Pages의 HTTPS 강제 전환 활성화
- 주요 페이지 5개의 대표 주소(canonical), 동일 포트폴리오의 기존 하위 경로도 해당 대표 주소로 연결

기존 CNAME의 `www.jihyunpark.art` 설정을 따릅니다. `https://jihyunpark.art/`에서 www 주소로 이동하는 것은 기존 GitHub Pages 설정입니다. 사이트맵에는 대표 페이지 5개만 포함하며, 같은 내용의 기존 하위 경로는 중복해서 넣지 않았습니다. 기존 화면, 스타일, 기능 스크립트와 GA4 ID `G-GBLKSHTRN8`은 유지합니다.

## 시작 전: 배포 확인

1. [사이트맵 열기](https://www.jihyunpark.art/sitemap.xml)를 누릅니다.
2. 브라우저에 주소 5개가 담긴 XML 문서가 보이면 준비된 것입니다. 예쁘게 디자인된 화면이 아니어도 정상입니다.
3. 404 오류가 나오면 GitHub Pages 배포가 끝난 뒤 다시 확인합니다. GitHub 저장소의 **Actions**에서 이번 커밋의 Pages 배포 상태를 확인할 수 있습니다.

이미 운영 중인 사이트이므로 GitHub의 게시 브랜치, DNS, CNAME을 새로 바꾸실 필요는 없습니다. SEO 파일들은 HTML과 함께 제공되는 정적 파일이며 별도 서버 설정이나 플러그인이 필요하지 않습니다.

## Google: 한 단계씩 따라 하기

### 1단계 — 로그인

[Google Search Console](https://search.google.com/search-console/welcome)을 열고, 사이트를 관리할 Google 계정으로 로그인합니다. 기존 GA4 관리 계정을 사용하면 편리합니다.

### 2단계 — 사이트 주소 입력

처음 등록하는 화면에서 **URL 접두어**를 선택합니다. 아래 주소를 그대로 입력하고 **계속**을 누릅니다.

```text
https://www.jihyunpark.art/
```

이미 다른 사이트가 등록되어 있다면 왼쪽 위 사이트 선택 메뉴에서 **속성 추가**를 찾습니다. 이번 안내에서는 URL 접두어 방식을 사용합니다.

### 3단계 — 소유권 확인용 태그 받기

자동으로 소유권 확인이 완료되면 5단계로 이동합니다. 확인 방법을 선택하는 화면이 나오면 **다른 확인 방법 → HTML 태그**를 펼칩니다. `<meta name="google-site-verification" ...>`으로 시작하는 태그 전체를 복사해 이 채팅에 붙여 넣어주세요. 이 단계에서는 확인 버튼을 누르기 전에 태그를 사이트에 반영해야 합니다.

로그인 비밀번호나 일회용 인증번호가 아니라, 사이트에 공개하는 소유권 확인용 태그입니다. 실제 발급된 태그를 받아 홈페이지의 정적인 `<head>`에 추가하고 GitHub Pages에 반영하는 작업은 제가 이어서 처리할 수 있습니다.

### 4단계 — 확인 버튼 누르기

태그 반영과 배포가 끝났다는 안내를 받은 뒤 Search Console 화면으로 돌아가 **확인**을 누릅니다. 소유권 확인에 성공하면 **속성으로 이동**을 누릅니다. 확인 태그는 이후에도 삭제하지 않습니다.

### 5단계 — 사이트맵 제출

왼쪽 메뉴에서 **Sitemaps / 사이트맵**을 누릅니다. 새 사이트맵 입력란에 `sitemap.xml`을 입력하고 **제출**을 누릅니다. 입력란 앞에 사이트 주소가 표시되지 않고 전체 주소를 요구하면 아래 주소를 입력합니다.

```text
https://www.jihyunpark.art/sitemap.xml
```

### 6단계 — 홈페이지 색인 요청

위쪽 **URL 검사** 입력란에 `https://www.jihyunpark.art/`를 붙여 넣습니다. 검사 결과를 확인하고, 아직 Google에 등록되지 않은 상태라면 **실제 URL 테스트**를 진행한 뒤 **색인 생성 요청**을 누릅니다. 이 요청은 사이트를 수집해 달라는 요청이며 즉시 검색 노출을 보장하지는 않습니다.

Google 공식 안내: [소유권 확인](https://support.google.com/webmasters/answer/9008080?hl=ko), [사이트맵 제출](https://support.google.com/webmasters/answer/7451001?hl=ko), [재크롤링 요청](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl?hl=ko).

## 네이버: 한 단계씩 따라 하기

### 1단계 — 로그인

[네이버 서치어드바이저](https://searchadvisor.naver.com/)를 열고 네이버 계정으로 로그인합니다. **웹마스터 도구**를 누릅니다. 처음 이용하는 경우 이용약관에 동의합니다.

### 2단계 — 사이트 추가

사이트 등록 입력란에 아래 주소를 넣고 추가 버튼을 누릅니다.

```text
https://www.jihyunpark.art
```

### 3단계 — HTML 태그 복사

소유 확인 방식에서 **HTML 태그**를 선택합니다. `<meta name="naver-site-verification" ...>`으로 시작하는 태그 전체를 복사해 이 채팅에 붙여 넣어주세요. 발급된 태그를 홈페이지의 정적인 `<head>`에 추가하고 배포하는 작업은 제가 이어서 처리할 수 있습니다. 네이버는 이 확인 과정에서 JavaScript로 나중에 삽입한 태그를 사용하지 않습니다.

### 4단계 — 소유 확인

배포가 끝났다는 안내를 받은 뒤 네이버 화면에서 **소유 확인**을 누릅니다. 보안문자가 나오면 직접 입력합니다. 확인 태그는 이후에도 삭제하지 않습니다.

### 5단계 — 사이트맵 제출

등록한 사이트를 선택합니다. 왼쪽 **요청 → 사이트맵 제출**로 들어가 아래 주소를 입력하고 확인을 누릅니다.

```text
https://www.jihyunpark.art/sitemap.xml
```

이 사이트는 사이트맵을 제출하면 되므로 RSS를 별도로 만들거나 제출할 필요는 없습니다.

### 6단계 — 홈페이지 수집 요청

**요청 → 웹 페이지 수집** 메뉴에서 홈페이지 주소를 입력하고 수집을 요청합니다. 사이트 주소 뒤의 경로만 입력하는 형식이라면 `/`를 입력합니다. 전체 주소 입력 형식이라면 `https://www.jihyunpark.art/`를 입력합니다.

네이버 공식 안내: [사이트 등록 및 소유확인](https://searchadvisor.naver.com/guide/faq-start-register), [사이트맵 제출](https://searchadvisor.naver.com/guide/request-feed).

## 등록 후 확인

검색엔진이 페이지를 수집하고 검색결과에 반영하기까지 시간이 걸릴 수 있습니다. 등록 직후 검색되지 않는 것만으로 설정 오류라고 판단하지 마세요. Google의 URL 검사와 네이버의 수집·색인 보고서에서 상태를 확인합니다. 검색엔진은 검색어와 페이지 내용에 따라 제목과 설명을 다르게 표시할 수 있습니다.

사이트에 실제로 적용한 제목과 설명은 홈페이지에서 **페이지 소스 보기**를 열고 `<title>`과 `name="description"`을 찾아 확인할 수 있습니다. 새 페이지를 추가하거나 주소를 바꾸면 `sitemap.xml`도 함께 수정합니다.

GitHub 공식 안내: [사용자 지정 도메인 관리](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
