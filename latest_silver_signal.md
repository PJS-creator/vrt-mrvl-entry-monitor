# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-18**
- 실행시간(UTC): **2026-12-20 01:27:33**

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
- HY OAS 4주 변화: 19.0 bp / latest 3.71
- IG OAS 4주 변화: 5.0 bp / latest 0.99
- 10Y Real Yield 4주 변화: -2.0 bp / latest 2.86
- VIX: 20.38
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 7.29% / slope_proxy: 0.007233
- GDXJ/GLD gap: -0.95% / slope_proxy: -0.011963

## VZLA (Vizsla Silver)
- close: 3.22 | RSI14: 53.0317 | ATR14%: 6.11%
- MA20 gap: 4.85% | MA50 gap: 2.27% | MA200 gap: -6.67%
- vol_ratio(Volume/Vol20): 1.687545 | gap_open: 1.54%
- RS vs SILJ gap: 10.47% / slope_proxy: 0.004565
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
- close: 8.52 | RSI14: 58.570899 | ATR14%: 7.11%
- MA20 gap: 8.48% | MA50 gap: 11.08% | MA200 gap: 5.86%
- vol_ratio(Volume/Vol20): 2.280698 | gap_open: 2.44%
- SilverMarginGate: SI=42.745998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 20.07% / slope_proxy: 0.020391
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
- close: 16.690001 | RSI14: 48.431539 | ATR14%: 8.09%
- MA20 gap: 1.20% | MA50 gap: -0.51% | MA200 gap: -35.00%
- vol_ratio(Volume/Vol20): 1.188326 | gap_open: 5.30%
- RS vs SILJ gap: 7.95% / slope_proxy: 0.01824
- RS vs GDXJ gap: 5.91% / slope_proxy: 5.4e-05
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
