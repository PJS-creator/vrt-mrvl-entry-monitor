# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-08**
- 실행시간(UTC): **2026-12-09 03:01:27**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 29.0 bp / latest 3.63
- IG OAS 4주 변화: 5.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 23.0 bp / latest 2.89
- VIX: 23.26
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 7.89% / slope_proxy: 0.002291
- GDXJ/GLD gap: -0.19% / slope_proxy: -0.012297

## VZLA (Vizsla Silver)
- close: 3.14 | RSI14: 50.278364 | ATR14%: 6.48%
- MA20 gap: 3.39% | MA50 gap: -2.61% | MA200 gap: -10.02%
- vol_ratio(Volume/Vol20): 0.374562 | gap_open: 0.90%
- RS vs SILJ gap: 3.66% / slope_proxy: 0.004554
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
- close: 8.31 | RSI14: 56.056211 | ATR14%: 6.99%
- MA20 gap: 9.86% | MA50 gap: 6.05% | MA200 gap: 1.30%
- vol_ratio(Volume/Vol20): 0.613912 | gap_open: 0.95%
- SilverMarginGate: SI=44.860001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 13.99% / slope_proxy: 0.014195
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
- close: 17.85 | RSI14: 56.435938 | ATR14%: 8.07%
- MA20 gap: 11.29% | MA50 gap: 5.08% | MA200 gap: -33.70%
- vol_ratio(Volume/Vol20): 0.510843 | gap_open: 0.44%
- RS vs SILJ gap: 11.86% / slope_proxy: -0.010402
- RS vs GDXJ gap: 8.42% / slope_proxy: -0.00641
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
