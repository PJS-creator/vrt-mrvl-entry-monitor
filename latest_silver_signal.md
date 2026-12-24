# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-24**
- 실행시간(UTC): **2026-12-24 15:02:04**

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
- VIX: 15.68
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 8.43% / slope_proxy: 0.011945
- GDXJ/GLD gap: 1.94% / slope_proxy: -0.009652

## VZLA (Vizsla Silver)
- close: 3.355 | RSI14: 57.365216 | ATR14%: 5.34%
- MA20 gap: 5.05% | MA50 gap: 6.84% | MA200 gap: -2.32%
- vol_ratio(Volume/Vol20): 0.069026 | gap_open: 0.60%
- RS vs SILJ gap: 12.38% / slope_proxy: 0.004907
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
- close: 8.815 | RSI14: 60.609202 | ATR14%: 6.24%
- MA20 gap: 7.83% | MA50 gap: 15.11% | MA200 gap: 10.01%
- vol_ratio(Volume/Vol20): 0.093465 | gap_open: 1.64%
- SilverMarginGate: SI=42.689999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 20.55% / slope_proxy: 0.021642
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
- close: 17.57 | RSI14: 53.565904 | ATR14%: 6.99%
- MA20 gap: 1.93% | MA50 gap: 5.25% | MA200 gap: -30.22%
- vol_ratio(Volume/Vol20): 0.064087 | gap_open: 0.70%
- RS vs SILJ gap: 11.07% / slope_proxy: 0.028207
- RS vs GDXJ gap: 8.72% / slope_proxy: 0.002626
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
