# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-23**
- 실행시간(UTC): **2026-12-23 22:36:22**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -14.0 bp / latest 3.58
- IG OAS 4주 변화: -1.0 bp / latest 0.97
- 10Y Real Yield 4주 변화: 7.0 bp / latest 2.86
- VIX: 17.35
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 9.67% / slope_proxy: 0.01013
- GDXJ/GLD gap: 1.23% / slope_proxy: -0.010661

## VZLA (Vizsla Silver)
- close: 3.33 | RSI14: 56.728856 | ATR14%: 5.73%
- MA20 gap: 5.97% | MA50 gap: 6.07% | MA200 gap: -3.28%
- vol_ratio(Volume/Vol20): 0.624219 | gap_open: 1.83%
- RS vs SILJ gap: 12.75% / slope_proxy: 0.004836
- Checks:
  - trend_ok: **False**
  - rs_ok: **True**
  - risk_ok: **True**
  - triggers: pullback=False, breakout=False
- **ENTRY_CANDIDATE**: **False**
- **ENTRY_CONFIRMED**: **False**

### Why not today?
- SilverUptrend=FALSE
- Trend(MA200/MA50)=FALSE
- Trigger(Pullback/Breakout)=FALSE

## SCZM (Santacruz Silver)
- close: 8.56 | RSI14: 58.191996 | ATR14%: 6.82%
- MA20 gap: 6.41% | MA50 gap: 11.95% | MA200 gap: 6.57%
- vol_ratio(Volume/Vol20): 0.866954 | gap_open: 1.45%
- SilverMarginGate: SI=42.290001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 18.75% / slope_proxy: 0.021336
- Checks:
  - trend_ok: **False**
  - rs_ok: **True**
  - risk_ok: **True**
  - triggers: pullback=False, breakout=False
- **ENTRY_CANDIDATE**: **False**
- **ENTRY_CONFIRMED**: **False**

### Why not today?
- SilverUptrend=FALSE
- Trend(MA200/MA50)=FALSE
- Trigger(Pullback/Breakout)=FALSE

## HYMC (Hycroft Mining)
- close: 17.24 | RSI14: 51.511098 | ATR14%: 7.58%
- MA20 gap: 2.13% | MA50 gap: 3.25% | MA200 gap: -32.26%
- vol_ratio(Volume/Vol20): 0.743475 | gap_open: 1.54%
- RS vs SILJ gap: 10.21% / slope_proxy: 0.023394
- RS vs GDXJ gap: 8.10% / slope_proxy: 0.001381
- Checks:
  - trend_ok: **False**
  - rs_ok: **True**
  - risk_ok: **True**
  - triggers: breakout=False, retest=False
- **ENTRY_CANDIDATE**: **False**
- **ENTRY_CONFIRMED**: **False**

### Why not today?
- MetalsUptrend(SI&GC)=FALSE
- Trend(MA200/MA50)=FALSE
- Trigger(Breakout/Retest)=FALSE
