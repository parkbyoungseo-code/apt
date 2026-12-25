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
- **경매 권리분석** — 등기부등본·매각물건명세서 파일/원문 붙여넣기/수동 체크로 1차 권리분석(소멸 예상 vs 낙찰자 인수 위험)과 입찰가 손익·안전마진을 계산합니다. **모든 분석은 브라우저 로컬(Client-side)에서만 실행되며, 올린 파일과 입력 내용은 서버·GitHub로 전송·저장되지 않습니다.** (참고용 1차 스크리닝이며 법률 자문이 아닙니다.)

## `cheongyak` 데이터 섹션 (청약 공고)
`public/data.json`의 `cheongyak` 객체와 `public/index.html`의 `<script id="seed">`(같은 JSON의 compact 직렬화)는 항상 동일하게 유지합니다.
- `updatedAt` (YYYY-MM-DD)
- `criteria`: `labels`(필터 배지), `tracks`(① 무순위·임의공급 / ② 다자녀 특별공급 안내 카드) — 일반 조건 라벨만 사용
- `summary`: `headline`, `notes`(각주 목록), `total`/`open`/`upcoming`/`closed`, `inRegion`
- `items[]`: `id`(청약홈 공고번호), `region`, `name`, `noticeType`, `areaTypes[]`, `householdCount`, `status`(`open`|`upcoming`|`closed`), `statusNote`, `applyStart`, `applyEnd`, `announceDate`, `fitTrack`, `fitLevel`(`partial`|`low`), `fitVerdict`, `fitReason`, `cautions[]`, `competition`, `priceInfo`, `sourceLabel`, `sourceUrl`, `adjacent`(관심 4개 시 외 참고 공고 여부)

청약 공고는 공개된 청약홈(한국부동산원)·LH 청약플러스 공고만 옮기며, 개인 정보·연락처·가족 정보는 넣지 않습니다.
