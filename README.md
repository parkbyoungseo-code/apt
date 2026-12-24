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
