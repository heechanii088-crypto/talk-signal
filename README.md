# 톡시그널 · 썸인가 어장인가

카톡 대화를 붙여넣으면 관계 온도와 상대 유형, 마지막 톡에 뭐라고 답할지까지 뽑아주는 **단일 페이지 웹 앱**입니다.
빌드도, 서버도 없습니다. `index.html` 하나가 전부입니다.

- 배포: Vercel (`main` 브랜치 자동 배포)
- 주소: https://talk-signal.vercel.app/
- 동작: 카톡 대화는 100% 브라우저 안에서만 처리. 결제 버튼을 누를 때만 포트원 SDK를 불러옵니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (HTML + CSS + JS 한 파일) |
| `og.png` | 공유 미리보기 이미지 1200×630 (카톡·인스타·스레드·X) |
| `icon.svg`, `icon-180.png`, `icon-512.png` | 파비콘 / 애플 터치 아이콘 |
| `robots.txt` | 검색 허용 |

## 무료 / 990원 유료 리포트

| 구간 | 내용 | 공개 |
| --- | --- | --- |
| 호감 온도 게이지, 상대 유형, 한 줄 요약, 태그 | 무료 | 항상 |
| 기본 통계 (주고받은 톡 수, 질문 수) | 무료 | 항상 |
| 답장 치트키 3개, 상황 6, 고백 타이밍 | 무료 | 항상 |
| 찐 시그널 3줄 (`#lockPsych`) | 유료 | 블러 잠금 |
| 템포 비교 카드 (`#lockData`) | 유료 | 블러 잠금 |
| SIGNAL RECEIPT 풀버전 + 스토리 카드 저장 (`#lockReceipt`) | 유료 | 블러 잠금 |

샘플 대화(칩 3종)는 체험용으로 전체 공개됩니다.

잠금 판정은 `gateOpen()` 하나로 모여 있습니다. 결제 후 열람 권한은 `localStorage`의 `ts.paid.v1`에 대화 서명별로 저장되고, 브라우저 기록을 지우면 다시 잠깁니다.

## 결제 설정

`index.html`의 스크립트 상단 두 객체만 채우면 됩니다.

```js
const PAY_CONFIG = {
  mode: 'kakaopay_link',   // 지금 방식: 카카오페이 송금 링크
  price: 990,
  kakaoPayLink: 'https://qr.kakaopay.com/Ej79jvIF6',
  storeId: '',             // 정식 PG 전환 시 (포트원 관리자 콘솔 > 상점 ID)
  channelKey: '',          // 정식 PG 전환 시 (채널 키)
  ...
};

const BUSINESS = {         // 운영 정보. 비어 있는 항목은 화면에 나오지 않습니다.
  company: '톡시그널', email: 'heechanii088@gmail.com', ...
};
```

- `mode: 'kakaopay_link'` (지금): 결제 모달이 ① `[💛 카카오페이로 990원 보내기]` (송금 링크 새 창) → ② `990원 송금을 완료했습니다` 확인 체크 → ③ `[전체 리포트 + 영수증 열기]` 순서로 동작합니다. ③을 누르면 `ts.paid.v1`에 열람 권한이 저장되고 즉시 잠금이 풀립니다.
- `mode: 'portone'`: `storeId` / `channelKey`를 채우면 포트원 V2 결제창(`PortOne.requestPayment`)으로 전환됩니다. 결제수단은 카드(`CARD`), 토스페이(`EASY_PAY`+`TOSSPAY`), 카카오페이(`EASY_PAY`+`KAKAOPAY`)입니다.
- 결제 ID는 `kakaopay-link-<timestamp>` 또는 `talk-<timestamp>-<random>` 형식으로 매번 새로 만듭니다.

### 남은 일 (정식 오픈 전)

1. `mode`를 `portone`으로 바꾸고 포트원 콘솔에서 상점 ID와 채널 키를 받아 `PAY_CONFIG`에 넣기.
2. `BUSINESS`에 상호, 대표자, 사업자등록번호, 통신판매업 신고번호, 주소, 문의 이메일·전화 채우기.
3. **서버 결제 검증**: 포트원 모드에서 지금은 브라우저 응답만으로 잠금을 풉니다. `paymentId`를 서버(Vercel 서버리스 함수)로 보내 PortOne REST로 결제 상태를 조회하고, `status === "PAID"`일 때만 열어야 합니다. 검증이 없으면 개발자 도구로 우회할 수 있습니다.

## 법적 고지

푸터의 사업자 정보 블록과 이용약관·개인정보처리방침·환불 규정 모달은 `DOCS` 객체에 들어 있습니다. 문구나 사업자 정보가 바뀌면 그대로 수정하면 됩니다.

## 수정 방법

```bash
git clone https://github.com/heechanii088-crypto/talk-signal.git
cd talk-signal
# index.html 수정 후
git commit -am "update"
git push
```

## 안내

재미로 보는 판독 도구입니다. 의학적·전문적 판단이 아니고, 관계의 결과를 보장하지 않습니다.
