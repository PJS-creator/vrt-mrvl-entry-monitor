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

- 실행시간(UTC): **2026-12-15 16:17:36**
- 데이터 기준일(일봉): **2026-12-15**
- 데이터 기준일(주봉): **2026-12-14**
- VXN 기준일: **2026-12-14** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **E: 급락 진행/공포, QLD 대기**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 633.82
- Weekly RSI14: **40.88**
- 52W MA: 669.07 / gap: **-5.27%**
- 104W MA gap: **4.68%**
- 52W MA 13W slope: **2.92%**
- VXN: **31.72** / 5D change: -0.72

## Daily trigger: 실제 매수 타이밍

- QQQ close: 633.82
- Daily RSI14: **41.46**
- 20D gap: **-2.12%**
- 50D gap: **-7.32%**
- 200D gap: **-7.54%**
- MACD hist: -0.1057 / change: -0.1938
- ATR14%: **2.69%**
- 20D high drawdown: **-5.70%**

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

- 데이터 기준일(주가): **2026-12-15**
- 실행시간(UTC): **2026-12-15 16:12:41**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.8 / 4주 변화 57.0 bp
- IG OAS (BAMLC0A0CM): 0.99 / 4주 변화 10.0 bp
- 10Y Real Yield (DFII10): 2.79 / 4주 변화 -12.0 bp
- VIX (VIXCLS): 24.61
- NFCI: -0.422

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.404955
- MA60: 7.542968
- gap: -15.09%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.368026
- MA60: 0.379127
- gap: -2.93%
- MA60_slope_proxy: -0.0251
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-15**
- 실행시간(UTC): **2026-12-15 16:13:27**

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
- TERM_SPREAD_10Y_POLICY: 98.78 bp / 4주 변화 -31.33 bp
- CURVE_10s5s: 31.92 bp / 4주 변화 -2.93 bp

## NWG Price
- close: 565.8
- MA50: 609.52 / gap50: -7.17%
- MA200: 628.1647 / gap200: -9.93%

## Relative Strength
- RS vs FTSE gap: -7.99% / slope_proxy: -0.003208
- RS vs Peers gap: 3.15% / slope_proxy: 0.009423

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-15 16:14:11**

## Commodity Regime

- WTI ref (CL=F): 76.21 / 5D -7.39%
- Brent ref (BZ=F): 81.94 / 5D -9.71%
- Brent Tier: **80-90**
- Brent-WTI spread: 5.73
- Gas ref (NG=F): 3.90 / 5D 8.12%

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

- close: 48.39
- MA20 / MA60 / MA200: 53.40 / 57.27 / 56.79
- gap20 / gap60: -9.38% / -15.51%
- 5D return: -10.62%
- 20D high/low: 56.23 / 48.39

### Relative Strength

- ratio: 0.840323
- ratio_MA60: 0.896285
- ratio_gap: -6.24%
- ratio_slope_proxy(20d): -0.022451

### Volume (if available)

- volume: 2288323.00
- volume_MA20: 8634031.15
- volume_ratio: 0.27

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **False**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 15.22
- MA20 / MA60 / MA200: 16.00 / 19.71 / 18.60
- gap20 / gap60: -4.82% / -22.76%
- 5D return: -4.50%
- 20D high/low: 16.98 / 15.22

### Relative Strength

- ratio: 0.528279
- ratio_MA60: 0.559737
- ratio_gap: -5.62%
- ratio_slope_proxy(20d): -0.001442

### Volume (if available)

- volume: 4121277.00
- volume_MA20: 20692103.85
- volume_ratio: 0.20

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

- close: 4.38
- MA20 / MA60 / MA200: 4.83 / 5.38 / 5.79
- gap20 / gap60: -9.46% / -18.75%
- 5D return: -7.51%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.013542
- ratio_MA60: 0.014428
- ratio_gap: -6.15%
- ratio_slope_proxy(20d): -0.000001

### Volume (if available)

- volume: 13642173.00
- volume_MA20: 67873598.65
- volume_ratio: 0.20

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

- close: 10.39
- MA20 / MA60 / MA200: 11.84 / 12.62 / 13.07
- gap20 / gap60: -12.22% / -17.70%
- 5D return: -9.02%
- 20D high/low: 13.04 / 10.39

### Relative Strength

- ratio: 0.033540
- ratio_MA60: 0.043000
- ratio_gap: -22.00%
- ratio_slope_proxy(20d): -0.004760

### Volume (if available)

- volume: 3416372.00
- volume_MA20: 10466763.60
- volume_ratio: 0.33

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

- 데이터 기준일(주가): **2026-12-15**
- 실행시간(UTC): **2026-12-15 16:15:45**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: 57.0 bp / latest 3.8
- IG OAS 4주 변화: 10.0 bp / latest 0.99
- 10Y Real Yield 4주 변화: -12.0 bp / latest 2.79
- VIX: 24.61
- NFCI: -0.422

### Leadership ratios
- SILJ/SLV gap: 5.30% / slope_proxy: 0.004722
- GDXJ/GLD gap: -3.31% / slope_proxy: -0.012729

## VZLA (Vizsla Silver)
- close: 3.07 | RSI14: 48.31047 | ATR14%: 6.39%
- MA20 gap: 1.42% | MA50 gap: -2.96% | MA200 gap: -11.35%
- vol_ratio(Volume/Vol20): 0.135202 | gap_open: 1.00%
- RS vs SILJ gap: 7.47% / slope_proxy: 0.004605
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
- close: 7.37 | RSI14: 45.101911 | ATR14%: 7.53%
- MA20 gap: -4.53% | MA50 gap: -4.51% | MA200 gap: -8.88%
- vol_ratio(Volume/Vol20): 0.148247 | gap_open: 0.97%
- SilverMarginGate: SI=43.150002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 6.43% / slope_proxy: 0.018747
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
- close: 18.16 | RSI14: 56.135369 | ATR14%: 7.61%
- MA20 gap: 12.19% | MA50 gap: 7.68% | MA200 gap: -30.45%
- vol_ratio(Volume/Vol20): 0.255904 | gap_open: 0.80%
- RS vs SILJ gap: 19.83% / slope_proxy: 0.010048
- RS vs GDXJ gap: 15.90% / slope_proxy: -0.001684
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

- 실행시간(UTC): **2026-12-15 16:17:26**
- 데이터 기준일(주가): **2026-12-15**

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

- HY OAS: 3.80 / 4주 변화 0.57 bp-ish / 2026-12-11
- IG OAS: 0.99 / 4주 변화 0.10 bp-ish / 2026-12-11
- 10Y Real Yield: 2.79 / 4주 변화 -0.07 bp-ish / 2026-12-11
- VIX: 24.61 / 4주 변화 1.70 / 2026-12-14
- NFCI: -0.42 / 4주 변화 0.10 / 2026-12-04

### Leadership ratios

- GDX/GLD: gap -1.10% / slope_proxy 0.26%
- GDXJ/GLD: gap -3.31% / slope_proxy 0.83%
- SILJ/SLV: gap 5.30% / slope_proxy 4.74%
- Gold breadth proxy: above50 23.08%, above200 15.38%, count 13
- Silver breadth proxy: above50 7.69%, above200 7.69%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.45 | RSI14: 69.08 | ATR14%: 4.55%
- MA20/50/200 gap: 4.77% / -4.46% / -7.85%
- 5D return: -2.42% | 20D drawdown: -4.55% | vol_ratio: 0.20
- RS vs GDXJ: gap 2.27% / slope_proxy 10.07%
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
- close: 3.63 | RSI14: 54.78 | ATR14%: 5.41%
- MA20/50/200 gap: -3.46% / -26.87% / -42.22%
- 5D return: -6.68% | 20D drawdown: -11.46% | vol_ratio: 0.11
- RS vs GDXJ: gap -24.51% / slope_proxy -7.50%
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
- close: 0.54 | RSI14: 42.42 | ATR14%: 8.47%
- MA20/50/200 gap: -7.53% / -28.12% / -55.43%
- 5D return: -5.26% | 20D drawdown: -15.62% | vol_ratio: 0.05
- RS vs GDXJ: gap -26.73% / slope_proxy -11.54%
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
- close: 1.07 | RSI14: 25.93 | ATR14%: 10.08%
- MA20/50/200 gap: -12.04% / -31.93% / -43.26%
- 5D return: -13.01% | 20D drawdown: -20.15% | vol_ratio: 0.14
- RS vs GDXJ: gap -30.42% / slope_proxy -23.85%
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
- close: 22.38 | RSI14: 66.36 | ATR14%: 6.21%
- MA20/50/200 gap: 3.40% / -5.59% / 3.98%
- 5D return: -4.11% | 20D drawdown: -7.86% | vol_ratio: 0.21
- RS vs SILJ: gap 5.60% / slope_proxy 8.85%
- FundamentalScore: 86 | TechnicalScore: 65 | RegimeScore: 55 | OverallScore: **72.5**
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
- Thesis: Zgounder 생산/현금흐름, 5Moz+ 규모, 모로코 관할권. 프리미엄 밸류 주의.
- Watch: Zgounder cash cost, Boumadine PEA/FS, 밸류에이션 과열.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, Trigger(Pullback/Breakout)=FALSE

### SCZM (Santacruz Silver)
- Style: **공격형 은 가격 레버리지** | Static rank: 3 | Risk: High | Max signal: ENTRY
- close: 7.37 | RSI14: 56.47 | ATR14%: 7.71%
- MA20/50/200 gap: -4.53% / -4.51% / -8.88%
- 5D return: -11.31% | 20D drawdown: -14.70% | vol_ratio: 0.15
- RS vs SILJ: gap 6.43% / slope_proxy 4.30%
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
- close: 3.07 | RSI14: 63.19 | ATR14%: 6.18%
- MA20/50/200 gap: 1.42% / -2.96% / -11.35%
- 5D return: -2.23% | 20D drawdown: -7.53% | vol_ratio: 0.14
- RS vs SILJ: gap 7.47% / slope_proxy 8.40%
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
- close: 6.74 | RSI14: 66.38 | ATR14%: 6.05%
- MA20/50/200 gap: 0.50% / -9.53% / -24.53%
- 5D return: -5.67% | 20D drawdown: -9.23% | vol_ratio: 0.17
- RS vs SILJ: gap 0.58% / slope_proxy -0.94%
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
- close: 11.75 | RSI14: 59.91 | ATR14%: 5.22%
- MA20/50/200 gap: -2.84% / -14.36% / -30.02%
- 5D return: -9.68% | 20D drawdown: -11.52% | vol_ratio: 0.22
- RS vs SILJ: gap -5.53% / slope_proxy -1.43%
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
- close: 1.75 | RSI14: 42.79 | ATR14%: 9.78%
- MA20/50/200 gap: -15.89% / -38.74% / -63.79%
- 5D return: -16.51% | 20D drawdown: -23.80% | vol_ratio: 0.29
- RS vs SILJ: gap -34.78% / slope_proxy -19.03%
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
- close: 3.70 | RSI14: 56.44 | ATR14%: 6.57%
- MA20/50/200 gap: -4.98% / -17.20% / -39.11%
- 5D return: -9.30% | 20D drawdown: -12.31% | vol_ratio: 0.17
- RS vs SILJ: gap -8.76% / slope_proxy -5.12%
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
- close: 18.16 | RSI14: 77.24 | ATR14%: 7.47%
- MA20/50/200 gap: 12.19% / 7.68% / -30.45%
- 5D return: 1.74% | 20D drawdown: -2.94% | vol_ratio: 0.26
- RS vs SILJ: gap 19.83% / slope_proxy 21.38%
- FundamentalScore: 42 | TechnicalScore: 25 | RegimeScore: 55 | OverallScore: **38.7**
- Checks:
  - sector_ok: **False**
  - breadth_ok: **False**
  - strategic_ok: **False**
  - trend_ok: **False**
  - rs_ok: **True**
  - pullback: **False**
  - breakout: **False**
  - not_extended: **False**
  - entry_candidate: **False**
  - entry_confirmed: **False**
- Thesis: 생산주가 아니라 PEA/공정 선택 전 개발 옵션.
- Watch: PEA, 공정 선택, capex, 회수율.
- Why not today: SilverUptrend=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, Trigger(Pullback/Breakout)=FALSE, Overextended=TRUE, StaticRiskPolicy=WATCH_ONLY

---

## Rule notes

- 이 보고서는 신규 매수/추가매수 후보를 거르는 체크리스트입니다. 기존 보유분 자동 매도 신호가 아닙니다.
- BPGDM은 직접 조회 대신 금광/은광 후보군의 MA50/MA200 breadth proxy로 대체했습니다.
- VZLA, TSK, ORV, HYMC처럼 허가/보안/공정/관할권 리스크가 큰 종목은 기술적 신호가 좋아도 WATCH_ONLY로 제한했습니다.
- 개별 회사의 실적/허가/보안 이벤트는 가격 데이터만으로 완전히 포착되지 않으므로 분기 실적과 보도자료 확인이 필요합니다.
