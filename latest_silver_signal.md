# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-04**
- 실행시간(UTC): **2026-12-06 15:00:59**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 0.0 bp / latest 3.48
- IG OAS 4주 변화: 0.0 bp / latest 0.93
- 10Y Real Yield 4주 변화: 35.0 bp / latest 2.95
- VIX: 18.46
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 6.61% / slope_proxy: 0.002166
- GDXJ/GLD gap: 0.07% / slope_proxy: -0.011419

## VZLA (Vizsla Silver)
- close: 3.32 | RSI14: 56.889232 | ATR14%: 6.17%
- MA20 gap: 8.71% | MA50 gap: 2.14% | MA200 gap: -5.05%
- vol_ratio(Volume/Vol20): 0.685926 | gap_open: 1.53%
- RS vs SILJ gap: 8.85% / slope_proxy: 0.00433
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
- close: 8.43 | RSI14: 57.753633 | ATR14%: 7.41%
- MA20 gap: 12.30% | MA50 gap: 7.11% | MA200 gap: 2.34%
- vol_ratio(Volume/Vol20): 1.043157 | gap_open: 0.58%
- SilverMarginGate: SI=46.123001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 15.18% / slope_proxy: 0.012498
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
- close: 17.790001 | RSI14: 56.655173 | ATR14%: 8.30%
- MA20 gap: 9.53% | MA50 gap: 4.10% | MA200 gap: -34.50%
- vol_ratio(Volume/Vol20): 0.567916 | gap_open: 0.28%
- RS vs SILJ gap: 10.87% / slope_proxy: -0.017759
- RS vs GDXJ gap: 7.02% / slope_proxy: -0.008433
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
