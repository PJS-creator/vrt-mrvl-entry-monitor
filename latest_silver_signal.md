# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-10**
- 실행시간(UTC): **2026-12-10 15:01:21**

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
- VIX: 20.73
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 6.98% / slope_proxy: 0.002798
- GDXJ/GLD gap: -0.79% / slope_proxy: -0.012645

## VZLA (Vizsla Silver)
- close: 3.072 | RSI14: 47.88265 | ATR14%: 6.55%
- MA20 gap: 1.55% | MA50 gap: -3.94% | MA200 gap: -11.78%
- vol_ratio(Volume/Vol20): 0.036221 | gap_open: 3.08%
- RS vs SILJ gap: 2.11% / slope_proxy: 0.004556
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
- close: 8.29 | RSI14: 55.010188 | ATR14%: 6.80%
- MA20 gap: 8.25% | MA50 gap: 6.07% | MA200 gap: 1.53%
- vol_ratio(Volume/Vol20): 0.086432 | gap_open: 2.52%
- SilverMarginGate: SI=45.419998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 13.89% / slope_proxy: 0.016379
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
- close: 17.9 | RSI14: 55.362633 | ATR14%: 7.82%
- MA20 gap: 11.93% | MA50 gap: 5.60% | MA200 gap: -32.78%
- vol_ratio(Volume/Vol20): 0.07352 | gap_open: 2.19%
- RS vs SILJ gap: 12.70% / slope_proxy: -0.003788
- RS vs GDXJ gap: 9.33% / slope_proxy: -0.004807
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
