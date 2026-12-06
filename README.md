# 내 앱

지금까지 만든 GitHub Pages 앱을 한 화면에서 찾아 바로 여는 설치형 웹앱(PWA).

- 앱 39개를 카테고리별 카드로 보여 주고, 이름·기능 키워드로 바로 검색
- ★ 즐겨찾기와 최근 사용한 앱을 위쪽 "바로가기" 카드에 모아 둔다
- ⚙️ 연결 설정에서 앱별 `#s=` / `#fb=` 연결 주소를 넣고, JSON으로 한 번에 옮기고,
  외부 설정 주소(`?cfg=` 또는 `#s=`)에서 읽어 올 수 있다
- 설정은 이 기기 브라우저(localStorage)에만 저장된다. 서버로 보내지 않는다

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 화면·앱 목록·설정 시트 전체 (단일 파일) |
| `manifest.webmanifest` | PWA 설치 정보 |
| `sw.js` | 화면 껍데기만 캐시(오프라인에서도 목록이 뜬다) |
| `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` / `apple-touch-icon.png` | 앱 아이콘 |

## 앱 목록 고치기

`index.html`의 `APPS` 배열에 한 줄씩 추가하면 된다.

```js
{id:"저장소이름", sn:"타일 짧은 이름", n:"앱 이름", d:"한 줄 설명", c:"family|kids|money|school|health|tools", p:"저장소이름/", k:"검색 키워드"}
```

`p`는 `https://wjoehasa-eng.github.io/` 뒤에 붙는 경로이고, 아이콘은 그 경로의
`icon-192.png`를 읽는다(다른 위치면 `ICON_OVERRIDE`에 적는다).
