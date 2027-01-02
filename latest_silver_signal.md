# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-31**
- 실행시간(UTC): **2027-01-02 02:55:41**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 8.0 bp / latest 3.56
- IG OAS 4주 변화: 2.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: -1.0 bp / latest 2.9
- VIX: 16.82
- NFCI: -0.458

### Leadership ratios
- SILJ/SLV gap: 3.52% / slope_proxy: 0.014261
- GDXJ/GLD gap: -0.83% / slope_proxy: -0.008494

## VZLA (Vizsla Silver)
- close: 3.08 | RSI14: 47.156572 | ATR14%: 5.59%
- MA20 gap: -3.18% | MA50 gap: -1.45% | MA200 gap: -10.02%
- vol_ratio(Volume/Vol20): 0.665939 | gap_open: 1.01%
- RS vs SILJ gap: 7.46% / slope_proxy: 0.005114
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
- close: 8.56 | RSI14: 56.238376 | ATR14%: 6.27%
- MA20 gap: 5.13% | MA50 gap: 11.75% | MA200 gap: 7.05%
- vol_ratio(Volume/Vol20): 0.850967 | gap_open: 3.96%
- SilverMarginGate: SI=42.442001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 20.99% / slope_proxy: 0.022612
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
- close: 16.33 | RSI14: 47.371247 | ATR14%: 7.24%
- MA20 gap: -4.80% | MA50 gap: -1.74% | MA200 gap: -33.93%
- vol_ratio(Volume/Vol20): 1.021212 | gap_open: 4.33%
- RS vs SILJ gap: 7.50% / slope_proxy: 0.032424
- RS vs GDXJ gap: 5.88% / slope_proxy: 0.003575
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
