# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-15**
- 실행시간(UTC): **2026-12-15 15:03:48**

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
- SILJ/SLV gap: 5.79% / slope_proxy: 0.004765
- GDXJ/GLD gap: -2.91% / slope_proxy: -0.01271

## VZLA (Vizsla Silver)
- close: 3.07 | RSI14: 48.31047 | ATR14%: 6.39%
- MA20 gap: 1.42% | MA50 gap: -2.96% | MA200 gap: -11.35%
- vol_ratio(Volume/Vol20): 0.047245 | gap_open: 1.00%
- RS vs SILJ gap: 7.29% / slope_proxy: 0.004601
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
- close: 7.47 | RSI14: 46.336368 | ATR14%: 7.43%
- MA20 gap: -3.30% | MA50 gap: -3.24% | MA200 gap: -7.65%
- vol_ratio(Volume/Vol20): 0.079229 | gap_open: 0.97%
- SilverMarginGate: SI=43.23 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 7.67% / slope_proxy: 0.018817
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
- close: 17.955 | RSI14: 55.237569 | ATR14%: 7.70%
- MA20 gap: 10.99% | MA50 gap: 6.49% | MA200 gap: -31.23%
- vol_ratio(Volume/Vol20): 0.132145 | gap_open: 0.80%
- RS vs SILJ gap: 18.31% / slope_proxy: 0.009861
- RS vs GDXJ gap: 14.29% / slope_proxy: -0.00173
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
