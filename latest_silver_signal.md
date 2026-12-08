# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-07**
- 실행시간(UTC): **2026-12-08 03:01:14**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 13.0 bp / latest 3.55
- IG OAS 4주 변화: 1.0 bp / latest 0.94
- 10Y Real Yield 4주 변화: 27.0 bp / latest 2.9
- VIX: 21.67
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 9.14% / slope_proxy: 0.002301
- GDXJ/GLD gap: 0.18% / slope_proxy: -0.011861

## VZLA (Vizsla Silver)
- close: 3.32 | RSI14: 56.889232 | ATR14%: 6.03%
- MA20 gap: 8.67% | MA50 gap: 2.54% | MA200 gap: -4.97%
- vol_ratio(Volume/Vol20): 0.536113 | gap_open: 2.71%
- RS vs SILJ gap: 8.16% / slope_proxy: 0.004495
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
- close: 8.45 | RSI14: 57.942175 | ATR14%: 7.12%
- MA20 gap: 11.88% | MA50 gap: 7.64% | MA200 gap: 2.76%
- vol_ratio(Volume/Vol20): 0.791431 | gap_open: 2.37%
- SilverMarginGate: SI=45.775002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 14.61% / slope_proxy: 0.013305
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
- close: 18.129999 | RSI14: 58.072004 | ATR14%: 8.03%
- MA20 gap: 11.84% | MA50 gap: 6.50% | MA200 gap: -32.97%
- vol_ratio(Volume/Vol20): 0.959066 | gap_open: 2.92%
- RS vs SILJ gap: 12.22% / slope_proxy: -0.013608
- RS vs GDXJ gap: 9.14% / slope_proxy: -0.007288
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
