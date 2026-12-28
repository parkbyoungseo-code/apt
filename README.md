# APT Radar — 서울·경기 40평대 아파트 레이더

서울·경기 전역에서 **4~5억대 · 매매 · 40평대(132~165㎡) · 방 4개·화장실 2개 · 1,000세대 이상 · 준공 15년 이하(2011년 이후)** 조건에 맞는 단지와 실매물을 매일 추적하는 정적 웹앱입니다.

## 구조
- `public/index.html` — 단일 정적 HTML (빌드 과정·외부 CDN 의존성 없음)
- `public/data.json` — 일일 조사 데이터 JSON (`fetch('data.json', { cache: 'no-store' })`)
- `wrangler.jsonc` — Cloudflare Workers Static Assets 배포 설정

## 로컬 확인
```bash
python3 -m http.server 8000 --directory public
```

## Cloudflare Workers Git 배포 연결
1. Cloudflare Dashboard → **Workers & Pages** → **Create / Connect to Git** → 이 저장소(`main` 브랜치) 선택
2. Root directory: 저장소 루트 (`.`)
3. Build command: 비움 (정적 HTML/JSON)
4. Deploy command: `npx wrangler deploy`
5. `public/data.json`이 갱신되어 `main` 브랜치에 푸시되면 자동 재배포됩니다.

## 메뉴 구성
- **매매 레이더** — 40평대 저평가 매매 레이더(맨 위 동탄 예측 그래프 포함, 기존 화면 그대로)
- **동탄 예측** — 동탄 시세 변화·폭락 시기 예측 차트만 보기
- **청약 공고** — 맞춤 청약 공고(무주택 · 다자녀 3자녀 · 통장 있음(비1순위) · 40평 전후(전용 100㎡+) · 경기 남부). `public/data.json`의 `cheongyak` 섹션을 읽어 표시하며, 매일 오전 8시 보고에서 갱신됩니다.
- **경매 권리분석** — 탭 상단에 **동탄2·인근 실전 경매·공매 리스트업**(`auction_listings`)을 두고, 그 아래에서 등기부등본·매각물건명세서 파일/원문 붙여넣기/수동 체크로 1차 권리분석(소멸 예상 vs 낙찰자 인수 위험)과 입찰가 손익·안전마진을 계산합니다. **모든 분석은 브라우저 로컬(Client-side)에서만 실행되며, 올린 파일과 입력 내용은 서버·GitHub로 전송·저장되지 않습니다.** (참고용 1차 스크리닝이며 법률 자문이 아닙니다.)
- **우리집 관리비** — 아파트아이(APT i) 스타일의 개인 관리비 대시보드. 고지서 JSON 가져오기/백업 내보내기/직접 입력(월 추가)/가상 샘플 보기/초기화를 제공하고, 요약 카드(D-day)·에너지 비교(우리집 vs 동일면적 평균)·절감 인사이트(월별 단가 추적·평균 대비 초과액·절감 체크리스트)·전년동월 비교·13개월 사용량 추이·25개 세부 항목 명세(정렬·검색·급증 TOP 3)·검침 지침을 표시합니다. **모든 데이터는 브라우저 `localStorage`(`apt_homefee_v1`)에만 저장되며 서버·GitHub로 전송·저장되지 않습니다.** 공개 저장소에는 익명 템플릿과 가상 샘플만 포함합니다.

## `auction_listings` 데이터 섹션 (동탄2·인근 경매·공매 리스트업)
`public/data.json`의 `auction_listings` 객체와 `public/index.html`의 `<script id="seed">`(같은 JSON의 compact 직렬화)는 항상 동일하게 유지합니다. 매일 오전 8시 자동 갱신 기준은 **평형 제한 없이 「방 4개 · 화장실 2개」 아파트 진행 경매·공매(동탄2 우선, 인근은 별도 분리)**입니다 (`daily_update.criteria`).
- `as_of` / `checked_at`, `scope`, `result_summary`, `daily_update`
- `sources_checked[]`: `name`, `url`, `method`, `status` (등기부등본은 유료·로그인 필요로 미열람 → 권리는 공개 매각물건명세서·현황조사서 요약 추정)
- `items[]`: 조건(동탄2·40평 전후·진행 중)에 맞는 물건. 2026-12-25 기준 `[]`(0건)
- `empty_reason`: `summary`, `counts`, `why_zero[]`, `filter_caveat`, `limitations[]`
- `dongtan2_other_active_apartments[]` — 동탄2에서 진행 중인 다른 평형 물건 (2026-12-25 기준 4건, 전부 74~85㎡)
- `nearby_reference_items[]` — 인근(동탄1·오산 등) 참고 물건 (2026-12-25 기준 5건)
- 각 물건 공통 필드: `id`, `case_no`, `court`, `complex`, `address`, `dong_name`, `dongtan_zone`, `exclusive_m2`, `supply_pyeong_est`, `rooms_baths`, `room_bath_check{status,label}`, `size_40pyeong_match`, `appraisal_krw`, `min_bid_krw`, `discount_pct`, `fail_count`, `sale_date`, `status`, `risk_grade`(`low`|`mid`|`high`|`unknown`), `risk_summary`, `rights_details{malso_basis_right_est, tenant_status, opposing_power, special_notes, sale_spec_checked}`, `registry_status`, `source_url`, `cross_check_urls[]`, `notes`, `market_ref_krw`, `market_ref_label`, `calc_prefill{appraisal_man, minbid_man, bid_man, market_man, baseline, movein, dividend, no_tenant, mortgage}`
- `recommendation`: `dongtan2_40pyeong_candidate`(null 가능), `comment`, `nearby_cheapest_low_risk[]`(추천 id·이유), `dongtan2_same_region_cheap_but_small[]`
- `attachments_and_next_steps[]`

등기부등본(인터넷등기소 유료 700~1,000원)은 자동으로 발급하지 않으며, 물건 카드의 `이 물건 입찰가 계산기로 불러오기`는 `calc_prefill` 값으로 아래 로컬 분석기(감정가·최저입찰가·예상 시세·말소기준일·전입일·임차인 없음·근저당)를 채웁니다. 개인 이름은 공개자료의 가림 표기(OO) 그대로이며 연락처·생년월일 등 개인 정보는 넣지 않습니다.

## `cheongyak` 데이터 섹션 (청약 공고)
`public/data.json`의 `cheongyak` 객체와 `public/index.html`의 `<script id="seed">`(같은 JSON의 compact 직렬화)는 항상 동일하게 유지합니다.
- `updatedAt` (YYYY-MM-DD)
- `criteria`: `labels`(필터 배지), `tracks`(① 무순위·임의공급 / ② 다자녀 특별공급 안내 카드) — 일반 조건 라벨만 사용
- `summary`: `headline`, `notes`(각주 목록), `total`/`open`/`upcoming`/`closed`, `inRegion`
- `items[]`: `id`(청약홈 공고번호), `region`, `name`, `noticeType`, `areaTypes[]`, `householdCount`, `status`(`open`|`upcoming`|`closed`), `statusNote`, `applyStart`, `applyEnd`, `announceDate`, `fitTrack`, `fitLevel`(`partial`|`low`), `fitVerdict`, `fitReason`, `cautions[]`, `competition`, `priceInfo`, `sourceLabel`, `sourceUrl`, `adjacent`(관심 4개 시 외 참고 공고 여부)

청약 공고는 공개된 청약홈(한국부동산원)·LH 청약플러스 공고만 옮기며, 개인 정보·연락처·가족 정보는 넣지 않습니다.

## 우리집 관리비 — 브라우저 로컬 데이터 (`localStorage`)
`우리집 관리비` 메뉴는 서버 API나 `public/data.json`을 쓰지 않고, 사용자가 올린 JSON(또는 직접 입력)을 **현재 브라우저의 `localStorage` 키 `apt_homefee_v1`**에만 보관합니다. 서버·GitHub로 전송·저장하지 않으며, 공개 저장소에는 실제 고지서·동호수·금액을 넣지 않습니다(가상 샘플만 코드에 포함).
- 가져오기(JSON) 형식 — 단일 월 객체, 배열, `{"months":[...]}`, `{"months":{"YYYY-MM":{...}}}`, 백업 `{"schema":"apt-homefee-backup-v1","months":[...]}` 모두 지원.
- 월 객체 주요 필드: `month`(YYYY-MM), `total`, `prevTotal`, `delta`, `dueDate`, `household`, `areaM2`, `periodElectric`, `periodWaterHeat`, `cardDiscountTotal`, `discountAmount`, `yoyComparison[{month,prevYear,currYear}]`, `energyCompare{electric{ours,avg,detail},heat{ours,avg,detail}}`, `items[{name,prev,curr,delta}]`, `usageHistory[{month,e,hw,w,h}]`, `meters{electric,hotwater,water,heat{label,unit,prev,curr,usage}}`.
- 절감 인사이트(단가 추적·평균 대비 초과액 연간 환산·절감 체크리스트)는 모두 이 화면의 입력값으로 계산한 참고 추정치입니다.
