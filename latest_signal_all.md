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

- 실행시간(UTC): **2026-12-22 22:37:04**
- 데이터 기준일(일봉): **2026-12-22**
- 데이터 기준일(주봉): **2026-12-21**
- VXN 기준일: **2026-12-21** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,500,000원** (75%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **500,000원** (25%)

## Weekly gate: 큰 환경

- QQQ close: 669.19
- Weekly RSI14: **47.96**
- 52W MA: 669.68 / gap: **-0.07%**
- 104W MA gap: **10.37%**
- 52W MA 13W slope: **2.74%**
- VXN: **22.70** / 5D change: -9.02

## Daily trigger: 실제 매수 타이밍

- QQQ close: 669.19
- Daily RSI14: **53.36**
- 20D gap: **2.68%**
- 50D gap: **-0.71%**
- 200D gap: **-2.43%**
- MACD hist: 5.5079 / change: 0.0098
- ATR14%: **2.53%**
- 20D high drawdown: **-1.30%**

## Checks

- weekly_good: **True**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **False**
- daily_a: **False**
- daily_b: **False**
- daily_overheated: **False**
- rebound_after_panic: **True**

## Why

- 주봉과 일봉 조건이 과열/공포를 크게 보이지 않음

## Rule note

- 이 알림은 월 신규 적립금 배분 판단용입니다. 기존 보유분을 자동 매도하라는 뜻이 아닙니다.
- QLD 및 국내 레버리지 ETF는 일간 2배 구조라 장기 누적성과가 단순 2배와 다를 수 있습니다.
- 한국 상장 레버리지 ETF는 한국장/미국장 시차 때문에 장중 괴리가 생길 수 있으므로 시장가보다 지정가가 안전합니다.

---

## Core report

# Daily Signal Monitor

- 데이터 기준일(주가): **2026-12-22**
- 실행시간(UTC): **2026-12-22 22:35:41**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.57 / 4주 변화 -6.0 bp
- IG OAS (BAMLC0A0CM): 0.96 / 4주 변화 -1.0 bp
- 10Y Real Yield (DFII10): 2.87 / 4주 변화 8.0 bp
- VIX (VIXCLS): 17.0
- NFCI: -0.433

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.466548
- MA60: 7.391079
- gap: -12.51%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.363929
- MA60: 0.37517
- gap: -3.00%
- MA60_slope_proxy: -0.021174
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-22**
- 실행시간(UTC): **2026-12-22 22:35:52**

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
- close: 589.8
- MA50: 602.152 / gap50: -2.05%
- MA200: 627.9819 / gap200: -6.08%

## Relative Strength
- RS vs FTSE gap: -4.50% / slope_proxy: -0.003469
- RS vs Peers gap: 4.06% / slope_proxy: 0.010453

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-22 22:36:08**

## Commodity Regime

- WTI ref (CL=F): 84.52 / 5D 11.09%
- Brent ref (BZ=F): 91.52 / 5D 10.04%
- Brent Tier: **>=90**
- Brent-WTI spread: 7.00
- Gas ref (NG=F): 3.54 / 5D -8.13%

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

- close: 52.37
- MA20 / MA60 / MA200: 52.46 / 56.73 / 56.72
- gap20 / gap60: -0.17% / -7.68%
- 5D return: 9.45%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.852238
- ratio_MA60: 0.896344
- ratio_gap: -4.92%
- ratio_slope_proxy(20d): -0.023382

### Volume (if available)

- volume: 8828604.00
- volume_MA20: 8815885.20
- volume_ratio: 1.00

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.58
- MA20 / MA60 / MA200: 15.99 / 19.36 / 18.60
- gap20 / gap60: 3.70% / -14.36%
- 5D return: 9.29%
- 20D high/low: 16.58 / 15.14

### Relative Strength

- ratio: 0.553774
- ratio_MA60: 0.576334
- ratio_gap: -3.91%
- ratio_slope_proxy(20d): -0.007570

### Volume (if available)

- volume: 14653167.00
- volume_MA20: 20715543.35
- volume_ratio: 0.71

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

- close: 4.87
- MA20 / MA60 / MA200: 4.81 / 5.33 / 5.75
- gap20 / gap60: 1.27% / -8.62%
- 5D return: 11.70%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.014067
- ratio_MA60: 0.014719
- ratio_gap: -4.43%
- ratio_slope_proxy(20d): -0.000002

### Volume (if available)

- volume: 40493802.00
- volume_MA20: 73899370.10
- volume_ratio: 0.55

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

- close: 11.56
- MA20 / MA60 / MA200: 11.52 / 12.41 / 13.00
- gap20 / gap60: 0.39% / -6.86%
- 5D return: 13.89%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.037118
- ratio_MA60: 0.041841
- ratio_gap: -11.29%
- ratio_slope_proxy(20d): -0.004909

### Volume (if available)

- volume: 17315128.00
- volume_MA20: 13277306.40
- volume_ratio: 1.30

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

- 데이터 기준일(주가): **2026-12-22**
- 실행시간(UTC): **2026-12-22 22:36:30**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -6.0 bp / latest 3.57
- IG OAS 4주 변화: -1.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 8.0 bp / latest 2.87
- VIX: 17.0
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 8.50% / slope_proxy: 0.010027
- GDXJ/GLD gap: 0.09% / slope_proxy: -0.010715

## VZLA (Vizsla Silver)
- close: 3.22 | RSI14: 52.680811 | ATR14%: 5.85%
- MA20 gap: 2.65% | MA50 gap: 2.64% | MA200 gap: -6.46%
- vol_ratio(Volume/Vol20): 0.652368 | gap_open: 1.53%
- RS vs SILJ gap: 11.54% / slope_proxy: 0.004808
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
- close: 8.17 | RSI14: 54.065065 | ATR14%: 7.02%
- MA20 gap: 1.81% | MA50 gap: 6.96% | MA200 gap: 1.74%
- vol_ratio(Volume/Vol20): 0.783397 | gap_open: 2.18%
- SilverMarginGate: SI=41.759998 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 15.99% / slope_proxy: 0.021178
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
- close: 16.139999 | RSI14: 45.714649 | ATR14%: 7.97%
- MA20 gap: -4.08% | MA50 gap: -3.21% | MA200 gap: -36.57%
- vol_ratio(Volume/Vol20): 0.703527 | gap_open: 2.58%
- RS vs SILJ gap: 5.62% / slope_proxy: 0.022827
- RS vs GDXJ gap: 2.97% / slope_proxy: 0.001234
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

- 실행시간(UTC): **2026-12-22 22:37:01**
- 데이터 기준일(주가): **2026-12-22**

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

- HY OAS: 3.57 / 4주 변화 -0.06 bp-ish / 2026-12-21
- IG OAS: 0.96 / 4주 변화 -0.01 bp-ish / 2026-12-21
- 10Y Real Yield: 2.87 / 4주 변화 0.10 bp-ish / 2026-12-21
- VIX: 17.00 / 4주 변화 -9.62 / 2026-12-21
- NFCI: -0.43 / 4주 변화 0.10 / 2026-12-11

### Leadership ratios

- GDX/GLD: gap 1.12% / slope_proxy 5.19%
- GDXJ/GLD: gap 0.05% / slope_proxy 8.69%
- SILJ/SLV: gap 8.50% / slope_proxy 8.20%
- Gold breadth proxy: above50 23.08%, above200 23.08%, count 13
- Silver breadth proxy: above50 23.08%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.63 | RSI14: 61.36 | ATR14%: 4.33%
- MA20/50/200 gap: 3.70% / -0.05% / -5.50%
- 5D return: 3.67% | 20D drawdown: -2.18% | vol_ratio: 0.82
- RS vs GDXJ: gap 5.23% / slope_proxy 3.74%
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
- close: 3.71 | RSI14: 39.16 | ATR14%: 5.18%
- MA20/50/200 gap: -3.20% / -20.29% / -39.83%
- 5D return: 1.09% | 20D drawdown: -9.51% | vol_ratio: 1.04
- RS vs GDXJ: gap -19.69% / slope_proxy 3.68%
- FundamentalScore: 82 | TechnicalScore: 30 | RegimeScore: 55 | OverallScore: **58.4**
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
- close: 0.56 | RSI14: 46.67 | ATR14%: 7.40%
- MA20/50/200 gap: -2.65% / -20.85% / -52.65%
- 5D return: 4.67% | 20D drawdown: -12.50% | vol_ratio: 0.48
- RS vs GDXJ: gap -19.63% / slope_proxy -7.52%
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
- close: 1.08 | RSI14: 33.33 | ATR14%: 10.05%
- MA20/50/200 gap: -8.75% / -26.40% / -42.08%
- 5D return: 0.00% | 20D drawdown: -18.80% | vol_ratio: 0.88
- RS vs GDXJ: gap -26.02% / slope_proxy -19.60%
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
- close: 22.02 | RSI14: 46.01 | ATR14%: 5.37%
- MA20/50/200 gap: -1.43% / -5.26% / 1.86%
- 5D return: -1.52% | 20D drawdown: -9.35% | vol_ratio: 0.39
- RS vs SILJ: gap 3.12% / slope_proxy 6.63%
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
- close: 8.17 | RSI14: 45.92 | ATR14%: 6.55%
- MA20/50/200 gap: 1.81% / 6.96% / 1.74%
- 5D return: 12.23% | 20D drawdown: -5.44% | vol_ratio: 0.78
- RS vs SILJ: gap 15.99% / slope_proxy 8.52%
- FundamentalScore: 74 | TechnicalScore: 85 | RegimeScore: 55 | OverallScore: **74.0**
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
- Thesis: 볼리비아/멕시코 생산 + 은/아연/납 복합 레버리지. 변동성 큼.
- Watch: Bolivar 회복, Zimapan 문제, Bolivia 사회/정치 리스크.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE

### VZLA (Vizsla Silver)
- Style: **최고 명목 업사이드 / 보안 리스크** | Static rank: 7 | Risk: Very High | Max signal: WATCH
- close: 3.22 | RSI14: 50.83 | ATR14%: 5.51%
- MA20/50/200 gap: 2.65% / 2.64% / -6.46%
- 5D return: 3.87% | 20D drawdown: -3.01% | vol_ratio: 0.65
- RS vs SILJ: gap 11.54% / slope_proxy 8.91%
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
- close: 8.37 | RSI14: 67.97 | ATR14%: 5.62%
- MA20/50/200 gap: 16.10% / 12.74% / -5.34%
- 5D return: 24.93% | 20D drawdown: -4.56% | vol_ratio: 0.72
- RS vs SILJ: gap 22.58% / slope_proxy 31.76%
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
- close: 11.44 | RSI14: 33.72 | ATR14%: 4.47%
- MA20/50/200 gap: -5.59% / -13.25% / -30.87%
- 5D return: -2.05% | 20D drawdown: -13.86% | vol_ratio: 0.73
- RS vs SILJ: gap -7.14% / slope_proxy -4.51%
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
- close: 2.04 | RSI14: 40.40 | ATR14%: 7.70%
- MA20/50/200 gap: -0.61% / -22.12% / -56.14%
- 5D return: 15.25% | 20D drawdown: -10.92% | vol_ratio: 0.71
- RS vs SILJ: gap -20.15% / slope_proxy -2.31%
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
- close: 16.14 | RSI14: 44.82 | ATR14%: 7.38%
- MA20/50/200 gap: -4.08% / -3.21% / -36.57%
- 5D return: -9.48% | 20D drawdown: -13.74% | vol_ratio: 0.70
- RS vs SILJ: gap 5.62% / slope_proxy 14.11%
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
- close: 3.82 | RSI14: 43.14 | ATR14%: 5.83%
- MA20/50/200 gap: -2.68% / -11.36% / -36.02%
- 5D return: 2.96% | 20D drawdown: -9.48% | vol_ratio: 0.56
- RS vs SILJ: gap -4.99% / slope_proxy 0.16%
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
