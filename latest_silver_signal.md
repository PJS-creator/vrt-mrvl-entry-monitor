# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-01**
- 실행시간(UTC): **2026-12-01 15:01:09**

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
- VIX: 21.96
- NFCI: -0.444

### Leadership ratios
- SILJ/SLV gap: 9.17% / slope_proxy: 0.001547
- GDXJ/GLD gap: -1.73% / slope_proxy: -0.010881

## VZLA (Vizsla Silver)
- close: 3.145 | RSI14: 51.962613 | ATR14%: 6.90%
- MA20 gap: 3.45% | MA50 gap: -4.71% | MA200 gap: -10.25%
- vol_ratio(Volume/Vol20): 0.100499 | gap_open: 1.30%
- RS vs SILJ gap: 7.62% / slope_proxy: 0.003808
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
- close: 8.805 | RSI14: 61.763343 | ATR14%: 7.07%
- MA20 gap: 20.09% | MA50 gap: 11.28% | MA200 gap: 6.67%
- vol_ratio(Volume/Vol20): 0.138449 | gap_open: 1.97%
- SilverMarginGate: SI=43.98 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 25.90% / slope_proxy: 0.010023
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
- close: 17.1971 | RSI14: 54.284024 | ATR14%: 9.11%
- MA20 gap: 6.47% | MA50 gap: -0.82% | MA200 gap: -37.42%
- vol_ratio(Volume/Vol20): 0.114421 | gap_open: 2.82%
- RS vs SILJ gap: 11.71% / slope_proxy: -0.031184
- RS vs GDXJ gap: 9.14% / slope_proxy: -0.011781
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
