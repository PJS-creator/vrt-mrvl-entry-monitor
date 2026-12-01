# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **🟡 QLD/TIGER 레버리지 소액만 허용**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **🟡 Precious miners watch/add-on candidates: AYA**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-01 22:35:55**
- 데이터 기준일(일봉): **2026-12-01**
- 데이터 기준일(주봉): **2026-11-30**
- VXN 기준일: **2026-11-30** / source: `FRED: VXNCLS`

## Verdict

**🟡 QLD/TIGER 레버리지 소액만 허용**
- Regime: **D: 급락 후 반등 확인, QLD 소액만**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,200,000원** (60%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **200,000원** (10%)
- 대기자금: **600,000원** (30%)

## Weekly gate: 큰 환경

- QQQ close: 670.01
- Weekly RSI14: **47.05**
- 52W MA: 668.42 / gap: **0.24%**
- 104W MA gap: **11.04%**
- 52W MA 13W slope: **3.61%**
- VXN: **30.46** / 5D change: -14.79

## Daily trigger: 실제 매수 타이밍

- QQQ close: 670.01
- Daily RSI14: **49.62**
- 20D gap: **1.31%**
- 50D gap: **-4.70%**
- 200D gap: **-1.96%**
- MACD hist: 2.6461 / change: 1.9188
- ATR14%: **2.98%**
- 20D high drawdown: **-3.17%**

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

- 데이터 기준일(주가): **2026-12-01**
- 실행시간(UTC): **2026-12-01 22:35:29**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.6 / 4주 변화 17.0 bp
- IG OAS (BAMLC0A0CM): 0.96 / 4주 변화 2.0 bp
- 10Y Real Yield (DFII10): 2.78 / 4주 변화 16.0 bp
- VIX (VIXCLS): 21.96
- NFCI: -0.444

## VRT 신규진입 룰
- ratio (VRT/SRVR): 7.550298
- MA60: 7.80645
- gap: -3.28%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.328966
- MA60: 0.389901
- gap: -15.63%
- MA60_slope_proxy: -0.026702
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-01**
- 실행시간(UTC): **2026-12-01 22:35:32**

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
- TERM_SPREAD_10Y_POLICY: 115.6 bp / 4주 변화 -34.37 bp
- CURVE_10s5s: 30.64 bp / 4주 변화 -4.94 bp

## NWG Price
- close: 596.8
- MA50: 627.884 / gap50: -4.95%
- MA200: 629.5044 / gap200: -5.20%

## Relative Strength
- RS vs FTSE gap: -7.64% / slope_proxy: -0.002905
- RS vs Peers gap: 0.43% / slope_proxy: 0.004164

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-01 22:35:39**

## Commodity Regime

- WTI ref (CL=F): 86.33 / 5D 7.68%
- Brent ref (BZ=F): 92.00 / 5D 2.94%
- Brent Tier: **>=90**
- Brent-WTI spread: 5.67
- Gas ref (NG=F): 3.51 / 5D 10.27%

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

- close: 55.86
- MA20 / MA60 / MA200: 55.90 / 58.80 / 56.95
- gap20 / gap60: -0.08% / -5.00%
- 5D return: 6.00%
- 20D high/low: 60.43 / 52.70

### Relative Strength

- ratio: 0.885402
- ratio_MA60: 0.913685
- ratio_gap: -3.10%
- ratio_slope_proxy(20d): -0.017976

### Volume (if available)

- volume: 8181936.00
- volume_MA20: 11092876.80
- volume_ratio: 0.74

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.87
- MA20 / MA60 / MA200: 17.53 / 21.00 / 19.03
- gap20 / gap60: -3.78% / -19.66%
- 5D return: 6.70%
- 20D high/low: 21.08 / 15.67

### Relative Strength

- ratio: 0.517326
- ratio_MA60: 0.577509
- ratio_gap: -10.42%
- ratio_slope_proxy(20d): 0.012376

### Volume (if available)

- volume: 17761407.00
- volume_MA20: 22803705.35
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

- close: 5.21
- MA20 / MA60 / MA200: 5.15 / 5.54 / 5.87
- gap20 / gap60: 1.23% / -6.00%
- 5D return: 11.09%
- 20D high/low: 5.90 / 4.64

### Relative Strength

- ratio: 0.014199
- ratio_MA60: 0.014477
- ratio_gap: -1.92%
- ratio_slope_proxy(20d): 0.000161

### Volume (if available)

- volume: 84999302.00
- volume_MA20: 57964590.10
- volume_ratio: 1.47

### Checks

- RISK_OK_STRICT: **True**
- OIL_TREND_UP: **False**
- OIH_TREND_UP: **False**
- RIG_BREAKOUT: **False**
- RIG_VOLUME_CONFIRM: **True**
- RIG_RELATIVE_OK: **True**

## VG

- **ENTRY**: **False**

### Trend

- close: 12.83
- MA20 / MA60 / MA200: 12.23 / 13.17 / 12.97
- gap20 / gap60: 4.88% / -2.61%
- 5D return: 8.00%
- 20D high/low: 13.26 / 11.52

### Relative Strength

- ratio: 0.040066
- ratio_MA60: 0.046055
- ratio_gap: -13.00%
- ratio_slope_proxy(20d): -0.003317

### Volume (if available)

- volume: 12244976.00
- volume_MA20: 11928133.80
- volume_ratio: 1.03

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

- 데이터 기준일(주가): **2026-12-01**
- 실행시간(UTC): **2026-12-01 22:35:45**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 17.0 bp / latest 3.6
- IG OAS 4주 변화: 2.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 16.0 bp / latest 2.78
- VIX: 21.96
- NFCI: -0.444

### Leadership ratios
- SILJ/SLV gap: 9.88% / slope_proxy: 0.001608
- GDXJ/GLD gap: -1.51% / slope_proxy: -0.01087

## VZLA (Vizsla Silver)
- close: 3.15 | RSI14: 52.097204 | ATR14%: 6.91%
- MA20 gap: 3.60% | MA50 gap: -4.56% | MA200 gap: -10.11%
- vol_ratio(Volume/Vol20): 0.599184 | gap_open: 1.30%
- RS vs SILJ gap: 7.94% / slope_proxy: 0.003815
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
- close: 8.61 | RSI14: 60.289174 | ATR14%: 7.31%
- MA20 gap: 17.59% | MA50 gap: 8.87% | MA200 gap: 4.32%
- vol_ratio(Volume/Vol20): 0.899733 | gap_open: 1.97%
- SilverMarginGate: SI=43.380001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 23.33% / slope_proxy: 0.009883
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
- close: 16.940001 | RSI14: 53.334853 | ATR14%: 9.25%
- MA20 gap: 4.96% | MA50 gap: -2.27% | MA200 gap: -38.35%
- vol_ratio(Volume/Vol20): 0.714813 | gap_open: 2.82%
- RS vs SILJ gap: 10.22% / slope_proxy: -0.031362
- RS vs GDXJ gap: 8.15% / slope_proxy: -0.011809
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

- 실행시간(UTC): **2026-12-01 22:35:54**
- 데이터 기준일(주가): **2026-12-01**

## Verdict
**🟡 Precious miners watch/add-on candidates: AYA**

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

- HY OAS: 3.60 / 4주 변화 0.17 bp-ish / 2026-11-30
- IG OAS: 0.96 / 4주 변화 0.02 bp-ish / 2026-11-30
- 10Y Real Yield: 2.78 / 4주 변화 0.15 bp-ish / 2026-11-30
- VIX: 21.96 / 4주 변화 0.81 / 2026-11-30
- NFCI: -0.44 / 4주 변화 0.07 / 2026-11-20

### Leadership ratios

- GDX/GLD: gap 2.77% / slope_proxy 9.42%
- GDXJ/GLD: gap -1.51% / slope_proxy 7.27%
- SILJ/SLV: gap 9.88% / slope_proxy 11.68%
- Gold breadth proxy: above50 7.69%, above200 7.69%, count 13
- Silver breadth proxy: above50 7.69%, above200 15.38%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.14 | RSI14: 36.97 | ATR14%: 5.70%
- MA20/50/200 gap: -1.00% / -13.15% / -11.72%
- 5D return: 10.87% | 20D drawdown: -15.00% | vol_ratio: 0.78
- RS vs GDXJ: gap -3.93% / slope_proxy -0.24%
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
- close: 3.98 | RSI14: 29.89 | ATR14%: 9.34%
- MA20/50/200 gap: -8.57% / -29.53% / -39.03%
- 5D return: 22.46% | 20D drawdown: -32.43% | vol_ratio: 0.44
- RS vs GDXJ: gap -23.71% / slope_proxy -19.69%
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
- close: 0.60 | RSI14: 27.91 | ATR14%: 10.48%
- MA20/50/200 gap: -12.79% / -30.72% / -53.31%
- 5D return: 9.09% | 20D drawdown: -33.33% | vol_ratio: 0.50
- RS vs GDXJ: gap -28.28% / slope_proxy -22.08%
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
- close: 1.19 | RSI14: 26.73 | ATR14%: 11.22%
- MA20/50/200 gap: -16.81% / -34.33% / -38.04%
- 5D return: -2.46% | 20D drawdown: -33.89% | vol_ratio: 0.78
- RS vs GDXJ: gap -29.45% / slope_proxy -24.18%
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
- close: 22.44 | RSI14: 40.95 | ATR14%: 7.19%
- MA20/50/200 gap: 0.89% / -8.91% / 5.24%
- 5D return: 19.68% | 20D drawdown: -16.17% | vol_ratio: 0.95
- RS vs SILJ: gap 3.91% / slope_proxy 0.26%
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
- close: 8.61 | RSI14: 58.78 | ATR14%: 7.64%
- MA20/50/200 gap: 17.59% / 8.87% / 4.32%
- 5D return: 25.51% | 20D drawdown: -0.35% | vol_ratio: 0.90
- RS vs SILJ: gap 23.33% / slope_proxy 30.86%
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
- close: 3.15 | RSI14: 45.41 | ATR14%: 6.97%
- MA20/50/200 gap: 3.60% / -4.56% / -10.11%
- 5D return: 14.96% | 20D drawdown: -10.00% | vol_ratio: 0.60
- RS vs SILJ: gap 7.94% / slope_proxy 6.97%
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
- close: 6.89 | RSI14: 36.95 | ATR14%: 7.07%
- MA20/50/200 gap: -2.64% / -12.25% / -25.25%
- 5D return: 12.40% | 20D drawdown: -17.39% | vol_ratio: 0.69
- RS vs SILJ: gap -1.97% / slope_proxy 0.84%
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
- close: 12.50 | RSI14: 37.05 | ATR14%: 5.95%
- MA20/50/200 gap: -2.33% / -15.09% / -27.90%
- 5D return: 11.61% | 20D drawdown: -18.88% | vol_ratio: 0.96
- RS vs SILJ: gap -5.01% / slope_proxy -2.64%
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
- close: 2.22 | RSI14: 26.19 | ATR14%: 9.23%
- MA20/50/200 gap: -10.45% / -33.96% / -56.83%
- 5D return: 9.36% | 20D drawdown: -32.52% | vol_ratio: 0.71
- RS vs SILJ: gap -26.99% / slope_proxy -15.71%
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
- close: 16.94 | RSI14: 41.86 | ATR14%: 8.97%
- MA20/50/200 gap: 4.96% / -2.27% / -38.35%
- 5D return: 29.21% | 20D drawdown: -20.36% | vol_ratio: 0.71
- RS vs SILJ: gap 10.22% / slope_proxy 8.33%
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
- close: 3.99 | RSI14: 37.05 | ATR14%: 6.98%
- MA20/50/200 gap: -3.97% / -17.35% / -37.01%
- 5D return: 8.72% | 20D drawdown: -18.74% | vol_ratio: 0.67
- RS vs SILJ: gap -8.06% / slope_proxy -3.85%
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
