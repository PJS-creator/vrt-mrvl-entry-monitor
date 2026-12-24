# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-24**
- 실행시간(UTC): **2026-12-24 15:00:56**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- BoE IUDBEDR failed (HTTPSConnectionPool(host='www.bankofengland.co.uk', port=443): Read timed out. (read timeout=20)), using cached values if available.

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
- TERM_SPREAD_10Y_POLICY: None bp / 4주 변화 None bp
- CURVE_10s5s: 36.49 bp / 4주 변화 1.71 bp

## NWG Price
- close: 598.0
- MA50: 599.2 / gap50: -0.20%
- MA200: 628.1572 / gap200: -4.80%

## Relative Strength
- RS vs FTSE gap: -3.95% / slope_proxy: -0.003478
- RS vs Peers gap: 3.07% / slope_proxy: 0.010187

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE
