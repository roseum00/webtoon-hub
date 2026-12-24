# 웹툰 모아보기

네이버웹툰, 카카오웹툰, 카카오페이지, 레진코믹스, 투믹스, 탑툰에서 보는 작품을 요일별로 한 화면에 모아 보는 개인용 페이지입니다. 작품 카드를 누르면 원래 플랫폼의 작품 페이지로 이동합니다.

- 다루는 정보: 작품명, 플랫폼, 연재 요일, 상태, 마지막으로 본 회차, 마지막으로 읽은 날짜, 메모, 링크
- 다루지 않는 정보: 웹툰 이미지·본문(크롤링·복제·재호스팅 안 함), 각 플랫폼의 로그인 정보나 쿠키
- 저장 위치: 사용하는 기기의 브라우저 localStorage. 서버로 보내지 않습니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 전체(HTML·CSS·JS). 빌드 도구 없음 |
| `manifest.webmanifest`, `sw.js`, `icon.svg`, `icons/` | PWA(홈 화면 추가, 오프라인 실행) |
| `my-webtoons.json` | **내 작품 목록. `.gitignore`에 포함되어 저장소에 올라가지 않음** |
| `.gitignore` | `my-webtoons.json`과 `webtoons-backup-*.json` 제외 |

## PC에서 실행

PWA의 service worker는 `file://`에서 동작하지 않으므로 간단한 로컬 서버로 엽니다. 이 폴더에서 다음 명령을 실행합니다.

```powershell
python -m http.server 8080
```

그다음 브라우저에서 `http://localhost:8080`을 엽니다. `index.html`을 더블클릭해서 열어도 목록 관리는 되지만, 오프라인 실행과 앱 설치는 서버로 열었을 때만 됩니다.

### 내 목록 불러오기

1. 오른쪽 위 `⋯` 메뉴에서 **JSON 가져오기**를 누르고 `my-webtoons.json`을 고릅니다.
2. 기존 목록이 있으면 **합치기**(같은 작품명+플랫폼은 갱신) 또는 **기존 목록 바꾸기** 중 하나를 고릅니다.

## 사용법

- **탭**: 월~일, 완결/휴재, 전체. 처음 열면 오늘 요일 탭이 선택됩니다.
- **빨간 테두리 카드**: 오늘이 연재일인데 오늘 아직 읽지 않은 작품입니다. 오늘 탭의 빨간 숫자가 그 개수입니다.
- **이어보기 ↗**: 작품 URL이 있으면 그 주소로, 없으면 해당 플랫폼의 작품명 검색 결과로 새 탭을 엽니다.
- **+1화 읽음**: 회차를 1 올리고 읽은 날짜를 오늘로 바꿉니다. 잘못 눌렀으면 아래 알림의 **되돌리기**를 누릅니다.
- **✎**: 수정과 삭제
- **＋ 추가**: 작품 URL을 붙여넣으면 도메인으로 플랫폼을 자동 인식합니다.
- 필터: 플랫폼, 제목·메모 검색, 정렬(요일 / 플랫폼 / 최근 읽은 순)
- `⋯` 메뉴: JSON 내보내기(백업), 가져오기, 테마(시스템/라이트/다크), 모두 지우기

### 플랫폼 인식과 검색 주소

| 플랫폼 | 인식 도메인 | URL이 없을 때 쓰는 검색 주소 |
|---|---|---|
| 네이버웹툰 | comic.naver.com | `https://comic.naver.com/search?keyword=작품명` |
| 카카오웹툰 | webtoon.kakao.com | `https://webtoon.kakao.com/search?keyword=작품명` |
| 카카오페이지 | page.kakao.com | `https://page.kakao.com/search/result?keyword=작품명` |
| 레진코믹스 | lezhin.com | `https://www.lezhin.com/ko/explore?q=작품명` |
| 투믹스 | toomics.com | `https://www.toomics.com/webtoon/search?search_val=작품명` |
| 탑툰 | toptoon.com | `https://toptoon.com/hashtag?keyword=작품명` |
| 기타 | — | Google에서 "작품명 웹툰" 검색 |

레진, 투믹스, 탑툰, 카카오페이지 주소는 2026년 12월에 각 사이트 검색창에서 검색해 보고 확인했습니다. 카카오웹툰 주소는 사이트의 검색 페이지 코드에서 `keyword` 매개변수를 확인했습니다. 네이버웹툰은 확인용 브라우저에서 접속이 막혀 있어 직접 확인하지 못했습니다. 지금까지 널리 쓰여 온 형식을 그대로 썼습니다. 사이트가 주소 형식을 바꾸면 `index.html`의 `PLATFORMS` 항목에서 고칠 수 있습니다. 작품마다 URL을 넣어 두면 검색 주소에 영향받지 않습니다.

## my-webtoons.json 형식

```json
{
  "version": 1,
  "webtoons": [
    {
      "title": "작품명",
      "platform": "naver",
      "days": ["mon", "thu"],
      "status": "연재",
      "lastEpisode": 42,
      "lastReadAt": "2026-12-15",
      "memo": "",
      "url": "https://comic.naver.com/webtoon/list?titleId=000000"
    }
  ]
}
```

- `platform`: `naver`, `kakao`, `kakaopage`, `lezhin`, `toomics`, `toptoon`, `etc`. "네이버웹툰", "레진" 같은 한글 이름도 받습니다. 비어 있으면 `url`의 도메인으로 정합니다.
- `days`: `["mon","thu"]`, `"월,목"`, `"월목"`, `"월요일"` 모두 받습니다. 빈 배열이면 '미정'입니다. 미정 작품은 '전체' 탭에서 볼 수 있습니다.
- `status`: `연재`, `휴재`, `완결`
- `title`만 필수이고 나머지는 생략할 수 있습니다. 페이지에서 **내보내기**한 파일도 같은 형식입니다.

## 스마트폰에서 쓰기

PWA는 HTTPS 주소가 필요하므로 정적 호스팅에 올립니다. 이 앱은 빌드가 없어서 GitHub Pages가 가장 간단하고 무료입니다. 또 Git으로 올리면 `.gitignore` 덕분에 `my-webtoons.json`이 자동으로 빠집니다.

### GitHub Pages (권장)

1. GitHub에서 새 저장소를 만듭니다(예: `webtoon-hub`). 공개 저장소여도 괜찮습니다. 코드에는 개인 목록이 없습니다.
2. 이 폴더를 저장소에 올립니다. Git 명령줄이 없으면 [GitHub Desktop](https://desktop.github.com/)으로 이 폴더를 열어 Commit → Push 합니다. 두 방법 모두 `.gitignore`를 지키므로 `my-webtoons.json`은 올라가지 않습니다.
   - ⚠️ GitHub 웹사이트의 "Add file → Upload files"로 폴더를 통째로 끌어 놓으면 `.gitignore`가 적용되지 않습니다. 이 방법을 쓸 때는 `my-webtoons.json`을 빼고 올리세요.
3. 저장소의 **Settings → Pages**에서 Source를 `Deploy from a branch`, 브랜치를 `main` / `(root)`로 정하고 저장합니다.
4. 1~2분 뒤 `https://<아이디>.github.io/webtoon-hub/`에서 열립니다.

> 다른 선택지: Netlify Drop(app.netlify.com/drop)이나 Cloudflare Pages에 폴더를 직접 끌어 놓아도 됩니다. 이때도 폴더에서 `my-webtoons.json`을 먼저 빼야 합니다. 그렇지 않으면 누구나 그 주소로 목록 파일을 열 수 있습니다.

### 홈 화면에 추가

- **iPhone (Safari)**: 주소를 연 뒤 공유 버튼 → **홈 화면에 추가**
- **Android (Chrome)**: 주소를 연 뒤 메뉴 `⋮` → **홈 화면에 추가** 또는 **앱 설치**

### 휴대폰으로 목록 옮기기

1. `my-webtoons.json`(또는 PC에서 내보낸 백업 파일)을 휴대폰으로 보냅니다. 클라우드 드라이브나 메신저의 '나에게 보내기'를 쓰면 됩니다.
2. **홈 화면에 추가한 앱을 연 상태에서** `⋯` → **JSON 가져오기**로 그 파일을 고릅니다.
   - iPhone은 홈 화면 앱과 Safari의 저장 공간이 따로입니다. 반드시 홈 화면 앱 안에서 가져오세요.
3. 기기마다 데이터가 따로 저장됩니다. 다른 기기와 맞추려면 **내보내기 → 다른 기기에서 가져오기(합치기)** 를 쓰세요.

## 주의

- 브라우저의 사이트 데이터를 지우면 목록도 지워집니다. 가끔 **내보내기**로 백업해 두세요.
- 백업 파일(`webtoons-backup-*.json`)도 `.gitignore`에 들어 있습니다.
