# 링크 공유 미리보기 확인 안내

## 설정한 내용

- 제목: jihyunpark | 박지현 공식 포트폴리오
- 설명: 박지현의 공식 포트폴리오. 예술, 디자인, AI 미디어 아트 작업과 전시·연구·교육 활동을 소개합니다.
- 대표 이미지: 기존 JP 로고
- 이미지 주소: https://www.jihyunpark.art/images/jp_logo.png
- 공유할 대표 주소: https://www.jihyunpark.art/

홈페이지와 주요 하위 페이지, 기존 포트폴리오 경로의 총 10개 HTML에 같은 공유 제목·설명·이미지를 설정했습니다. 각 페이지의 `og:url`은 그 페이지의 대표 주소를 사용합니다. 홈페이지 이외의 검색용 제목과 설명은 기존 페이지별 정보를 유지합니다.

`og:title`, `og:description`, `og:image`, `og:image:secure_url`, `og:image:type`, 이미지 크기·대체 텍스트, `og:url`, `og:type`, `og:site_name`, `og:locale`을 HTML의 `<head>`에 직접 넣었습니다. JavaScript를 실행하지 않는 공유 수집기도 읽을 수 있습니다. Twitter 카드 정보도 같은 문구와 이미지로 맞췄습니다.

JP 로고는 원본 PNG(2218 × 2224px, 약 63KB)를 그대로 사용했습니다. 거의 정사각형인 원본에 맞춰 Twitter 카드는 `summary`를 사용합니다. 서비스마다 이미지 비율, 문구 생략 길이, 설명 표시 여부가 달라 동일한 모양으로 보이지는 않을 수 있습니다.

기존 화면 본문, CSS, 기능 스크립트와 GA4 ID `G-GBLKSHTRN8`은 유지합니다. 이미지와 HTML 모두 GitHub Pages에서 제공되는 HTTPS 주소를 사용합니다. 별도 플러그인이나 서버 설치는 필요하지 않습니다.

## 1. 카카오톡에서 실제 확인

1. 휴대폰 또는 PC에서 카카오톡을 엽니다.
2. 내 프로필을 열고 **나와의 채팅**을 누릅니다.
3. 아래 주소를 붙여 넣고 전송합니다. 다른 사람에게 보낼 필요는 없습니다.

```text
https://www.jihyunpark.art/
```

4. 링크 아래에 나타나는 카드에서 제목과 JP 로고를 확인합니다. 설명은 기기나 카드 형태에 따라 일부만 표시될 수 있습니다.
5. 예전 제목이나 이미지가 보이면 다음 캐시 갱신 절차로 진행합니다. 이미 보낸 메시지의 카드 대신 새로 보낸 메시지로 다시 확인합니다.

### 카카오톡의 예전 정보 갱신

1. [카카오디벨로퍼스](https://developers.kakao.com/)를 열고 본인 카카오 계정으로 로그인합니다.
2. 위쪽 **도구 → 카카오톡 URL 메타정보 관리**를 선택합니다. [공유 디버거 바로가기](https://developers.kakao.com/tool/debugger/sharing)로 이동할 수도 있습니다.
3. URL 입력란에 `https://www.jihyunpark.art/`를 입력합니다.
4. **메타 정보 조회**를 누르고, 제목·설명·이미지 주소와 미리보기를 확인합니다.
5. 예전 정보가 나오면 **캐시 초기화**를 누르고 다시 조회합니다.
6. 카카오톡 나와의 채팅에서 같은 주소를 새 메시지로 다시 보냅니다.

실제로 `https://jihyunpark.art/`처럼 www가 없는 주소를 공유했다면 그 주소도 도구에서 따로 조회해 주세요. 최종적으로는 위에 적힌 www 포함 대표 주소로 테스트하는 것이 편리합니다. 기기나 이미지 캐시 때문에 갱신이 늦을 수 있으며, 이미 전송한 카드가 자동으로 바뀌는 것은 보장되지 않습니다.

공식 안내: [카카오톡 URL 메타정보 관리](https://developers.kakao.com/docs/ko/tool/common#sharing-debugger).

## 2. Facebook에서 확인

1. [Facebook 공유 디버거](https://developers.facebook.com/tools/debug/)를 엽니다.
2. 로그인이 나오면 본인 Facebook 계정으로 로그인합니다.
3. 주소 입력란에 `https://www.jihyunpark.art/`를 넣고 **Debug / 디버그**를 누릅니다.
4. 처음 조회하는 주소라면 화면의 새 정보 가져오기 버튼을 누릅니다. 기존 정보가 보이면 **Scrape Again / 다시 스크랩**을 누릅니다.
5. 링크 미리보기에서 제목·JP 로고를 확인하고, 수집된 Open Graph 정보에서 설명도 확인합니다. 설명은 실제 카드에서 생략될 수 있습니다.
6. 실제 Facebook 글 작성창에 주소를 붙여 넣어 카드가 생성되는지도 확인할 수 있습니다. 확인만 하려면 게시 버튼을 누를 필요는 없습니다.

기본 링크 미리보기에는 Facebook 앱을 새로 만들거나 임의의 `fb:app_id`를 넣을 필요가 없습니다. 진단 도구에 선택적인 앱 ID 안내만 표시되는 경우에는 핵심 OG 제목·설명·이미지의 수집 결과를 먼저 확인합니다.

공식 안내: [Facebook 공유 권장사항](https://developers.facebook.com/documentation/sharing/best-practices).

## 3. Instagram에서 확인

Instagram은 DM, 프로필 링크, 스토리 링크 스티커 등 공유 위치와 앱 버전에 따라 표현이 다릅니다. 모든 위치에서 Facebook과 같은 제목·설명·이미지 카드가 자동으로 표시된다고 보장할 수 없습니다.

1. Instagram을 열고 테스트할 DM 대화를 선택합니다. 다른 사람에게 시험 메시지를 보내고 싶지 않으면 이 단계는 건너뛰어도 됩니다.
2. `https://www.jihyunpark.art/`를 붙여 넣습니다. 미리보기가 제공되는 화면이라면 로고와 제목을 확인합니다. 새 메시지로 실제 전송하는 것은 본인이 결정합니다.
3. 스토리에서 사용하려면 스토리 작성 화면을 열고 **스티커 → 링크**에 홈페이지 주소를 입력합니다. 표시되는 미리보기 또는 링크 버튼을 확인합니다.
4. 스토리에서 JP 로고를 확실하게 보여주고 싶으면 로고 이미지를 스토리 배경이나 이미지 요소로 직접 넣고 링크 스티커를 함께 사용합니다. OG 설정만으로 스토리 배경이 자동으로 정해지지는 않습니다.

Meta는 Facebook·Instagram·Messenger에 공유된 링크의 정보를 수집하는 FacebookExternalHit 수집기를 안내합니다. [공식 수집기 문서](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers). Facebook 디버거에서 수집 여부를 점검하되, Instagram의 실제 표시 결과는 해당 앱 화면에서 확인합니다.

## 미리보기가 나오지 않을 때

1. 홈페이지와 [JP 로고 이미지](https://www.jihyunpark.art/images/jp_logo.png)를 브라우저에서 각각 열어봅니다. 로그인 없이 열려야 합니다.
2. GitHub 저장소의 **Actions**에서 최신 **pages build and deployment**가 성공했는지 확인합니다.
3. 실제 공유한 주소를 위 진단 도구에 넣어 다시 가져옵니다. 다른 하위 페이지를 공유했다면 그 페이지 주소를 입력해야 합니다.
4. 404·접근 제한·요청 제한 오류가 나오면 오류 문구를 이 채팅에 알려주세요. 수집기가 페이지를 가져오지 못하는 동안에는 올바른 태그가 있어도 카드가 생성되지 않을 수 있습니다.

검색엔진 등록은 [별도 안내](SEO_GUIDE.md)에 정리되어 있습니다. Google과 네이버의 소유권 확인은 각 서비스에서 발급한 태그를 받아야 이어서 완료할 수 있습니다.
