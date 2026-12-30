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
- **경매 권리분석** — 탭 상단에 **동탄2·인근 실전 경매·공매 리스트업**(`auction_listings`)을 두고, **물건 유형 필터 칩 `전체 / 아파트 / 상가·근린`**으로 아파트 경매와 **상가·근린(근린생활시설·업무시설) 경매물건**(`commercial_items`)을 나눠 봅니다. 상가·근린을 선택하면 **상가 전용 권리분석 체크리스트**(`commercial_checklist`: 상가임대차 대항력·확정일자·환산보증금 / 선순위 임차인 보증금 인수·배당요구 종기일 / 체납 관리비(공용부분) / 업종·건축물 용도·위반건축물 / 부가가치세(건물분)·명도·공실 / 권리금 / 근저당·가압류·압류·유치권·말소기준권리)가 표시됩니다. 그 아래에서 등기부등본·매각물건명세서 파일/원문 붙여넣기/수동 체크로 1차 권리분석(소멸 예상 vs 낙찰자 인수 위험)과 입찰가 손익·안전마진을 계산합니다. **모든 분석은 브라우저 로컬(Client-side)에서만 실행되며, 올린 파일과 입력 내용은 서버·GitHub로 전송·저장되지 않습니다.** (참고용 1차 스크리닝이며 법률 자문이 아닙니다.)
- **동탄 예측** — `dongtan_forecast` 전용 탭(2021~2029 그래프·KPI·시그널·시나리오 표). **매매 레이더 탭에는 그래프를 중복 표시하지 않고 `동탄 예측 보기 →` 이동 버튼만** 둡니다.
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
- `reflected_at`: 탭 상단 배지에 표시하는 `최종 반영 YYYY-MM-DD HH:MM KST`
- `commercial_items[]` — 경기 남부(화성 동탄구·수원 영통구·오산·용인 기흥구) 진행 중 **상가·근린생활시설·업무시설(법원 물건종별: 상가)** 경매물건. 공통 필드: `id`, `case_no`, `court`, `complex`, `address`, `region_group`, `region_label`, `dong_name`, `usage_type`, `building_use`, `exclusive_m2`, `flat_pyeong`, `land_share_m2`, `floor`, `appraisal_krw`, `min_bid_krw`, `discount_pct`, `fail_count`, `sale_date`, `status`, `claim_krw`, `claim_label`, `dividend_end`, `appraisal_date`, `occupancy`, `risk_grade`(공개 화면에서 권리가 가려져 `unknown`), `risk_summary`, `rights_details{malso_basis_right_est, tenant_status, opposing_power, special_notes, sale_spec_checked}`, `registry_status`, `source_url`, `cross_check_urls[]`(미공 원문), `notes`, `commercial_ctx{hwan_threshold_man, hwan_threshold_note}`(상가임대차법 시행령 제2조 지역별 환산보증금 기준), `calc_prefill`
- `commercial_meta`: `as_of`, `checked_at`, `reflected_at`, `scope`, `source`, `regions[]`, `count`, `sources_checked[]`, `limitations[]`, `disclaimer`
- `commercial_checklist[]`: 상가 전용 권리분석 체크리스트 7개 항목(`key`, `title`, `detail`, `check`)

상가·근린 물건은 미공(migong.kr — 대법원 법원경매정보 공개 물건 전재)에서 2026-12-28 21시경 직접 조회한 값만 수록했습니다. 말소기준권리·임차인 보증금·대항력·관리비 체납·상가 시세는 공개 화면에서 가려져 있어 모두 `미확인`으로 표기하며, 등기부등본·매각물건명세서·현황조사서·관리비 체납 원본 열람이 필수입니다.

등기부등본(인터넷등기소 유료 700~1,000원)은 자동으로 발급하지 않으며, 물건 카드의 `이 물건 입찰가 계산기로 불러오기`는 `calc_prefill` 값으로 아래 로컬 분석기(감정가·최저입찰가·예상 시세·말소기준일·전입일·임차인 없음·근저당)를 채웁니다. 개인 이름은 공개자료의 가림 표기(OO) 그대로이며 연락처·생년월일 등 개인 정보는 넣지 않습니다.

## `cheongyak` 데이터 섹션 (청약 공고)
`public/data.json`의 `cheongyak` 객체와 `public/index.html`의 `<script id="seed">`(같은 JSON의 compact 직렬화)는 항상 동일하게 유지합니다.
- `updatedAt` (YYYY-MM-DD)
- `criteria`: `labels`(필터 배지), `tracks`(① 무순위·임의공급 / ② 다자녀 특별공급 안내 카드) — 일반 조건 라벨만 사용
- `summary`: `headline`, `notes`(각주 목록), `total`/`open`/`upcoming`/`closed`, `inRegion`
- `items[]`: `id`(청약홈 공고번호), `region`, `name`, `noticeType`, `areaTypes[]`, `householdCount`, `status`(`open`|`upcoming`|`closed`), `statusNote`, `applyStart`, `applyEnd`, `announceDate`, `fitTrack`, `fitLevel`(`partial`|`low`), `fitVerdict`, `fitReason`, `cautions[]`, `competition`, `priceInfo`, `sourceLabel`, `sourceUrl`, `adjacent`(관심 4개 시 외 참고 공고 여부)

청약 공고는 공개된 청약홈(한국부동산원)·LH 청약플러스 공고만 옮기며, 개인 정보·연락처·가족 정보는 넣지 않습니다.

## `cheongyak_price_table` 데이터 섹션 (청약 공고 평수 기준 분양가)
`cheongyak`을 주택형 단위로 정규화한 표로, `public/index.html`의 `청약 공고` 탭(KPI·정렬/필터·41행 타입 표·카드 미니 표)이 이 데이터를 사용합니다. `meta.cheongyakUpdatedAt`이 `cheongyak.updatedAt`과 같은 스냅샷일 때만 표시되고, 다르면 기존 문자열 분양가 카드로 자동 폴백합니다. **`cheongyak`을 갱신할 때 이 섹션도 함께 재생성**하고 `<script id="seed">`는 `data.json`과 동일하게 유지합니다.
- `meta`: `cheongyakUpdatedAt`, `statusBasis`, `formula`(1㎡ = 0.3025평), `today` 등
- `notices[]`: `cheongyak.items`에서 파생한 공고 목록(이름·지역·상태·일정·cautions·옵션 등)
- `rows[]`: 주택형 행 — `typeSpec`, `exclM2Min/Max` → `exclPyeongMin/Max/Mid`(전용 평), `band`(`40plus`|`30s`|`small`), `priceMin/Max`(원), `supplyM2`·`supplyPyeong`(원문 명시 없으면 null → UI `공급 미확인`), `ppExclMin/Max`·`ppSupplyMin/Max`(평당가, 만원/평)
- 공급면적은 원문에 타입별로 명시된 경우만 채우고 추정하지 않습니다.

## `dongtan_urgent_sales` 데이터 섹션 (🔥 동탄1·2 급매)
네이버 부동산 실조회 `급매` 표기 매매 매물입니다. **`items[]`는 `price_man`(만원) 오름차순 — 가장 싼 매물이 맨 위**이며(`sort_order: "price_man_asc"`), `index.html` 렌더러도 `price_man` 오름차순으로 정렬해 기본 정렬은 `가격 낮은 순(최저가 → 높은 가격)`입니다. `items[]` 필드: `id`, `complex`, `zone`(동탄1|동탄2), `dong`, `building_dong`, `type_label`, `pyeong`, `area_class`, `rooms`, `baths`, `price_man`, `price_text`, `price_band`, `urgent_quote`, `confirm_date`, `owner_verified`, `provider`, `realtor`, `url`, `flags[]`, `recent_trade_text`(미확인 가능) 등.

## 방3·화1 제외 필터 (2026-12-30, `room_bath_filter`)
사용자 지시("apt에서 방3개, 화1은 제외해 주세요")에 따라 **방 3개 이하 또는 화장실 1개 이하**인 주거용 물건을 모든 탭의 목록에서 제외했습니다. 기준은 방4·화장실2 유지입니다.
- `room_bath_filter`(최상위): `rule`, `user_instruction`, `applied_at`, `excluded_total`(17), `breakdown[]`(섹션·탭별 before/excluded/after/unknown_kept)
- `dongtan_urgent_sales.room_filter`: 급매 16건 중 방3 7건 제외 → 9건(전부 방4·화2, `price_man` 오름차순 유지). 제외 7건은 `excluded_items[]`에 기록
- `auction_listings.room_filter`: 주거용 경매 방3·화2 10건 제외 — 동탄2 3건(1722·1745·1163), 동탄1 3건(58284·57177·1642), 서울 40평대 후보 4건(트리마제·항동제일풍경채포레스트·갤러리아팰리스·장안삼성쉐르빌 119.78㎡). 상가·근린 9건은 주거용이 아니므로 유지
- **미확인·상충은 임의 추정 없이 유지(따로 표기)**: 경매 동탄2 3건(12063·57733·54762) · 동탄1 2건(1813-1·2) · 인근 3건(56229 미확인, 57062·58323 방4·욕실 미확인) · 서울 40평대 상충 1건(건영신림5차: 평면도 방4·욕실2 vs 감정평가서 화장실1개) · 매매 레이더 표기 엇갈림 1개 단지(한빛마을5단지캐슬앤칸타빌: 단지정보 3/2 vs 매물 설명 방4)
- `cheongyak_price_table.meta.roomBathFilter`: 청약 데이터에는 주택형별 방·욕실 수가 없어 41개 타입 전부 `미확인` → 제외 0건(추정 안 함). `cheongyak.criteria.labels`에 `방3·화1 제외 적용` 배지 추가
- UI: 상단 `#room-filter-badge`(방3·화1 제외 적용 · 17건 제외), 매매 레이더 필터 칩, 경매 탭 `#al-roomfilter`, 급매 KPI·유의사항, 청약 notes에 제외 건수 표시

## `radar_integrated_insight` (🎯 방4·화2 통합 저평가 분석·예측, 2026-12-30)
`매매 레이더` 탭 최상단의 4축 통합 패널이 읽는 데이터입니다. 사용자 확정 결정("경매는 경매 권리분석에 그대로 두고 매매, 동탄예측, SNS팩트체크 급매 데이터만 활용해서 매매레이더에 반영하겠습니다.")에 따라 **경매(`auction_listings`)·청약(`cheongyak`)·상가(`commercial_items`)는 포함하지 않습니다.**
- 4축: ① `complexes`(일반 매매 10개 단지, 방4·화2 제외 규칙 유지) ② `dongtan_forecast`(동탄 예측) ③ `sns_factcheck`(SNS 팩트체크) ④ `dongtan_urgent_sales`(동탄1·2 급매 9건, 가격 낮은 순 유지)
- `axes_summary[4]`: 4축 요약 스트립 값(최저 호가·핵심 할인율 / 급매 최저 / 동탄 예측 국면 / SNS 사실 확인·과장 주의 건수)
- `comparison[19]`: 통합 비교표 행 — `kind`(`매매`|`급매`), `name`, `region`, `type_text`, `pyeong_text`, `rooms:4`, `baths:2`, `price_man`, `price_text`, `recent_trade_man`, `recent_trade_text`(`미확인` 가능), `discount_text`, `diff_man`/`diff_text`(호가 − 최근 동일 평형 실거래, 음수 = 호가가 더 낮음), `constraints_text`(세안고/입주 제약), `evidence{key,label,note}`(충분|일부 미확인), `sns_badge{label,signal_id,note}`(과장 주의|사실 확인|해당 없음)
- `top_candidates[5]` + `top_candidates_basis`: 가짜 종합 점수·억지 확률 없이 "호가가 최근 동일 평형 실거래보다 낮은지, 3년 최고 대비 할인"이라는 화면 기준의 단순 정렬
- `hypothesis`: `blocks[3]`(동탄 예측 국면 / SNS 심리 과열·과장 여부 / 매매·급매 가격 위치) + `actions.watch`(지금 관망할 조건) · `actions.precheck`(선제 검토할 가격대) · `actions.falsify`(가설 반증 조건) — 모두 **추론·예측 가설, 투자 권유 아님**으로 명시
- `sns_relations[]`: SNS 신호와 행의 연결 근거(과장 주의 sns-04 → 급매, 사실 확인 sns-05 → 김포, extra-01 → 평택, sns-07 → 시장 배경)
- `verification`: `auction_rows_included:0`, `cheongyak_rows_included:0`, `non_room4_or_non_bath2_rows:0`, `urgent_prices_man`(오름차순), `urgent_recent_trade`(확인·최근 3년 7 / 2019년 마지막 거래 1 / 미확인 1)
- `scope.excluded` / `scope.excluded_keys`: 제외 데이터 명시 · `caveats[]` · `sources[]` · `reflected_at`

## 급매 9건 동일 평형 실거래 보강 (2026-12-30, `dongtan_urgent_sales`)
`dongtan_urgent_sales.items[]`의 `recent_trade_text`·`recent_trade_man`·`recent_trade_date`·`recent_trade_floor`·`recent_trade_diff`(문자열)·`recent_trade_diff_man`·`recent_trade_diff_pct`·`recent_trade_status`(`confirmed`|`old`|`not_found`)·`recent_trade_3y_range`·`recent_trade_avg_3m_man`·`trade_lookup`을 2026-12-30 네이버페이 부동산 단지 시세(실거래가) 탭에서 직접 조회해 채웠습니다(국토교통부 실거래가 기준, 전화 금지).
- 9건 중 8건 확인: 최근 3년 내 거래 7건 + 서해더블루스페이스(2019.11.21이 마지막 거래 → 차액 계산 보류) 1건
- 미확인 1건: 중흥에스클래스더테라스리버파크3차 155.68D㎡ — 단지 시세 탭 실거래 정보 없음 → `미확인` 유지
- `summary`에 `recent_trade_confirmed:7` · `recent_trade_old:1` · `recent_trade_unknown:1` 추가

## 우리집 관리비 — 브라우저 로컬 데이터 (`localStorage`)
`우리집 관리비` 메뉴는 서버 API나 `public/data.json`을 쓰지 않고, 사용자가 올린 JSON(또는 직접 입력)을 **현재 브라우저의 `localStorage` 키 `apt_homefee_v1`**에만 보관합니다. 서버·GitHub로 전송·저장하지 않으며, 공개 저장소에는 실제 고지서·동호수·금액을 넣지 않습니다(가상 샘플만 코드에 포함).
- 가져오기(JSON) 형식 — 단일 월 객체, 배열, `{"months":[...]}`, `{"months":{"YYYY-MM":{...}}}`, 백업 `{"schema":"apt-homefee-backup-v1","months":[...]}` 모두 지원.
- 월 객체 주요 필드: `month`(YYYY-MM), `total`, `prevTotal`, `delta`, `dueDate`, `household`, `areaM2`, `periodElectric`, `periodWaterHeat`, `cardDiscountTotal`, `discountAmount`, `yoyComparison[{month,prevYear,currYear}]`, `energyCompare{electric{ours,avg,detail},heat{ours,avg,detail}}`, `items[{name,prev,curr,delta}]`, `usageHistory[{month,e,hw,w,h}]`, `meters{electric,hotwater,water,heat{label,unit,prev,curr,usage}}`.
- 절감 인사이트(단가 추적·평균 대비 초과액 연간 환산·절감 체크리스트)는 모두 이 화면의 입력값으로 계산한 참고 추정치입니다.
