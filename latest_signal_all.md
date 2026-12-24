# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **⏸ QLD/TIGER 레버리지 대기**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **🟡 Precious miners watch/add-on candidates: MAKO, SCZM**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-24 15:02:36**
- 데이터 기준일(일봉): **2026-12-24**
- 데이터 기준일(주봉): **2026-12-21**
- VXN 기준일: **2026-12-23** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 677.26
- Weekly RSI14: **49.38**
- 52W MA: 669.84 / gap: **1.11%**
- 104W MA gap: **11.68%**
- 52W MA 13W slope: **2.76%**
- VXN: **21.07** / 5D change: -9.43

## Daily trigger: 실제 매수 타이밍

- QQQ close: 682.22
- Daily RSI14: **57.28**
- 20D gap: **3.97%**
- 50D gap: **1.55%**
- 200D gap: **-0.64%**
- MACD hist: 6.0613 / change: 0.2537
- ATR14%: **2.31%**
- 20D high drawdown: **0.00%**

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

- 데이터 기준일(주가): **2026-12-24**
- 실행시간(UTC): **2026-12-24 15:00:42**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.58 / 4주 변화 -14.0 bp
- IG OAS (BAMLC0A0CM): 0.97 / 4주 변화 -1.0 bp
- 10Y Real Yield (DFII10): 2.86 / 4주 변화 7.0 bp
- VIX (VIXCLS): 15.68
- NFCI: -0.438

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.509434
- MA60: 7.321782
- gap: -11.09%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.359458
- MA60: 0.372738
- gap: -3.56%
- MA60_slope_proxy: -0.021137
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-24**
- 실행시간(UTC): **2026-12-24 15:00:56**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- BoE IUDBEDR failed (HTTPSConnectionPool(host='www.bankofengland.co.uk', port=443): Read timed out. (read timeout=20)), using cached values if available.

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
- TERM_SPREAD_10Y_POLICY: None bp / 4주 변화 None bp
- CURVE_10s5s: 36.49 bp / 4주 변화 1.71 bp

## NWG Price
- close: 598.0
- MA50: 599.2 / gap50: -0.20%
- MA200: 628.1572 / gap200: -4.80%

## Relative Strength
- RS vs FTSE gap: -3.95% / slope_proxy: -0.003478
- RS vs Peers gap: 3.07% / slope_proxy: 0.010187

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-24 15:01:34**

## Commodity Regime

- WTI ref (CL=F): 80.65 / 5D -1.06%
- Brent ref (BZ=F): 87.82 / 5D -2.05%
- Brent Tier: **80-90**
- Brent-WTI spread: 7.17
- Gas ref (NG=F): 3.06 / 5D -15.25%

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

- close: 52.23
- MA20 / MA60 / MA200: 52.33 / 56.64 / 56.70
- gap20 / gap60: -0.18% / -7.78%
- 5D return: 6.07%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.842487
- ratio_MA60: 0.894534
- ratio_gap: -5.82%
- ratio_slope_proxy(20d): -0.023264

### Volume (if available)

- volume: 359801.00
- volume_MA20: 8169415.05
- volume_ratio: 0.04

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.39
- MA20 / MA60 / MA200: 15.71 / 18.76 / 18.12
- gap20 / gap60: 4.33% / -12.59%
- 5D return: 5.99%
- 20D high/low: 16.39 / 14.76

### Relative Strength

- ratio: 0.540732
- ratio_MA60: 0.561319
- ratio_gap: -3.67%
- ratio_slope_proxy(20d): -0.007367

### Volume (if available)

- volume: 457860.00
- volume_MA20: 18465288.00
- volume_ratio: 0.02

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

- close: 4.78
- MA20 / MA60 / MA200: 4.79 / 5.31 / 5.74
- gap20 / gap60: -0.40% / -10.15%
- 5D return: 2.25%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.013628
- ratio_MA60: 0.014707
- ratio_gap: -7.34%
- ratio_slope_proxy(20d): -0.000038

### Volume (if available)

- volume: 1177099.00
- volume_MA20: 67755679.95
- volume_ratio: 0.02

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

- close: 11.42
- MA20 / MA60 / MA200: 11.48 / 12.37 / 13.00
- gap20 / gap60: -0.52% / -7.70%
- 5D return: 7.13%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.036633
- ratio_MA60: 0.041501
- ratio_gap: -11.73%
- ratio_slope_proxy(20d): -0.004874

### Volume (if available)

- volume: 784600.00
- volume_MA20: 13037520.00
- volume_ratio: 0.06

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

- 데이터 기준일(주가): **2026-12-24**
- 실행시간(UTC): **2026-12-24 15:02:04**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -14.0 bp / latest 3.58
- IG OAS 4주 변화: -1.0 bp / latest 0.97
- 10Y Real Yield 4주 변화: 7.0 bp / latest 2.86
- VIX: 15.68
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 8.43% / slope_proxy: 0.011945
- GDXJ/GLD gap: 1.94% / slope_proxy: -0.009652

## VZLA (Vizsla Silver)
- close: 3.355 | RSI14: 57.365216 | ATR14%: 5.34%
- MA20 gap: 5.05% | MA50 gap: 6.84% | MA200 gap: -2.32%
- vol_ratio(Volume/Vol20): 0.069026 | gap_open: 0.60%
- RS vs SILJ gap: 12.38% / slope_proxy: 0.004907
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
- close: 8.815 | RSI14: 60.609202 | ATR14%: 6.24%
- MA20 gap: 7.83% | MA50 gap: 15.11% | MA200 gap: 10.01%
- vol_ratio(Volume/Vol20): 0.093465 | gap_open: 1.64%
- SilverMarginGate: SI=42.689999 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 20.55% / slope_proxy: 0.021642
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
- close: 17.57 | RSI14: 53.565904 | ATR14%: 6.99%
- MA20 gap: 1.93% | MA50 gap: 5.25% | MA200 gap: -30.22%
- vol_ratio(Volume/Vol20): 0.064087 | gap_open: 0.70%
- RS vs SILJ gap: 11.07% / slope_proxy: 0.028207
- RS vs GDXJ gap: 8.72% / slope_proxy: 0.002626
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

- 실행시간(UTC): **2026-12-24 15:02:32**
- 데이터 기준일(주가): **2026-12-24**

## Verdict
**🟡 Precious miners watch/add-on candidates: MAKO, SCZM**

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

- HY OAS: 3.58 / 4주 변화 -0.14 bp-ish / 2026-12-22
- IG OAS: 0.97 / 4주 변화 -0.01 bp-ish / 2026-12-22
- 10Y Real Yield: 2.86 / 4주 변화 0.07 bp-ish / 2026-12-22
- VIX: 15.68 / 4주 변화 -12.61 / 2026-12-23
- NFCI: -0.44 / 4주 변화 0.10 / 2026-12-18

### Leadership ratios

- GDX/GLD: gap 2.50% / slope_proxy -1.22%
- GDXJ/GLD: gap 1.90% / slope_proxy 0.77%
- SILJ/SLV: gap 8.43% / slope_proxy 2.31%
- Gold breadth proxy: above50 30.77%, above200 23.08%, count 13
- Silver breadth proxy: above50 30.77%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.82 | RSI14: 59.04 | ATR14%: 4.07%
- MA20/50/200 gap: 4.66% / 2.98% / -3.17%
- 5D return: 2.62% | 20D drawdown: 0.00% | vol_ratio: 0.02
- RS vs GDXJ: gap 4.95% / slope_proxy 9.96%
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
- close: 3.83 | RSI14: 41.38 | ATR14%: 4.61%
- MA20/50/200 gap: -0.74% / -15.85% / -37.34%
- 5D return: 0.26% | 20D drawdown: -6.59% | vol_ratio: 0.04
- RS vs GDXJ: gap -18.12% / slope_proxy -3.47%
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
- close: 0.56 | RSI14: 40.00 | ATR14%: 7.21%
- MA20/50/200 gap: -1.97% / -19.16% / -52.17%
- 5D return: 5.66% | 20D drawdown: -12.50% | vol_ratio: 0.05
- RS vs GDXJ: gap -20.47% / slope_proxy -12.89%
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
- close: 1.13 | RSI14: 34.09 | ATR14%: 8.82%
- MA20/50/200 gap: -3.25% / -20.97% / -39.10%
- 5D return: -0.88% | 20D drawdown: -11.72% | vol_ratio: 0.10
- RS vs GDXJ: gap -23.33% / slope_proxy -9.27%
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
- close: 8.81 | RSI14: 54.88 | ATR14%: 5.77%
- MA20/50/200 gap: 7.83% / 15.11% / 10.01%
- 5D return: 13.30% | 20D drawdown: 0.00% | vol_ratio: 0.09
- RS vs SILJ: gap 20.55% / slope_proxy 5.48%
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
- close: 3.36 | RSI14: 51.44 | ATR14%: 5.16%
- MA20/50/200 gap: 5.05% / 6.84% / -2.32%
- 5D return: 3.23% | 20D drawdown: 0.00% | vol_ratio: 0.07
- RS vs SILJ: gap 12.38% / slope_proxy 8.53%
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
- close: 8.53 | RSI14: 68.09 | ATR14%: 5.33%
- MA20/50/200 gap: 14.28% / 14.60% / -3.22%
- 5D return: 3.27% | 20D drawdown: -2.74% | vol_ratio: 0.05
- RS vs SILJ: gap 20.29% / slope_proxy 24.51%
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

### AYA (Aya Gold & Silver)
- Style: **품질형 은광 코어** | Static rank: 1 | Risk: Medium | Max signal: ENTRY
- close: 22.70 | RSI14: 46.49 | ATR14%: 4.68%
- MA20/50/200 gap: 0.16% / -1.79% / 4.78%
- 5D return: 0.58% | 20D drawdown: -6.55% | vol_ratio: 0.04
- RS vs SILJ: gap 2.99% / slope_proxy -0.34%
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

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 11.77 | RSI14: 31.65 | ATR14%: 4.02%
- MA20/50/200 gap: -3.43% / -9.75% / -28.48%
- 5D return: 2.04% | 20D drawdown: -11.41% | vol_ratio: 0.03
- RS vs SILJ: gap -6.88% / slope_proxy -2.66%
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
- close: 2.17 | RSI14: 44.75 | ATR14%: 7.01%
- MA20/50/200 gap: 4.55% / -14.78% / -52.59%
- 5D return: 7.14% | 20D drawdown: -5.02% | vol_ratio: 0.06
- RS vs SILJ: gap -15.97% / slope_proxy -2.20%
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
- close: 17.57 | RSI14: 48.74 | ATR14%: 6.51%
- MA20/50/200 gap: 1.93% / 5.25% / -30.22%
- 5D return: 0.17% | 20D drawdown: -6.09% | vol_ratio: 0.06
- RS vs SILJ: gap 11.07% / slope_proxy 11.72%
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
- close: 4.01 | RSI14: 44.94 | ATR14%: 5.49%
- MA20/50/200 gap: 1.08% / -6.04% / -32.39%
- 5D return: 1.26% | 20D drawdown: -4.98% | vol_ratio: 0.10
- RS vs SILJ: gap -2.88% / slope_proxy -2.16%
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
