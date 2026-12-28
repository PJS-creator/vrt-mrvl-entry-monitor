# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **⏸ QLD/TIGER 레버리지 대기**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **🟡 Precious miners watch/add-on candidates: MAKO, AYA, EXK, SCZM**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-28 15:02:31**
- 데이터 기준일(일봉): **2026-12-28**
- 데이터 기준일(주봉): **2026-12-28**
- VXN 기준일: **2026-12-24** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 674.89
- Weekly RSI14: **48.91**
- 52W MA: 671.16 / gap: **0.56%**
- 104W MA gap: **11.00%**
- 52W MA 13W slope: **2.51%**
- VXN: **20.14** / 5D change: -6.97

## Daily trigger: 실제 매수 타이밍

- QQQ close: 674.89
- Daily RSI14: **54.50**
- 20D gap: **2.66%**
- 50D gap: **0.62%**
- 200D gap: **-1.77%**
- MACD hist: 5.4251 / change: -0.5484
- ATR14%: **2.26%**
- 20D high drawdown: **-0.87%**

## Checks

- weekly_good: **True**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **False**
- daily_a: **False**
- daily_b: **False**
- daily_overheated: **True**
- rebound_after_panic: **False**

## Why

- 일봉도 단기 과열 또는 고점 근처라 QLD 추격매수 부적합

## Rule note

- 이 알림은 월 신규 적립금 배분 판단용입니다. 기존 보유분을 자동 매도하라는 뜻이 아닙니다.
- QLD 및 국내 레버리지 ETF는 일간 2배 구조라 장기 누적성과가 단순 2배와 다를 수 있습니다.
- 한국 상장 레버리지 ETF는 한국장/미국장 시차 때문에 장중 괴리가 생길 수 있으므로 시장가보다 지정가가 안전합니다.

---

## Core report

# Daily Signal Monitor

- 데이터 기준일(주가): **2026-12-28**
- 실행시간(UTC): **2026-12-28 15:00:45**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.55 / 4주 변화 -22.0 bp
- IG OAS (BAMLC0A0CM): 0.96 / 4주 변화 -3.0 bp
- 10Y Real Yield (DFII10): 2.86 / 4주 변화 7.0 bp
- VIX (VIXCLS): 14.82
- NFCI: -0.438

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.497382
- MA60: 7.283646
- gap: -10.79%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.357681
- MA60: 0.371425
- gap: -3.70%
- MA60_slope_proxy: -0.02152
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-24**
- 실행시간(UTC): **2026-12-28 15:01:03**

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
- close: 598.0
- MA50: 599.2 / gap50: -0.20%
- MA200: 628.1572 / gap200: -4.80%

## Relative Strength
- RS vs FTSE gap: -3.88% / slope_proxy: -0.003477
- RS vs Peers gap: 3.07% / slope_proxy: 0.010187

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-28 15:01:18**

## Commodity Regime

- WTI ref (CL=F): 80.22 / 5D -1.27%
- Brent ref (BZ=F): 88.00 / 5D -2.24%
- Brent Tier: **80-90**
- Brent-WTI spread: 7.78
- Gas ref (NG=F): 2.78 / 5D -22.21%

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

- close: 53.04
- MA20 / MA60 / MA200: 52.30 / 56.57 / 56.68
- gap20 / gap60: 1.41% / -6.23%
- 5D return: 5.78%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.850248
- ratio_MA60: 0.893371
- ratio_gap: -4.83%
- ratio_slope_proxy(20d): -0.023450

### Volume (if available)

- volume: 562751.00
- volume_MA20: 8108957.55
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

- close: 16.43
- MA20 / MA60 / MA200: 15.73 / 18.70 / 18.12
- gap20 / gap60: 4.42% / -12.13%
- 5D return: 4.51%
- 20D high/low: 16.43 / 14.76

### Relative Strength

- ratio: 0.546291
- ratio_MA60: 0.561168
- ratio_gap: -2.65%
- ratio_slope_proxy(20d): -0.006877

### Volume (if available)

- volume: 1145144.00
- volume_MA20: 17543887.20
- volume_ratio: 0.07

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

- close: 4.84
- MA20 / MA60 / MA200: 4.78 / 5.31 / 5.73
- gap20 / gap60: 1.30% / -8.83%
- 5D return: -0.63%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.013702
- ratio_MA60: 0.014701
- ratio_gap: -6.80%
- ratio_slope_proxy(20d): -0.000049

### Volume (if available)

- volume: 2323677.00
- volume_MA20: 64866918.85
- volume_ratio: 0.04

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

- close: 11.62
- MA20 / MA60 / MA200: 11.47 / 12.36 / 12.99
- gap20 / gap60: 1.34% / -5.96%
- 5D return: 3.57%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.036800
- ratio_MA60: 0.041337
- ratio_gap: -10.97%
- ratio_slope_proxy(20d): -0.004869

### Volume (if available)

- volume: 593645.00
- volume_MA20: 12997317.25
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

- 데이터 기준일(주가): **2026-12-28**
- 실행시간(UTC): **2026-12-28 15:01:48**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -22.0 bp / latest 3.55
- IG OAS 4주 변화: -3.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 7.0 bp / latest 2.86
- VIX: 14.82
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 7.43% / slope_proxy: 0.012782
- GDXJ/GLD gap: 0.59% / slope_proxy: -0.009299

## VZLA (Vizsla Silver)
- close: 3.235 | RSI14: 52.331354 | ATR14%: 5.37%
- MA20 gap: 1.15% | MA50 gap: 3.10% | MA200 gap: -5.72%
- vol_ratio(Volume/Vol20): 0.035398 | gap_open: 1.51%
- RS vs SILJ gap: 10.93% / slope_proxy: 0.00494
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
- close: 8.6 | RSI14: 57.642045 | ATR14%: 6.29%
- MA20 gap: 5.07% | MA50 gap: 12.23% | MA200 gap: 7.41%
- vol_ratio(Volume/Vol20): 0.101485 | gap_open: 3.30%
- SilverMarginGate: SI=41.924999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 20.08% / slope_proxy: 0.022021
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
- close: 16.85 | RSI14: 49.609526 | ATR14%: 7.12%
- MA20 gap: -2.42% | MA50 gap: 1.07% | MA200 gap: -32.77%
- vol_ratio(Volume/Vol20): 0.088811 | gap_open: 2.45%
- RS vs SILJ gap: 9.02% / slope_proxy: 0.029705
- RS vs GDXJ gap: 7.01% / slope_proxy: 0.003038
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

- 실행시간(UTC): **2026-12-28 15:02:27**
- 데이터 기준일(주가): **2026-12-28**

## Verdict
**🟡 Precious miners watch/add-on candidates: MAKO, AYA, EXK, SCZM**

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

- HY OAS: 3.55 / 4주 변화 -0.22 bp-ish / 2026-12-23
- IG OAS: 0.96 / 4주 변화 -0.03 bp-ish / 2026-12-23
- 10Y Real Yield: 2.86 / 4주 변화 0.07 bp-ish / 2026-12-22
- VIX: 14.82 / 4주 변화 -11.98 / 2026-12-24
- NFCI: -0.44 / 4주 변화 0.10 / 2026-12-18

### Leadership ratios

- GDX/GLD: gap 1.64% / slope_proxy -1.18%
- GDXJ/GLD: gap 0.56% / slope_proxy 0.20%
- SILJ/SLV: gap 7.43% / slope_proxy 0.72%
- Gold breadth proxy: above50 23.08%, above200 23.08%, count 13
- Silver breadth proxy: above50 30.77%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.77 | RSI14: 51.92 | ATR14%: 4.03%
- MA20/50/200 gap: 3.50% / 2.64% / -3.83%
- 5D return: 3.46% | 20D drawdown: -0.89% | vol_ratio: 0.04
- RS vs GDXJ: gap 7.09% / slope_proxy 10.26%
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
- close: 3.86 | RSI14: 42.57 | ATR14%: 4.64%
- MA20/50/200 gap: -0.00% / -15.21% / -36.85%
- 5D return: 1.05% | 20D drawdown: -5.85% | vol_ratio: 0.32
- RS vs GDXJ: gap -16.93% / slope_proxy -2.04%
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
- close: 0.55 | RSI14: 38.71 | ATR14%: 7.47%
- MA20/50/200 gap: -3.64% / -20.58% / -53.02%
- 5D return: 3.77% | 20D drawdown: -14.06% | vol_ratio: 0.21
- RS vs GDXJ: gap -21.34% / slope_proxy -13.85%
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
- close: 1.14 | RSI14: 35.56 | ATR14%: 8.90%
- MA20/50/200 gap: -2.44% / -20.28% / -38.56%
- 5D return: 0.00% | 20D drawdown: -10.94% | vol_ratio: 0.26
- RS vs GDXJ: gap -22.14% / slope_proxy -7.84%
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
- close: 21.79 | RSI14: 38.34 | ATR14%: 4.80%
- MA20/50/200 gap: -3.57% / -5.36% / 0.47%
- 5D return: -0.27% | 20D drawdown: -10.29% | vol_ratio: 0.06
- RS vs SILJ: gap 1.31% / slope_proxy 1.00%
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

### EXK (Endeavour Silver)
- Style: **밸류/베타 균형형 은광** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 8.34 | RSI14: 64.07 | ATR14%: 5.38%
- MA20/50/200 gap: 10.67% / 12.05% / -5.24%
- 5D return: -2.91% | 20D drawdown: -4.90% | vol_ratio: 0.04
- RS vs SILJ: gap 20.11% / slope_proxy 25.24%
- FundamentalScore: 82 | TechnicalScore: 40 | RegimeScore: 55 | OverallScore: **61.9**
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
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 8.60 | RSI14: 51.83 | ATR14%: 6.01%
- MA20/50/200 gap: 5.07% / 12.23% / 7.41%
- 5D return: 0.94% | 20D drawdown: -2.16% | vol_ratio: 0.10
- RS vs SILJ: gap 20.08% / slope_proxy 1.64%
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

### VZLA (Vizsla Silver)
- Style: **최고 명목 업사이드 / 보안 리스크** | Static rank: 7 | Risk: Very High | Max signal: WATCH
- close: 3.23 | RSI14: 46.69 | ATR14%: 5.28%
- MA20/50/200 gap: 1.15% / 3.10% / -5.72%
- 5D return: 0.47% | 20D drawdown: -2.85% | vol_ratio: 0.04
- RS vs SILJ: gap 10.93% / slope_proxy 7.25%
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
- close: 11.46 | RSI14: 26.29 | ATR14%: 4.07%
- MA20/50/200 gap: -5.65% / -11.52% / -30.14%
- 5D return: -2.05% | 20D drawdown: -13.70% | vol_ratio: 0.03
- RS vs SILJ: gap -6.77% / slope_proxy -4.71%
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
- close: 2.12 | RSI14: 46.25 | ATR14%: 7.21%
- MA20/50/200 gap: 2.22% / -15.76% / -53.48%
- 5D return: 4.46% | 20D drawdown: -7.40% | vol_ratio: 0.13
- RS vs SILJ: gap -15.27% / slope_proxy -2.46%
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
- close: 16.85 | RSI14: 42.40 | ATR14%: 6.65%
- MA20/50/200 gap: -2.42% / 1.07% / -32.77%
- 5D return: 0.96% | 20D drawdown: -9.94% | vol_ratio: 0.09
- RS vs SILJ: gap 9.02% / slope_proxy 3.28%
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
- close: 3.92 | RSI14: 42.11 | ATR14%: 5.50%
- MA20/50/200 gap: -0.80% / -7.48% / -33.62%
- 5D return: -1.88% | 20D drawdown: -6.99% | vol_ratio: 0.09
- RS vs SILJ: gap -2.38% / slope_proxy -0.55%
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
