# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-17**
- 실행시간(UTC): **2026-12-17 15:03:54**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 48.0 bp / latest 3.91
- IG OAS 4주 변화: 11.0 bp / latest 1.03
- 10Y Real Yield 4주 변화: -12.0 bp / latest 2.77
- VIX: 23.77
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 5.07% / slope_proxy: 0.005928
- GDXJ/GLD gap: -1.80% / slope_proxy: -0.012495

## VZLA (Vizsla Silver)
- close: 3.24 | RSI14: 53.853429 | ATR14%: 5.97%
- MA20 gap: 6.21% | MA50 gap: 2.75% | MA200 gap: -6.20%
- vol_ratio(Volume/Vol20): 0.04962 | gap_open: 1.59%
- RS vs SILJ gap: 12.57% / slope_proxy: 0.004639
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
- close: 7.6 | RSI14: 48.427231 | ATR14%: 7.09%
- MA20 gap: -1.93% | MA50 gap: -0.86% | MA200 gap: -5.65%
- vol_ratio(Volume/Vol20): 0.105148 | gap_open: 2.19%
- SilverMarginGate: SI=43.615002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 8.81% / slope_proxy: 0.019391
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
- close: 17.215 | RSI14: 51.277818 | ATR14%: 7.85%
- MA20 gap: 5.42% | MA50 gap: 2.47% | MA200 gap: -33.27%
- vol_ratio(Volume/Vol20): 0.063969 | gap_open: 2.90%
- RS vs SILJ gap: 12.75% / slope_proxy: 0.015592
- RS vs GDXJ gap: 9.63% / slope_proxy: -0.00057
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
