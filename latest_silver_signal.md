# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-11-30**
- 실행시간(UTC): **2026-11-30 15:01:11**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 51.0 bp / latest 3.77
- IG OAS 4주 변화: 10.0 bp / latest 0.99
- 10Y Real Yield 4주 변화: 6.0 bp / latest 2.73
- VIX: 23.81
- NFCI: -0.444

### Leadership ratios
- SILJ/SLV gap: 8.65% / slope_proxy: 0.000966
- GDXJ/GLD gap: -3.05% / slope_proxy: -0.010777

## VZLA (Vizsla Silver)
- close: 3.015 | RSI14: 48.436495 | ATR14%: 7.46%
- MA20 gap: -0.57% | MA50 gap: -9.12% | MA200 gap: -14.03%
- vol_ratio(Volume/Vol20): 0.064433 | gap_open: 2.58%
- RS vs SILJ gap: 5.08% / slope_proxy: 0.003555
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
- close: 8.33 | RSI14: 58.297753 | ATR14%: 7.61%
- MA20 gap: 15.31% | MA50 gap: 5.30% | MA200 gap: 0.87%
- vol_ratio(Volume/Vol20): 0.272307 | gap_open: 3.34%
- SilverMarginGate: SI=43.165001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 21.65% / slope_proxy: 0.008576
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
- close: 15.6 | RSI14: 48.08307 | ATR14%: 9.92%
- MA20 gap: -2.84% | MA50 gap: -10.26% | MA200 gap: -43.41%
- vol_ratio(Volume/Vol20): 0.165428 | gap_open: 4.06%
- RS vs SILJ gap: 3.23% / slope_proxy: -0.036419
- RS vs GDXJ gap: -0.09% / slope_proxy: -0.013044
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
