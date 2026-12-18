# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-17**
- 실행시간(UTC): **2026-12-18 03:03:39**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 42.0 bp / latest 3.89
- IG OAS 4주 변화: 10.0 bp / latest 1.03
- 10Y Real Yield 4주 변화: -7.0 bp / latest 2.81
- VIX: 23.77
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 4.44% / slope_proxy: 0.00513
- GDXJ/GLD gap: -1.96% / slope_proxy: -0.012503

## VZLA (Vizsla Silver)
- close: 3.15 | RSI14: 50.935742 | ATR14%: 6.31%
- MA20 gap: 3.70% | MA50 gap: -0.22% | MA200 gap: -8.93%
- vol_ratio(Volume/Vol20): 0.719804 | gap_open: 1.61%
- RS vs SILJ gap: 12.50% / slope_proxy: 0.004689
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
- close: 7.29 | RSI14: 44.082767 | ATR14%: 7.57%
- MA20 gap: -5.44% | MA50 gap: -5.11% | MA200 gap: -9.65%
- vol_ratio(Volume/Vol20): 0.889908 | gap_open: 2.34%
- SilverMarginGate: SI=43.060001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 7.39% / slope_proxy: 0.018869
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
- close: 16.91 | RSI14: 49.694012 | ATR14%: 8.23%
- MA20 gap: 4.18% | MA50 gap: 0.57% | MA200 gap: -34.84%
- vol_ratio(Volume/Vol20): 0.73508 | gap_open: 2.64%
- RS vs SILJ gap: 13.87% / slope_proxy: 0.012929
- RS vs GDXJ gap: 9.66% / slope_proxy: -0.001113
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
