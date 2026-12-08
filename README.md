# 톡시그널 · 썸인가 어장인가

카톡 대화를 붙여넣으면 관계 온도와 상대 유형, 마지막 톡에 뭐라고 답할지까지 뽑아주는 **단일 페이지 웹 앱**입니다.
빌드도, 서버도, 외부 라이브러리도 없습니다. `index.html` 하나가 전부입니다.

- 배포: GitHub Pages (`main` 브랜치 `/` 루트)
- 주소: https://heechanii088-crypto.github.io/talk-signal/
- 동작: 100% 클라이언트 사이드. 카톡 내보내기 파일이나 붙여넣은 글은 브라우저 밖으로 나가지 않습니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (HTML + CSS + JS 한 파일) |
| `og.png` | 공유 미리보기 이미지 1200×630 (카톡·인스타·스레드·X) |
| `icon.svg`, `icon-180.png`, `icon-512.png` | 파비콘 / 애플 터치 아이콘 |
| `robots.txt` | 검색 허용 |

## 수익화 붙이는 자리

`index.html` 맨 아래 푸터(`<footer class="site-foot">`)에 자리를 비워 두었습니다.

1. **광고(애드센스·애드핏)** — `<div class="ad-slot" id="ad-slot-bottom">` 안에 배너 코드를 넣으면 그때부터 영역이 보입니다.
   비어 있는 동안은 `:empty` 규칙으로 화면에서 완전히 빠집니다.
2. **쿠팡파트너스 배너** — 같은 `.ad-slot` 안에 넣거나 블록을 하나 더 복사해서 쓰세요.
3. **송금·후원 링크(토스·카카오페이 등)** — `.sf-row` 안의 주석 자리에 `<a class="sf-link" href="...">` 를 추가하세요.
4. **문의 메일** — 같은 `.sf-row` 안에 `<a class="sf-link" href="mailto:...">문의</a>`.

애드센스를 붙일 때는 푸터의 "대화 내용은 어디로 가나요?" 안내(개인정보 처리 설명)를 그대로 두는 편이 승인에 유리합니다.

## 수정 방법

파일을 고치고 `main` 브랜치에 푸시하면 1~2분 안에 자동 반영됩니다. 별도 빌드 단계는 없습니다.

```bash
git clone https://github.com/heechanii088-crypto/talk-signal.git
cd talk-signal
# index.html 수정 후
git commit -am "update"
git push
```

Vercel에서 쓰려면 **Add New → Project → Import Git Repository**에서 이 저장소를 그대로 선택하면 됩니다(프레임워크 없음, 루트 `index.html`).

## 안내

재미로 보는 판독 도구입니다. 의학적·전문적 판단이 아니고, 관계의 결과를 보장하지 않습니다.
