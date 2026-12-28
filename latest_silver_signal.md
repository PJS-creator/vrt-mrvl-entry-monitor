# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-28**
- 실행시간(UTC): **2026-12-28 15:01:48**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -22.0 bp / latest 3.55
- IG OAS 4주 변화: -3.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 7.0 bp / latest 2.86
- VIX: 14.82
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 7.43% / slope_proxy: 0.012782
- GDXJ/GLD gap: 0.59% / slope_proxy: -0.009299

## VZLA (Vizsla Silver)
- close: 3.235 | RSI14: 52.331354 | ATR14%: 5.37%
- MA20 gap: 1.15% | MA50 gap: 3.10% | MA200 gap: -5.72%
- vol_ratio(Volume/Vol20): 0.035398 | gap_open: 1.51%
- RS vs SILJ gap: 10.93% / slope_proxy: 0.00494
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
- close: 8.6 | RSI14: 57.642045 | ATR14%: 6.29%
- MA20 gap: 5.07% | MA50 gap: 12.23% | MA200 gap: 7.41%
- vol_ratio(Volume/Vol20): 0.101485 | gap_open: 3.30%
- SilverMarginGate: SI=41.924999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 20.08% / slope_proxy: 0.022021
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
- close: 16.85 | RSI14: 49.609526 | ATR14%: 7.12%
- MA20 gap: -2.42% | MA50 gap: 1.07% | MA200 gap: -32.77%
- vol_ratio(Volume/Vol20): 0.088811 | gap_open: 2.45%
- RS vs SILJ gap: 9.02% / slope_proxy: 0.029705
- RS vs GDXJ gap: 7.01% / slope_proxy: 0.003038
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
