# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-07**
- 실행시간(UTC): **2026-12-07 15:01:16**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 0.0 bp / latest 3.48
- IG OAS 4주 변화: 0.0 bp / latest 0.93
- 10Y Real Yield 4주 변화: 35.0 bp / latest 2.95
- VIX: 21.67
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 8.63% / slope_proxy: 0.002257
- GDXJ/GLD gap: 0.81% / slope_proxy: -0.01183

## VZLA (Vizsla Silver)
- close: 3.3 | RSI14: 56.127805 | ATR14%: 6.03%
- MA20 gap: 8.05% | MA50 gap: 1.93% | MA200 gap: -5.54%
- vol_ratio(Volume/Vol20): 0.046692 | gap_open: 2.71%
- RS vs SILJ gap: 7.73% / slope_proxy: 0.004485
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
- close: 8.28 | RSI14: 55.874959 | ATR14%: 7.23%
- MA20 gap: 9.75% | MA50 gap: 5.52% | MA200 gap: 0.71%
- vol_ratio(Volume/Vol20): 0.108226 | gap_open: 1.86%
- SilverMarginGate: SI=45.325001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 12.57% / slope_proxy: 0.013192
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
- close: 18.0275 | RSI14: 57.654722 | ATR14%: 8.00%
- MA20 gap: 11.24% | MA50 gap: 5.92% | MA200 gap: -33.34%
- vol_ratio(Volume/Vol20): 0.165744 | gap_open: 3.04%
- RS vs SILJ gap: 11.82% / slope_proxy: -0.013657
- RS vs GDXJ gap: 7.83% / slope_proxy: -0.007325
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
