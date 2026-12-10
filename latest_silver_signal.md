# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-10**
- 실행시간(UTC): **2026-12-10 10:46:45**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 30.0 bp / latest 3.6
- IG OAS 4주 변화: 5.0 bp / latest 0.95
- 10Y Real Yield 4주 변화: 10.0 bp / latest 2.88
- VIX: 21.83
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 6.73% / slope_proxy: 0.002419
- GDXJ/GLD gap: 1.57% / slope_proxy: -0.012398

## VZLA (Vizsla Silver)
- close: 3.25 | RSI14: 53.810796 | ATR14%: 6.24%
- MA20 gap: 7.14% | MA50 gap: 1.17% | MA200 gap: -6.78%
- vol_ratio(Volume/Vol20): 0.606662 | gap_open: 2.23%
- RS vs SILJ gap: 3.62% / slope_proxy: 0.004541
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
- close: 8.52 | RSI14: 58.251335 | ATR14%: 6.85%
- MA20 gap: 11.94% | MA50 gap: 8.86% | MA200 gap: 4.09%
- vol_ratio(Volume/Vol20): 0.80276 | gap_open: 1.56%
- SilverMarginGate: SI=45.494999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 12.62% / slope_proxy: 0.015166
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
- close: 18.709999 | RSI14: 60.149526 | ATR14%: 7.68%
- MA20 gap: 16.71% | MA50 gap: 10.23% | MA200 gap: -30.14%
- vol_ratio(Volume/Vol20): 0.759946 | gap_open: 1.79%
- RS vs SILJ gap: 13.14% / slope_proxy: -0.006811
- RS vs GDXJ gap: 9.08% / slope_proxy: -0.005545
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
