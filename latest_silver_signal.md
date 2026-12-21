# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-21**
- 실행시간(UTC): **2026-12-21 15:03:56**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- FRED BAMLC0A0CM failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=BAMLC0A0CM), using cached values if available.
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
- SILJ/SLV gap: 8.25% / slope_proxy: 0.008613
- GDXJ/GLD gap: -0.71% / slope_proxy: -0.011318

## VZLA (Vizsla Silver)
- close: 3.275 | RSI14: 54.881582 | ATR14%: 5.84%
- MA20 gap: 5.20% | MA50 gap: 4.20% | MA200 gap: -4.97%
- vol_ratio(Volume/Vol20): 0.088266 | gap_open: 0.31%
- RS vs SILJ gap: 12.78% / slope_proxy: 0.004799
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
- close: 8.37 | RSI14: 56.588882 | ATR14%: 6.95%
- MA20 gap: 5.09% | MA50 gap: 9.34% | MA200 gap: 4.10%
- vol_ratio(Volume/Vol20): 0.096207 | gap_open: 0.82%
- SilverMarginGate: SI=42.285 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 18.26% / slope_proxy: 0.021079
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
- close: 15.97 | RSI14: 44.993505 | ATR14%: 8.17%
- MA20 gap: -4.14% | MA50 gap: -4.44% | MA200 gap: -37.53%
- vol_ratio(Volume/Vol20): 0.107636 | gap_open: 1.26%
- RS vs SILJ gap: 3.88% / slope_proxy: 0.020285
- RS vs GDXJ gap: 2.12% / slope_proxy: 0.000599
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
