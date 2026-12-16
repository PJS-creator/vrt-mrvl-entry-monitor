# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-15**
- 실행시간(UTC): **2026-12-16 03:03:47**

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
- SILJ/SLV gap: 7.29% / slope_proxy: 0.004132
- GDXJ/GLD gap: -4.02% / slope_proxy: -0.012883

## VZLA (Vizsla Silver)
- close: 3.01 | RSI14: 46.252523 | ATR14%: 6.79%
- MA20 gap: -0.33% | MA50 gap: -5.13% | MA200 gap: -13.25%
- vol_ratio(Volume/Vol20): 0.534498 | gap_open: 2.88%
- RS vs SILJ gap: 6.61% / slope_proxy: 0.004615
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
- close: 7.23 | RSI14: 43.275083 | ATR14%: 7.94%
- MA20 gap: -5.77% | MA50 gap: -6.70% | MA200 gap: -10.87%
- vol_ratio(Volume/Vol20): 0.615718 | gap_open: 2.79%
- SilverMarginGate: SI=42.529999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 5.77% / slope_proxy: 0.0178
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
- close: 17.459999 | RSI14: 52.910319 | ATR14%: 8.04%
- MA20 gap: 8.83% | MA50 gap: 3.45% | MA200 gap: -33.61%
- vol_ratio(Volume/Vol20): 0.774841 | gap_open: 1.23%
- RS vs SILJ gap: 16.91% / slope_proxy: 0.004666
- RS vs GDXJ gap: 13.47% / slope_proxy: -0.002882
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
