# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-15**
- 실행시간(UTC): **2026-12-15 16:15:45**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 57.0 bp / latest 3.8
- IG OAS 4주 변화: 10.0 bp / latest 0.99
- 10Y Real Yield 4주 변화: -12.0 bp / latest 2.79
- VIX: 24.61
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 5.30% / slope_proxy: 0.004722
- GDXJ/GLD gap: -3.31% / slope_proxy: -0.012729

## VZLA (Vizsla Silver)
- close: 3.07 | RSI14: 48.31047 | ATR14%: 6.39%
- MA20 gap: 1.42% | MA50 gap: -2.96% | MA200 gap: -11.35%
- vol_ratio(Volume/Vol20): 0.135202 | gap_open: 1.00%
- RS vs SILJ gap: 7.47% / slope_proxy: 0.004605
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
- close: 7.37 | RSI14: 45.101911 | ATR14%: 7.53%
- MA20 gap: -4.53% | MA50 gap: -4.51% | MA200 gap: -8.88%
- vol_ratio(Volume/Vol20): 0.148247 | gap_open: 0.97%
- SilverMarginGate: SI=43.150002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 6.43% / slope_proxy: 0.018747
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
- close: 18.16 | RSI14: 56.135369 | ATR14%: 7.61%
- MA20 gap: 12.19% | MA50 gap: 7.68% | MA200 gap: -30.45%
- vol_ratio(Volume/Vol20): 0.255904 | gap_open: 0.80%
- RS vs SILJ gap: 19.83% / slope_proxy: 0.010048
- RS vs GDXJ gap: 15.90% / slope_proxy: -0.001684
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
