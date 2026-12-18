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

- 실행시간(UTC): **2026-12-18 15:05:38**
- 데이터 기준일(일봉): **2026-12-18**
- 데이터 기준일(주봉): **2026-12-14**
- VXN 기준일: **2026-12-17** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 665.54
- Weekly RSI14: **47.07**
- 52W MA: 669.68 / gap: **-0.62%**
- 104W MA gap: **9.86%**
- 52W MA 13W slope: **3.02%**
- VXN: **27.11** / 5D change: -7.03

## Daily trigger: 실제 매수 타이밍

- QQQ close: 665.55
- Daily RSI14: **52.70**
- 20D gap: **2.75%**
- 50D gap: **-1.82%**
- 200D gap: **-3.02%**
- MACD hist: 3.4732 / change: 1.2795
- ATR14%: **2.58%**
- 20D high drawdown: **-0.98%**

## Checks

- weekly_good: **False**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **False**
- daily_a: **False**
- daily_b: **False**
- daily_overheated: **True**
- rebound_after_panic: **True**

## Why

- 일봉도 단기 과열 또는 고점 근처라 QLD 추격매수 부적합
- VXN이 24 초과라 레버리지 비중 확대에는 불리

## Rule note

- 이 알림은 월 신규 적립금 배분 판단용입니다. 기존 보유분을 자동 매도하라는 뜻이 아닙니다.
- QLD 및 국내 레버리지 ETF는 일간 2배 구조라 장기 누적성과가 단순 2배와 다를 수 있습니다.
- 한국 상장 레버리지 ETF는 한국장/미국장 시차 때문에 장중 괴리가 생길 수 있으므로 시장가보다 지정가가 안전합니다.

---

## Core report

# Daily Signal Monitor

- 데이터 기준일(주가): **2026-12-18**
- 실행시간(UTC): **2026-12-18 15:00:41**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.89 / 4주 변화 42.0 bp
- IG OAS (BAMLC0A0CM): 1.03 / 4주 변화 10.0 bp
- 10Y Real Yield (DFII10): 2.81 / 4주 변화 -7.0 bp
- VIX (VIXCLS): 20.38
- NFCI: -0.433

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.677427
- MA60: 7.454414
- gap: -10.42%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.37604
- MA60: 0.376144
- gap: -0.03%
- MA60_slope_proxy: -0.022364
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-18**
- 실행시간(UTC): **2026-12-18 15:01:29**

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
- TERM_SPREAD_10Y_POLICY: 92.87 bp / 4주 변화 -33.93 bp
- CURVE_10s5s: 35.5 bp / 4주 변화 1.14 bp

## NWG Price
- close: 577.2
- MA50: 605.028 / gap50: -4.60%
- MA200: 627.9256 / gap200: -8.08%

## Relative Strength
- RS vs FTSE gap: -5.84% / slope_proxy: -0.003366
- RS vs Peers gap: 3.07% / slope_proxy: 0.01032

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-18 15:02:11**

## Commodity Regime

- WTI ref (CL=F): 80.88 / 5D 4.77%
- Brent ref (BZ=F): 87.97 / 5D 3.77%
- Brent Tier: **80-90**
- Brent-WTI spread: 7.09
- Gas ref (NG=F): 3.56 / 5D -10.25%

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

- close: 49.72
- MA20 / MA60 / MA200: 52.57 / 56.87 / 56.73
- gap20 / gap60: -5.42% / -12.57%
- 5D return: -0.78%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.835349
- ratio_MA60: 0.892536
- ratio_gap: -6.41%
- ratio_slope_proxy(20d): -0.023156

### Volume (if available)

- volume: 1572648.00
- volume_MA20: 8460152.40
- volume_ratio: 0.19

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 15.98
- MA20 / MA60 / MA200: 15.88 / 19.47 / 18.60
- gap20 / gap60: 0.64% / -17.92%
- 5D return: 2.73%
- 20D high/low: 16.45 / 15.14

### Relative Strength

- ratio: 0.545098
- ratio_MA60: 0.576925
- ratio_gap: -5.52%
- ratio_slope_proxy(20d): -0.005801

### Volume (if available)

- volume: 1171691.00
- volume_MA20: 20835174.55
- volume_ratio: 0.06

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
- MA20 / MA60 / MA200: 4.78 / 5.34 / 5.76
- gap20 / gap60: -0.02% / -10.52%
- 5D return: 6.94%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.013954
- ratio_MA60: 0.014426
- ratio_gap: -3.27%
- ratio_slope_proxy(20d): -0.000007

### Volume (if available)

- volume: 6810349.00
- volume_MA20: 70080457.45
- volume_ratio: 0.10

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

- close: 10.97
- MA20 / MA60 / MA200: 11.55 / 12.45 / 13.00
- gap20 / gap60: -5.01% / -11.86%
- 5D return: 3.44%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.035238
- ratio_MA60: 0.042186
- ratio_gap: -16.47%
- ratio_slope_proxy(20d): -0.004912

### Volume (if available)

- volume: 1479644.00
- volume_MA20: 11706207.20
- volume_ratio: 0.13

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

- 데이터 기준일(주가): **2026-12-18**
- 실행시간(UTC): **2026-12-18 15:03:51**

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
- VIX: 20.38
- NFCI: -0.433

### Leadership ratios
- SILJ/SLV gap: 5.68% / slope_proxy: 0.007093
- GDXJ/GLD gap: -2.54% / slope_proxy: -0.012038

## VZLA (Vizsla Silver)
- close: 3.195 | RSI14: 52.129572 | ATR14%: 5.82%
- MA20 gap: 4.08% | MA50 gap: 1.50% | MA200 gap: -7.39%
- vol_ratio(Volume/Vol20): 0.090481 | gap_open: 1.54%
- RS vs SILJ gap: 12.38% / slope_proxy: 0.004609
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
- close: 7.8 | RSI14: 50.906977 | ATR14%: 6.90%
- MA20 gap: -0.23% | MA50 gap: 1.88% | MA200 gap: -3.05%
- vol_ratio(Volume/Vol20): 0.175722 | gap_open: 3.08%
- SilverMarginGate: SI=42.485001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 12.87% / slope_proxy: 0.019983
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
- close: 16.330999 | RSI14: 46.776653 | ATR14%: 8.26%
- MA20 gap: -0.87% | MA50 gap: -2.61% | MA200 gap: -36.40%
- vol_ratio(Volume/Vol20): 0.151467 | gap_open: 5.30%
- RS vs SILJ gap: 8.33% / slope_proxy: 0.018286
- RS vs GDXJ gap: 5.84% / slope_proxy: 5.2e-05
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

- 실행시간(UTC): **2026-12-18 15:05:28**
- 데이터 기준일(주가): **2026-12-18**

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
- VIX: 20.38 / 4주 변화 -8.06 / 2026-12-17
- NFCI: -0.43 / 4주 변화 0.10 / 2026-12-11

### Leadership ratios

- GDX/GLD: gap -0.30% / slope_proxy 7.39%
- GDXJ/GLD: gap -2.53% / slope_proxy 9.08%
- SILJ/SLV: gap 5.71% / slope_proxy 8.55%
- Gold breadth proxy: above50 15.38%, above200 23.08%, count 13
- Silver breadth proxy: above50 23.08%, above200 0.00%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.48 | RSI14: 60.56 | ATR14%: 4.34%
- MA20/50/200 gap: 3.54% / -2.87% / -7.35%
- 5D return: 0.81% | 20D drawdown: -4.10% | vol_ratio: 0.10
- RS vs GDXJ: gap 4.68% / slope_proxy 9.55%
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
- close: 3.68 | RSI14: 39.04 | ATR14%: 5.28%
- MA20/50/200 gap: -3.03% / -23.00% / -40.74%
- 5D return: -1.87% | 20D drawdown: -10.24% | vol_ratio: 0.22
- RS vs GDXJ: gap -20.33% / slope_proxy -0.09%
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
- close: 0.51 | RSI14: 35.48 | ATR14%: 7.70%
- MA20/50/200 gap: -11.34% / -29.59% / -57.28%
- 5D return: -5.56% | 20D drawdown: -20.31% | vol_ratio: 0.36
- RS vs GDXJ: gap -27.06% / slope_proxy -20.33%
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
- close: 1.17 | RSI14: 47.83 | ATR14%: 8.73%
- MA20/50/200 gap: -2.70% / -22.56% / -37.54%
- 5D return: 6.36% | 20D drawdown: -12.03% | vol_ratio: 0.23
- RS vs GDXJ: gap -20.28% / slope_proxy -8.61%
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
- close: 21.51 | RSI14: 46.83 | ATR14%: 5.46%
- MA20/50/200 gap: -1.82% / -8.17% / -0.28%
- 5D return: -4.61% | 20D drawdown: -11.45% | vol_ratio: 0.10
- RS vs SILJ: gap 2.14% / slope_proxy 10.54%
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

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 7.80 | RSI14: 34.21 | ATR14%: 6.17%
- MA20/50/200 gap: -0.23% / 1.88% / -3.05%
- 5D return: 3.72% | 20D drawdown: -9.72% | vol_ratio: 0.18
- RS vs SILJ: gap 12.84% / slope_proxy 13.10%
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
- close: 3.19 | RSI14: 54.62 | ATR14%: 5.22%
- MA20/50/200 gap: 4.08% / 1.50% / -7.39%
- 5D return: 2.40% | 20D drawdown: -3.77% | vol_ratio: 0.09
- RS vs SILJ: gap 12.35% / slope_proxy 17.44%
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
- close: 8.27 | RSI14: 72.30 | ATR14%: 5.21%
- MA20/50/200 gap: 19.31% / 11.41% / -6.79%
- 5D return: 20.83% | 20D drawdown: 0.00% | vol_ratio: 0.17
- RS vs SILJ: gap 23.49% / slope_proxy 29.74%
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
- close: 11.28 | RSI14: 36.03 | ATR14%: 4.53%
- MA20/50/200 gap: -6.26% / -15.81% / -32.21%
- 5D return: -7.08% | 20D drawdown: -15.06% | vol_ratio: 0.06
- RS vs SILJ: gap -7.77% / slope_proxy -4.23%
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
- close: 1.97 | RSI14: 37.91 | ATR14%: 7.85%
- MA20/50/200 gap: -3.81% / -27.43% / -58.30%
- 5D return: 2.88% | 20D drawdown: -14.19% | vol_ratio: 0.09
- RS vs SILJ: gap -23.62% / slope_proxy -8.59%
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
- close: 16.33 | RSI14: 48.03 | ATR14%: 7.30%
- MA20/50/200 gap: -0.87% / -2.61% / -36.40%
- 5D return: -6.68% | 20D drawdown: -12.72% | vol_ratio: 0.15
- RS vs SILJ: gap 8.30% / slope_proxy 15.67%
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
- close: 3.87 | RSI14: 44.44 | ATR14%: 5.49%
- MA20/50/200 gap: -0.65% / -11.60% / -35.69%
- 5D return: 0.91% | 20D drawdown: -8.41% | vol_ratio: 0.14
- RS vs SILJ: gap -3.13% / slope_proxy 0.35%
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
