# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-04**
- 실행시간(UTC): **2026-12-04 15:01:13**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 16.0 bp / latest 3.48
- IG OAS 4주 변화: 3.0 bp / latest 0.94
- 10Y Real Yield 4주 변화: 27.0 bp / latest 2.91
- VIX: 18.46
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 7.61% / slope_proxy: 0.002253
- GDXJ/GLD gap: 0.18% / slope_proxy: -0.011413

## VZLA (Vizsla Silver)
- close: 3.22 | RSI14: 53.787708 | ATR14%: 6.23%
- MA20 gap: 5.61% | MA50 gap: -0.87% | MA200 gap: -7.89%
- vol_ratio(Volume/Vol20): 0.086004 | gap_open: 1.53%
- RS vs SILJ gap: 6.88% / slope_proxy: 0.004285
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
- close: 8.295 | RSI14: 56.175166 | ATR14%: 7.41%
- MA20 gap: 10.60% | MA50 gap: 5.43% | MA200 gap: 0.71%
- vol_ratio(Volume/Vol20): 0.176726 | gap_open: 0.58%
- SilverMarginGate: SI=45.380001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 14.71% / slope_proxy: 0.012472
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
- close: 17.584999 | RSI14: 55.603187 | ATR14%: 8.16%
- MA20 gap: 8.33% | MA50 gap: 2.92% | MA200 gap: -35.25%
- vol_ratio(Volume/Vol20): 0.115476 | gap_open: 0.11%
- RS vs SILJ gap: 10.92% / slope_proxy: -0.017754
- RS vs GDXJ gap: 7.48% / slope_proxy: -0.00842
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
