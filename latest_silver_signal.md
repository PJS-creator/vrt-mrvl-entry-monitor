# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-01**
- 실행시간(UTC): **2026-12-01 22:35:45**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 17.0 bp / latest 3.6
- IG OAS 4주 변화: 2.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 16.0 bp / latest 2.78
- VIX: 21.96
- NFCI: -0.444

### Leadership ratios
- SILJ/SLV gap: 9.88% / slope_proxy: 0.001608
- GDXJ/GLD gap: -1.51% / slope_proxy: -0.01087

## VZLA (Vizsla Silver)
- close: 3.15 | RSI14: 52.097204 | ATR14%: 6.91%
- MA20 gap: 3.60% | MA50 gap: -4.56% | MA200 gap: -10.11%
- vol_ratio(Volume/Vol20): 0.599184 | gap_open: 1.30%
- RS vs SILJ gap: 7.94% / slope_proxy: 0.003815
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
- close: 8.61 | RSI14: 60.289174 | ATR14%: 7.31%
- MA20 gap: 17.59% | MA50 gap: 8.87% | MA200 gap: 4.32%
- vol_ratio(Volume/Vol20): 0.899733 | gap_open: 1.97%
- SilverMarginGate: SI=43.380001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 23.33% / slope_proxy: 0.009883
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
- close: 16.940001 | RSI14: 53.334853 | ATR14%: 9.25%
- MA20 gap: 4.96% | MA50 gap: -2.27% | MA200 gap: -38.35%
- vol_ratio(Volume/Vol20): 0.714813 | gap_open: 2.82%
- RS vs SILJ gap: 10.22% / slope_proxy: -0.031362
- RS vs GDXJ gap: 8.15% / slope_proxy: -0.011809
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
