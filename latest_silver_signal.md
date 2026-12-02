# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-02**
- 실행시간(UTC): **2026-12-02 17:49:14**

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
- 10Y Real Yield 4주 변화: 16.0 bp / latest 2.78
- VIX: 19.26
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 6.70% / slope_proxy: 0.001837
- GDXJ/GLD gap: -1.18% / slope_proxy: -0.010943

## VZLA (Vizsla Silver)
- close: 3.175 | RSI14: 52.809133 | ATR14%: 6.72%
- MA20 gap: 4.18% | MA50 gap: -3.14% | MA200 gap: -9.33%
- vol_ratio(Volume/Vol20): 0.407596 | gap_open: 2.86%
- RS vs SILJ gap: 8.77% / slope_proxy: 0.004005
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
- close: 8.3729 | RSI14: 57.631353 | ATR14%: 7.51%
- MA20 gap: 13.11% | MA50 gap: 6.19% | MA200 gap: 1.49%
- vol_ratio(Volume/Vol20): 0.57512 | gap_open: 3.83%
- SilverMarginGate: SI=44.544998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 19.73% / slope_proxy: 0.011012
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
- close: 16.700001 | RSI14: 52.244391 | ATR14%: 9.08%
- MA20 gap: 3.28% | MA50 gap: -2.99% | MA200 gap: -39.04%
- vol_ratio(Volume/Vol20): 0.315725 | gap_open: 1.95%
- RS vs SILJ gap: 8.75% / slope_proxy: -0.027427
- RS vs GDXJ gap: 5.35% / slope_proxy: -0.010872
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
