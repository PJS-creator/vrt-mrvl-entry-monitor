# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-09**
- 실행시간(UTC): **2026-12-09 15:01:15**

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
- VIX: 21.83
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 7.58% / slope_proxy: 0.002492
- GDXJ/GLD gap: 1.11% / slope_proxy: -0.012421

## VZLA (Vizsla Silver)
- close: 3.2 | RSI14: 52.269443 | ATR14%: 6.15%
- MA20 gap: 5.58% | MA50 gap: -0.36% | MA200 gap: -8.21%
- vol_ratio(Volume/Vol20): 0.029147 | gap_open: 2.23%
- RS vs SILJ gap: 3.46% / slope_proxy: 0.004538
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
- close: 8.405 | RSI14: 57.077165 | ATR14%: 6.64%
- MA20 gap: 10.51% | MA50 gap: 7.42% | MA200 gap: 2.69%
- vol_ratio(Volume/Vol20): 0.075859 | gap_open: 2.29%
- SilverMarginGate: SI=46.235001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 12.65% / slope_proxy: 0.015168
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
- close: 18.360001 | RSI14: 58.717333 | ATR14%: 7.54%
- MA20 gap: 14.65% | MA50 gap: 8.21% | MA200 gap: -31.45%
- vol_ratio(Volume/Vol20): 0.042202 | gap_open: 1.79%
- RS vs SILJ gap: 12.59% / slope_proxy: -0.006878
- RS vs GDXJ gap: 9.11% / slope_proxy: -0.005544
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
