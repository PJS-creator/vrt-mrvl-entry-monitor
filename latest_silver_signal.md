# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-11**
- 실행시간(UTC): **2026-12-11 15:04:06**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 56.0 bp / latest 3.76
- IG OAS 4주 변화: 8.0 bp / latest 0.97
- 10Y Real Yield 4주 변화: 3.0 bp / latest 2.81
- VIX: 26.23
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 6.27% / slope_proxy: 0.003455
- GDXJ/GLD gap: -2.28% / slope_proxy: -0.012812

## VZLA (Vizsla Silver)
- close: 2.99 | RSI14: 45.487496 | ATR14%: 6.76%
- MA20 gap: -0.88% | MA50 gap: -6.03% | MA200 gap: -13.98%
- vol_ratio(Volume/Vol20): 0.059295 | gap_open: 0.00%
- RS vs SILJ gap: 4.47% / slope_proxy: 0.004581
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
- close: 7.41 | RSI14: 45.14699 | ATR14%: 7.98%
- MA20 gap: -3.10% | MA50 gap: -4.74% | MA200 gap: -8.95%
- vol_ratio(Volume/Vol20): 0.128658 | gap_open: 1.69%
- SilverMarginGate: SI=43.145 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 6.93% / slope_proxy: 0.017086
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
- close: 16.999901 | RSI14: 50.884346 | ATR14%: 8.35%
- MA20 gap: 6.64% | MA50 gap: 0.63% | MA200 gap: -35.75%
- vol_ratio(Volume/Vol20): 0.162626 | gap_open: 2.84%
- RS vs SILJ gap: 12.47% / slope_proxy: 7.2e-05
- RS vs GDXJ gap: 7.52% / slope_proxy: -0.003954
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
