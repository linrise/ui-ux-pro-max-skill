# 한국어 대시보드 프리셋 (팀 아이너스 추가분)

이 문서는 이 포크(`linrise/ui-ux-pro-max-skill`)에서 추가한 자체 확장을 설명합니다.
업스트림의 검색 엔진·데이터 CSV·스크립트는 **한 줄도 수정하지 않았습니다.**

- 프리셋: [`presets/vanilla-dashboard/`](../presets/vanilla-dashboard/)
  - `index.html` — 빌드·CDN 없는 단일 파일 대시보드
  - `README.md` — 토큰 표, 3단 테마 계약, 한국어 UI/UX 규칙, 체크리스트
- 대상 화면: `ainusteam/team-ainus` 의 `/` 상태 페이지 (M1 Pro 작업 서버)

## 업스트림과 충돌하지 않게 둔 이유

업스트림은 `src/ui-ux-pro-max/data/` 의 CSV 와 `scripts/core.py` 바이트를
`catalog-summary.json`·`scripts/evaluate-relevance.py` 의 해시로 검증합니다
(`npm run verify:data`, relevance gate). 행을 하나 더하거나 스택을 등록하면
그 지문이 깨져 CI 게이트가 실패합니다. 그래서 확장은 **데이터·코드 바깥의
`presets/` 디렉터리**에 두고, 스택 CSV 를 건드리지 않았습니다.

## 업스트림 검색을 그대로 쓰는 법

```bash
python3 src/ui-ux-pro-max/scripts/search.py "dashboard ops status" --stack html-tailwind
python3 src/ui-ux-pro-max/scripts/search.py "tabular numbers korean dashboard" --domain ux
python3 src/ui-ux-pro-max/scripts/search.py "monitoring dashboard" --design-system --density 8
```

- `--density 8` 은 간격 토큰을 조밀하게 만들어 대시보드에 맞습니다.
- `--variance`·`--motion` 은 마케팅 페이지용이라 운영 화면에서는 낮게(1~3) 둡니다.

## 우리 규칙 (이 프리셋의 계약)

1. **테마는 `data-theme` 하나로만.** `data-theme-mode` 는 사용자가 고른 값, `data-theme` 은 해석된 값.
2. **숫자는 `tabular-nums`, 1,000 이상은 k/M 축약, 원값은 `title`/`aria-label`.**
3. **반응형은 360px 기준.** KPI 4열 → 2열, 타임라인 3열 → 2열.
4. **`word-break: keep-all` + 해시만 `overflow-wrap: anywhere`.**
5. **상태색 단독 사용 금지.** 글자 라벨을 항상 붙인다.

자세한 표와 체크리스트는 [프리셋 README](../presets/vanilla-dashboard/README.md) 에 있습니다.
