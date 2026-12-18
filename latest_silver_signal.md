# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-18**
- 실행시간(UTC): **2026-12-18 15:03:51**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 42.0 bp / latest 3.89
- IG OAS 4주 변화: 10.0 bp / latest 1.03
- 10Y Real Yield 4주 변화: -7.0 bp / latest 2.81
- VIX: 20.38
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 5.68% / slope_proxy: 0.007093
- GDXJ/GLD gap: -2.54% / slope_proxy: -0.012038

## VZLA (Vizsla Silver)
- close: 3.195 | RSI14: 52.129572 | ATR14%: 5.82%
- MA20 gap: 4.08% | MA50 gap: 1.50% | MA200 gap: -7.39%
- vol_ratio(Volume/Vol20): 0.090481 | gap_open: 1.54%
- RS vs SILJ gap: 12.38% / slope_proxy: 0.004609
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
- close: 7.8 | RSI14: 50.906977 | ATR14%: 6.90%
- MA20 gap: -0.23% | MA50 gap: 1.88% | MA200 gap: -3.05%
- vol_ratio(Volume/Vol20): 0.175722 | gap_open: 3.08%
- SilverMarginGate: SI=42.485001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 12.87% / slope_proxy: 0.019983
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
- close: 16.330999 | RSI14: 46.776653 | ATR14%: 8.26%
- MA20 gap: -0.87% | MA50 gap: -2.61% | MA200 gap: -36.40%
- vol_ratio(Volume/Vol20): 0.151467 | gap_open: 5.30%
- RS vs SILJ gap: 8.33% / slope_proxy: 0.018286
- RS vs GDXJ gap: 5.84% / slope_proxy: 5.2e-05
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
