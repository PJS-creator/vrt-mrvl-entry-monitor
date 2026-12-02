# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-02**
- 실행시간(UTC): **2026-12-02 15:01:12**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 17.0 bp / latest 3.6
- IG OAS 4주 변화: 2.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 16.0 bp / latest 2.78
- VIX: 19.26
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 8.43% / slope_proxy: 0.001987
- GDXJ/GLD gap: -0.14% / slope_proxy: -0.010892

## VZLA (Vizsla Silver)
- close: 3.235 | RSI14: 54.434407 | ATR14%: 6.56%
- MA20 gap: 6.04% | MA50 gap: -1.34% | MA200 gap: -7.63%
- vol_ratio(Volume/Vol20): 0.129584 | gap_open: 2.86%
- RS vs SILJ gap: 8.87% / slope_proxy: 0.004008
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
- close: 8.77 | RSI14: 61.487727 | ATR14%: 6.94%
- MA20 gap: 18.16% | MA50 gap: 11.11% | MA200 gap: 6.27%
- vol_ratio(Volume/Vol20): 0.297872 | gap_open: 3.83%
- SilverMarginGate: SI=45.02 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 23.12% / slope_proxy: 0.011198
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
- close: 17.049999 | RSI14: 53.77704 | ATR14%: 8.85%
- MA20 gap: 5.33% | MA50 gap: -0.99% | MA200 gap: -37.77%
- vol_ratio(Volume/Vol20): 0.132487 | gap_open: 1.95%
- RS vs SILJ gap: 9.07% / slope_proxy: -0.027389
- RS vs GDXJ gap: 6.29% / slope_proxy: -0.010845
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
