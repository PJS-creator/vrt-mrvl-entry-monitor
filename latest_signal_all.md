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

- 실행시간(UTC): **2026-12-14 10:16:46**
- 데이터 기준일(일봉): **2026-12-11**
- 데이터 기준일(주봉): **2026-12-07**
- VXN 기준일: **2026-12-10** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **E: 급락 진행/공포, QLD 대기**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 640.57
- Weekly RSI14: **41.95**
- 52W MA: 668.69 / gap: **-4.21%**
- 104W MA gap: **5.99%**
- 52W MA 13W slope: **3.25%**
- VXN: **34.14** / 5D change: 7.68

## Daily trigger: 실제 매수 타이밍

- QQQ close: 640.57
- Daily RSI14: **43.02**
- 20D gap: **-1.66%**
- 50D gap: **-6.99%**
- 200D gap: **-6.52%**
- MACD hist: 0.7649 / change: -0.2919
- ATR14%: **2.75%**
- 20D high drawdown: **-5.78%**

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

- 데이터 기준일(주가): **2026-12-11**
- 실행시간(UTC): **2026-12-14 10:11:41**

## MacroGreen
- **MacroGreen**: **False**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.76 / 4주 변화 56.0 bp
- IG OAS (BAMLC0A0CM): 0.97 / 4주 변화 8.0 bp
- 10Y Real Yield (DFII10): 2.8 / 4주 변화 -6.0 bp
- VIX (VIXCLS): 26.23
- NFCI: -0.422

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.467342
- MA60: 7.608406
- gap: -15.00%
- **VRT_ENTRY**: **False**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.348594
- MA60: 0.381366
- gap: -8.59%
- MA60_slope_proxy: -0.026731
- **MRVL_ENTRY**: **False**

## Verdict
⏸ No entry today

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-14**
- 실행시간(UTC): **2026-12-14 10:12:30**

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
- TERM_SPREAD_10Y_POLICY: 107.41 bp / 4주 변화 -17.73 bp
- CURVE_10s5s: 30.66 bp / 4주 변화 -1.92 bp

## NWG Price
- close: 585.2
- MA50: 611.676 / gap50: -4.33%
- MA200: 628.291 / gap200: -6.86%

## Relative Strength
- RS vs FTSE gap: -6.98% / slope_proxy: -0.003152
- RS vs Peers gap: 1.97% / slope_proxy: 0.008852

## Why not today?
- RiskGreen=FALSE
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-14 10:13:13**

## Commodity Regime

- WTI ref (CL=F): 78.20 / 5D -4.15%
- Brent ref (BZ=F): 84.21 / 5D -6.32%
- Brent Tier: **80-90**
- Brent-WTI spread: 6.01
- Gas ref (NG=F): 3.91 / 5D 12.48%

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

- close: 50.11
- MA20 / MA60 / MA200: 54.30 / 57.57 / 56.83
- gap20 / gap60: -7.71% / -12.96%
- 5D return: -7.68%
- 20D high/low: 58.45 / 50.11

### Relative Strength

- ratio: 0.851921
- ratio_MA60: 0.898688
- ratio_gap: -5.20%
- ratio_slope_proxy(20d): -0.022134

### Volume (if available)

- volume: 12972800.00
- volume_MA20: 9054560.00
- volume_ratio: 1.43

### Checks

- RISK_OK_STRICT: **False**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 15.56
- MA20 / MA60 / MA200: 16.20 / 19.87 / 18.60
- gap20 / gap60: -3.95% / -21.71%
- 5D return: -3.22%
- 20D high/low: 17.88 / 15.28

### Relative Strength

- ratio: 0.514550
- ratio_MA60: 0.560132
- ratio_gap: -8.14%
- ratio_slope_proxy(20d): -0.000118

### Volume (if available)

- volume: 29786800.00
- volume_MA20: 21620385.00
- volume_ratio: 1.38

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

- close: 4.47
- MA20 / MA60 / MA200: 4.94 / 5.43 / 5.81
- gap20 / gap60: -9.46% / -17.61%
- 5D return: -7.64%
- 20D high/low: 5.54 / 4.47

### Relative Strength

- ratio: 0.013500
- ratio_MA60: 0.014446
- ratio_gap: -6.55%
- ratio_slope_proxy(20d): 0.000025

### Volume (if available)

- volume: 57988200.00
- volume_MA20: 67584070.00
- volume_ratio: 0.86

### Checks

- RISK_OK_STRICT: **False**
- OIL_TREND_UP: **False**
- OIH_TREND_UP: **False**
- RIG_BREAKOUT: **False**
- RIG_VOLUME_CONFIRM: **False**
- RIG_RELATIVE_OK: **True**

## VG

- **ENTRY**: **False**

### Trend

- close: 10.65
- MA20 / MA60 / MA200: 12.07 / 12.74 / 13.07
- gap20 / gap60: -11.77% / -16.38%
- 5D return: -12.99%
- 20D high/low: 13.14 / 10.65

### Relative Strength

- ratio: 0.034443
- ratio_MA60: 0.043584
- ratio_gap: -20.97%
- ratio_slope_proxy(20d): -0.004491

### Volume (if available)

- volume: 21202900.00
- volume_MA20: 10455025.00
- volume_ratio: 2.03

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

- 데이터 기준일(주가): **2026-12-14**
- 실행시간(UTC): **2026-12-14 10:14:53**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 56.0 bp / latest 3.76
- IG OAS 4주 변화: 8.0 bp / latest 0.97
- 10Y Real Yield 4주 변화: -6.0 bp / latest 2.8
- VIX: 26.23
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 6.44% / slope_proxy: 0.003471
- GDXJ/GLD gap: -1.99% / slope_proxy: -0.012798

## VZLA (Vizsla Silver)
- close: 3.12 | RSI14: 49.615348 | ATR14%: 6.71%
- MA20 gap: 3.21% | MA50 gap: -2.03% | MA200 gap: -10.26%
- vol_ratio(Volume/Vol20): 0.695546 | gap_open: 0.00%
- RS vs SILJ gap: 7.23% / slope_proxy: 0.004644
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
- close: 7.52 | RSI14: 46.234399 | ATR14%: 7.91%
- MA20 gap: -1.73% | MA50 gap: -3.35% | MA200 gap: -7.60%
- vol_ratio(Volume/Vol20): 0.562341 | gap_open: 1.69%
- SilverMarginGate: SI=42.935001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 6.80% / slope_proxy: 0.017079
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
- close: 17.5 | RSI14: 53.117547 | ATR14%: 8.29%
- MA20 gap: 9.61% | MA50 gap: 3.53% | MA200 gap: -33.87%
- vol_ratio(Volume/Vol20): 1.348297 | gap_open: 2.84%
- RS vs SILJ gap: 13.92% / slope_proxy: 0.000248
- RS vs GDXJ gap: 9.57% / slope_proxy: -0.003896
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

- 실행시간(UTC): **2026-12-14 10:16:37**
- 데이터 기준일(주가): **2026-12-11**

## Verdict
**⏸ No confirmed entry; watchlist only**

## Regime / 공통 게이트

- RiskGreen: **False**
- RealYieldHeadwind: **False**
- GoldUptrend(GC=F/GLD): **False**
- SilverUptrend(SI=F/SLV): **False**
- GoldMinerLeadership(GDX/GLD or GDXJ/GLD): **True**
- SilverMinerLeadership(SILJ/SLV): **True**
- GoldBreadthProxy >=45% above MA50: **False**
- SilverBreadthProxy >=45% above MA50: **False**

### Macro (FRED, if available)

- HY OAS: 3.76 / 4주 변화 0.56 bp-ish / 2026-12-10
- IG OAS: 0.97 / 4주 변화 0.08 bp-ish / 2026-12-10
- 10Y Real Yield: 2.80 / 4주 변화 0.02 bp-ish / 2026-12-10
- VIX: 26.23 / 4주 변화 7.53 / 2026-12-10
- NFCI: -0.42 / 4주 변화 0.10 / 2026-12-04

### Leadership ratios

- GDX/GLD: gap 0.96% / slope_proxy 0.75%
- GDXJ/GLD: gap -1.99% / slope_proxy 0.17%
- SILJ/SLV: gap 6.44% / slope_proxy 4.88%
- Gold breadth proxy: above50 23.08%, above200 23.08%, count 13
- Silver breadth proxy: above50 7.69%, above200 7.69%, count 13

---

## Gold miners

### JAG.TO (Jaguar Mining)
- Style: **저평가 FCF/램프업 후보** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 3.75 | RSI14: 57.92 | ATR14%: 6.08%
- MA20/50/200 gap: -1.22% / -26.40% / -40.84%
- 5D return: -8.09% | 20D drawdown: -8.54% | vol_ratio: 0.37
- RS vs GDXJ: gap -24.94% / slope_proxy -14.56%
- FundamentalScore: 82 | TechnicalScore: 15 | RegimeScore: 25 | OverallScore: **47.1**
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
- Why not today: RiskGreen=FALSE, GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.42 | RSI14: 77.02 | ATR14%: 5.08%
- MA20/50/200 gap: 4.79% / -5.63% / -8.28%
- 5D return: -1.33% | 20D drawdown: -4.87% | vol_ratio: 0.67
- RS vs GDXJ: gap -0.61% / slope_proxy 4.40%
- FundamentalScore: 88 | TechnicalScore: 0 | RegimeScore: 25 | OverallScore: **44.6**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **False**
  - rs_ok: **False**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **False**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: San Albino 현금흐름 + Moss 램프업 + Mt. Hamilton/Eagle Mountain 성장 옵션.
- Watch: Moss AISC 하락, Mt. Hamilton 일정, 니카라과 리스크.
- Why not today: RiskGreen=FALSE, GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, Overextended=TRUE

### TSK.TO (Talisker Resources)
- Style: **BC 고품위 M&A 콜옵션** | Static rank: 3 | Risk: Medium | Max signal: WATCH
- close: 0.54 | RSI14: 42.86 | ATR14%: 10.05%
- MA20/50/200 gap: -9.40% / -29.85% / -55.91%
- 5D return: -12.90% | 20D drawdown: -21.74% | vol_ratio: 0.74
- RS vs GDXJ: gap -30.23% / slope_proxy -26.02%
- FundamentalScore: 70 | TechnicalScore: 15 | RegimeScore: 25 | OverallScore: **41.8**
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
- Why not today: RiskGreen=FALSE, GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### ORV.TO (Orvana Minerals)
- Style: **고위험 턴어라운드** | Static rank: 4 | Risk: High | Max signal: WATCH
- close: 1.10 | RSI14: 36.23 | ATR14%: 10.65%
- MA20/50/200 gap: -12.28% / -31.93% / -42.01%
- 5D return: -13.39% | 20D drawdown: -25.17% | vol_ratio: 0.90
- RS vs GDXJ: gap -31.43% / slope_proxy -25.63%
- FundamentalScore: 55 | TechnicalScore: 15 | RegimeScore: 25 | OverallScore: **35.0**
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
- Why not today: RiskGreen=FALSE, GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

---

## Silver miners

### AYA (Aya Gold & Silver)
- Style: **품질형 은광 코어** | Static rank: 1 | Risk: Medium | Max signal: ENTRY
- close: 22.55 | RSI14: 72.50 | ATR14%: 6.59%
- MA20/50/200 gap: 4.24% / -5.64% / 4.81%
- 5D return: -2.97% | 20D drawdown: -7.16% | vol_ratio: 0.80
- RS vs SILJ: gap 4.60% / slope_proxy 5.47%
- FundamentalScore: 86 | TechnicalScore: 40 | RegimeScore: 25 | OverallScore: **57.7**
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
- Thesis: Zgounder 생산/현금흐름, 5Moz+ 규모, 모로코 관할권. 프리미엄 밸류 주의.
- Watch: Zgounder cash cost, Boumadine PEA/FS, 밸류에이션 과열.
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 7.52 | RSI14: 65.81 | ATR14%: 8.51%
- MA20/50/200 gap: -1.73% / -3.35% / -7.60%
- 5D return: -10.79% | 20D drawdown: -12.96% | vol_ratio: 0.56
- RS vs SILJ: gap 6.80% / slope_proxy 17.82%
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
- close: 3.12 | RSI14: 71.17 | ATR14%: 6.72%
- MA20/50/200 gap: 3.21% / -2.03% / -10.26%
- 5D return: -6.02% | 20D drawdown: -6.02% | vol_ratio: 0.70
- RS vs SILJ: gap 7.23% / slope_proxy 8.75%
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
- close: 12.14 | RSI14: 67.16 | ATR14%: 5.54%
- MA20/50/200 gap: -0.40% / -12.89% / -28.25%
- 5D return: -6.62% | 20D drawdown: -8.58% | vol_ratio: 1.11
- RS vs SILJ: gap -4.72% / slope_proxy -0.83%
- FundamentalScore: 78 | TechnicalScore: 30 | RegimeScore: 25 | OverallScore: **50.6**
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

### EXK (Endeavour Silver)
- Style: **밸류/베타 균형형 은광** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 6.84 | RSI14: 66.96 | ATR14%: 6.46%
- MA20/50/200 gap: 0.97% / -9.05% / -23.94%
- 5D return: -3.53% | 20D drawdown: -10.70% | vol_ratio: 0.79
- RS vs SILJ: gap -0.14% / slope_proxy -4.45%
- FundamentalScore: 82 | TechnicalScore: 15 | RegimeScore: 25 | OverallScore: **47.1**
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
- Thesis: 8Moz+ 생산 가이던스, Terronera/Kolpa 성장, Pitarrilla 장기 옵션.
- Watch: Terronera 램프업, AISC, 멕시코/페루 운영 리스크.
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### USAS (Americas Gold and Silver)
- Style: **고품위 북미/antimony 옵션** | Static rank: 5 | Risk: Medium-High | Max signal: ENTRY
- close: 1.91 | RSI14: 49.57 | ATR14%: 9.69%
- MA20/50/200 gap: -10.69% / -35.37% / -61.02%
- 5D return: -16.59% | 20D drawdown: -23.60% | vol_ratio: 0.32
- RS vs SILJ: gap -31.62% / slope_proxy -18.24%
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
- close: 17.50 | RSI14: 75.18 | ATR14%: 8.21%
- MA20/50/200 gap: 9.61% / 3.53% / -33.87%
- 5D return: -1.63% | 20D drawdown: -6.47% | vol_ratio: 1.35
- RS vs SILJ: gap 13.92% / slope_proxy 17.78%
- FundamentalScore: 42 | TechnicalScore: 40 | RegimeScore: 25 | OverallScore: **37.9**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **False**
  - trend_ok: **False**
  - rs_ok: **True**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **False**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: 생산주가 아니라 PEA/공정 선택 전 개발 옵션.
- Watch: PEA, 공정 선택, capex, 회수율.
- Why not today: RiskGreen=FALSE, SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, Overextended=TRUE, StaticRiskPolicy=WATCH_ONLY

### ASM (Avino Silver & Gold)
- Style: **재무 안정형 소형 은광** | Static rank: 6 | Risk: Medium | Max signal: ENTRY
- close: 3.83 | RSI14: 59.70 | ATR14%: 6.99%
- MA20/50/200 gap: -2.85% / -15.72% / -37.58%
- 5D return: -8.15% | 20D drawdown: -10.72% | vol_ratio: 0.66
- RS vs SILJ: gap -8.03% / slope_proxy -4.46%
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
