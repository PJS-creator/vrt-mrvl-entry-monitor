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

- 실행시간(UTC): **2026-12-17 22:40:27**
- 데이터 기준일(일봉): **2026-12-17**
- 데이터 기준일(주봉): **2026-12-14**
- VXN 기준일: **2026-12-16** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **E: 급락 진행/공포, QLD 대기**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 667.39
- Weekly RSI14: **47.41**
- 52W MA: 669.72 / gap: **-0.35%**
- 104W MA gap: **10.16%**
- 52W MA 13W slope: **3.02%**
- VXN: **30.50** / 5D change: 1.63

## Daily trigger: 실제 매수 타이밍

- QQQ close: 667.39
- Daily RSI14: **53.30**
- 20D gap: **3.20%**
- 50D gap: **-1.79%**
- 200D gap: **-2.71%**
- MACD hist: 2.1937 / change: 2.2490
- ATR14%: **2.70%**
- 20D high drawdown: **-0.71%**

## Checks

- weekly_good: **False**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **True**
- daily_a: **False**
- daily_b: **False**
- daily_overheated: **True**
- rebound_after_panic: **False**

## Why

- 공포/급락 구간은 QLD 몰빵보다 반등 확인이 우선
- 일봉도 단기 과열 또는 고점 근처라 QLD 추격매수 부적합
- VXN이 24 초과라 레버리지 비중 확대에는 불리

## Rule note

- 이 알림은 월 신규 적립금 배분 판단용입니다. 기존 보유분을 자동 매도하라는 뜻이 아닙니다.
- QLD 및 국내 레버리지 ETF는 일간 2배 구조라 장기 누적성과가 단순 2배와 다를 수 있습니다.
- 한국 상장 레버리지 ETF는 한국장/미국장 시차 때문에 장중 괴리가 생길 수 있으므로 시장가보다 지정가가 안전합니다.

---

## Core report

# Daily Signal Monitor

- 데이터 기준일(주가): **2026-12-17**
- 실행시간(UTC): **2026-12-17 22:35:32**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.89 / 4주 변화 42.0 bp
- IG OAS (BAMLC0A0CM): 1.03 / 4주 변화 10.0 bp
- 10Y Real Yield (DFII10): 2.81 / 4주 변화 -7.0 bp
- VIX (VIXCLS): 23.77
- NFCI: -0.433

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.82431
- MA60: 7.483242
- gap: -8.81%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.377306
- MA60: 0.377062
- gap: 0.06%
- MA60_slope_proxy: -0.023638
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-17**
- 실행시간(UTC): **2026-12-17 22:36:20**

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
- TERM_SPREAD_10Y_POLICY: 93.74 bp / 4주 변화 -41.46 bp
- CURVE_10s5s: 33.27 bp / 4주 변화 -1.93 bp

## NWG Price
- close: 572.8
- MA50: 606.336 / gap50: -5.53%
- MA200: 627.916 / gap200: -8.78%

## Relative Strength
- RS vs FTSE gap: -6.30% / slope_proxy: -0.003307
- RS vs Peers gap: 3.37% / slope_proxy: 0.010348

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-17 22:37:05**

## Commodity Regime

- WTI ref (CL=F): 80.64 / 5D -1.55%
- Brent ref (BZ=F): 87.46 / 5D -3.02%
- Brent Tier: **80-90**
- Brent-WTI spread: 6.82
- Gas ref (NG=F): 3.63 / 5D -8.66%

## Gates

- **RISK_OK_STRICT**: **True**
- **RISK_OK_SOFT**: **True**
- **OVX_OK**: **True**
- **WTI_TREND_UP**: **False**
- **BRENT_TREND_UP**: **False**
- **OIL_TREND_UP**: **False**
- **BRAZIL_RISK_OK**: **True**

## OXY

- **ENTRY**: **False**

### Trend

- close: 49.24
- MA20 / MA60 / MA200: 52.76 / 57.00 / 56.75
- gap20 / gap60: -6.68% / -13.62%
- 5D return: -6.35%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.838985
- ratio_MA60: 0.893989
- ratio_gap: -6.15%
- ratio_slope_proxy(20d): -0.022640

### Volume (if available)

- volume: 9118902.00
- volume_MA20: 8834940.10
- volume_ratio: 1.03

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 15.87
- MA20 / MA60 / MA200: 15.88 / 19.55 / 18.60
- gap20 / gap60: -0.05% / -18.81%
- 5D return: -2.28%
- 20D high/low: 16.45 / 15.14

### Relative Strength

- ratio: 0.536149
- ratio_MA60: 0.577324
- ratio_gap: -7.13%
- ratio_slope_proxy(20d): -0.004482

### Volume (if available)

- volume: 21299566.00
- volume_MA20: 21860468.30
- volume_ratio: 0.97

### Checks

- RISK_OK_SOFT: **True**
- BRENT_TREND_UP: **False**
- BRAZIL_RISK_OK: **True**
- PBR_TREND_OK: **False**
- PBR_PULLBACK_OK: **False**
- PBR_RELATIVE_OK: **False**

## RIG

- **ENTRY**: **False**

### Trend

- close: 4.67
- MA20 / MA60 / MA200: 4.78 / 5.35 / 5.77
- gap20 / gap60: -2.31% / -12.76%
- 5D return: -2.71%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.013829
- ratio_MA60: 0.014423
- ratio_gap: -4.12%
- ratio_slope_proxy(20d): -0.000011

### Volume (if available)

- volume: 63514936.00
- volume_MA20: 71859806.80
- volume_ratio: 0.88

### Checks

- RISK_OK_STRICT: **True**
- OIL_TREND_UP: **False**
- OIH_TREND_UP: **False**
- RIG_BREAKOUT: **False**
- RIG_VOLUME_CONFIRM: **False**
- RIG_RELATIVE_OK: **False**

## VG

- **ENTRY**: **False**

### Trend

- close: 10.66
- MA20 / MA60 / MA200: 11.61 / 12.49 / 13.01
- gap20 / gap60: -8.18% / -14.64%
- 5D return: -6.13%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.034874
- ratio_MA60: 0.042396
- ratio_gap: -17.74%
- ratio_slope_proxy(20d): -0.004856

### Volume (if available)

- volume: 15948482.00
- volume_MA20: 12085304.10
- volume_ratio: 1.32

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

- 데이터 기준일(주가): **2026-12-17**
- 실행시간(UTC): **2026-12-17 22:38:40**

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
- VIX: 23.77
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 4.98% / slope_proxy: 0.00592
- GDXJ/GLD gap: -1.96% / slope_proxy: -0.012503

## VZLA (Vizsla Silver)
- close: 3.25 | RSI14: 54.156337 | ATR14%: 5.95%
- MA20 gap: 6.52% | MA50 gap: 3.06% | MA200 gap: -5.91%
- vol_ratio(Volume/Vol20): 0.646617 | gap_open: 1.59%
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
- vol_ratio(Volume/Vol20): 0.827991 | gap_open: 2.19%
- SilverMarginGate: SI=43.610001 / watch>=32.0:True / entry>=35.0:True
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
- vol_ratio(Volume/Vol20): 0.663723 | gap_open: 2.90%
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


---

## Precious miners report

# Precious Miners Daily Entry Monitor (Gold / Silver)

- 실행시간(UTC): **2026-12-17 22:40:17**
- 데이터 기준일(주가): **2026-12-17**

## Verdict
**🟡 Precious miners watch/add-on candidates: MAKO, AYA, SCZM**

## Regime / 공통 게이트

- RiskGreen: **True**
- RealYieldHeadwind: **False**
- GoldUptrend(GC=F/GLD): **False**
- SilverUptrend(SI=F/SLV): **False**
- GoldMinerLeadership(GDX/GLD or GDXJ/GLD): **False**
- SilverMinerLeadership(SILJ/SLV): **True**
- GoldBreadthProxy >=45% above MA50: **False**
- SilverBreadthProxy >=45% above MA50: **False**

### Macro (FRED, if available)

- HY OAS: 3.89 / 4주 변화 0.42 bp-ish / 2026-12-16
- IG OAS: 1.03 / 4주 변화 0.10 bp-ish / 2026-12-16
- 10Y Real Yield: 2.81 / 4주 변화 -0.08 bp-ish / 2026-12-16
- VIX: 23.77 / 4주 변화 -0.79 / 2026-12-16
- NFCI: -0.43 / 4주 변화 0.10 / 2026-12-11

### Leadership ratios

- GDX/GLD: gap -0.24% / slope_proxy 6.04%
- GDXJ/GLD: gap -1.96% / slope_proxy 8.04%
- SILJ/SLV: gap 4.98% / slope_proxy 8.63%
- Gold breadth proxy: above50 23.08%, above200 23.08%, count 13
- Silver breadth proxy: above50 30.77%, above200 7.69%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.62 | RSI14: 66.07 | ATR14%: 4.25%
- MA20/50/200 gap: 6.37% / -1.44% / -5.62%
- 5D return: 2.97% | 20D drawdown: -2.31% | vol_ratio: 1.08
- RS vs GDXJ: gap 3.66% / slope_proxy 11.34%
- FundamentalScore: 88 | TechnicalScore: 55 | RegimeScore: 30 | OverallScore: **64.8**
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
- Why not today: GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### JAG.TO (Jaguar Mining)
- Style: **저평가 FCF/램프업 후보** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 3.82 | RSI14: 45.26 | ATR14%: 4.99%
- MA20/50/200 gap: 1.19% / -21.07% / -38.71%
- 5D return: -0.26% | 20D drawdown: -6.83% | vol_ratio: 0.68
- RS vs GDXJ: gap -20.19% / slope_proxy 0.40%
- FundamentalScore: 82 | TechnicalScore: 15 | RegimeScore: 30 | OverallScore: **48.1**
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
- Why not today: GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### TSK.TO (Talisker Resources)
- Style: **BC 고품위 M&A 콜옵션** | Static rank: 3 | Risk: Medium | Max signal: WATCH
- close: 0.53 | RSI14: 33.33 | ATR14%: 8.09%
- MA20/50/200 gap: -8.34% / -27.68% / -55.82%
- 5D return: -3.64% | 20D drawdown: -17.19% | vol_ratio: 1.60
- RS vs GDXJ: gap -27.07% / slope_proxy -14.95%
- FundamentalScore: 70 | TechnicalScore: 30 | RegimeScore: 30 | OverallScore: **48.0**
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
- Why not today: GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### ORV.TO (Orvana Minerals)
- Style: **고위험 턴어라운드** | Static rank: 4 | Risk: High | Max signal: WATCH
- close: 1.14 | RSI14: 39.58 | ATR14%: 9.34%
- MA20/50/200 gap: -5.08% / -25.48% / -39.26%
- 5D return: 0.00% | 20D drawdown: -14.29% | vol_ratio: 0.95
- RS vs GDXJ: gap -25.14% / slope_proxy -13.11%
- FundamentalScore: 55 | TechnicalScore: 15 | RegimeScore: 30 | OverallScore: **36.0**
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
- Why not today: GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

---

## Silver miners

### AYA (Aya Gold & Silver)
- Style: **품질형 은광 코어** | Static rank: 1 | Risk: Medium | Max signal: ENTRY
- close: 22.57 | RSI14: 48.30 | ATR14%: 5.23%
- MA20/50/200 gap: 3.64% / -4.04% / 4.72%
- 5D return: 0.45% | 20D drawdown: -7.08% | vol_ratio: 0.90
- RS vs SILJ: gap 4.99% / slope_proxy 10.91%
- FundamentalScore: 86 | TechnicalScore: 65 | RegimeScore: 55 | OverallScore: **72.5**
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
- Thesis: Zgounder 생산/현금흐름, 5Moz+ 규모, 모로코 관할권. 프리미엄 밸류 주의.
- Watch: Zgounder cash cost, Boumadine PEA/FS, 밸류에이션 과열.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, Trigger(Pullback/Breakout)=FALSE

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 7.78 | RSI14: 39.66 | ATR14%: 6.42%
- MA20/50/200 gap: 0.28% / 1.44% / -3.43%
- 5D return: 0.91% | 20D drawdown: -9.95% | vol_ratio: 0.83
- RS vs SILJ: gap 10.51% / slope_proxy 9.31%
- FundamentalScore: 74 | TechnicalScore: 40 | RegimeScore: 55 | OverallScore: **58.3**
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
- Thesis: 볼리비아/멕시코 생산 + 은/아연/납 복합 레버리지. 변동성 큼.
- Watch: Bolivar 회복, Zimapan 문제, Bolivia 사회/정치 리스크.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### EXK (Endeavour Silver)
- Style: **밸류/베타 균형형 은광** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 8.26 | RSI14: 70.75 | ATR14%: 5.10%
- MA20/50/200 gap: 21.15% / 11.25% / -7.01%
- 5D return: 20.41% | 20D drawdown: 0.00% | vol_ratio: 2.02
- RS vs SILJ: gap 21.28% / slope_proxy 26.17%
- FundamentalScore: 82 | TechnicalScore: 40 | RegimeScore: 55 | OverallScore: **61.9**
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

### VZLA (Vizsla Silver)
- Style: **최고 명목 업사이드 / 보안 리스크** | Static rank: 7 | Risk: Very High | Max signal: WATCH
- close: 3.25 | RSI14: 56.20 | ATR14%: 5.22%
- MA20/50/200 gap: 6.52% / 3.06% / -5.91%
- 5D return: 7.26% | 20D drawdown: -2.11% | vol_ratio: 0.65
- RS vs SILJ: gap 12.08% / slope_proxy 7.04%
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

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 11.53 | RSI14: 41.55 | ATR14%: 4.60%
- MA20/50/200 gap: -4.13% / -14.63% / -30.90%
- 5D return: -6.49% | 20D drawdown: -13.18% | vol_ratio: 0.41
- RS vs SILJ: gap -7.95% / slope_proxy -3.96%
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
- close: 2.03 | RSI14: 40.00 | ATR14%: 7.85%
- MA20/50/200 gap: -0.83% / -26.27% / -57.22%
- 5D return: 4.64% | 20D drawdown: -11.35% | vol_ratio: 0.77
- RS vs SILJ: gap -23.48% / slope_proxy -8.03%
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
- close: 17.54 | RSI14: 61.02 | ATR14%: 6.95%
- MA20/50/200 gap: 7.30% / 4.37% / -32.02%
- 5D return: 3.85% | 20D drawdown: -6.25% | vol_ratio: 0.66
- RS vs SILJ: gap 13.99% / slope_proxy 18.22%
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
- close: 3.96 | RSI14: 44.90 | ATR14%: 5.34%
- MA20/50/200 gap: 2.08% / -10.09% / -34.33%
- 5D return: 2.59% | 20D drawdown: -6.16% | vol_ratio: 0.76
- RS vs SILJ: gap -3.03% / slope_proxy 0.76%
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
