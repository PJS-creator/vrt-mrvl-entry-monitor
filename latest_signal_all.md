# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **⏸ QLD/TIGER 레버리지 대기**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **🟡 Precious miners watch/add-on candidates: MAKO, AYA, EXK**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-31 15:02:15**
- 데이터 기준일(일봉): **2026-12-31**
- 데이터 기준일(주봉): **2026-12-28**
- VXN 기준일: **2026-12-30** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,500,000원** (75%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **500,000원** (25%)

## Weekly gate: 큰 환경

- QQQ close: 666.33
- Weekly RSI14: **47.37**
- 52W MA: 670.99 / gap: **-0.69%**
- 104W MA gap: **9.61%**
- 52W MA 13W slope: **2.49%**
- VXN: **23.05** / 5D change: -0.67

## Daily trigger: 실제 매수 타이밍

- QQQ close: 666.29
- Daily RSI14: **50.73**
- 20D gap: **1.18%**
- 50D gap: **-0.28%**
- 200D gap: **-3.18%**
- MACD hist: 2.8874 / change: -1.0489
- ATR14%: **2.08%**
- 20D high drawdown: **-2.14%**

## Checks

- weekly_good: **True**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **False**
- daily_a: **False**
- daily_b: **False**
- daily_overheated: **False**
- rebound_after_panic: **False**

## Why

- 주봉과 일봉 조건이 과열/공포를 크게 보이지 않음

## Rule note

- 이 알림은 월 신규 적립금 배분 판단용입니다. 기존 보유분을 자동 매도하라는 뜻이 아닙니다.
- QLD 및 국내 레버리지 ETF는 일간 2배 구조라 장기 누적성과가 단순 2배와 다를 수 있습니다.
- 한국 상장 레버리지 ETF는 한국장/미국장 시차 때문에 장중 괴리가 생길 수 있으므로 시장가보다 지정가가 안전합니다.

---

## Core report

# Daily Signal Monitor

- 데이터 기준일(주가): **2026-12-31**
- 실행시간(UTC): **2026-12-31 15:00:50**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.51 / 4주 변화 0.0 bp
- IG OAS (BAMLC0A0CM): 0.96 / 4주 변화 1.0 bp
- 10Y Real Yield (DFII10): 2.89 / 4주 변화 1.0 bp
- VIX (VIXCLS): 16.82
- NFCI: -0.458

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.37957
- MA60: 7.163134
- gap: -10.94%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.359596
- MA60: 0.36763
- gap: -2.19%
- MA60_slope_proxy: -0.022534
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-31**
- 실행시간(UTC): **2026-12-31 15:01:01**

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
- close: 599.4
- MA50: 596.14 / gap50: 0.55%
- MA200: 628.5731 / gap200: -4.64%

## Relative Strength
- RS vs FTSE gap: -3.07% / slope_proxy: -0.003458
- RS vs Peers gap: 4.00% / slope_proxy: 0.010349

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-31 15:01:17**

## Commodity Regime

- WTI ref (CL=F): 80.39 / 5D -1.11%
- Brent ref (BZ=F): 88.99 / 5D -1.83%
- Brent Tier: **80-90**
- Brent-WTI spread: 8.60
- Gas ref (NG=F): 2.62 / 5D -25.91%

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

- close: 53.28
- MA20 / MA60 / MA200: 51.96 / 56.33 / 56.63
- gap20 / gap60: 2.53% / -5.41%
- 5D return: 2.60%
- 20D high/low: 54.72 / 47.85

### Relative Strength

- ratio: 0.844709
- ratio_MA60: 0.889569
- ratio_gap: -5.04%
- ratio_slope_proxy(20d): -0.024536

### Volume (if available)

- volume: 618473.00
- volume_MA20: 7598038.65
- volume_ratio: 0.08

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **False**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.64
- MA20 / MA60 / MA200: 15.83 / 18.43 / 18.11
- gap20 / gap60: 5.06% / -9.73%
- 5D return: 1.74%
- 20D high/low: 16.67 / 14.76

### Relative Strength

- ratio: 0.550372
- ratio_MA60: 0.561204
- ratio_gap: -1.93%
- ratio_slope_proxy(20d): -0.005763

### Volume (if available)

- volume: 815155.00
- volume_MA20: 16684857.75
- volume_ratio: 0.05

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
- MA20 / MA60 / MA200: 4.72 / 5.28 / 5.71
- gap20 / gap60: -1.02% / -11.44%
- 5D return: -2.46%
- 20D high/low: 4.93 / 4.29

### Relative Strength

- ratio: 0.013382
- ratio_MA60: 0.014671
- ratio_gap: -8.79%
- ratio_slope_proxy(20d): -0.000093

### Volume (if available)

- volume: 2761527.00
- volume_MA20: 48154886.35
- volume_ratio: 0.06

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

- close: 11.59
- MA20 / MA60 / MA200: 11.30 / 12.27 / 12.97
- gap20 / gap60: 2.54% / -5.54%
- 5D return: 1.85%
- 20D high/low: 12.56 / 10.15

### Relative Strength

- ratio: 0.036382
- ratio_MA60: 0.040719
- ratio_gap: -10.65%
- ratio_slope_proxy(20d): -0.004939

### Volume (if available)

- volume: 641413.00
- volume_MA20: 12344420.65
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

- 데이터 기준일(주가): **2026-12-31**
- 실행시간(UTC): **2026-12-31 15:01:42**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 0.0 bp / latest 3.51
- IG OAS 4주 변화: 1.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 1.0 bp / latest 2.89
- VIX: 16.82
- NFCI: -0.458

### Leadership ratios
- SILJ/SLV gap: 3.42% / slope_proxy: 0.014253
- GDXJ/GLD gap: 0.25% / slope_proxy: -0.008443

## VZLA (Vizsla Silver)
- close: 3.085 | RSI14: 47.35387 | ATR14%: 5.54%
- MA20 gap: -3.03% | MA50 gap: -1.29% | MA200 gap: -9.87%
- vol_ratio(Volume/Vol20): 0.090984 | gap_open: 1.01%
- RS vs SILJ gap: 5.86% / slope_proxy: 0.005075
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
- close: 8.52 | RSI14: 55.826635 | ATR14%: 6.30%
- MA20 gap: 4.67% | MA50 gap: 11.24% | MA200 gap: 6.55%
- vol_ratio(Volume/Vol20): 0.103594 | gap_open: 3.96%
- SilverMarginGate: SI=42.814999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 18.47% / slope_proxy: 0.02246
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
- close: 16.889999 | RSI14: 50.572522 | ATR14%: 6.85%
- MA20 gap: -1.70% | MA50 gap: 1.56% | MA200 gap: -31.67%
- vol_ratio(Volume/Vol20): 0.148594 | gap_open: 4.90%
- RS vs SILJ gap: 9.29% / slope_proxy: 0.032656
- RS vs GDXJ gap: 7.83% / slope_proxy: 0.003631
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

- 실행시간(UTC): **2026-12-31 15:02:12**
- 데이터 기준일(주가): **2026-12-31**

## Verdict
**🟡 Precious miners watch/add-on candidates: MAKO, AYA, EXK**

## Regime / 공통 게이트

- RiskGreen: **True**
- RealYieldHeadwind: **False**
- GoldUptrend(GC=F/GLD): **False**
- SilverUptrend(SI=F/SLV): **False**
- GoldMinerLeadership(GDX/GLD or GDXJ/GLD): **False**
- SilverMinerLeadership(SILJ/SLV): **False**
- GoldBreadthProxy >=45% above MA50: **False**
- SilverBreadthProxy >=45% above MA50: **False**

### Macro (FRED, if available)

- HY OAS: 3.51 / 4주 변화 -0.09 bp-ish / 2026-12-29
- IG OAS: 0.96 / 4주 변화 0.00 bp-ish / 2026-12-29
- 10Y Real Yield: 2.89 / 4주 변화 0.11 bp-ish / 2026-12-29
- VIX: 16.82 / 4주 변화 -2.26 / 2026-12-30
- NFCI: -0.46 / 4주 변화 0.08 / 2026-12-25

### Leadership ratios

- GDX/GLD: gap 1.42% / slope_proxy -2.08%
- GDXJ/GLD: gap 0.21% / slope_proxy -1.73%
- SILJ/SLV: gap 0.85% / slope_proxy -2.46%
- Gold breadth proxy: above50 23.08%, above200 23.08%, count 13
- Silver breadth proxy: above50 23.08%, above200 7.69%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.58 | RSI14: 56.00 | ATR14%: 3.94%
- MA20/50/200 gap: 0.40% / 1.28% / -6.29%
- 5D return: -1.81% | 20D drawdown: -3.32% | vol_ratio: 0.08
- RS vs GDXJ: gap 5.33% / slope_proxy 7.27%
- FundamentalScore: 88 | TechnicalScore: 40 | RegimeScore: 30 | OverallScore: **59.6**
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
- close: 3.75 | RSI14: 38.46 | ATR14%: 4.63%
- MA20/50/200 gap: -1.74% / -14.46% / -37.98%
- 5D return: 1.08% | 20D drawdown: -8.54% | vol_ratio: 0.13
- RS vs GDXJ: gap -15.11% / slope_proxy -2.71%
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
- close: 0.55 | RSI14: 37.93 | ATR14%: 7.08%
- MA20/50/200 gap: -1.39% / -17.53% / -52.42%
- 5D return: -1.79% | 20D drawdown: -11.29% | vol_ratio: 0.10
- RS vs GDXJ: gap -17.15% / slope_proxy -1.09%
- FundamentalScore: 70 | TechnicalScore: 15 | RegimeScore: 30 | OverallScore: **42.8**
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
- close: 0.99 | RSI14: 25.00 | ATR14%: 10.61%
- MA20/50/200 gap: -13.01% / -27.56% / -46.29%
- 5D return: -8.33% | 20D drawdown: -22.66% | vol_ratio: 0.43
- RS vs GDXJ: gap -28.44% / slope_proxy -16.05%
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
- close: 21.46 | RSI14: 42.12 | ATR14%: 4.45%
- MA20/50/200 gap: -4.34% / -5.51% / -1.43%
- 5D return: -4.32% | 20D drawdown: -11.65% | vol_ratio: 0.13
- RS vs SILJ: gap 2.85% / slope_proxy 0.35%
- FundamentalScore: 86 | TechnicalScore: 40 | RegimeScore: 30 | OverallScore: **58.7**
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
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### EXK (Endeavour Silver)
- Style: **밸류/베타 균형형 은광** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 8.28 | RSI14: 68.43 | ATR14%: 5.19%
- MA20/50/200 gap: 7.24% / 11.40% / -5.54%
- 5D return: -2.30% | 20D drawdown: -5.53% | vol_ratio: 0.07
- RS vs SILJ: gap 21.73% / slope_proxy 27.80%
- FundamentalScore: 82 | TechnicalScore: 40 | RegimeScore: 30 | OverallScore: **56.9**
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
- Thesis: 8Moz+ 생산 가이던스, Terronera/Kolpa 성장, Pitarrilla 장기 옵션.
- Watch: Terronera 램프업, AISC, 멕시코/페루 운영 리스크.
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 8.52 | RSI14: 60.41 | ATR14%: 5.90%
- MA20/50/200 gap: 4.67% / 11.24% / 6.55%
- 5D return: -0.47% | 20D drawdown: -3.07% | vol_ratio: 0.10
- RS vs SILJ: gap 21.47% / slope_proxy 9.35%
- FundamentalScore: 74 | TechnicalScore: 40 | RegimeScore: 30 | OverallScore: **53.3**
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
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### VZLA (Vizsla Silver)
- Style: **최고 명목 업사이드 / 보안 리스크** | Static rank: 7 | Risk: Very High | Max signal: WATCH
- close: 3.09 | RSI14: 52.42 | ATR14%: 5.04%
- MA20/50/200 gap: -3.03% / -1.29% / -9.87%
- 5D return: -7.36% | 20D drawdown: -7.36% | vol_ratio: 0.09
- RS vs SILJ: gap 8.56% / slope_proxy 4.08%
- FundamentalScore: 72 | TechnicalScore: 40 | RegimeScore: 30 | OverallScore: **52.4**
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
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

### ASM (Avino Silver & Gold)
- Style: **재무 안정형 소형 은광** | Static rank: 6 | Risk: Medium | Max signal: ENTRY
- close: 3.91 | RSI14: 51.80 | ATR14%: 4.93%
- MA20/50/200 gap: -0.42% / -5.93% / -33.35%
- 5D return: -2.01% | 20D drawdown: -7.35% | vol_ratio: 0.21
- RS vs SILJ: gap 0.93% / slope_proxy 3.38%
- FundamentalScore: 60 | TechnicalScore: 40 | RegimeScore: 30 | OverallScore: **47.0**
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
- Thesis: 재무 안정성은 좋지만 2026 생산 가이던스가 낮음. La Preciosa 전환 전까지 베타 제한.
- Watch: La Preciosa 개발 속도, 생산량 회복.
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 11.50 | RSI14: 36.48 | ATR14%: 3.54%
- MA20/50/200 gap: -3.99% / -9.62% / -29.36%
- 5D return: -2.04% | 20D drawdown: -13.40% | vol_ratio: 0.07
- RS vs SILJ: gap -2.74% / slope_proxy -1.87%
- FundamentalScore: 78 | TechnicalScore: 15 | RegimeScore: 30 | OverallScore: **46.4**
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
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### USAS (Americas Gold and Silver)
- Style: **고품위 북미/antimony 옵션** | Static rank: 5 | Risk: Medium-High | Max signal: ENTRY
- close: 2.11 | RSI14: 59.56 | ATR14%: 6.53%
- MA20/50/200 gap: 2.86% / -12.75% / -52.89%
- 5D return: -3.65% | 20D drawdown: -7.86% | vol_ratio: 0.25
- RS vs SILJ: gap -10.58% / slope_proxy 2.24%
- FundamentalScore: 68 | TechnicalScore: 15 | RegimeScore: 30 | OverallScore: **41.9**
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
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

### HYMC (Hycroft Mining)
- Style: **네바다 대형 자원 옵션** | Static rank: 8 | Risk: Very High | Max signal: WATCH
- close: 16.87 | RSI14: 49.87 | ATR14%: 5.98%
- MA20/50/200 gap: -1.81% / 1.45% / -31.75%
- 5D return: -2.15% | 20D drawdown: -9.83% | vol_ratio: 0.15
- RS vs SILJ: gap 11.94% / slope_proxy 3.89%
- FundamentalScore: 42 | TechnicalScore: 40 | RegimeScore: 30 | OverallScore: **38.9**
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
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, StaticRiskPolicy=WATCH_ONLY

---

## Rule notes

- 이 보고서는 신규 매수/추가매수 후보를 거르는 체크리스트입니다. 기존 보유분 자동 매도 신호가 아닙니다.
- BPGDM은 직접 조회 대신 금광/은광 후보군의 MA50/MA200 breadth proxy로 대체했습니다.
- VZLA, TSK, ORV, HYMC처럼 허가/보안/공정/관할권 리스크가 큰 종목은 기술적 신호가 좋아도 WATCH_ONLY로 제한했습니다.
- 개별 회사의 실적/허가/보안 이벤트는 가격 데이터만으로 완전히 포착되지 않으므로 분기 실적과 보도자료 확인이 필요합니다.
