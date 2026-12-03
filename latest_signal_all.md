# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **⏸ QLD/TIGER 레버리지 대기**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **🟡 Precious miners watch/add-on candidates: AYA**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-03 22:36:02**
- 데이터 기준일(일봉): **2026-12-03**
- 데이터 기준일(주봉): **2026-11-30**
- VXN 기준일: **2026-12-02** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,500,000원** (75%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **500,000원** (25%)

## Weekly gate: 큰 환경

- QQQ close: 672.16
- Weekly RSI14: **47.42**
- 52W MA: 668.46 / gap: **0.55%**
- 104W MA gap: **11.39%**
- 52W MA 13W slope: **3.61%**
- VXN: **26.46** / 5D change: -9.96

## Daily trigger: 실제 매수 타이밍

- QQQ close: 672.16
- Daily RSI14: **50.36**
- 20D gap: **1.93%**
- 50D gap: **-3.98%**
- 200D gap: **-1.74%**
- MACD hist: 4.5735 / change: 0.9475
- ATR14%: **2.77%**
- 20D high drawdown: **-2.64%**

## Checks

- weekly_good: **False**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **False**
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

- 데이터 기준일(주가): **2026-12-03**
- 실행시간(UTC): **2026-12-03 22:35:28**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.48 / 4주 변화 16.0 bp
- IG OAS (BAMLC0A0CM): 0.94 / 4주 변화 3.0 bp
- 10Y Real Yield (DFII10): 2.91 / 4주 변화 27.0 bp
- VIX (VIXCLS): 18.38
- NFCI: -0.407

## VRT 신규진입 룰
- ratio (VRT/SRVR): 7.584501
- MA60: 7.758949
- gap: -2.25%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.344118
- MA60: 0.387904
- gap: -11.29%
- MA60_slope_proxy: -0.027231
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-03**
- 실행시간(UTC): **2026-12-03 22:35:31**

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
- TERM_SPREAD_10Y_POLICY: 123.48 bp / 4주 변화 -22.5 bp
- CURVE_10s5s: 32.19 bp / 4주 변화 -3.25 bp

## NWG Price
- close: 586.6
- MA50: 624.208 / gap50: -6.02%
- MA200: 629.1879 / gap200: -6.77%

## Relative Strength
- RS vs FTSE gap: -9.88% / slope_proxy: -0.002918
- RS vs Peers gap: -1.99% / slope_proxy: 0.00499

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-03 22:35:38**

## Commodity Regime

- WTI ref (CL=F): 84.36 / 5D 0.81%
- Brent ref (BZ=F): 90.15 / 5D -4.71%
- Brent Tier: **>=90**
- Brent-WTI spread: 5.79
- Gas ref (NG=F): 3.68 / 5D 12.66%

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

- close: 55.00
- MA20 / MA60 / MA200: 55.57 / 58.63 / 57.04
- gap20 / gap60: -1.03% / -6.19%
- 5D return: 1.95%
- 20D high/low: 58.75 / 52.70

### Relative Strength

- ratio: 0.875378
- ratio_MA60: 0.911670
- ratio_gap: -3.98%
- ratio_slope_proxy(20d): -0.017697

### Volume (if available)

- volume: 5565073.00
- volume_MA20: 10673358.65
- volume_ratio: 0.52

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.48
- MA20 / MA60 / MA200: 17.16 / 20.86 / 19.05
- gap20 / gap60: -3.98% / -20.98%
- 5D return: 2.68%
- 20D high/low: 18.80 / 15.67

### Relative Strength

- ratio: 0.525510
- ratio_MA60: 0.576806
- ratio_gap: -8.89%
- ratio_slope_proxy(20d): 0.007443

### Volume (if available)

- volume: 16809507.00
- volume_MA20: 21526690.35
- volume_ratio: 0.78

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

- close: 4.89
- MA20 / MA60 / MA200: 5.07 / 5.52 / 5.86
- gap20 / gap60: -3.62% / -11.35%
- 5D return: -2.78%
- 20D high/low: 5.54 / 4.64

### Relative Strength

- ratio: 0.013423
- ratio_MA60: 0.014481
- ratio_gap: -7.31%
- ratio_slope_proxy(20d): 0.000127

### Volume (if available)

- volume: 66325653.00
- volume_MA20: 60829427.65
- volume_ratio: 1.09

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

- close: 12.61
- MA20 / MA60 / MA200: 12.27 / 13.10 / 13.01
- gap20 / gap60: 2.80% / -3.76%
- 5D return: 7.41%
- 20D high/low: 13.26 / 11.52

### Relative Strength

- ratio: 0.038979
- ratio_MA60: 0.045559
- ratio_gap: -14.44%
- ratio_slope_proxy(20d): -0.003474

### Volume (if available)

- volume: 11193088.00
- volume_MA20: 11184474.40
- volume_ratio: 1.00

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

- 데이터 기준일(주가): **2026-12-03**
- 실행시간(UTC): **2026-12-03 22:35:47**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 16.0 bp / latest 3.48
- IG OAS 4주 변화: 3.0 bp / latest 0.94
- 10Y Real Yield 4주 변화: 27.0 bp / latest 2.91
- VIX: 18.38
- NFCI: -0.407

### Leadership ratios
- SILJ/SLV gap: 6.18% / slope_proxy: 0.002034
- GDXJ/GLD gap: -0.81% / slope_proxy: -0.011249

## VZLA (Vizsla Silver)
- close: 3.26 | RSI14: 55.196053 | ATR14%: 6.38%
- MA20 gap: 6.97% | MA50 gap: -0.09% | MA200 gap: -6.84%
- vol_ratio(Volume/Vol20): 0.891878 | gap_open: 2.50%
- RS vs SILJ gap: 8.06% / slope_proxy: 0.004172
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
- close: 8.57 | RSI14: 59.487059 | ATR14%: 7.37%
- MA20 gap: 15.02% | MA50 gap: 8.75% | MA200 gap: 3.93%
- vol_ratio(Volume/Vol20): 1.410108 | gap_open: 3.43%
- SilverMarginGate: SI=46.115002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 18.48% / slope_proxy: 0.011729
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
- close: 17.860001 | RSI14: 57.023559 | ATR14%: 8.36%
- MA20 gap: 10.22% | MA50 gap: 4.13% | MA200 gap: -34.54%
- vol_ratio(Volume/Vol20): 0.531466 | gap_open: 5.21%
- RS vs SILJ gap: 12.54% / slope_proxy: -0.022596
- RS vs GDXJ gap: 9.59% / slope_proxy: -0.009661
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

- 실행시간(UTC): **2026-12-03 22:36:00**
- 데이터 기준일(주가): **2026-12-03**

## Verdict
**🟡 Precious miners watch/add-on candidates: AYA**

## Regime / 공통 게이트

- RiskGreen: **True**
- RealYieldHeadwind: **True**
- GoldUptrend(GC=F/GLD): **False**
- SilverUptrend(SI=F/SLV): **False**
- GoldMinerLeadership(GDX/GLD or GDXJ/GLD): **True**
- SilverMinerLeadership(SILJ/SLV): **True**
- GoldBreadthProxy >=45% above MA50: **False**
- SilverBreadthProxy >=45% above MA50: **False**

### Macro (FRED, if available)

- HY OAS: 3.48 / 4주 변화 0.16 bp-ish / 2026-12-02
- IG OAS: 0.94 / 4주 변화 0.03 bp-ish / 2026-12-02
- 10Y Real Yield: 2.91 / 4주 변화 0.29 bp-ish / 2026-12-02
- VIX: 18.38 / 4주 변화 1.77 / 2026-12-02
- NFCI: -0.41 / 4주 변화 0.11 / 2026-11-27

### Leadership ratios

- GDX/GLD: gap 2.98% / slope_proxy 3.55%
- GDXJ/GLD: gap -0.81% / slope_proxy 2.05%
- SILJ/SLV: gap 6.18% / slope_proxy 5.47%
- Gold breadth proxy: above50 23.08%, above200 23.08%, count 13
- Silver breadth proxy: above50 15.38%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.51 | RSI14: 48.62 | ATR14%: 5.48%
- MA20/50/200 gap: 4.42% / -7.36% / -7.17%
- 5D return: 13.96% | 20D drawdown: -10.60% | vol_ratio: 0.64
- RS vs GDXJ: gap -2.71% / slope_proxy 3.08%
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
- close: 4.10 | RSI14: 41.75 | ATR14%: 7.58%
- MA20/50/200 gap: -2.89% / -25.35% / -36.82%
- 5D return: 12.64% | 20D drawdown: -30.39% | vol_ratio: 0.54
- RS vs GDXJ: gap -23.50% / slope_proxy -18.20%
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
- close: 0.60 | RSI14: 31.82 | ATR14%: 10.24%
- MA20/50/200 gap: -9.84% / -28.28% / -52.80%
- 5D return: -4.76% | 20D drawdown: -33.33% | vol_ratio: 1.07
- RS vs GDXJ: gap -29.46% / slope_proxy -20.49%
- FundamentalScore: 70 | TechnicalScore: 30 | RegimeScore: 55 | OverallScore: **53.0**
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
- close: 1.28 | RSI14: 36.73 | ATR14%: 10.55%
- MA20/50/200 gap: -7.75% / -27.04% / -33.22%
- 5D return: 4.07% | 20D drawdown: -28.89% | vol_ratio: 1.11
- RS vs GDXJ: gap -25.93% / slope_proxy -15.71%
- FundamentalScore: 55 | TechnicalScore: 30 | RegimeScore: 55 | OverallScore: **46.2**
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
- close: 23.52 | RSI14: 52.38 | ATR14%: 6.63%
- MA20/50/200 gap: 6.33% / -3.56% / 9.96%
- 5D return: 18.43% | 20D drawdown: -12.14% | vol_ratio: 0.92
- RS vs SILJ: gap 5.40% / slope_proxy 2.64%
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
- close: 8.57 | RSI14: 63.43 | ATR14%: 8.06%
- MA20/50/200 gap: 15.02% / 8.75% / 3.93%
- 5D return: 14.11% | 20D drawdown: -0.81% | vol_ratio: 1.41
- RS vs SILJ: gap 18.48% / slope_proxy 25.52%
- FundamentalScore: 74 | TechnicalScore: 65 | RegimeScore: 55 | OverallScore: **67.1**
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
- close: 3.26 | RSI14: 53.98 | ATR14%: 6.69%
- MA20/50/200 gap: 6.97% / -0.09% / -6.84%
- 5D return: 13.99% | 20D drawdown: -6.86% | vol_ratio: 0.89
- RS vs SILJ: gap 8.06% / slope_proxy 9.49%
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
- close: 12.89 | RSI14: 46.38 | ATR14%: 5.74%
- MA20/50/200 gap: 1.79% / -11.01% / -25.27%
- 5D return: 14.27% | 20D drawdown: -16.35% | vol_ratio: 1.56
- RS vs SILJ: gap -4.44% / slope_proxy -4.43%
- FundamentalScore: 78 | TechnicalScore: 30 | RegimeScore: 55 | OverallScore: **56.6**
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

### EXK (Endeavour Silver)
- Style: **밸류/베타 균형형 은광** | Static rank: 2 | Risk: Medium | Max signal: ENTRY
- close: 7.13 | RSI14: 42.08 | ATR14%: 6.79%
- MA20/50/200 gap: 1.35% / -7.85% / -22.27%
- 5D return: 16.12% | 20D drawdown: -14.51% | vol_ratio: 0.80
- RS vs SILJ: gap -1.10% / slope_proxy 0.65%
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

### USAS (Americas Gold and Silver)
- Style: **고품위 북미/antimony 옵션** | Static rank: 5 | Risk: Medium-High | Max signal: ENTRY
- close: 2.27 | RSI14: 32.67 | ATR14%: 8.84%
- MA20/50/200 gap: -5.98% / -30.14% / -55.41%
- 5D return: 18.85% | 20D drawdown: -31.00% | vol_ratio: 1.12
- RS vs SILJ: gap -26.34% / slope_proxy -17.56%
- FundamentalScore: 68 | TechnicalScore: 30 | RegimeScore: 55 | OverallScore: **52.1**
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
- close: 17.86 | RSI14: 53.94 | ATR14%: 8.20%
- MA20/50/200 gap: 10.22% / 4.13% / -34.54%
- 5D return: 30.17% | 20D drawdown: -16.03% | vol_ratio: 0.53
- RS vs SILJ: gap 12.54% / slope_proxy 12.43%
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
- close: 4.16 | RSI14: 45.08 | ATR14%: 6.56%
- MA20/50/200 gap: 1.12% / -12.25% / -33.80%
- 5D return: 12.74% | 20D drawdown: -15.27% | vol_ratio: 0.85
- RS vs SILJ: gap -6.16% / slope_proxy -2.69%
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
