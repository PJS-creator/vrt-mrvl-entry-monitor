# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-03**
- 실행시간(UTC): **2026-12-03 21:47:08**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 16.0 bp / latest 3.48
- IG OAS 4주 변화: 3.0 bp / latest 0.94
- 10Y Real Yield 4주 변화: 27.0 bp / latest 2.91
- VIX: 18.38
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 6.18% / slope_proxy: 0.002034
- GDXJ/GLD gap: -0.81% / slope_proxy: -0.011249

## VZLA (Vizsla Silver)
- close: 3.26 | RSI14: 55.196053 | ATR14%: 6.38%
- MA20 gap: 6.97% | MA50 gap: -0.09% | MA200 gap: -6.84%
- vol_ratio(Volume/Vol20): 0.891712 | gap_open: 2.50%
- RS vs SILJ gap: 8.06% / slope_proxy: 0.004172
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
- close: 8.57 | RSI14: 59.487059 | ATR14%: 7.37%
- MA20 gap: 15.02% | MA50 gap: 8.75% | MA200 gap: 3.93%
- vol_ratio(Volume/Vol20): 1.408585 | gap_open: 3.43%
- SilverMarginGate: SI=46.134998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 18.48% / slope_proxy: 0.011729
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
- close: 17.860001 | RSI14: 57.023559 | ATR14%: 8.36%
- MA20 gap: 10.22% | MA50 gap: 4.13% | MA200 gap: -34.54%
- vol_ratio(Volume/Vol20): 0.530471 | gap_open: 5.21%
- RS vs SILJ gap: 12.54% / slope_proxy: -0.022596
- RS vs GDXJ gap: 9.59% / slope_proxy: -0.009661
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
