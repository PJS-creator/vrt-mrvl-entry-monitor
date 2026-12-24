# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-23**
- 실행시간(UTC): **2026-12-24 02:55:29**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -14.0 bp / latest 3.58
- IG OAS 4주 변화: -1.0 bp / latest 0.97
- 10Y Real Yield 4주 변화: 7.0 bp / latest 2.86
- VIX: 17.35
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 8.50% / slope_proxy: 0.010027
- GDXJ/GLD gap: 1.36% / slope_proxy: -0.010105

## VZLA (Vizsla Silver)
- close: 3.22 | RSI14: 52.680811 | ATR14%: 5.85%
- MA20 gap: 2.65% | MA50 gap: 2.64% | MA200 gap: -6.46%
- vol_ratio(Volume/Vol20): 0.676686 | gap_open: 1.53%
- RS vs SILJ gap: 11.54% / slope_proxy: 0.004808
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
- close: 8.17 | RSI14: 54.065065 | ATR14%: 7.02%
- MA20 gap: 1.81% | MA50 gap: 6.96% | MA200 gap: 1.74%
- vol_ratio(Volume/Vol20): 0.795847 | gap_open: 2.18%
- SilverMarginGate: SI=42.255001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 15.99% / slope_proxy: 0.021178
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
- close: 16.139999 | RSI14: 45.714649 | ATR14%: 7.97%
- MA20 gap: -4.08% | MA50 gap: -3.21% | MA200 gap: -36.57%
- vol_ratio(Volume/Vol20): 0.703984 | gap_open: 2.40%
- RS vs SILJ gap: 5.62% / slope_proxy: 0.022827
- RS vs GDXJ gap: 2.97% / slope_proxy: 0.001234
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
