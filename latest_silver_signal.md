# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-30**
- 실행시간(UTC): **2026-12-30 22:36:51**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 0.0 bp / latest 3.51
- IG OAS 4주 변화: 1.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 1.0 bp / latest 2.89
- VIX: 15.55
- NFCI: -0.458

### Leadership ratios
- SILJ/SLV gap: 5.93% / slope_proxy: 0.013692
- GDXJ/GLD gap: -1.26% / slope_proxy: -0.008715

## VZLA (Vizsla Silver)
- close: 2.98 | RSI14: 42.875005 | ATR14%: 5.88%
- MA20 gap: -6.50% | MA50 gap: -4.76% | MA200 gap: -13.00%
- vol_ratio(Volume/Vol20): 0.819464 | gap_open: 0.00%
- RS vs SILJ gap: 6.51% / slope_proxy: 0.005048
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
- close: 8.08 | RSI14: 50.727076 | ATR14%: 6.51%
- MA20 gap: -0.70% | MA50 gap: 5.57% | MA200 gap: 1.04%
- vol_ratio(Volume/Vol20): 0.534074 | gap_open: 0.00%
- SilverMarginGate: SI=40.650002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 17.21% / slope_proxy: 0.0223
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
- close: 15.71 | RSI14: 43.305911 | ATR14%: 7.34%
- MA20 gap: -8.59% | MA50 gap: -5.54% | MA200 gap: -36.74%
- vol_ratio(Volume/Vol20): 0.695508 | gap_open: 0.61%
- RS vs SILJ gap: 5.91% / slope_proxy: 0.031607
- RS vs GDXJ gap: 3.78% / slope_proxy: 0.003325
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
