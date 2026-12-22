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

- 실행시간(UTC): **2026-12-22 03:01:33**
- 데이터 기준일(일봉): **2026-12-21**
- 데이터 기준일(주봉): **2026-12-21**
- VXN 기준일: **2026-12-18** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 677.99
- Weekly RSI14: **49.52**
- 52W MA: 669.85 / gap: **1.21%**
- 104W MA gap: **11.80%**
- 52W MA 13W slope: **2.76%**
- VXN: **23.53** / 5D change: -7.49

## Daily trigger: 실제 매수 타이밍

- QQQ close: 677.99
- Daily RSI14: **56.52**
- 20D gap: **4.19%**
- 50D gap: **0.37%**
- 200D gap: **-1.10%**
- MACD hist: 5.4980 / change: 1.2442
- ATR14%: **2.52%**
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

- 데이터 기준일(주가): **2026-12-21**
- 실행시간(UTC): **2026-12-22 03:00:43**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.65 / 4주 변화 -11.0 bp
- IG OAS (BAMLC0A0CM): 0.97 / 4주 변화 -1.0 bp
- 10Y Real Yield (DFII10): 2.84 / 4주 변화 7.0 bp
- VIX (VIXCLS): 17.39
- NFCI: -0.433

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.888418
- MA60: 7.425194
- gap: -7.23%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.375378
- MA60: 0.376118
- gap: -0.20%
- MA60_slope_proxy: -0.021513
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-21**
- 실행시간(UTC): **2026-12-22 03:00:45**

## ⚠️ DATA WARNING
일부 데이터 수집에 실패하여 최근 사용 가능한 값(캐시 포함)을 사용했습니다.

- BoE LPMVQJW failed (HTTPSConnectionPool(host='www.bankofengland.co.uk', port=443): Read timed out. (read timeout=20)), using cached values if available.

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
- close: 578.8
- MA50: 605.06 / gap50: -4.34%
- MA200: 627.9336 / gap200: -7.82%

## Relative Strength
- RS vs FTSE gap: -5.81% / slope_proxy: -0.003365
- RS vs Peers gap: 3.04% / slope_proxy: 0.010316

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-22 03:01:14**

## Commodity Regime

- WTI ref (CL=F): 81.60 / 5D 5.26%
- Brent ref (BZ=F): 88.57 / 5D 4.47%
- Brent Tier: **80-90**
- Brent-WTI spread: 6.97
- Gas ref (NG=F): 3.51 / 5D -10.81%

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

- close: 50.98
- MA20 / MA60 / MA200: 52.46 / 56.78 / 56.72
- gap20 / gap60: -2.82% / -10.22%
- 5D return: 3.77%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.841949
- ratio_MA60: 0.897219
- ratio_gap: -6.16%
- ratio_slope_proxy(20d): -0.023574

### Volume (if available)

- volume: 7585500.00
- volume_MA20: 9012820.00
- volume_ratio: 0.84

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.41
- MA20 / MA60 / MA200: 15.93 / 19.42 / 18.60
- gap20 / gap60: 3.01% / -15.49%
- 5D return: 6.42%
- 20D high/low: 16.45 / 15.14

### Relative Strength

- ratio: 0.544640
- ratio_MA60: 0.576683
- ratio_gap: -5.56%
- ratio_slope_proxy(20d): -0.006894

### Volume (if available)

- volume: 13810500.00
- volume_MA20: 21011480.00
- volume_ratio: 0.66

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

- close: 4.93
- MA20 / MA60 / MA200: 4.80 / 5.34 / 5.76
- gap20 / gap60: 2.71% / -7.61%
- 5D return: 14.92%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.014282
- ratio_MA60: 0.014715
- ratio_gap: -2.94%
- ratio_slope_proxy(20d): -0.000005

### Volume (if available)

- volume: 39820900.00
- volume_MA20: 74015640.00
- volume_ratio: 0.54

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

- close: 11.17
- MA20 / MA60 / MA200: 11.53 / 12.43 / 13.00
- gap20 / gap60: -3.12% / -10.15%
- 5D return: 6.48%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.035429
- ratio_MA60: 0.042017
- ratio_gap: -15.68%
- ratio_slope_proxy(20d): -0.004898

### Volume (if available)

- volume: 16086800.00
- volume_MA20: 13010005.00
- volume_ratio: 1.24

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

- 데이터 기준일(주가): **2026-12-21**
- 실행시간(UTC): **2026-12-22 03:01:19**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -11.0 bp / latest 3.65
- IG OAS 4주 변화: -1.0 bp / latest 0.97
- 10Y Real Yield 4주 변화: 7.0 bp / latest 2.84
- VIX: 17.39
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 8.81% / slope_proxy: 0.008661
- GDXJ/GLD gap: 0.20% / slope_proxy: -0.01127

## VZLA (Vizsla Silver)
- close: 3.27 | RSI14: 54.71945 | ATR14%: 5.89%
- MA20 gap: 5.04% | MA50 gap: 4.05% | MA200 gap: -5.12%
- vol_ratio(Volume/Vol20): 1.149488 | gap_open: 0.31%
- RS vs SILJ gap: 11.93% / slope_proxy: 0.004779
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
- close: 8.26 | RSI14: 55.218602 | ATR14%: 7.12%
- MA20 gap: 3.78% | MA50 gap: 7.93% | MA200 gap: 2.74%
- vol_ratio(Volume/Vol20): 0.748789 | gap_open: 0.47%
- SilverMarginGate: SI=42.110001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 16.03% / slope_proxy: 0.020952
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
- close: 16.27 | RSI14: 46.364892 | ATR14%: 8.02%
- MA20 gap: -2.43% | MA50 gap: -2.68% | MA200 gap: -36.36%
- vol_ratio(Volume/Vol20): 0.667215 | gap_open: 0.99%
- RS vs SILJ gap: 5.16% / slope_proxy: 0.020443
- RS vs GDXJ gap: 3.08% / slope_proxy: 0.000626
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

- 실행시간(UTC): **2026-12-22 03:01:31**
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

- HY OAS: 3.65 / 4주 변화 -0.11 bp-ish / 2026-12-18
- IG OAS: 0.97 / 4주 변화 -0.01 bp-ish / 2026-12-18
- 10Y Real Yield: 2.84 / 4주 변화 -0.04 bp-ish / 2026-12-18
- VIX: 17.39 / 4주 변화 -18.50 / 2026-12-18
- NFCI: -0.43 / 4주 변화 0.10 / 2026-12-11

### Leadership ratios

- GDX/GLD: gap 1.17% / slope_proxy 5.59%
- GDXJ/GLD: gap 0.16% / slope_proxy 7.96%
- SILJ/SLV: gap 8.81% / slope_proxy 11.19%
- Gold breadth proxy: above50 23.08%, above200 23.08%, count 13
- Silver breadth proxy: above50 23.08%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.53 | RSI14: 61.14 | ATR14%: 4.30%
- MA20/50/200 gap: 3.17% / -1.76% / -6.73%
- 5D return: 2.17% | 20D drawdown: -3.46% | vol_ratio: 1.04
- RS vs GDXJ: gap 3.10% / slope_proxy 8.87%
- FundamentalScore: 88 | TechnicalScore: 55 | RegimeScore: 55 | OverallScore: **69.8**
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
- close: 3.68 | RSI14: 39.58 | ATR14%: 5.23%
- MA20/50/200 gap: -3.40% / -21.94% / -40.52%
- 5D return: 2.22% | 20D drawdown: -10.24% | vol_ratio: 0.88
- RS vs GDXJ: gap -21.50% / slope_proxy -0.97%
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
- close: 0.55 | RSI14: 41.94 | ATR14%: 7.66%
- MA20/50/200 gap: -4.31% / -23.15% / -53.71%
- 5D return: 1.85% | 20D drawdown: -14.06% | vol_ratio: 0.23
- RS vs GDXJ: gap -22.31% / slope_proxy -14.65%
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
- close: 1.09 | RSI14: 39.58 | ATR14%: 10.22%
- MA20/50/200 gap: -8.44% / -26.74% / -41.67%
- 5D return: -0.91% | 20D drawdown: -18.05% | vol_ratio: 0.60
- RS vs GDXJ: gap -26.60% / slope_proxy -21.32%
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
- close: 22.40 | RSI14: 49.75 | ATR14%: 5.31%
- MA20/50/200 gap: 1.01% / -3.99% / 3.73%
- 5D return: 1.73% | 20D drawdown: -7.78% | vol_ratio: 0.66
- RS vs SILJ: gap 3.62% / slope_proxy 10.31%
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
- close: 8.26 | RSI14: 45.15 | ATR14%: 6.70%
- MA20/50/200 gap: 3.78% / 7.93% / 2.74%
- 5D return: 14.25% | 20D drawdown: -4.40% | vol_ratio: 0.75
- RS vs SILJ: gap 16.03% / slope_proxy 11.18%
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
- close: 3.27 | RSI14: 55.00 | ATR14%: 5.49%
- MA20/50/200 gap: 5.04% / 4.05% / -5.12%
- 5D return: 8.64% | 20D drawdown: -1.51% | vol_ratio: 1.15
- RS vs SILJ: gap 11.93% / slope_proxy 10.19%
- FundamentalScore: 72 | TechnicalScore: 55 | RegimeScore: 55 | OverallScore: **62.6**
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
- close: 8.77 | RSI14: 75.41 | ATR14%: 5.32%
- MA20/50/200 gap: 23.56% / 18.07% / -0.98%
- 5D return: 32.28% | 20D drawdown: 0.00% | vol_ratio: 1.03
- RS vs SILJ: gap 27.17% / slope_proxy 32.10%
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

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 11.54 | RSI14: 36.05 | ATR14%: 4.49%
- MA20/50/200 gap: -4.67% / -13.20% / -30.47%
- 5D return: -1.11% | 20D drawdown: -13.10% | vol_ratio: 0.66
- RS vs SILJ: gap -7.79% / slope_proxy -4.86%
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
- close: 2.04 | RSI14: 41.00 | ATR14%: 7.67%
- MA20/50/200 gap: -0.58% / -23.38% / -56.43%
- 5D return: 15.91% | 20D drawdown: -10.92% | vol_ratio: 0.55
- RS vs SILJ: gap -21.94% / slope_proxy -7.21%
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
- close: 16.27 | RSI14: 45.88 | ATR14%: 7.26%
- MA20/50/200 gap: -2.43% / -2.68% / -36.36%
- 5D return: -6.82% | 20D drawdown: -13.04% | vol_ratio: 0.67
- RS vs SILJ: gap 5.16% / slope_proxy 14.59%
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
- close: 3.85 | RSI14: 45.45 | ATR14%: 5.83%
- MA20/50/200 gap: -1.72% / -11.31% / -35.73%
- 5D return: 5.19% | 20D drawdown: -8.77% | vol_ratio: 0.71
- RS vs SILJ: gap -5.72% / slope_proxy -3.14%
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
