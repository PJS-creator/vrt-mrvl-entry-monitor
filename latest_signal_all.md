# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **⏸ QLD/TIGER 레버리지 대기**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **🟡 Precious miners watch/add-on candidates: MAKO, AYA, SCZM**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-21 15:05:47**
- 데이터 기준일(일봉): **2026-12-21**
- 데이터 기준일(주봉): **2026-12-21**
- VXN 기준일: **2026-12-21** / source: `Yahoo Finance ^VXN fallback; FRED error=403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 673.88
- Weekly RSI14: **48.57**
- 52W MA: 670.92 / gap: **0.44%**
- 104W MA gap: **10.94%**
- 52W MA 13W slope: **2.75%**
- VXN: **23.96** / 5D change: -7.76

## Daily trigger: 실제 매수 타이밍

- QQQ close: 673.89
- Daily RSI14: **54.79**
- 20D gap: **3.42%**
- 50D gap: **-0.40%**
- 200D gap: **-1.87%**
- MACD hist: 5.1705 / change: 0.9092
- ATR14%: **2.54%**
- 20D high drawdown: **-0.59%**

## Checks

- weekly_good: **True**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **False**
- daily_a: **False**
- daily_b: **False**
- daily_overheated: **True**
- rebound_after_panic: **True**

## Why

- 일봉도 단기 과열 또는 고점 근처라 QLD 추격매수 부적합

## Rule note

- 이 알림은 월 신규 적립금 배분 판단용입니다. 기존 보유분을 자동 매도하라는 뜻이 아닙니다.
- QLD 및 국내 레버리지 ETF는 일간 2배 구조라 장기 누적성과가 단순 2배와 다를 수 있습니다.
- 한국 상장 레버리지 ETF는 한국장/미국장 시차 때문에 장중 괴리가 생길 수 있으므로 시장가보다 지정가가 안전합니다.

---

## Core report

# Daily Signal Monitor

- 데이터 기준일(주가): **2026-12-21**
- 실행시간(UTC): **2026-12-21 15:00:52**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- FRED BAMLC0A0CM failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=BAMLC0A0CM), using cached values if available.
- FRED NFCI failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=NFCI), using cached values if available.

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.71 / 4주 변화 19.0 bp
- IG OAS (BAMLC0A0CM): 1.03 / 4주 변화 10.0 bp
- 10Y Real Yield (DFII10): 2.86 / 4주 변화 -2.0 bp
- VIX (VIXCLS): 17.39
- NFCI: -0.433

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.83456
- MA60: 7.424296
- gap: -7.94%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.371888
- MA60: 0.375084
- gap: -0.85%
- MA60_slope_proxy: -0.021498
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-21**
- 실행시간(UTC): **2026-12-21 15:01:40**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- FRED BAMLC0A0CM failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=BAMLC0A0CM), using cached values if available.
- FRED NFCI failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=NFCI), using cached values if available.

## Verdict
⏸ No entry today

## Checks
- RiskGreen: **True**
- CurveGreen: **False**
- DemandGreen(monthly): **False**
- MacroGreen: **False**
- PriceConfirm: **False**
- ENTRY_STRICT: **False**
- ENTRY_LOOSE: **False**

## Derived (UK rates/curve)
- TERM_SPREAD_10Y_POLICY: 100.0 bp / 4주 변화 -28.85 bp
- CURVE_10s5s: 36.49 bp / 4주 변화 1.71 bp

## NWG Price
- close: 578.6
- MA50: 603.56 / gap50: -4.14%
- MA200: 627.9493 / gap200: -7.86%

## Relative Strength
- RS vs FTSE gap: -5.66% / slope_proxy: -0.003434
- RS vs Peers gap: 3.06% / slope_proxy: 0.010304

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-21 15:02:21**

## ⚠️ DATA WARNING

- FRED OVXCLS failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=OVXCLS), using cached values if available.
- FRED BAMLC0A0CM failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=BAMLC0A0CM), using cached values if available.
- FRED NFCI failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=NFCI), using cached values if available.
- FRED VXEWZCLS failed (403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgraph.csv?id=VXEWZCLS), using cached values if available.

## Commodity Regime

- WTI ref (CL=F): 81.58 / 5D 5.24%
- Brent ref (BZ=F): 88.53 / 5D 4.42%
- Brent Tier: **80-90**
- Brent-WTI spread: 6.95
- Gas ref (NG=F): 3.48 / 5D -11.65%

## Gates

- **RISK_OK_STRICT**: **True**
- **RISK_OK_SOFT**: **True**
- **OVX_OK**: **True**
- **WTI_TREND_UP**: **False**
- **BRENT_TREND_UP**: **False**
- **OIL_TREND_UP**: **False**
- **BRAZIL_RISK_OK**: **False**

## OXY

- **ENTRY**: **False**

### Trend

- close: 50.58
- MA20 / MA60 / MA200: 52.44 / 56.78 / 56.72
- gap20 / gap60: -3.55% / -10.92%
- 5D return: 2.95%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.839745
- ratio_MA60: 0.891329
- ratio_gap: -5.79%
- ratio_slope_proxy(20d): -0.023361

### Volume (if available)

- volume: 668558.00
- volume_MA20: 8666972.90
- volume_ratio: 0.08

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.17
- MA20 / MA60 / MA200: 15.92 / 19.41 / 18.60
- gap20 / gap60: 1.59% / -16.71%
- 5D return: 4.87%
- 20D high/low: 16.45 / 15.14

### Relative Strength

- ratio: 0.542480
- ratio_MA60: 0.576647
- ratio_gap: -5.93%
- ratio_slope_proxy(20d): -0.006930

### Volume (if available)

- volume: 1842143.00
- volume_MA20: 20411192.15
- volume_ratio: 0.09

### Checks

- RISK_OK_SOFT: **True**
- BRENT_TREND_UP: **False**
- BRAZIL_RISK_OK: **False**
- PBR_TREND_OK: **False**
- PBR_PULLBACK_OK: **False**
- PBR_RELATIVE_OK: **False**

## RIG

- **ENTRY**: **False**

### Trend

- close: 4.94
- MA20 / MA60 / MA200: 4.80 / 5.34 / 5.76
- gap20 / gap60: 2.92% / -7.41%
- 5D return: 15.16%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.014321
- ratio_MA60: 0.014437
- ratio_gap: -0.80%
- ratio_slope_proxy(20d): 0.000000

### Volume (if available)

- volume: 3152957.00
- volume_MA20: 72181642.85
- volume_ratio: 0.04

### Checks

- RISK_OK_STRICT: **True**
- OIL_TREND_UP: **False**
- OIH_TREND_UP: **False**
- RIG_BREAKOUT: **False**
- RIG_VOLUME_CONFIRM: **False**
- RIG_RELATIVE_OK: **True**

## VG

- **ENTRY**: **False**

### Trend

- close: 11.21
- MA20 / MA60 / MA200: 11.53 / 12.43 / 13.00
- gap20 / gap60: -2.74% / -9.80%
- 5D return: 6.91%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.035946
- ratio_MA60: 0.042026
- ratio_gap: -14.47%
- ratio_slope_proxy(20d): -0.004889

### Volume (if available)

- volume: 844068.00
- volume_MA20: 12247868.40
- volume_ratio: 0.07

### Checks

- RISK_OK_STRICT: **True**
- LNG_PEER_TREND_UP: **False**
- VG_TREND_UP: **False**
- VG_RELATIVE_TURN_UP: **False**
- VG_NOT_EXTENDED: **True**

## Verdict

⏸ No entry today


---

## Silver report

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


---

## Precious miners report

# Precious Miners Daily Entry Monitor (Gold / Silver)

- 실행시간(UTC): **2026-12-21 15:05:38**
- 데이터 기준일(주가): **2026-12-21**

## Verdict
**🟡 Precious miners watch/add-on candidates: MAKO, AYA, SCZM**

## Regime / 공통 게이트

- RiskGreen: **True**
- RealYieldHeadwind: **False**
- GoldUptrend(GC=F/GLD): **False**
- SilverUptrend(SI=F/SLV): **False**
- GoldMinerLeadership(GDX/GLD or GDXJ/GLD): **True**
- SilverMinerLeadership(SILJ/SLV): **True**
- GoldBreadthProxy >=45% above MA50: **False**
- SilverBreadthProxy >=45% above MA50: **False**

### Macro (FRED, if available)

- HY OAS: 3.71 / 4주 변화 0.19 bp-ish / 2026-12-17
- IG OAS: N/A
- 10Y Real Yield: N/A
- VIX: 17.39 / 4주 변화 -18.50 / 2026-12-18
- NFCI: N/A

### Leadership ratios

- GDX/GLD: gap 0.22% / slope_proxy 4.58%
- GDXJ/GLD: gap -0.71% / slope_proxy 7.01%
- SILJ/SLV: gap 8.25% / slope_proxy 10.61%
- Gold breadth proxy: above50 15.38%, above200 23.08%, count 13
- Silver breadth proxy: above50 23.08%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.31 | RSI14: 54.40 | ATR14%: 4.34%
- MA20/50/200 gap: 0.31% / -4.58% / -9.45%
- 5D return: -0.81% | 20D drawdown: -6.28% | vol_ratio: 0.07
- RS vs GDXJ: gap 1.00% / slope_proxy 6.62%
- FundamentalScore: 88 | TechnicalScore: 40 | RegimeScore: 55 | OverallScore: **64.6**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **True**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **True**
  - entry_confirmed: **False**
- Thesis: San Albino 현금흐름 + Moss 램프업 + Mt. Hamilton/Eagle Mountain 성장 옵션.
- Watch: Moss AISC 하락, Mt. Hamilton 일정, 니카라과 리스크.
- Why not today: GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### JAG.TO (Jaguar Mining)
- Style: **저평가 FCF/램프업 후보** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 3.66 | RSI14: 39.04 | ATR14%: 5.25%
- MA20/50/200 gap: -3.90% / -22.36% / -40.84%
- 5D return: 1.67% | 20D drawdown: -10.73% | vol_ratio: 0.12
- RS vs GDXJ: gap -21.25% / slope_proxy -0.64%
- FundamentalScore: 82 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **53.1**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **False**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: Pilar 현금흐름 + MTL/Turmalina 재가동 + Santa Isabel 옵션.
- Watch: Q2~Q3 생산량 13~15koz/분기 이상, Satinoco 비용 정상화.
- Why not today: GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### TSK.TO (Talisker Resources)
- Style: **BC 고품위 M&A 콜옵션** | Static rank: 3 | Risk: Medium | Max signal: WATCH
- close: 0.55 | RSI14: 41.94 | ATR14%: 7.53%
- MA20/50/200 gap: -4.31% / -23.15% / -53.71%
- 5D return: 1.85% | 20D drawdown: -14.06% | vol_ratio: 0.04
- RS vs GDXJ: gap -21.64% / slope_proxy -13.90%
- FundamentalScore: 70 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **47.8**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **False**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: Bralorne 고품위/캐나다 관할권. 다만 PEA, AISC, 반복 생산 미검증.
- Watch: PEA economics, AISC 공개, inferred→indicated 전환.
- Why not today: GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### ORV.TO (Orvana Minerals)
- Style: **고위험 턴어라운드** | Static rank: 4 | Risk: High | Max signal: WATCH
- close: 1.11 | RSI14: 41.30 | ATR14%: 10.04%
- MA20/50/200 gap: -6.84% / -25.41% / -40.60%
- 5D return: 0.91% | 20D drawdown: -16.54% | vol_ratio: 0.30
- RS vs GDXJ: gap -24.62% / slope_proxy -19.18%
- FundamentalScore: 55 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **41.0**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **False**
  - trend_ok: **False**
  - rs_ok: **False**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: 금/구리 고가격에서 FCF 가능. 하지만 고비용 + Bolivia 물류/정치 리스크.
- Watch: Don Mario 물류 정상화, AISC 하향, Bolivia 리스크.
- Why not today: GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

---

## Silver miners

### AYA (Aya Gold & Silver)
- Style: **품질형 은광 코어** | Static rank: 1 | Risk: Medium | Max signal: ENTRY
- close: 21.68 | RSI14: 45.04 | ATR14%: 5.34%
- MA20/50/200 gap: -2.06% / -7.00% / 0.43%
- 5D return: -1.52% | 20D drawdown: -10.72% | vol_ratio: 0.05
- RS vs SILJ: gap 0.97% / slope_proxy 7.44%
- FundamentalScore: 86 | TechnicalScore: 85 | RegimeScore: 55 | OverallScore: **79.5**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **True**
  - rs_ok: **True**
  - pullback: **True**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **True**
  - entry_confirmed: **False**
- Thesis: Zgounder 생산/현금흐름, 5Moz+ 규모, 모로코 관할권. 프리미엄 밸류 주의.
- Watch: Zgounder cash cost, Boumadine PEA/FS, 밸류에이션 과열.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 8.37 | RSI14: 46.57 | ATR14%: 6.53%
- MA20/50/200 gap: 5.09% / 9.34% / 4.10%
- 5D return: 15.77% | 20D drawdown: -3.13% | vol_ratio: 0.10
- RS vs SILJ: gap 18.26% / slope_proxy 13.35%
- FundamentalScore: 74 | TechnicalScore: 65 | RegimeScore: 55 | OverallScore: **67.1**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **True**
  - rs_ok: **True**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **True**
  - entry_confirmed: **False**
- Thesis: 볼리비아/멕시코 생산 + 은/아연/납 복합 레버리지. 변동성 큼.
- Watch: Bolivar 회복, Zimapan 문제, Bolivia 사회/정치 리스크.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, Trigger(Pullback/Breakout)=FALSE

### VZLA (Vizsla Silver)
- Style: **최고 명목 업사이드 / 보안 리스크** | Static rank: 7 | Risk: Very High | Max signal: WATCH
- close: 3.28 | RSI14: 55.19 | ATR14%: 5.44%
- MA20/50/200 gap: 5.20% / 4.20% / -4.97%
- 5D return: 8.80% | 20D drawdown: -1.36% | vol_ratio: 0.09
- RS vs SILJ: gap 12.78% / slope_proxy 11.04%
- FundamentalScore: 72 | TechnicalScore: 40 | RegimeScore: 55 | OverallScore: **57.4**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **True**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: Panuco 광상 품질은 최상급. 하지만 Sinaloa 보안/허가/financing 리스크 큼.
- Watch: MIA 허가, 보안계획, 현장 정상화, financing.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### EXK (Endeavour Silver)
- Style: **밸류/베타 균형형 은광** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 8.71 | RSI14: 75.00 | ATR14%: 5.34%
- MA20/50/200 gap: 22.77% / 17.28% / -1.65%
- 5D return: 31.37% | 20D drawdown: 0.00% | vol_ratio: 0.13
- RS vs SILJ: gap 27.08% / slope_proxy 32.00%
- FundamentalScore: 82 | TechnicalScore: 25 | RegimeScore: 55 | OverallScore: **56.6**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **True**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **False**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: 8Moz+ 생산 가이던스, Terronera/Kolpa 성장, Pitarrilla 장기 옵션.
- Watch: Terronera 램프업, AISC, 멕시코/페루 운영 리스크.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, Overextended=TRUE

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 11.57 | RSI14: 36.42 | ATR14%: 4.44%
- MA20/50/200 gap: -4.39% / -12.94% / -30.26%
- 5D return: -0.81% | 20D drawdown: -12.84% | vol_ratio: 0.04
- RS vs SILJ: gap -6.95% / slope_proxy -3.99%
- FundamentalScore: 78 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **51.4**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **False**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: 북미 저비용 대형 은광. 다만 중형 고성장 베타는 낮음.
- Watch: 은 가격 대비 상대강도, 비용 인플레이션.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### USAS (Americas Gold and Silver)
- Style: **고품위 북미/antimony 옵션** | Static rank: 5 | Risk: Medium-High | Max signal: ENTRY
- close: 2.02 | RSI14: 39.80 | ATR14%: 7.71%
- MA20/50/200 gap: -1.74% / -24.31% / -56.96%
- 5D return: 14.49% | 20D drawdown: -12.01% | vol_ratio: 0.07
- RS vs SILJ: gap -22.42% / slope_proxy -7.79%
- FundamentalScore: 68 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **46.9**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **False**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: Galena/Crescent 고품위 + 미국 전략광물 프리미엄. 5Moz 규모는 아직 미달.
- Watch: AISC $30~35, capex, Idaho 생산 확대.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### HYMC (Hycroft Mining)
- Style: **네바다 대형 자원 옵션** | Static rank: 8 | Risk: Very High | Max signal: WATCH
- close: 15.97 | RSI14: 44.25 | ATR14%: 7.39%
- MA20/50/200 gap: -4.14% / -4.44% / -37.53%
- 5D return: -8.53% | 20D drawdown: -14.64% | vol_ratio: 0.11
- RS vs SILJ: gap 3.88% / slope_proxy 13.17%
- FundamentalScore: 42 | TechnicalScore: 40 | RegimeScore: 55 | OverallScore: **43.9**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **False**
  - trend_ok: **False**
  - rs_ok: **True**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: 생산주가 아니라 PEA/공정 선택 전 개발 옵션.
- Watch: PEA, 공정 선택, capex, 회수율.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### ASM (Avino Silver & Gold)
- Style: **재무 안정형 소형 은광** | Static rank: 6 | Risk: Medium | Max signal: ENTRY
- close: 3.92 | RSI14: 47.78 | ATR14%: 5.54%
- MA20/50/200 gap: 0.10% / -9.61% / -34.48%
- 5D return: 7.24% | 20D drawdown: -6.99% | vol_ratio: 0.09
- RS vs SILJ: gap -3.33% / slope_proxy -0.64%
- FundamentalScore: 60 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **43.2**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **False**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: 재무 안정성은 좋지만 2026 생산 가이던스가 낮음. La Preciosa 전환 전까지 베타 제한.
- Watch: La Preciosa 개발 속도, 생산량 회복.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

---

## Rule notes

- 이 보고서는 신규 매수/추가매수 후보를 거르는 체크리스트입니다. 기존 보유분 자동 매도 신호가 아닙니다.
- BPGDM은 직접 조회 대신 금광/은광 후보군의 MA50/MA200 breadth proxy로 대체했습니다.
- VZLA, TSK, ORV, HYMC처럼 허가/보안/공정/관할권 리스크가 큰 종목은 기술적 신호가 좋아도 WATCH_ONLY로 제한했습니다.
- 개별 회사의 실적/허가/보안 이벤트는 가격 데이터만으로 완전히 포착되지 않으므로 분기 실적과 보도자료 확인이 필요합니다.
