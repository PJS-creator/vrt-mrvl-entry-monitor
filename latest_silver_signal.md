# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-24**
- 실행시간(UTC): **2026-12-25 02:45:47**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -22.0 bp / latest 3.55
- IG OAS 4주 변화: -3.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 7.0 bp / latest 2.86
- VIX: 15.68
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 8.18% / slope_proxy: 0.011923
- GDXJ/GLD gap: 1.51% / slope_proxy: -0.009673

## VZLA (Vizsla Silver)
- close: 3.31 | RSI14: 55.635259 | ATR14%: 5.45%
- MA20 gap: 3.71% | MA50 gap: 5.43% | MA200 gap: -3.63%
- vol_ratio(Volume/Vol20): 0.420042 | gap_open: 0.60%
- RS vs SILJ gap: 11.46% / slope_proxy: 0.004885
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
- close: 8.79 | RSI14: 60.380555 | ATR14%: 6.29%
- MA20 gap: 7.54% | MA50 gap: 14.80% | MA200 gap: 9.70%
- vol_ratio(Volume/Vol20): 0.698341 | gap_open: 1.64%
- SilverMarginGate: SI=42.752998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 20.82% / slope_proxy: 0.021657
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
- close: 17.110001 | RSI14: 51.128615 | ATR14%: 7.35%
- MA20 gap: -0.60% | MA50 gap: 2.56% | MA200 gap: -32.04%
- vol_ratio(Volume/Vol20): 0.419401 | gap_open: 0.70%
- RS vs SILJ gap: 8.76% / slope_proxy: 0.02792
- RS vs GDXJ gap: 6.64% / slope_proxy: 0.002566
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
