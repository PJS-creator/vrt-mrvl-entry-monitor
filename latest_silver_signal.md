# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-22**
- 실행시간(UTC): **2026-12-22 15:01:00**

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
- VIX: 17.0
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 9.54% / slope_proxy: 0.010119
- GDXJ/GLD gap: 0.33% / slope_proxy: -0.010704

## VZLA (Vizsla Silver)
- close: 3.295 | RSI14: 55.578956 | ATR14%: 5.59%
- MA20 gap: 4.91% | MA50 gap: 4.98% | MA200 gap: -4.30%
- vol_ratio(Volume/Vol20): 0.076514 | gap_open: 1.53%
- RS vs SILJ gap: 13.29% / slope_proxy: 0.004849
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
- close: 8.265 | RSI14: 55.271622 | ATR14%: 6.92%
- MA20 gap: 2.94% | MA50 gap: 8.17% | MA200 gap: 2.92%
- vol_ratio(Volume/Vol20): 0.093891 | gap_open: 2.18%
- SilverMarginGate: SI=41.685001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 16.50% / slope_proxy: 0.021207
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
- close: 16.07 | RSI14: 45.37202 | ATR14%: 7.79%
- MA20 gap: -4.47% | MA50 gap: -3.62% | MA200 gap: -36.84%
- vol_ratio(Volume/Vol20): 0.092093 | gap_open: 2.58%
- RS vs SILJ gap: 4.44% / slope_proxy: 0.02268
- RS vs GDXJ gap: 2.09% / slope_proxy: 0.001209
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
