# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-15**
- 실행시간(UTC): **2026-12-15 22:38:44**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 51.0 bp / latest 3.85
- IG OAS 4주 변화: 11.0 bp / latest 1.01
- 10Y Real Yield 4주 변화: -14.0 bp / latest 2.78
- VIX: 24.61
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 5.55% / slope_proxy: 0.004744
- GDXJ/GLD gap: -3.93% / slope_proxy: -0.012759

## VZLA (Vizsla Silver)
- close: 3.1 | RSI14: 49.281455 | ATR14%: 6.43%
- MA20 gap: 2.36% | MA50 gap: -2.04% | MA200 gap: -10.49%
- vol_ratio(Volume/Vol20): 0.546135 | gap_open: 1.00%
- RS vs SILJ gap: 8.90% / slope_proxy: 0.004639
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
- close: 7.28 | RSI14: 43.941318 | ATR14%: 7.63%
- MA20 gap: -5.64% | MA50 gap: -5.65% | MA200 gap: -9.99%
- vol_ratio(Volume/Vol20): 0.531268 | gap_open: 0.97%
- SilverMarginGate: SI=42.955002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 5.55% / slope_proxy: 0.018698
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
- close: 17.83 | RSI14: 54.671865 | ATR14%: 7.75%
- MA20 gap: 10.26% | MA50 gap: 5.76% | MA200 gap: -31.71%
- vol_ratio(Volume/Vol20): 0.690984 | gap_open: 0.80%
- RS vs SILJ gap: 18.14% / slope_proxy: 0.00984
- RS vs GDXJ gap: 14.43% / slope_proxy: -0.001726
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
