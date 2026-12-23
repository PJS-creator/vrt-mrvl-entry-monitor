# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-23**
- 실행시간(UTC): **2026-12-23 15:01:43**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -6.0 bp / latest 3.57
- IG OAS 4주 변화: -1.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 8.0 bp / latest 2.87
- VIX: 17.35
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 11.10% / slope_proxy: 0.010255
- GDXJ/GLD gap: 1.17% / slope_proxy: -0.010664

## VZLA (Vizsla Silver)
- close: 3.265 | RSI14: 54.508518 | ATR14%: 5.65%
- MA20 gap: 4.01% | MA50 gap: 4.04% | MA200 gap: -5.16%
- vol_ratio(Volume/Vol20): 0.062617 | gap_open: 1.83%
- RS vs SILJ gap: 11.50% / slope_proxy: 0.004807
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
- close: 8.36 | RSI14: 56.255632 | ATR14%: 6.76%
- MA20 gap: 4.06% | MA50 gap: 9.39% | MA200 gap: 4.09%
- vol_ratio(Volume/Vol20): 0.077248 | gap_open: 1.45%
- SilverMarginGate: SI=41.145 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 17.00% / slope_proxy: 0.021235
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
- close: 16.77 | RSI14: 49.146915 | ATR14%: 7.56%
- MA20 gap: -0.52% | MA50 gap: 0.49% | MA200 gap: -34.10%
- vol_ratio(Volume/Vol20): 0.142896 | gap_open: 1.54%
- RS vs SILJ gap: 8.15% / slope_proxy: 0.023139
- RS vs GDXJ gap: 6.34% / slope_proxy: 0.001331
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
