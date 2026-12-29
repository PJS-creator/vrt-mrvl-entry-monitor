# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-29**
- 실행시간(UTC): **2026-12-29 15:01:42**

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
- VIX: 15.43
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 4.59% / slope_proxy: 0.013312
- GDXJ/GLD gap: 0.78% / slope_proxy: -0.00888

## VZLA (Vizsla Silver)
- close: 3.205 | RSI14: 51.122972 | ATR14%: 5.22%
- MA20 gap: 0.07% | MA50 gap: 2.20% | MA200 gap: -6.54%
- vol_ratio(Volume/Vol20): 0.056681 | gap_open: 0.31%
- RS vs SILJ gap: 12.00% / slope_proxy: 0.005034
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
- close: 8.7 | RSI14: 58.541956 | ATR14%: 5.90%
- MA20 gap: 6.29% | MA50 gap: 13.45% | MA200 gap: 8.71%
- vol_ratio(Volume/Vol20): 0.104764 | gap_open: 0.64%
- SilverMarginGate: SI=42.125 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 23.53% / slope_proxy: 0.022245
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
- close: 17.0 | RSI14: 50.550151 | ATR14%: 6.75%
- MA20 gap: -1.62% | MA50 gap: 2.00% | MA200 gap: -31.88%
- vol_ratio(Volume/Vol20): 0.096873 | gap_open: 0.54%
- RS vs SILJ gap: 12.04% / slope_proxy: 0.030906
- RS vs GDXJ gap: 8.25% / slope_proxy: 0.003302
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
