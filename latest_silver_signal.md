# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-18**
- 실행시간(UTC): **2026-12-19 01:41:43**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- FRED BAMLH0A0HYM2 failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=BAMLH0A0HYM2), using cached values if available.
- FRED BAMLC0A0CM failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=BAMLC0A0CM), using cached values if available.
- FRED DFII10 failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=DFII10), using cached values if available.
- FRED VIXCLS failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=VIXCLS), using cached values if available.
- FRED NFCI failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=NFCI), using cached values if available.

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
- SILJ/SLV gap: 4.98% / slope_proxy: 0.00592
- GDXJ/GLD gap: -1.96% / slope_proxy: -0.012503

## VZLA (Vizsla Silver)
- close: 3.25 | RSI14: 54.156337 | ATR14%: 5.95%
- MA20 gap: 6.52% | MA50 gap: 3.06% | MA200 gap: -5.91%
- vol_ratio(Volume/Vol20): 0.661713 | gap_open: 1.59%
- RS vs SILJ gap: 12.08% / slope_proxy: 0.004627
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
- close: 7.78 | RSI14: 50.653406 | ATR14%: 7.13%
- MA20 gap: 0.28% | MA50 gap: 1.44% | MA200 gap: -3.43%
- vol_ratio(Volume/Vol20): 0.877658 | gap_open: 1.65%
- SilverMarginGate: SI=43.105 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 10.51% / slope_proxy: 0.019488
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
- close: 17.540001 | RSI14: 52.859294 | ATR14%: 7.71%
- MA20 gap: 7.30% | MA50 gap: 4.37% | MA200 gap: -32.02%
- vol_ratio(Volume/Vol20): 0.663947 | gap_open: 2.99%
- RS vs SILJ gap: 13.99% / slope_proxy: 0.015744
- RS vs GDXJ gap: 10.60% / slope_proxy: -0.000543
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
