# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **⏸ QLD/TIGER 레버리지 대기**
- Core (VRT/MRVL): **⏸ No entry today**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **⏸ No confirmed entry; watchlist only**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-16 22:40:34**
- 데이터 기준일(일봉): **2026-12-16**
- 데이터 기준일(주봉): **2026-12-14**
- VXN 기준일: **2026-12-15** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **E: 급락 진행/공포, QLD 대기**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 638.94
- Weekly RSI14: **41.68**
- 52W MA: 669.17 / gap: **-4.52%**
- 104W MA gap: **5.51%**
- 52W MA 13W slope: **2.94%**
- VXN: **32.04** / 5D change: 1.54

## Daily trigger: 실제 매수 타이밍

- QQQ close: 638.94
- Daily RSI14: **44.12**
- 20D gap: **-1.14%**
- 50D gap: **-6.22%**
- 200D gap: **-6.82%**
- MACD hist: -0.0554 / change: 0.5158
- ATR14%: **2.69%**
- 20D high drawdown: **-4.94%**

## Checks

- weekly_good: **False**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **True**
- daily_a: **False**
- daily_b: **False**
- daily_overheated: **False**
- rebound_after_panic: **False**

## Why

- 공포/급락 구간은 QLD 몰빵보다 반등 확인이 우선
- VXN이 24 초과라 레버리지 비중 확대에는 불리

## Rule note

- 이 알림은 월 신규 적립금 배분 판단용입니다. 기존 보유분을 자동 매도하라는 뜻이 아닙니다.
- QLD 및 국내 레버리지 ETF는 일간 2배 구조라 장기 누적성과가 단순 2배와 다를 수 있습니다.
- 한국 상장 레버리지 ETF는 한국장/미국장 시차 때문에 장중 괴리가 생길 수 있으므로 시장가보다 지정가가 안전합니다.

---

## Core report

# Daily Signal Monitor

- 데이터 기준일(주가): **2026-12-16**
- 실행시간(UTC): **2026-12-16 22:35:27**

## MacroGreen
- **MacroGreen**: **False**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.91 / 4주 변화 48.0 bp
- IG OAS (BAMLC0A0CM): 1.03 / 4주 변화 11.0 bp
- 10Y Real Yield (DFII10): 2.77 / 4주 변화 -12.0 bp
- VIX (VIXCLS): 25.4
- NFCI: -0.433

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.59614
- MA60: 7.509906
- gap: -12.17%
- **VRT_ENTRY**: **False**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.368156
- MA60: 0.378002
- gap: -2.60%
- MA60_slope_proxy: -0.024626
- **MRVL_ENTRY**: **False**

## Verdict
⏸ No entry today

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-16**
- 실행시간(UTC): **2026-12-16 22:36:16**

## Verdict
⏸ No entry today

## Checks
- RiskGreen: **False**
- CurveGreen: **False**
- DemandGreen(monthly): **False**
- MacroGreen: **False**
- PriceConfirm: **False**
- ENTRY_STRICT: **False**
- ENTRY_LOOSE: **False**

## Derived (UK rates/curve)
- TERM_SPREAD_10Y_POLICY: 97.53 bp / 4주 변화 -33.98 bp
- CURVE_10s5s: 31.88 bp / 4주 변화 -2.29 bp

## NWG Price
- close: 557.8
- MA50: 607.676 / gap50: -8.21%
- MA200: 627.9804 / gap200: -11.18%

## Relative Strength
- RS vs FTSE gap: -8.15% / slope_proxy: -0.003259
- RS vs Peers gap: 3.03% / slope_proxy: 0.01

## Why not today?
- RiskGreen=FALSE
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- PullbackZone=FALSE
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-16 22:37:00**

## Commodity Regime

- WTI ref (CL=F): 78.72 / 5D -4.01%
- Brent ref (BZ=F): 84.89 / 5D -5.36%
- Brent Tier: **80-90**
- Brent-WTI spread: 6.17
- Gas ref (NG=F): 3.92 / 5D 7.57%

## Gates

- **RISK_OK_STRICT**: **False**
- **RISK_OK_SOFT**: **True**
- **OVX_OK**: **True**
- **WTI_TREND_UP**: **False**
- **BRENT_TREND_UP**: **False**
- **OIL_TREND_UP**: **False**
- **BRAZIL_RISK_OK**: **True**

## OXY

- **ENTRY**: **False**

### Trend

- close: 48.34
- MA20 / MA60 / MA200: 52.97 / 57.13 / 56.76
- gap20 / gap60: -8.75% / -15.39%
- 5D return: -10.68%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.845253
- ratio_MA60: 0.895255
- ratio_gap: -5.59%
- ratio_slope_proxy(20d): -0.022457

### Volume (if available)

- volume: 7961765.00
- volume_MA20: 9009323.25
- volume_ratio: 0.88

### Checks

- RISK_OK_STRICT: **False**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **False**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 15.14
- MA20 / MA60 / MA200: 15.90 / 19.63 / 18.60
- gap20 / gap60: -4.78% / -22.85%
- 5D return: -7.80%
- 20D high/low: 16.45 / 15.14

### Relative Strength

- ratio: 0.526060
- ratio_MA60: 0.577890
- ratio_gap: -8.97%
- ratio_slope_proxy(20d): -0.002927

### Volume (if available)

- volume: 28265935.00
- volume_MA20: 22034916.75
- volume_ratio: 1.28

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

- close: 4.38
- MA20 / MA60 / MA200: 4.80 / 5.37 / 5.78
- gap20 / gap60: -8.72% / -18.38%
- 5D return: -10.98%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.013458
- ratio_MA60: 0.014422
- ratio_gap: -6.69%
- ratio_slope_proxy(20d): -0.000008

### Volume (if available)

- volume: 42476864.00
- volume_MA20: 70799303.20
- volume_ratio: 0.60

### Checks

- RISK_OK_STRICT: **False**
- OIL_TREND_UP: **False**
- OIH_TREND_UP: **False**
- RIG_BREAKOUT: **False**
- RIG_VOLUME_CONFIRM: **False**
- RIG_RELATIVE_OK: **False**

## VG

- **ENTRY**: **False**

### Trend

- close: 10.35
- MA20 / MA60 / MA200: 11.68 / 12.53 / 13.01
- gap20 / gap60: -11.36% / -17.41%
- 5D return: -9.34%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.034389
- ratio_MA60: 0.042622
- ratio_gap: -19.32%
- ratio_slope_proxy(20d): -0.004793

### Volume (if available)

- volume: 16623404.00
- volume_MA20: 11763290.20
- volume_ratio: 1.41

### Checks

- RISK_OK_STRICT: **False**
- LNG_PEER_TREND_UP: **False**
- VG_TREND_UP: **False**
- VG_RELATIVE_TURN_UP: **False**
- VG_NOT_EXTENDED: **True**

## Verdict

⏸ No entry today


---

## Silver report

# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-12-16**
- 실행시간(UTC): **2026-12-16 22:38:35**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 48.0 bp / latest 3.91
- IG OAS 4주 변화: 11.0 bp / latest 1.03
- 10Y Real Yield 4주 변화: -12.0 bp / latest 2.77
- VIX: 25.4
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 4.44% / slope_proxy: 0.00513
- GDXJ/GLD gap: -3.57% / slope_proxy: -0.01286

## VZLA (Vizsla Silver)
- close: 3.15 | RSI14: 50.935742 | ATR14%: 6.31%
- MA20 gap: 3.70% | MA50 gap: -0.22% | MA200 gap: -8.93%
- vol_ratio(Volume/Vol20): 0.698722 | gap_open: 1.61%
- RS vs SILJ gap: 12.50% / slope_proxy: 0.004689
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
- close: 7.29 | RSI14: 44.082767 | ATR14%: 7.57%
- MA20 gap: -5.44% | MA50 gap: -5.11% | MA200 gap: -9.65%
- vol_ratio(Volume/Vol20): 0.882569 | gap_open: 2.34%
- SilverMarginGate: SI=42.549999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 7.39% / slope_proxy: 0.018869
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
- close: 16.91 | RSI14: 49.694012 | ATR14%: 8.23%
- MA20 gap: 4.18% | MA50 gap: 0.57% | MA200 gap: -34.84%
- vol_ratio(Volume/Vol20): 0.73429 | gap_open: 2.64%
- RS vs SILJ gap: 13.87% / slope_proxy: 0.012929
- RS vs GDXJ gap: 9.66% / slope_proxy: -0.001113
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

- 실행시간(UTC): **2026-12-16 22:40:24**
- 데이터 기준일(주가): **2026-12-16**

## Verdict
**⏸ No confirmed entry; watchlist only**

## Regime / 공통 게이트

- RiskGreen: **False**
- RealYieldHeadwind: **False**
- GoldUptrend(GC=F/GLD): **False**
- SilverUptrend(SI=F/SLV): **False**
- GoldMinerLeadership(GDX/GLD or GDXJ/GLD): **False**
- SilverMinerLeadership(SILJ/SLV): **True**
- GoldBreadthProxy >=45% above MA50: **False**
- SilverBreadthProxy >=45% above MA50: **False**

### Macro (FRED, if available)

- HY OAS: 3.91 / 4주 변화 0.48 bp-ish / 2026-12-15
- IG OAS: 1.03 / 4주 변화 0.11 bp-ish / 2026-12-15
- 10Y Real Yield: 2.77 / 4주 변화 -0.15 bp-ish / 2026-12-15
- VIX: 25.40 / 4주 변화 -0.06 / 2026-12-15
- NFCI: -0.43 / 4주 변화 0.10 / 2026-12-11

### Leadership ratios

- GDX/GLD: gap -1.03% / slope_proxy 3.13%
- GDXJ/GLD: gap -3.57% / slope_proxy 3.27%
- SILJ/SLV: gap 4.44% / slope_proxy 4.57%
- Gold breadth proxy: above50 15.38%, above200 23.08%, count 13
- Silver breadth proxy: above50 15.38%, above200 7.69%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.33 | RSI14: 69.68 | ATR14%: 4.51%
- MA20/50/200 gap: 2.96% / -5.49% / -9.24%
- 5D return: -6.03% | 20D drawdown: -6.03% | vol_ratio: 1.21
- RS vs GDXJ: gap 2.40% / slope_proxy 7.23%
- FundamentalScore: 88 | TechnicalScore: 55 | RegimeScore: 0 | OverallScore: **58.9**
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
- Thesis: San Albino 현금흐름 + Moss 램프업 + Mt. Hamilton/Eagle Mountain 성장 옵션.
- Watch: Moss AISC 하락, Mt. Hamilton 일정, 니카라과 리스크.
- Why not today: RiskGreen=FALSE, GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### JAG.TO (Jaguar Mining)
- Style: **저평가 FCF/램프업 후보** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 3.63 | RSI14: 49.66 | ATR14%: 5.57%
- MA20/50/200 gap: -3.41% / -25.87% / -41.99%
- 5D return: -11.03% | 20D drawdown: -11.46% | vol_ratio: 0.80
- RS vs GDXJ: gap -22.68% / slope_proxy -3.53%
- FundamentalScore: 82 | TechnicalScore: 15 | RegimeScore: 0 | OverallScore: **42.1**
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
- Why not today: RiskGreen=FALSE, GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### TSK.TO (Talisker Resources)
- Style: **BC 고품위 M&A 콜옵션** | Static rank: 3 | Risk: Medium | Max signal: WATCH
- close: 0.51 | RSI14: 31.25 | ATR14%: 8.61%
- MA20/50/200 gap: -12.11% / -31.20% / -57.70%
- 5D return: -17.74% | 20D drawdown: -20.31% | vol_ratio: 0.56
- RS vs GDXJ: gap -28.69% / slope_proxy -13.30%
- FundamentalScore: 70 | TechnicalScore: 15 | RegimeScore: 0 | OverallScore: **36.8**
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
- Why not today: RiskGreen=FALSE, GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### ORV.TO (Orvana Minerals)
- Style: **고위험 턴어라운드** | Static rank: 4 | Risk: High | Max signal: WATCH
- close: 1.08 | RSI14: 32.56 | ATR14%: 9.59%
- MA20/50/200 gap: -10.30% / -30.30% / -42.58%
- 5D return: -14.96% | 20D drawdown: -18.80% | vol_ratio: 0.38
- RS vs GDXJ: gap -27.86% / slope_proxy -20.53%
- FundamentalScore: 55 | TechnicalScore: 15 | RegimeScore: 0 | OverallScore: **30.0**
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
- Why not today: RiskGreen=FALSE, GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

---

## Silver miners

### AYA (Aya Gold & Silver)
- Style: **품질형 은광 코어** | Static rank: 1 | Risk: Medium | Max signal: ENTRY
- close: 21.94 | RSI14: 60.10 | ATR14%: 6.05%
- MA20/50/200 gap: 1.28% / -7.00% / 1.88%
- 5D return: -9.67% | 20D drawdown: -9.67% | vol_ratio: 0.84
- RS vs SILJ: gap 5.68% / slope_proxy 10.09%
- FundamentalScore: 86 | TechnicalScore: 85 | RegimeScore: 25 | OverallScore: **73.5**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **True**
  - rs_ok: **True**
  - pullback: **True**
  - breakout: **False**
  - not_extended: **True**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: Zgounder 생산/현금흐름, 5Moz+ 규모, 모로코 관할권. 프리미엄 밸류 주의.
- Watch: Zgounder cash cost, Boumadine PEA/FS, 밸류에이션 과열.
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE

### EXK (Endeavour Silver)
- Style: **밸류/베타 균형형 은광** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 7.79 | RSI14: 72.85 | ATR14%: 5.59%
- MA20/50/200 gap: 15.70% / 4.90% / -12.51%
- 5D return: 4.99% | 20D drawdown: 0.00% | vol_ratio: 4.24
- RS vs SILJ: gap 18.69% / slope_proxy 20.84%
- FundamentalScore: 82 | TechnicalScore: 40 | RegimeScore: 25 | OverallScore: **55.9**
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
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, Overextended=TRUE

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 7.29 | RSI14: 46.65 | ATR14%: 7.14%
- MA20/50/200 gap: -5.44% / -5.11% / -9.65%
- 5D return: -14.44% | 20D drawdown: -15.63% | vol_ratio: 0.88
- RS vs SILJ: gap 7.39% / slope_proxy 9.09%
- FundamentalScore: 74 | TechnicalScore: 40 | RegimeScore: 25 | OverallScore: **52.3**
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
- Thesis: 볼리비아/멕시코 생산 + 은/아연/납 복합 레버리지. 변동성 큼.
- Watch: Bolivar 회복, Zimapan 문제, Bolivia 사회/정치 리스크.
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### VZLA (Vizsla Silver)
- Style: **최고 명목 업사이드 / 보안 리스크** | Static rank: 7 | Risk: Very High | Max signal: WATCH
- close: 3.15 | RSI14: 60.74 | ATR14%: 5.67%
- MA20/50/200 gap: 3.70% / -0.22% / -8.93%
- 5D return: -3.08% | 20D drawdown: -5.12% | vol_ratio: 0.70
- RS vs SILJ: gap 12.50% / slope_proxy 7.56%
- FundamentalScore: 72 | TechnicalScore: 40 | RegimeScore: 25 | OverallScore: **51.4**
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
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 11.36 | RSI14: 50.96 | ATR14%: 5.01%
- MA20/50/200 gap: -5.60% / -16.49% / -32.13%
- 5D return: -14.46% | 20D drawdown: -14.46% | vol_ratio: 0.39
- RS vs SILJ: gap -6.46% / slope_proxy -0.95%
- FundamentalScore: 78 | TechnicalScore: 15 | RegimeScore: 25 | OverallScore: **45.4**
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
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### USAS (Americas Gold and Silver)
- Style: **고품위 북미/antimony 옵션** | Static rank: 5 | Risk: Medium-High | Max signal: ENTRY
- close: 1.82 | RSI14: 45.95 | ATR14%: 9.12%
- MA20/50/200 gap: -11.39% / -34.91% / -61.95%
- 5D return: -15.35% | 20D drawdown: -20.52% | vol_ratio: 0.88
- RS vs SILJ: gap -29.73% / slope_proxy -14.66%
- FundamentalScore: 68 | TechnicalScore: 15 | RegimeScore: 25 | OverallScore: **40.9**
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
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### HYMC (Hycroft Mining)
- Style: **네바다 대형 자원 옵션** | Static rank: 8 | Risk: Very High | Max signal: WATCH
- close: 16.91 | RSI14: 66.88 | ATR14%: 7.73%
- MA20/50/200 gap: 4.18% / 0.57% / -34.84%
- 5D return: -9.62% | 20D drawdown: -9.62% | vol_ratio: 0.73
- RS vs SILJ: gap 13.87% / slope_proxy 12.83%
- FundamentalScore: 42 | TechnicalScore: 40 | RegimeScore: 25 | OverallScore: **37.9**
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
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### ASM (Avino Silver & Gold)
- Style: **재무 안정형 소형 은광** | Static rank: 6 | Risk: Medium | Max signal: ENTRY
- close: 3.68 | RSI14: 49.69 | ATR14%: 6.02%
- MA20/50/200 gap: -5.02% / -16.96% / -39.21%
- 5D return: -12.80% | 20D drawdown: -12.80% | vol_ratio: 0.53
- RS vs SILJ: gap -7.00% / slope_proxy -2.99%
- FundamentalScore: 60 | TechnicalScore: 15 | RegimeScore: 25 | OverallScore: **37.2**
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
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

---

## Rule notes

- 이 보고서는 신규 매수/추가매수 후보를 거르는 체크리스트입니다. 기존 보유분 자동 매도 신호가 아닙니다.
- BPGDM은 직접 조회 대신 금광/은광 후보군의 MA50/MA200 breadth proxy로 대체했습니다.
- VZLA, TSK, ORV, HYMC처럼 허가/보안/공정/관할권 리스크가 큰 종목은 기술적 신호가 좋아도 WATCH_ONLY로 제한했습니다.
- 개별 회사의 실적/허가/보안 이벤트는 가격 데이터만으로 완전히 포착되지 않으므로 분기 실적과 보도자료 확인이 필요합니다.
