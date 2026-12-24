# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-23**
- 실행시간(UTC): **2026-12-24 03:01:03**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- BoE LPMVTVX failed (HTTPSConnectionPool(host='www.bankofengland.co.uk', port=443): Read timed out. (read timeout=20)), using cached values if available.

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
- close: 589.8
- MA50: 602.152 / gap50: -2.05%
- MA200: 627.9819 / gap200: -6.08%

## Relative Strength
- RS vs FTSE gap: -4.50% / slope_proxy: -0.003469
- RS vs Peers gap: 4.06% / slope_proxy: 0.010453

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE
