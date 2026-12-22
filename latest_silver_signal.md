# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-21**
- 실행시간(UTC): **2026-12-22 03:01:19**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -11.0 bp / latest 3.65
- IG OAS 4주 변화: -1.0 bp / latest 0.97
- 10Y Real Yield 4주 변화: 7.0 bp / latest 2.84
- VIX: 17.39
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 8.81% / slope_proxy: 0.008661
- GDXJ/GLD gap: 0.20% / slope_proxy: -0.01127

## VZLA (Vizsla Silver)
- close: 3.27 | RSI14: 54.71945 | ATR14%: 5.89%
- MA20 gap: 5.04% | MA50 gap: 4.05% | MA200 gap: -5.12%
- vol_ratio(Volume/Vol20): 1.149488 | gap_open: 0.31%
- RS vs SILJ gap: 11.93% / slope_proxy: 0.004779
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
- close: 8.26 | RSI14: 55.218602 | ATR14%: 7.12%
- MA20 gap: 3.78% | MA50 gap: 7.93% | MA200 gap: 2.74%
- vol_ratio(Volume/Vol20): 0.748789 | gap_open: 0.47%
- SilverMarginGate: SI=42.110001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 16.03% / slope_proxy: 0.020952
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
- close: 16.27 | RSI14: 46.364892 | ATR14%: 8.02%
- MA20 gap: -2.43% | MA50 gap: -2.68% | MA200 gap: -36.36%
- vol_ratio(Volume/Vol20): 0.667215 | gap_open: 0.99%
- RS vs SILJ gap: 5.16% / slope_proxy: 0.020443
- RS vs GDXJ gap: 3.08% / slope_proxy: 0.000626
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
