# knollo-event

놀로 CRM 캠페인용 정적 랜딩 페이지 모음이에요. GitHub Pages로 배포해요.

## 페이지

| 경로 | 내용 |
| --- | --- |
| `/` | 놀로 스토어 메인(https://knollo.store/)으로 바로 이동 |
| `/santa-letter/` | 설채현케어 성향평가 유저용, 반려견이 산타에게 쓴 편지 |

## 폴더 이름 규칙

캠페인 하나 = 폴더 하나 = `index.html` 하나예요. 폴더 이름이 그대로 주소가 돼요 (`event.knollo.store/<폴더>/`).

1. **영문 소문자, 숫자, 하이픈(-)만** 써요. 한글, 대문자, 띄어쓰기, 밑줄(_)은 쓰지 않아요.
2. **영문자로 시작**하고, **3~30자**로 해요.
3. **무엇을 하는 페이지인지** 드러나게 지어요. 예: `santa-letter`, `persona-quiz`
4. **해마다 반복되는 캠페인은 끝에 연도**를 붙여요. 예: `santa-letter-2027`, `newyear-2027`
5. **테스트용 페이지는 `test-`로 시작**하고, 발송 전에 지워요. 예: `test-santa-letter`
6. **한 번 문자로 보낸 폴더는 이름을 바꾸거나 지우지 않아요.** 이미 나간 링크가 깨져요. 끝난 캠페인은 페이지 안에 종료 안내를 넣어요.
7. **예약된 이름은 쓰지 않아요:** `assets`(공통 이미지·폰트), `index.html`(루트), `CNAME`, `.`이나 `_`로 시작하는 이름
8. **측정값도 폴더 이름과 맞춰요:** 버튼 링크의 `utm_campaign` 값은 폴더 이름과 똑같이 써요. 예: `utm_campaign=santa-letter`

## santa-letter 링크 규칙

```
https://event.knollo.store/santa-letter/?e=low&d=7IS47IOB7J20
```

| 파라미터 | 필수 | 값 |
| --- | --- | --- |
| `e` | 권장 | 에너지 구간. `low`, `excite`, `energy`, `frustrate`, `high` 중 하나. 없거나 틀리면 `low` |
| `d` | 선택 (권장) | 강아지 이름을 인코딩한 값. UTF-8 → base64url, 끝의 `=` 제거. 예: 세상이 → `7IS47IOB7J20`. `n`보다 우선 |
| `n` | 선택 | 강아지 이름 그대로(최대 10자). `d`가 없을 때만 씀. 둘 다 없으면 "우리 아이"로 표시 |

### 에너지 구간 매핑

| `e` | 성향평가 좌표 | 연계 상품 | 버튼 링크 |
| --- | --- | --- | --- |
| `low` | Z=1 | 터키츄 링 | https://a.knollo.store/santa-low |
| `excite` | Z=2, 순번 (n-1)%3 = 0 | 이지트릿 | https://a.knollo.store/santa-excite |
| `energy` | Z=2, 순번 (n-1)%3 = 1 | 산양유밀크 | https://a.knollo.store/santa-energy |
| `frustrate` | Z=2, 순번 (n-1)%3 = 2 | 터키츄 링 | https://a.knollo.store/santa-frustrate |
| `high` | Z=3 | 터키츄 링 | https://a.knollo.store/santa-high |

쿠폰 안내는 고정 문구예요: 첫 구매 25% 쿠폰, 12월 13일(일)까지 사용.

중에너지 순번 규칙은 결과 코드(예: `T112_01`)의 순번이 페르소나 문서의 행 순서와 같다는 가정이에요. 발송 전에 몇 개 대조해 확인해 주세요.

## year-end 링크 규칙

연말 성향별 놀이 랜딩이에요. 상품 요소 없이 플레이 챌린지로만 연결해요.

```
https://event.knollo.store/year-end/?c=T112_01&d=7IS47IOB7J20
```

| 파라미터 | 필수 | 값 |
| --- | --- | --- |
| `c` | 권장 | 성향평가코드(예: `T112_01`, `112`). 앞 세 자리로 성향명과 에너지 구간을 정해요(세 번째 자리 1=저, 2=중, 3=고) |
| `e` | 선택 | `c`가 없을 때만 씀. `low`, `mid`, `high`. 둘 다 없으면 `mid` |
| `d` / `n` | 선택 | 강아지 이름. santa-letter와 같은 규칙 |

### 구간별 카드

| 구간 | 놀이 티켓 1 (성향 맞춤) | 놀이 티켓 2 (시즈널, 공통) | 공통 |
| --- | --- | --- | --- |
| 저 | 꺼내 먹어요 컵 속에 간식 | 귀여운 산타로 변신! | 겨울 읽을거리 |
| 중 | 트릿으로 이름 쓰기 | 귀여운 산타로 변신! | 겨울 읽을거리 |
| 고 | 돌돌 말아요 수건 김밥 | 귀여운 산타로 변신! | 겨울 읽을거리 |

### 카드별 에어브릿지 링크

| 구간 | 놀이 티켓 1 | 놀이 티켓 2 | 겨울 읽을거리 |
| --- | --- | --- | --- |
| 저 | https://a.knollo.store/vsgmdae | https://a.knollo.store/g8yrowf | https://a.knollo.store/5c9wtr3 |
| 중 | https://a.knollo.store/ye6yiso | https://a.knollo.store/q87ga7g | https://a.knollo.store/mwwotjp |
| 고 | https://a.knollo.store/ifadku3 | https://a.knollo.store/8cdby8i | https://a.knollo.store/1lu85b1 |

## 배포 전 할 일

- Pages 설정에서 사용자 지정 도메인 등록, HTTPS 켜기
- 저장소가 공개이므로 회원 정보·내부 정보는 넣지 않기
