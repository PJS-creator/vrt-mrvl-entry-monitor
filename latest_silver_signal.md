# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-11**
- 실행시간(UTC): **2026-12-11 22:38:36**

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
- 10Y Real Yield 4주 변화: -6.0 bp / latest 2.8
- VIX: 26.23
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 6.44% / slope_proxy: 0.003471
- GDXJ/GLD gap: -1.99% / slope_proxy: -0.012798

## VZLA (Vizsla Silver)
- close: 3.12 | RSI14: 49.615348 | ATR14%: 6.71%
- MA20 gap: 3.21% | MA50 gap: -2.03% | MA200 gap: -10.26%
- vol_ratio(Volume/Vol20): 0.638828 | gap_open: 0.00%
- RS vs SILJ gap: 7.23% / slope_proxy: 0.004644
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
- close: 7.52 | RSI14: 46.234399 | ATR14%: 7.87%
- MA20 gap: -1.73% | MA50 gap: -3.35% | MA200 gap: -7.60%
- vol_ratio(Volume/Vol20): 0.534412 | gap_open: 1.69%
- SilverMarginGate: SI=43.884998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 6.80% / slope_proxy: 0.017079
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
- close: 17.5 | RSI14: 53.117547 | ATR14%: 8.29%
- MA20 gap: 9.61% | MA50 gap: 3.53% | MA200 gap: -33.87%
- vol_ratio(Volume/Vol20): 1.347866 | gap_open: 2.84%
- RS vs SILJ gap: 13.92% / slope_proxy: 0.000248
- RS vs GDXJ gap: 9.57% / slope_proxy: -0.003896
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
