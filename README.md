# 픽킷의 살림·가전 가이드 — 반품마켓 에버그린 큐레이션 허브

병옥 님의 티스토리·SNS에서 연결하는 **쿠팡 반품마켓 에버그린 큐레이션 허브** 정적 페이지입니다.
배포: <https://zeno-deal-hub.vercel.app/> · 저장소: `frashpower456-dotcom/zeno-deal-hub` (Vercel 자동 배포, 빌드 없음)

- 가격·할인율·반품 재고 수량·도착 예정일·기준일처럼 시간이 지나면 틀리는 값은 페이지에 적지 않습니다(에버그린).
- 대신 카드마다 **추천 대상(이런 분께 딱!) · 핵심 포인트 칩 · 실시간 가격·반품 재고 확인 CTA**를 두고, 실제 가격·재고는 쿠팡 파트너스 링크로 확인하게 합니다.
- 매일 9시 자동 최신화 예약(`🛒-반품특가허브-아침-9시-업데이트`)은 중지(일시정지) 상태입니다. 이 페이지는 더 이상 가격 갱신이 필요 없습니다.

## 파일

| 경로 | 설명 |
| --- | --- |
| `index.html` | 페이지 본체 (단일 HTML, CSS·JS 인라인) |
| `fonts/PretendardVariable.woff2` | 본문 서체 Pretendard 가변폰트 (자체 호스팅. CSS에서 jsDelivr CDN도 함께 불러와 실패 시 대체) |
| `images/*.jpg` | 상품 사진 15장 (카드 15종과 1:1 대응) |
| `data/deals.json` | 에버그린 전환 전 마지막 실측 스냅샷(기록 보존용). 페이지는 이 파일을 읽지 않습니다. |

## 화면 구성

- **상단 바** — 픽킷의 살림·가전 가이드 / PICKIT · ZENO DEAL HUB, `🛍️ 반품마켓 큐레이션` 칩
- **히어로** — "고민 끝, 픽킷의 살림·가전 가이드" + 프로필 링크로 온 방문자를 반기는 인사, 바로 아래 공정위 고지(1곳)
- **반품 등급 가이드** — "반품 제품, 이렇게 고르면 실패 없어요" 미개봉·최상·상·중 4카드
- **필터 카드** — 카테고리 탭(전체 15 / 겨울가전 3 / IT·데스크 3 / 주방가전 9) + 고민별 태그 7종(가성비 입문, 전자파 걱정↓, 부부·가족용, 데스크 정리, 홈카페, 요리 시간↓, 음식물 냄새↓). 둘은 함께(AND) 동작하고, 태그 재클릭·`선택 해제`로 풀 수 있습니다. 결과가 없으면 안내 카드가 뜹니다.
- **상품 카드 15종** — 라운드 썸네일 + 파스텔 추천 타입 배지 + 카테고리 배지 + 상품명 + "이런 분께 딱!" 한 줄 + 포인트 칩 2~3개 + `실시간 가격·반품 재고 확인 →`(쿠팡 파트너스 단축 링크)
- **카테고리별 고르는 팁** 3카드 → **구매 전 확인 안내** → **블로그 배너**(zeno-info.tistory.com) → **푸터**(공정위 고지 2곳째 포함)

## 상품·링크 (변경 금지)

상품 번호는 기존 번호(1~3, 6~17)를 유지합니다. 파트너스 링크는 아래 15개가 전부이며, 카드 순서대로 1:1 대응합니다.

| # | 카테고리 | 상품 | 파트너스 링크 | 이미지 |
| --- | --- | --- | --- | --- |
| 1 | 겨울가전 | 한일의료기 탄소열선 고급 전기요 HL-D205(25) 북극곰 | `link.coupang.com/a/jbvKYMiZKC` | `images/winter-01-hanil-hl-d205.jpg` |
| 2 | 겨울가전 | 곰표한일 EMF 카본 탄소매트 MSP-F100GY | `link.coupang.com/a/jbvNqN5rdA` | `images/winter-02-gompyo-msp-f100gy.jpg` |
| 3 | 겨울가전 | 일월 워셔블 카본 온열 전기매트 더블 | `link.coupang.com/a/jbvOHpWCxU` | `images/winter-03-ilwol-iw-km59.jpg` |
| 6 | IT·데스크 | 벨킨 울트라차지 프로 3in1 WIZ040krCH | `link.coupang.com/a/jc4jm5h8yO` | `images/it-06-belkin-wiz040krch.jpg` |
| 7 | IT·데스크 | 벨킨 울트라차지 3in1 모듈형 WIZ052krWH | `link.coupang.com/a/jc4kD1TExU` | `images/it-07-belkin-wiz052krwh.jpg` |
| 8 | IT·데스크 | 벨킨 울트라차지 2in1 폴더블 WIZ039krBK | `link.coupang.com/a/jc4lGRGIuW` | `images/it-08-belkin-wiz039krbk.jpg` |
| 9 | 주방가전 | 네스프레소 버츄오 팝 GCV2 | `link.coupang.com/a/jgCellrbrw` | `images/kitchen-01-vertuo-pop-gcv2.jpg` |
| 10 | 주방가전 | 돌체구스토 네오 스타벅스 앳홈 세트 9782-A | `link.coupang.com/a/jgCe8ZxlW8` | `images/kitchen-02-dolce-gusto-neo-starbucks-9782a.jpg` |
| 11 | 주방가전 | 네스프레소 시티즈 D113 | `link.coupang.com/a/jgCfU93ZNQ` | `images/kitchen-03-nespresso-citiz-d113.jpg` |
| 12 | 주방가전 | 쿠쿠 에어프라이어 5.5L CAF-G0610TB | `link.coupang.com/a/jm4F6GBpzo` | `images/kitchen-04-cuckoo-caf-g0610tb.jpg` |
| 13 | 주방가전 | 키친아트 대용량 에어프라이어 6L KAF-880NK | `link.coupang.com/a/jm4GOxexbw` | `images/kitchen-05-kitchenart-kaf-880nk.jpg` |
| 14 | 주방가전 | 쿠쿠 스테인레스 오븐형 에어프라이어 18L CAFO-C1810EDG | `link.coupang.com/a/jm4HEz4vQW` | `images/kitchen-06-cuckoo-cafo-c1810edg.jpg` |
| 15 | 주방가전 | 드리미 리보 건조분쇄 음식물처리기 2.5L CVF70A | `link.coupang.com/a/jteOpcGQDs` | `images/kitchen-07-dreame-cvf70a.jpg` |
| 16 | 주방가전 | 쿠첸 제로핏 음식물처리기 3L CFP-EN302DBII | `link.coupang.com/a/jteO7ym7Eq` | `images/kitchen-08-cuchen-cfp-en302dbii.jpg` |
| 17 | 주방가전 | 스마트카라 블레이드X 5L SC-D0404-A | `link.coupang.com/a/jtePPM2Xwy` | `images/kitchen-09-smartkara-sc-d0404-a.jpg` |

- 파트너스 링크가 없던 4번(메디니스)·5번(보눔)은 삭제된 상태이며, `images/life-04-*.jpg`·`images/life-05-*.jpg`는 쓰이지 않는 파일로 남아 있습니다.
- 카드의 스펙·특징은 에버그린 전환 전 HTML에 적혀 있던 사실만 옮겼습니다.

## 고칠 때 규칙

- 고정 가격·할인율·재고 개수·도착일·기준 날짜 같은 시한성 문구를 다시 넣지 마세요(에버그린 원칙).
- 상품을 추가할 때는 파트너스 단축 링크·이미지·카테고리(`data-cat`)·고민 태그(`data-moods`, 여러 개는 공백 구분)를 함께 넣고, 카테고리 탭 숫자와 히어로의 "15종" 문구도 맞춰 주세요.
- 공정위 고지 문구는 상단·하단 2곳에 그대로 둡니다: "이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다."
- 수정 후 `git push origin main` 하면 Vercel이 자동 배포합니다(빌드 없음, 정적 파일, 루트 `index.html`).
