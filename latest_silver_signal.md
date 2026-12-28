# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-28**
- 실행시간(UTC): **2026-12-28 22:36:31**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -24.0 bp / latest 3.53
- IG OAS 4주 변화: -3.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 14.0 bp / latest 2.87
- VIX: 14.82
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 8.22% / slope_proxy: 0.012852
- GDXJ/GLD gap: 0.81% / slope_proxy: -0.009289

## VZLA (Vizsla Silver)
- close: 3.2 | RSI14: 50.920207 | ATR14%: 5.52%
- MA20 gap: 0.11% | MA50 gap: 2.01% | MA200 gap: -6.74%
- vol_ratio(Volume/Vol20): 0.498114 | gap_open: 1.51%
- RS vs SILJ gap: 8.96% / slope_proxy: 0.004894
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
- close: 8.55 | RSI14: 56.96218 | ATR14%: 6.33%
- MA20 gap: 4.49% | MA50 gap: 11.59% | MA200 gap: 6.79%
- vol_ratio(Volume/Vol20): 0.433225 | gap_open: 3.30%
- SilverMarginGate: SI=42.099998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 18.54% / slope_proxy: 0.021932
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
- close: 16.76 | RSI14: 49.104504 | ATR14%: 7.20%
- MA20 gap: -2.92% | MA50 gap: 0.54% | MA200 gap: -33.12%
- vol_ratio(Volume/Vol20): 0.463763 | gap_open: 2.45%
- RS vs SILJ gap: 7.67% / slope_proxy: 0.029537
- RS vs GDXJ gap: 6.22% / slope_proxy: 0.003015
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
