# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-21**
- 실행시간(UTC): **2026-12-22 03:00:45**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- BoE LPMVQJW failed (HTTPSConnectionPool(host='www.bankofengland.co.uk', port=443): Read timed out. (read timeout=20)), using cached values if available.

## Verdict
⏸ No entry today

## Checks
- RiskGreen: **True**
- CurveGreen: **False**
- DemandGreen(monthly): **False**
- MacroGreen: **False**
- PriceConfirm: **False**
- ENTRY_STRICT: **False**
- ENTRY_LOOSE: **False**

## Derived (UK rates/curve)
- TERM_SPREAD_10Y_POLICY: 100.0 bp / 4주 변화 -28.85 bp
- CURVE_10s5s: 36.49 bp / 4주 변화 1.71 bp

## NWG Price
- close: 578.8
- MA50: 605.06 / gap50: -4.34%
- MA200: 627.9336 / gap200: -7.82%

## Relative Strength
- RS vs FTSE gap: -5.81% / slope_proxy: -0.003365
- RS vs Peers gap: 3.04% / slope_proxy: 0.010316

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE
