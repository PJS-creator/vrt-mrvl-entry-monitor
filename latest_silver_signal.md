# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-29**
- 실행시간(UTC): **2026-12-30 02:59:46**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -8.0 bp / latest 3.52
- IG OAS 4주 변화: 0.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 9.0 bp / latest 2.87
- VIX: 15.43
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 6.86% / slope_proxy: 0.013161
- GDXJ/GLD gap: -0.00% / slope_proxy: -0.008917

## VZLA (Vizsla Silver)
- close: 3.06 | RSI14: 45.62088 | ATR14%: 5.87%
- MA20 gap: -4.24% | MA50 gap: -2.34% | MA200 gap: -10.75%
- vol_ratio(Volume/Vol20): 0.815773 | gap_open: 0.31%
- RS vs SILJ gap: 6.94% / slope_proxy: 0.005046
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
- close: 8.26 | RSI14: 53.053683 | ATR14%: 6.57%
- MA20 gap: 1.18% | MA50 gap: 7.83% | MA200 gap: 3.24%
- vol_ratio(Volume/Vol20): 0.631487 | gap_open: 0.18%
- SilverMarginGate: SI=41.380001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 17.32% / slope_proxy: 0.022468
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
- close: 16.35 | RSI14: 46.768756 | ATR14%: 7.21%
- MA20 gap: -5.21% | MA50 gap: -1.83% | MA200 gap: -34.48%
- vol_ratio(Volume/Vol20): 0.719868 | gap_open: 0.95%
- RS vs SILJ gap: 7.75% / slope_proxy: 0.031181
- RS vs GDXJ gap: 5.96% / slope_proxy: 0.003236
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
