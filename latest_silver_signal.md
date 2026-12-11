# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-10**
- 실행시간(UTC): **2026-12-11 03:04:02**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 35.0 bp / latest 3.65
- IG OAS 4주 변화: 5.0 bp / latest 0.95
- 10Y Real Yield 4주 변화: 3.0 bp / latest 2.81
- VIX: 20.73
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 6.64% / slope_proxy: 0.002769
- GDXJ/GLD gap: -1.81% / slope_proxy: -0.012694

## VZLA (Vizsla Silver)
- close: 3.03 | RSI14: 46.669505 | ATR14%: 6.86%
- MA20 gap: 0.23% | MA50 gap: -5.23% | MA200 gap: -12.98%
- vol_ratio(Volume/Vol20): 0.578061 | gap_open: 3.08%
- RS vs SILJ gap: 4.35% / slope_proxy: 0.004608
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
- close: 7.71 | RSI14: 48.241386 | ATR14%: 7.79%
- MA20 gap: 1.06% | MA50 gap: -1.21% | MA200 gap: -5.54%
- vol_ratio(Volume/Vol20): 0.712432 | gap_open: 2.00%
- SilverMarginGate: SI=42.575001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 9.86% / slope_proxy: 0.016154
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
- close: 16.889999 | RSI14: 50.364763 | ATR14%: 8.69%
- MA20 gap: 5.95% | MA50 gap: -0.24% | MA200 gap: -36.56%
- vol_ratio(Volume/Vol20): 0.758892 | gap_open: 2.19%
- RS vs SILJ gap: 10.26% / slope_proxy: -0.004084
- RS vs GDXJ gap: 6.30% / slope_proxy: -0.004893
- Checks:
  - trend_ok: **False**
  - rs_ok: **False**
  - risk_ok: **True**
  - triggers: breakout=False, retest=False
- **ENTRY_CANDIDATE**: **False**
- **ENTRY_CONFIRMED**: **False**

### Why not today?
- MetalsUptrend(SI&GC)=FALSE
- Trend(MA200/MA50)=FALSE
- RelativeStrength(vs GDXJ/SILJ)=FALSE
- Trigger(Breakout/Retest)=FALSE
