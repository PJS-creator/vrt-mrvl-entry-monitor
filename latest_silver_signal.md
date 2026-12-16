# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-16**
- 실행시간(UTC): **2026-12-16 15:03:59**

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
- VIX: 25.4
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 3.67% / slope_proxy: 0.005063
- GDXJ/GLD gap: -4.94% / slope_proxy: -0.012926

## VZLA (Vizsla Silver)
- close: 3.0509 | RSI14: 47.702056 | ATR14%: 6.24%
- MA20 gap: 0.61% | MA50 gap: -3.29% | MA200 gap: -11.78%
- vol_ratio(Volume/Vol20): 0.059306 | gap_open: 1.61%
- RS vs SILJ gap: 11.37% / slope_proxy: 0.004663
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
- close: 6.99 | RSI14: 40.93806 | ATR14%: 7.68%
- MA20 gap: -9.16% | MA50 gap: -8.95% | MA200 gap: -13.35%
- vol_ratio(Volume/Vol20): 0.281729 | gap_open: 2.34%
- SilverMarginGate: SI=42.055 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 5.27% / slope_proxy: 0.01875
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
- close: 16.645 | RSI14: 48.424034 | ATR14%: 8.23%
- MA20 gap: 2.63% | MA50 gap: -0.98% | MA200 gap: -35.86%
- vol_ratio(Volume/Vol20): 0.094283 | gap_open: 2.64%
- RS vs SILJ gap: 14.53% / slope_proxy: 0.01301
- RS vs GDXJ gap: 10.26% / slope_proxy: -0.001096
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
