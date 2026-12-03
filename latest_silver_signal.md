# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-02**
- 실행시간(UTC): **2026-12-03 03:01:07**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 11.0 bp / latest 3.51
- IG OAS 4주 변화: 2.0 bp / latest 0.95
- 10Y Real Yield 4주 변화: 23.0 bp / latest 2.88
- VIX: 19.26
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 7.16% / slope_proxy: 0.001877
- GDXJ/GLD gap: -0.72% / slope_proxy: -0.010921

## VZLA (Vizsla Silver)
- close: 3.2 | RSI14: 53.500218 | ATR14%: 6.67%
- MA20 gap: 4.95% | MA50 gap: -2.39% | MA200 gap: -8.62%
- vol_ratio(Volume/Vol20): 0.722865 | gap_open: 2.86%
- RS vs SILJ gap: 8.72% / slope_proxy: 0.004004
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
- close: 8.46 | RSI14: 58.580041 | ATR14%: 7.44%
- MA20 gap: 14.22% | MA50 gap: 7.27% | MA200 gap: 2.54%
- vol_ratio(Volume/Vol20): 1.056999 | gap_open: 3.83%
- SilverMarginGate: SI=46.009998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 19.97% / slope_proxy: 0.011025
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
- close: 16.99 | RSI14: 53.536891 | ATR14%: 8.94%
- MA20 gap: 4.98% | MA50 gap: -1.33% | MA200 gap: -37.98%
- vol_ratio(Volume/Vol20): 0.619992 | gap_open: 1.95%
- RS vs SILJ gap: 9.71% / slope_proxy: -0.027312
- RS vs GDXJ gap: 6.30% / slope_proxy: -0.010845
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
