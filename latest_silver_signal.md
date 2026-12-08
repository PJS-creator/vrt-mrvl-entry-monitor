# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-08**
- 실행시간(UTC): **2026-12-08 15:01:14**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 13.0 bp / latest 3.55
- IG OAS 4주 변화: 1.0 bp / latest 0.94
- 10Y Real Yield 4주 변화: 27.0 bp / latest 2.9
- VIX: 23.26
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 8.79% / slope_proxy: 0.002369
- GDXJ/GLD gap: 0.36% / slope_proxy: -0.01227

## VZLA (Vizsla Silver)
- close: 3.34 | RSI14: 57.509989 | ATR14%: 5.72%
- MA20 gap: 9.62% | MA50 gap: 3.46% | MA200 gap: -4.32%
- vol_ratio(Volume/Vol20): 0.038511 | gap_open: 0.90%
- RS vs SILJ gap: 8.76% / slope_proxy: 0.004671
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
- close: 8.49 | RSI14: 58.342613 | ATR14%: 6.71%
- MA20 gap: 12.11% | MA50 gap: 8.30% | MA200 gap: 3.48%
- vol_ratio(Volume/Vol20): 0.062034 | gap_open: 0.71%
- SilverMarginGate: SI=45.41 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 14.95% / slope_proxy: 0.014248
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
- close: 18.6 | RSI14: 60.017616 | ATR14%: 7.58%
- MA20 gap: 15.69% | MA50 gap: 9.39% | MA200 gap: -30.93%
- vol_ratio(Volume/Vol20): 0.080892 | gap_open: 0.44%
- RS vs SILJ gap: 15.01% / slope_proxy: -0.010021
- RS vs GDXJ gap: 11.61% / slope_proxy: -0.00632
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
