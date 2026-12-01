# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-01**
- 실행시간(UTC): **2026-12-01 11:10:09**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 24.0 bp / latest 3.68
- IG OAS 4주 변화: 3.0 bp / latest 0.97
- 10Y Real Yield 4주 변화: 19.0 bp / latest 2.79
- VIX: 23.81
- NFCI: -0.444

### Leadership ratios
- SILJ/SLV gap: 9.28% / slope_proxy: 0.001021
- GDXJ/GLD gap: -2.64% / slope_proxy: -0.010757

## VZLA (Vizsla Silver)
- close: 3.08 | RSI14: 50.141537 | ATR14%: 7.32%
- MA20 gap: 1.47% | MA50 gap: -7.20% | MA200 gap: -12.19%
- vol_ratio(Volume/Vol20): 0.758259 | gap_open: 2.58%
- RS vs SILJ gap: 7.06% / slope_proxy: 0.0036
- Checks:
  - trend_ok: **False**
  - rs_ok: **True**
  - risk_ok: **True**
  - triggers: pullback=True, breakout=False
- **ENTRY_CANDIDATE**: **False**
- **ENTRY_CONFIRMED**: **False**

### Why not today?
- SilverUptrend=FALSE
- Trend(MA200/MA50)=FALSE

## SCZM (Santacruz Silver)
- close: 8.64 | RSI14: 60.617633 | ATR14%: 7.57%
- MA20 gap: 19.35% | MA50 gap: 9.13% | MA200 gap: 4.60%
- vol_ratio(Volume/Vol20): 1.193033 | gap_open: 3.34%
- SilverMarginGate: SI=44.275002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 25.79% / slope_proxy: 0.008801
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
- close: 16.66 | RSI14: 52.25526 | ATR14%: 9.71%
- MA20 gap: 3.42% | MA50 gap: -4.28% | MA200 gap: -39.58%
- vol_ratio(Volume/Vol20): 0.889135 | gap_open: 4.06%
- RS vs SILJ gap: 9.87% / slope_proxy: -0.035626
- RS vs GDXJ gap: 6.95% / slope_proxy: -0.012845
- Checks:
  - trend_ok: **False**
  - rs_ok: **False**
  - risk_ok: **True**
  - triggers: breakout=False, retest=False
- **ENTRY_CANDIDATE**: **False**
- **ENTRY_CONFIRMED**: **False**

### Why not today?
- MetalsUptrend(SI&GC)=FALSE
- Trend(MA200/MA50)=FALSE
- RelativeStrength(vs GDXJ/SILJ)=FALSE
- Trigger(Breakout/Retest)=FALSE
