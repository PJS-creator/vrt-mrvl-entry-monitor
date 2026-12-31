# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-31**
- 실행시간(UTC): **2026-12-31 15:01:42**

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
- VIX: 16.82
- NFCI: -0.458

### Leadership ratios
- SILJ/SLV gap: 3.42% / slope_proxy: 0.014253
- GDXJ/GLD gap: 0.25% / slope_proxy: -0.008443

## VZLA (Vizsla Silver)
- close: 3.085 | RSI14: 47.35387 | ATR14%: 5.54%
- MA20 gap: -3.03% | MA50 gap: -1.29% | MA200 gap: -9.87%
- vol_ratio(Volume/Vol20): 0.090984 | gap_open: 1.01%
- RS vs SILJ gap: 5.86% / slope_proxy: 0.005075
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
- close: 8.52 | RSI14: 55.826635 | ATR14%: 6.30%
- MA20 gap: 4.67% | MA50 gap: 11.24% | MA200 gap: 6.55%
- vol_ratio(Volume/Vol20): 0.103594 | gap_open: 3.96%
- SilverMarginGate: SI=42.814999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 18.47% / slope_proxy: 0.02246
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
- close: 16.889999 | RSI14: 50.572522 | ATR14%: 6.85%
- MA20 gap: -1.70% | MA50 gap: 1.56% | MA200 gap: -31.67%
- vol_ratio(Volume/Vol20): 0.148594 | gap_open: 4.90%
- RS vs SILJ gap: 9.29% / slope_proxy: 0.032656
- RS vs GDXJ gap: 7.83% / slope_proxy: 0.003631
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
