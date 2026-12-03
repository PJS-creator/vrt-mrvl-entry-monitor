# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-03**
- 실행시간(UTC): **2026-12-03 15:01:11**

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
- VIX: 18.38
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 6.06% / slope_proxy: 0.002024
- GDXJ/GLD gap: -0.24% / slope_proxy: -0.011221

## VZLA (Vizsla Silver)
- close: 3.21 | RSI14: 53.791716 | ATR14%: 6.42%
- MA20 gap: 5.42% | MA50 gap: -1.59% | MA200 gap: -8.26%
- vol_ratio(Volume/Vol20): 0.178623 | gap_open: 2.50%
- RS vs SILJ gap: 5.92% / slope_proxy: 0.004123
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
- close: 8.3 | RSI14: 56.732547 | ATR14%: 7.61%
- MA20 gap: 11.60% | MA50 gap: 5.40% | MA200 gap: 0.67%
- vol_ratio(Volume/Vol20): 0.293471 | gap_open: 3.43%
- SilverMarginGate: SI=46.415001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 14.27% / slope_proxy: 0.011498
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
- close: 17.68 | RSI14: 56.345789 | ATR14%: 8.38%
- MA20 gap: 9.17% | MA50 gap: 3.10% | MA200 gap: -35.19%
- vol_ratio(Volume/Vol20): 0.119878 | gap_open: 5.21%
- RS vs SILJ gap: 10.89% / slope_proxy: -0.022794
- RS vs GDXJ gap: 7.28% / slope_proxy: -0.009727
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
