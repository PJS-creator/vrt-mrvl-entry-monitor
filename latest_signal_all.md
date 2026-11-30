# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **🟡 QLD/TIGER 레버리지 소액만 허용**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **⏸ No confirmed entry; watchlist only**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-11-30 15:01:25**
- 데이터 기준일(일봉): **2026-11-30**
- 데이터 기준일(주봉): **2026-11-30**
- VXN 기준일: **2026-11-27** / source: `FRED: VXNCLS`

## Verdict

**🟡 QLD/TIGER 레버리지 소액만 허용**
- Regime: **D: 급락 후 반등 확인, QLD 소액만**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,200,000원** (60%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **200,000원** (10%)
- 대기자금: **600,000원** (30%)

## Weekly gate: 큰 환경

- QQQ close: 655.85
- Weekly RSI14: **44.42**
- 52W MA: 668.15 / gap: **-1.84%**
- 104W MA gap: **8.72%**
- 52W MA 13W slope: **3.57%**
- VXN: **33.34** / 5D change: -3.14

## Daily trigger: 실제 매수 타이밍

- QQQ close: 655.85
- Daily RSI14: **45.50**
- 20D gap: **-0.90%**
- 50D gap: **-6.89%**
- 200D gap: **-3.98%**
- MACD hist: 0.5805 / change: 1.5106
- ATR14%: **3.09%**
- 20D high drawdown: **-5.22%**

## Checks

- weekly_good: **False**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **True**
- daily_a: **False**
- daily_b: **False**
- daily_overheated: **False**
- rebound_after_panic: **True**

## Why

- VXN이 24 초과라 레버리지 비중 확대에는 불리

## Rule note

- 이 알림은 월 신규 적립금 배분 판단용입니다. 기존 보유분을 자동 매도하라는 뜻이 아닙니다.
- QLD 및 국내 레버리지 ETF는 일간 2배 구조라 장기 누적성과가 단순 2배와 다를 수 있습니다.
- 한국 상장 레버리지 ETF는 한국장/미국장 시차 때문에 장중 괴리가 생길 수 있으므로 시장가보다 지정가가 안전합니다.

---

## Core report

# Daily Signal Monitor

- 데이터 기준일(주가): **2026-11-30**
- 실행시간(UTC): **2026-11-30 15:00:55**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.77 / 4주 변화 51.0 bp
- IG OAS (BAMLC0A0CM): 0.99 / 4주 변화 10.0 bp
- 10Y Real Yield (DFII10): 2.73 / 4주 변화 6.0 bp
- VIX (VIXCLS): 23.81
- NFCI: -0.444

## VRT 신규진입 룰
- ratio (VRT/SRVR): 7.110943
- MA60: 7.834094
- gap: -9.23%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.322007
- MA60: 0.390978
- gap: -17.64%
- MA60_slope_proxy: -0.02626
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-11-30**
- 실행시간(UTC): **2026-11-30 15:00:58**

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
- TERM_SPREAD_10Y_POLICY: 112.42 bp / 4주 변화 -38.47 bp
- CURVE_10s5s: 32.89 bp / 4주 변화 -2.38 bp

## NWG Price
- close: 596.8
- MA50: 629.848 / gap50: -5.25%
- MA200: 629.5897 / gap200: -5.21%

## Relative Strength
- RS vs FTSE gap: -7.36% / slope_proxy: -0.00294
- RS vs Peers gap: 1.66% / slope_proxy: 0.003292

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-11-30 15:01:06**

## Commodity Regime

- WTI ref (CL=F): 83.95 / 5D -0.04%
- Brent ref (BZ=F): 88.94 / 5D -3.92%
- Brent Tier: **80-90**
- Brent-WTI spread: 4.99
- Gas ref (NG=F): 3.41 / 5D 0.09%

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

- close: 55.15
- MA20 / MA60 / MA200: 56.15 / 58.86 / 56.89
- gap20 / gap60: -1.79% / -6.32%
- 5D return: 2.31%
- 20D high/low: 60.72 / 52.70

### Relative Strength

- ratio: 0.883168
- ratio_MA60: 0.914522
- ratio_gap: -3.43%
- ratio_slope_proxy(20d): -0.018319

### Volume (if available)

- volume: 750532.00
- volume_MA20: 10821001.60
- volume_ratio: 0.07

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.83
- MA20 / MA60 / MA200: 17.75 / 21.05 / 19.02
- gap20 / gap60: -5.16% / -20.03%
- 5D return: 5.15%
- 20D high/low: 21.16 / 15.67

### Relative Strength

- ratio: 0.505176
- ratio_MA60: 0.577762
- ratio_gap: -12.56%
- ratio_slope_proxy(20d): 0.015367

### Volume (if available)

- volume: 2664625.00
- volume_MA20: 22377586.25
- volume_ratio: 0.12

### Checks

- RISK_OK_SOFT: **True**
- BRENT_TREND_UP: **False**
- BRAZIL_RISK_OK: **False**
- PBR_TREND_OK: **False**
- PBR_PULLBACK_OK: **False**
- PBR_RELATIVE_OK: **True**

## RIG

- **ENTRY**: **False**

### Trend

- close: 5.21
- MA20 / MA60 / MA200: 5.20 / 5.56 / 5.88
- gap20 / gap60: 0.11% / -6.22%
- 5D return: 12.28%
- 20D high/low: 6.23 / 4.64

### Relative Strength

- ratio: 0.014419
- ratio_MA60: 0.014473
- ratio_gap: -0.37%
- ratio_slope_proxy(20d): 0.000198

### Volume (if available)

- volume: 7321522.00
- volume_MA20: 42810421.10
- volume_ratio: 0.17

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

- close: 11.99
- MA20 / MA60 / MA200: 12.22 / 13.20 / 12.95
- gap20 / gap60: -1.85% / -9.10%
- 5D return: 0.38%
- 20D high/low: 13.26 / 11.52

### Relative Strength

- ratio: 0.039262
- ratio_MA60: 0.046207
- ratio_gap: -15.03%
- ratio_slope_proxy(20d): -0.003340

### Volume (if available)

- volume: 662856.00
- volume_MA20: 12545872.80
- volume_ratio: 0.05

### Checks

- RISK_OK_STRICT: **True**
- LNG_PEER_TREND_UP: **True**
- VG_TREND_UP: **False**
- VG_RELATIVE_TURN_UP: **False**
- VG_NOT_EXTENDED: **True**

## Verdict

⏸ No entry today


---

## Silver report

# Silver Miners Daily Entry Monitor (VZLA / SCZM / HYMC)

- 데이터 기준일(주가): **2026-11-30**
- 실행시간(UTC): **2026-11-30 15:01:11**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 51.0 bp / latest 3.77
- IG OAS 4주 변화: 10.0 bp / latest 0.99
- 10Y Real Yield 4주 변화: 6.0 bp / latest 2.73
- VIX: 23.81
- NFCI: -0.444

### Leadership ratios
- SILJ/SLV gap: 8.65% / slope_proxy: 0.000966
- GDXJ/GLD gap: -3.05% / slope_proxy: -0.010777

## VZLA (Vizsla Silver)
- close: 3.015 | RSI14: 48.436495 | ATR14%: 7.46%
- MA20 gap: -0.57% | MA50 gap: -9.12% | MA200 gap: -14.03%
- vol_ratio(Volume/Vol20): 0.064433 | gap_open: 2.58%
- RS vs SILJ gap: 5.08% / slope_proxy: 0.003555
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
- close: 8.33 | RSI14: 58.297753 | ATR14%: 7.61%
- MA20 gap: 15.31% | MA50 gap: 5.30% | MA200 gap: 0.87%
- vol_ratio(Volume/Vol20): 0.272307 | gap_open: 3.34%
- SilverMarginGate: SI=43.165001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 21.65% / slope_proxy: 0.008576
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
- close: 15.6 | RSI14: 48.08307 | ATR14%: 9.92%
- MA20 gap: -2.84% | MA50 gap: -10.26% | MA200 gap: -43.41%
- vol_ratio(Volume/Vol20): 0.165428 | gap_open: 4.06%
- RS vs SILJ gap: 3.23% / slope_proxy: -0.036419
- RS vs GDXJ gap: -0.09% / slope_proxy: -0.013044
- Checks:
  - trend_ok: **False**
  - rs_ok: **False**
  - risk_ok: **True**
  - triggers: breakout=False, retest=False
- **ENTRY_CANDIDATE**: **False**
- **ENTRY_CONFIRMED**: **False**

### Why not today?
- MetalsUptrend(SI&GC)=FALSE
- Trend(MA200/MA50)=FALSE
- RelativeStrength(vs GDXJ/SILJ)=FALSE
- Trigger(Breakout/Retest)=FALSE


---

## Precious miners report

# Precious Miners Daily Entry Monitor (Gold / Silver)

- 실행시간(UTC): **2026-11-30 15:01:22**
- 데이터 기준일(주가): **2026-11-30**

## Verdict
**⏸ No confirmed entry; watchlist only**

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

- HY OAS: 3.77 / 4주 변화 0.51 bp-ish / 2026-11-26
- IG OAS: 0.99 / 4주 변화 0.10 bp-ish / 2026-11-26
- 10Y Real Yield: 2.73 / 4주 변화 0.09 bp-ish / 2026-11-25
- VIX: 23.81 / 4주 변화 4.39 / 2026-11-27
- NFCI: -0.44 / 4주 변화 0.07 / 2026-11-20

### Leadership ratios

- GDX/GLD: gap 1.72% / slope_proxy 6.94%
- GDXJ/GLD: gap -3.05% / slope_proxy 4.22%
- SILJ/SLV: gap 8.73% / slope_proxy 10.33%
- Gold breadth proxy: above50 7.69%, above200 15.38%, count 13
- Silver breadth proxy: above50 7.69%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 6.97 | RSI14: 30.97 | ATR14%: 6.10%
- MA20/50/200 gap: -3.44% / -15.75% / -13.76%
- 5D return: 14.72% | 20D drawdown: -16.96% | vol_ratio: 0.07
- RS vs GDXJ: gap -6.04% / slope_proxy -3.47%
- FundamentalScore: 88 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **55.9**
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
- Thesis: San Albino 현금흐름 + Moss 램프업 + Mt. Hamilton/Eagle Mountain 성장 옵션.
- Watch: Moss AISC 하락, Mt. Hamilton 일정, 니카라과 리스크.
- Why not today: GoldUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### JAG.TO (Jaguar Mining)
- Style: **저평가 FCF/램프업 후보** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 3.94 | RSI14: 27.64 | ATR14%: 9.43%
- MA20/50/200 gap: -10.50% / -31.14% / -39.83%
- 5D return: 13.87% | 20D drawdown: -33.11% | vol_ratio: 0.17
- RS vs GDXJ: gap -24.77% / slope_proxy -22.21%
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
- close: 0.62 | RSI14: 26.67 | ATR14%: 10.37%
- MA20/50/200 gap: -11.17% / -29.85% / -52.01%
- 5D return: 3.33% | 20D drawdown: -31.11% | vol_ratio: 0.23
- RS vs GDXJ: gap -26.59% / slope_proxy -17.61%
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
- close: 1.24 | RSI14: 26.47 | ATR14%: 11.23%
- MA20/50/200 gap: -14.66% / -32.75% / -35.53%
- 5D return: -3.88% | 20D drawdown: -31.11% | vol_ratio: 0.32
- RS vs GDXJ: gap -26.94% / slope_proxy -18.65%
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

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 8.33 | RSI14: 51.94 | ATR14%: 8.00%
- MA20/50/200 gap: 15.31% / 5.30% / 0.87%
- 5D return: 35.23% | 20D drawdown: -0.60% | vol_ratio: 0.27
- RS vs SILJ: gap 21.54% / slope_proxy 27.11%
- FundamentalScore: 74 | TechnicalScore: 50 | RegimeScore: 55 | OverallScore: **61.8**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **True**
  - trend_ok: **True**
  - rs_ok: **True**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **False**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: 볼리비아/멕시코 생산 + 은/아연/납 복합 레버리지. 변동성 큼.
- Watch: Bolivar 회복, Zimapan 문제, Bolivia 사회/정치 리스크.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, Trigger(Pullback/Breakout)=FALSE, Overextended=TRUE

### VZLA (Vizsla Silver)
- Style: **최고 명목 업사이드 / 보안 리스크** | Static rank: 7 | Risk: Very High | Max signal: WATCH
- close: 3.02 | RSI14: 38.02 | ATR14%: 7.57%
- MA20/50/200 gap: -0.57% / -9.12% / -14.03%
- 5D return: 24.07% | 20D drawdown: -13.86% | vol_ratio: 0.06
- RS vs SILJ: gap 4.98% / slope_proxy 4.84%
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

### AYA (Aya Gold & Silver)
- Style: **품질형 은광 코어** | Static rank: 1 | Risk: Medium | Max signal: ENTRY
- close: 22.08 | RSI14: 35.54 | ATR14%: 7.60%
- MA20/50/200 gap: -1.03% / -10.85% / 3.65%
- 5D return: 27.01% | 20D drawdown: -17.54% | vol_ratio: 0.19
- RS vs SILJ: gap 3.80% / slope_proxy -0.84%
- FundamentalScore: 86 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **55.0**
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
- Thesis: Zgounder 생산/현금흐름, 5Moz+ 규모, 모로코 관할권. 프리미엄 밸류 주의.
- Watch: Zgounder cash cost, Boumadine PEA/FS, 밸류에이션 과열.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### EXK (Endeavour Silver)
- Style: **밸류/베타 균형형 은광** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 6.77 | RSI14: 33.40 | ATR14%: 7.47%
- MA20/50/200 gap: -4.54% / -14.48% / -26.74%
- 5D return: 18.98% | 20D drawdown: -18.82% | vol_ratio: 0.09
- RS vs SILJ: gap -2.55% / slope_proxy -0.70%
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
- Thesis: 8Moz+ 생산 가이던스, Terronera/Kolpa 성장, Pitarrilla 장기 옵션.
- Watch: Terronera 램프업, AISC, 멕시코/페루 운영 리스크.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 12.09 | RSI14: 28.37 | ATR14%: 6.48%
- MA20/50/200 gap: -5.88% / -18.53% / -30.49%
- 5D return: 14.88% | 20D drawdown: -21.58% | vol_ratio: 0.08
- RS vs SILJ: gap -7.10% / slope_proxy -5.34%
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
- close: 2.24 | RSI14: 23.27 | ATR14%: 9.77%
- MA20/50/200 gap: -10.67% / -34.32% / -56.57%
- 5D return: 16.93% | 20D drawdown: -31.76% | vol_ratio: 0.20
- RS vs SILJ: gap -25.77% / slope_proxy -17.33%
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
- close: 15.64 | RSI14: 28.69 | ATR14%: 10.15%
- MA20/50/200 gap: -2.60% / -10.04% / -43.27%
- 5D return: 24.03% | 20D drawdown: -26.47% | vol_ratio: 0.17
- RS vs SILJ: gap 3.40% / slope_proxy 1.57%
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
- close: 4.06 | RSI14: 34.32 | ATR14%: 7.22%
- MA20/50/200 gap: -2.78% / -16.66% / -36.20%
- 5D return: 18.02% | 20D drawdown: -17.31% | vol_ratio: 0.17
- RS vs SILJ: gap -5.58% / slope_proxy -1.70%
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
