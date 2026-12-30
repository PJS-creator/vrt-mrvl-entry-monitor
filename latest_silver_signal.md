# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-30**
- 실행시간(UTC): **2026-12-30 15:01:45**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 0.0 bp / latest 3.51
- IG OAS 4주 변화: 1.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 9.0 bp / latest 2.87
- VIX: 15.55
- NFCI: -0.458

### Leadership ratios
- SILJ/SLV gap: 6.57% / slope_proxy: 0.013747
- GDXJ/GLD gap: 0.37% / slope_proxy: -0.008638

## VZLA (Vizsla Silver)
- close: 3.0615 | RSI14: 45.686106 | ATR14%: 5.59%
- MA20 gap: -4.06% | MA50 gap: -2.20% | MA200 gap: -10.63%
- vol_ratio(Volume/Vol20): 0.044407 | gap_open: 0.00%
- RS vs SILJ gap: 6.46% / slope_proxy: 0.005047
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
- close: 8.37 | RSI14: 54.333646 | ATR14%: 6.19%
- MA20 gap: 2.68% | MA50 gap: 9.27% | MA200 gap: 4.65%
- vol_ratio(Volume/Vol20): 0.087857 | gap_open: 0.00%
- SilverMarginGate: SI=41.384998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 18.12% / slope_proxy: 0.022354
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
- close: 16.43 | RSI14: 47.295552 | ATR14%: 6.80%
- MA20 gap: -4.60% | MA50 gap: -1.29% | MA200 gap: -33.85%
- vol_ratio(Volume/Vol20): 0.052114 | gap_open: 0.61%
- RS vs SILJ gap: 7.74% / slope_proxy: 0.031842
- RS vs GDXJ gap: 5.68% / slope_proxy: 0.00338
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
