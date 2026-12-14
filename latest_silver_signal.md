# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-14**
- 실행시간(UTC): **2026-12-14 15:04:04**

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
- VIX: 23.25
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 6.77% / slope_proxy: 0.004087
- GDXJ/GLD gap: -3.34% / slope_proxy: -0.01285

## VZLA (Vizsla Silver)
- close: 3.055 | RSI14: 47.571559 | ATR14%: 6.67%
- MA20 gap: 1.08% | MA50 gap: -3.73% | MA200 gap: -11.96%
- vol_ratio(Volume/Vol20): 0.046074 | gap_open: 2.88%
- RS vs SILJ gap: 6.94% / slope_proxy: 0.004623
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
- close: 7.34 | RSI14: 44.351879 | ATR14%: 7.83%
- MA20 gap: -4.40% | MA50 gap: -5.31% | MA200 gap: -9.52%
- vol_ratio(Volume/Vol20): 0.090779 | gap_open: 2.79%
- SilverMarginGate: SI=42.724998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 6.12% / slope_proxy: 0.017819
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
- close: 16.91 | RSI14: 50.216625 | ATR14%: 8.27%
- MA20 gap: 5.58% | MA50 gap: 0.26% | MA200 gap: -35.69%
- vol_ratio(Volume/Vol20): 0.12063 | gap_open: 2.00%
- RS vs SILJ gap: 12.00% / slope_proxy: 0.004066
- RS vs GDXJ gap: 8.67% / slope_proxy: -0.00302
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
