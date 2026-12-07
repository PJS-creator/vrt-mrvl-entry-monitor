# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **⏸ QLD/TIGER 레버리지 대기**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **🟡 Precious miners watch/add-on candidates: AYA, SCZM**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-07 15:01:30**
- 데이터 기준일(일봉): **2026-12-07**
- 데이터 기준일(주봉): **2026-12-07**
- VXN 기준일: **2026-12-04** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **E: 급락 진행/공포, QLD 대기**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 646.14
- Weekly RSI14: **42.80**
- 52W MA: 668.80 / gap: **-3.39%**
- 104W MA gap: **6.91%**
- 52W MA 13W slope: **3.26%**
- VXN: **30.33** / 5D change: -3.01

## Daily trigger: 실제 매수 타이밍

- QQQ close: 646.13
- Daily RSI14: **43.04**
- 20D gap: **-1.99%**
- 50D gap: **-7.21%**
- 200D gap: **-5.61%**
- MACD hist: 2.9221 / change: -1.0093
- ATR14%: **2.82%**
- 20D high drawdown: **-6.41%**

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

- 데이터 기준일(주가): **2026-12-07**
- 실행시간(UTC): **2026-12-07 15:00:57**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.48 / 4주 변화 0.0 bp
- IG OAS (BAMLC0A0CM): 0.93 / 4주 변화 0.0 bp
- 10Y Real Yield (DFII10): 2.95 / 4주 변화 35.0 bp
- VIX (VIXCLS): 21.67
- NFCI: -0.407

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.594904
- MA60: 7.708137
- gap: -14.44%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.341337
- MA60: 0.385667
- gap: -11.49%
- MA60_slope_proxy: -0.027042
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-07**
- 실행시간(UTC): **2026-12-07 15:01:00**

## Verdict
⏸ No entry today

## Checks
- RiskGreen: **True**
- CurveGreen: **True**
- DemandGreen(monthly): **False**
- MacroGreen: **False**
- PriceConfirm: **False**
- ENTRY_STRICT: **False**
- ENTRY_LOOSE: **False**

## Derived (UK rates/curve)
- TERM_SPREAD_10Y_POLICY: 124.02 bp / 4주 변화 10.1 bp
- CURVE_10s5s: 33.17 bp / 4주 변화 -3.61 bp

## NWG Price
- close: 589.63
- MA50: 620.0286 / gap50: -4.90%
- MA200: 628.9385 / gap200: -6.25%

## Relative Strength
- RS vs FTSE gap: -9.38% / slope_proxy: -0.002942
- RS vs Peers gap: 0.17% / slope_proxy: 0.006331

## Why not today?
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-07 15:01:10**

## Commodity Regime

- WTI ref (CL=F): 83.30 / 5D 1.09%
- Brent ref (BZ=F): 92.09 / 5D -3.73%
- Brent Tier: **>=90**
- Brent-WTI spread: 8.79
- Gas ref (NG=F): 3.50 / 5D 3.46%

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

- close: 55.13
- MA20 / MA60 / MA200: 55.42 / 58.41 / 57.08
- gap20 / gap60: -0.52% / -5.62%
- 5D return: 0.00%
- 20D high/low: 58.75 / 52.70

### Relative Strength

- ratio: 0.868394
- ratio_MA60: 0.908987
- ratio_gap: -4.47%
- ratio_slope_proxy(20d): -0.019089

### Volume (if available)

- volume: 704575.00
- volume_MA20: 10018213.75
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

- close: 16.89
- MA20 / MA60 / MA200: 16.96 / 20.70 / 19.07
- gap20 / gap60: -0.44% / -18.42%
- 5D return: 0.72%
- 20D high/low: 18.35 / 15.67

### Relative Strength

- ratio: 0.534240
- ratio_MA60: 0.576040
- ratio_gap: -7.26%
- ratio_slope_proxy(20d): 0.004225

### Volume (if available)

- volume: 2184068.00
- volume_MA20: 19853313.40
- volume_ratio: 0.11

### Checks

- RISK_OK_SOFT: **True**
- BRENT_TREND_UP: **False**
- BRAZIL_RISK_OK: **True**
- PBR_TREND_OK: **False**
- PBR_PULLBACK_OK: **False**
- PBR_RELATIVE_OK: **True**

## RIG

- **ENTRY**: **False**

### Trend

- close: 4.91
- MA20 / MA60 / MA200: 5.04 / 5.49 / 5.84
- gap20 / gap60: -2.75% / -10.62%
- 5D return: -3.44%
- 20D high/low: 5.54 / 4.64

### Relative Strength

- ratio: 0.013606
- ratio_MA60: 0.014478
- ratio_gap: -6.02%
- ratio_slope_proxy(20d): 0.000096

### Volume (if available)

- volume: 4382332.00
- volume_MA20: 59106111.60
- volume_ratio: 0.07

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

- close: 12.02
- MA20 / MA60 / MA200: 12.33 / 12.99 / 13.03
- gap20 / gap60: -2.49% / -7.44%
- 5D return: -2.12%
- 20D high/low: 13.26 / 11.74

### Relative Strength

- ratio: 0.037470
- ratio_MA60: 0.044937
- ratio_gap: -16.62%
- ratio_slope_proxy(20d): -0.003778

### Volume (if available)

- volume: 2617439.00
- volume_MA20: 10437141.95
- volume_ratio: 0.25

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

- 데이터 기준일(주가): **2026-12-07**
- 실행시간(UTC): **2026-12-07 15:01:16**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 0.0 bp / latest 3.48
- IG OAS 4주 변화: 0.0 bp / latest 0.93
- 10Y Real Yield 4주 변화: 35.0 bp / latest 2.95
- VIX: 21.67
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 8.63% / slope_proxy: 0.002257
- GDXJ/GLD gap: 0.81% / slope_proxy: -0.01183

## VZLA (Vizsla Silver)
- close: 3.3 | RSI14: 56.127805 | ATR14%: 6.03%
- MA20 gap: 8.05% | MA50 gap: 1.93% | MA200 gap: -5.54%
- vol_ratio(Volume/Vol20): 0.046692 | gap_open: 2.71%
- RS vs SILJ gap: 7.73% / slope_proxy: 0.004485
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
- close: 8.28 | RSI14: 55.874959 | ATR14%: 7.23%
- MA20 gap: 9.75% | MA50 gap: 5.52% | MA200 gap: 0.71%
- vol_ratio(Volume/Vol20): 0.108226 | gap_open: 1.86%
- SilverMarginGate: SI=45.325001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 12.57% / slope_proxy: 0.013192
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
- close: 18.0275 | RSI14: 57.654722 | ATR14%: 8.00%
- MA20 gap: 11.24% | MA50 gap: 5.92% | MA200 gap: -33.34%
- vol_ratio(Volume/Vol20): 0.165744 | gap_open: 3.04%
- RS vs SILJ gap: 11.82% / slope_proxy: -0.013657
- RS vs GDXJ gap: 7.83% / slope_proxy: -0.007325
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

- 실행시간(UTC): **2026-12-07 15:01:28**
- 데이터 기준일(주가): **2026-12-07**

## Verdict
**🟡 Precious miners watch/add-on candidates: AYA, SCZM**

## Regime / 공통 게이트

- RiskGreen: **True**
- RealYieldHeadwind: **True**
- GoldUptrend(GC=F/GLD): **False**
- SilverUptrend(SI=F/SLV): **False**
- GoldMinerLeadership(GDX/GLD or GDXJ/GLD): **False**
- SilverMinerLeadership(SILJ/SLV): **True**
- GoldBreadthProxy >=45% above MA50: **True**
- SilverBreadthProxy >=45% above MA50: **False**

### Macro (FRED, if available)

- HY OAS: 3.48 / 4주 변화 0.00 bp-ish / 2026-12-03
- IG OAS: 0.93 / 4주 변화 0.00 bp-ish / 2026-12-03
- 10Y Real Yield: 2.95 / 4주 변화 0.30 bp-ish / 2026-12-03
- VIX: 21.67 / 4주 변화 -3.97 / 2026-12-04
- NFCI: -0.41 / 4주 변화 0.11 / 2026-11-27

### Leadership ratios

- GDX/GLD: gap 4.21% / slope_proxy -0.74%
- GDXJ/GLD: gap 0.82% / slope_proxy -3.12%
- SILJ/SLV: gap 8.63% / slope_proxy 1.56%
- Gold breadth proxy: above50 61.54%, above200 30.77%, count 13
- Silver breadth proxy: above50 23.08%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.59 | RSI14: 62.85 | ATR14%: 4.81%
- MA20/50/200 gap: 6.15% / -5.17% / -6.16%
- 5D return: 6.97% | 20D drawdown: -9.58% | vol_ratio: 0.05
- RS vs GDXJ: gap -3.76% / slope_proxy 2.25%
- FundamentalScore: 88 | TechnicalScore: 15 | RegimeScore: 50 | OverallScore: **54.9**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **True**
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
- Why not today: GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### JAG.TO (Jaguar Mining)
- Style: **저평가 FCF/램프업 후보** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 4.03 | RSI14: 49.53 | ATR14%: 6.26%
- MA20/50/200 gap: -0.60% / -24.70% / -37.46%
- 5D return: 0.75% | 20D drawdown: -27.91% | vol_ratio: 0.05
- RS vs GDXJ: gap -25.51% / slope_proxy -22.63%
- FundamentalScore: 82 | TechnicalScore: 15 | RegimeScore: 50 | OverallScore: **52.1**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **True**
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
- Why not today: GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### TSK.TO (Talisker Resources)
- Style: **BC 고품위 M&A 콜옵션** | Static rank: 3 | Risk: Medium | Max signal: WATCH
- close: 0.60 | RSI14: 45.71 | ATR14%: 8.87%
- MA20/50/200 gap: -6.40% / -26.00% / -52.21%
- 5D return: 0.00% | 20D drawdown: -27.71% | vol_ratio: 0.04
- RS vs GDXJ: gap -29.56% / slope_proxy -24.61%
- FundamentalScore: 70 | TechnicalScore: 15 | RegimeScore: 50 | OverallScore: **46.8**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **True**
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
- Why not today: GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### ORV.TO (Orvana Minerals)
- Style: **고위험 턴어라운드** | Static rank: 4 | Risk: High | Max signal: WATCH
- close: 1.28 | RSI14: 40.66 | ATR14%: 10.77%
- MA20/50/200 gap: -4.62% / -24.86% / -33.08%
- 5D return: 7.56% | 20D drawdown: -25.58% | vol_ratio: 0.21
- RS vs GDXJ: gap -26.55% / slope_proxy -19.59%
- FundamentalScore: 55 | TechnicalScore: 15 | RegimeScore: 50 | OverallScore: **40.0**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **True**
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
- Why not today: GoldUptrend=FALSE, GoldMinerLeadership(GDX/GLD or GDXJ/GLD)=FALSE, PriceTrend=FALSE, RelativeStrength(vs GDXJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

---

## Silver miners

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 8.28 | RSI14: 67.48 | ATR14%: 8.28%
- MA20/50/200 gap: 9.75% / 5.52% / 0.71%
- 5D return: -4.17% | 20D drawdown: -4.17% | vol_ratio: 0.11
- RS vs SILJ: gap 12.57% / slope_proxy 18.31%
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

### AYA (Aya Gold & Silver)
- Style: **품질형 은광 코어** | Static rank: 1 | Risk: Medium | Max signal: ENTRY
- close: 23.33 | RSI14: 58.16 | ATR14%: 6.56%
- MA20/50/200 gap: 6.26% / -3.58% / 8.75%
- 5D return: 5.88% | 20D drawdown: -12.87% | vol_ratio: 0.10
- RS vs SILJ: gap 2.98% / slope_proxy 0.72%
- FundamentalScore: 86 | TechnicalScore: 40 | RegimeScore: 55 | OverallScore: **63.7**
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
- Thesis: Zgounder 생산/현금흐름, 5Moz+ 규모, 모로코 관할권. 프리미엄 밸류 주의.
- Watch: Zgounder cash cost, Boumadine PEA/FS, 밸류에이션 과열.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### VZLA (Vizsla Silver)
- Style: **최고 명목 업사이드 / 보안 리스크** | Static rank: 7 | Risk: Very High | Max signal: WATCH
- close: 3.30 | RSI14: 61.21 | ATR14%: 6.55%
- MA20/50/200 gap: 8.06% / 1.93% / -5.54%
- 5D return: 7.14% | 20D drawdown: -5.71% | vol_ratio: 0.05
- RS vs SILJ: gap 7.73% / slope_proxy 8.99%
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
- close: 7.11 | RSI14: 49.54 | ATR14%: 6.51%
- MA20/50/200 gap: 2.03% / -7.00% / -21.97%
- 5D return: 4.63% | 20D drawdown: -14.69% | vol_ratio: 0.08
- RS vs SILJ: gap -2.17% / slope_proxy -1.38%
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
- close: 13.01 | RSI14: 57.34 | ATR14%: 5.44%
- MA20/50/200 gap: 4.01% / -8.94% / -24.14%
- 5D return: 5.90% | 20D drawdown: -15.61% | vol_ratio: 0.06
- RS vs SILJ: gap -4.26% / slope_proxy -2.44%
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
- close: 2.20 | RSI14: 46.36 | ATR14%: 8.25%
- MA20/50/200 gap: -5.86% / -30.13% / -56.31%
- 5D return: -0.90% | 20D drawdown: -33.13% | vol_ratio: 0.19
- RS vs SILJ: gap -28.26% / slope_proxy -22.70%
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

### ASM (Avino Silver & Gold)
- Style: **재무 안정형 소형 은광** | Static rank: 6 | Risk: Medium | Max signal: ENTRY
- close: 4.14 | RSI14: 52.48 | ATR14%: 6.37%
- MA20/50/200 gap: 1.65% / -11.45% / -33.68%
- 5D return: 2.61% | 20D drawdown: -15.78% | vol_ratio: 0.11
- RS vs SILJ: gap -7.16% / slope_proxy -2.65%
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

### HYMC (Hycroft Mining)
- Style: **네바다 대형 자원 옵션** | Static rank: 8 | Risk: Very High | Max signal: WATCH
- close: 18.08 | RSI14: 64.54 | ATR14%: 7.93%
- MA20/50/200 gap: 11.55% / 6.22% / -33.15%
- 5D return: 8.52% | 20D drawdown: -15.00% | vol_ratio: 0.17
- RS vs SILJ: gap 12.14% / slope_proxy -1.74%
- FundamentalScore: 42 | TechnicalScore: 15 | RegimeScore: 55 | OverallScore: **35.2**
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
- Thesis: 생산주가 아니라 PEA/공정 선택 전 개발 옵션.
- Watch: PEA, 공정 선택, capex, 회수율.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

---

## Rule notes

- 이 보고서는 신규 매수/추가매수 후보를 거르는 체크리스트입니다. 기존 보유분 자동 매도 신호가 아닙니다.
- BPGDM은 직접 조회 대신 금광/은광 후보군의 MA50/MA200 breadth proxy로 대체했습니다.
- VZLA, TSK, ORV, HYMC처럼 허가/보안/공정/관할권 리스크가 큰 종목은 기술적 신호가 좋아도 WATCH_ONLY로 제한했습니다.
- 개별 회사의 실적/허가/보안 이벤트는 가격 데이터만으로 완전히 포착되지 않으므로 분기 실적과 보도자료 확인이 필요합니다.
