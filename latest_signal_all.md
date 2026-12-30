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

- 실행시간(UTC): **2026-12-30 03:00:21**
- 데이터 기준일(일봉): **2026-12-29**
- 데이터 기준일(주봉): **2026-12-28**
- VXN 기준일: **2026-12-28** / source: `FRED: VXNCLS`

## Verdict

**⏸ QLD/TIGER 레버리지 대기**
- Regime: **G: 중립, QQQ 중심**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,000,000원** (50%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **0원** (0%)
- 대기자금: **1,000,000원** (50%)

## Weekly gate: 큰 환경

- QQQ close: 674.72
- Weekly RSI14: **48.87**
- 52W MA: 671.15 / gap: **0.53%**
- 104W MA gap: **10.97%**
- 52W MA 13W slope: **2.51%**
- VXN: **21.02** / 5D change: -2.51

## Daily trigger: 실제 매수 타이밍

- QQQ close: 674.72
- Daily RSI14: **54.32**
- 20D gap: **2.47%**
- 50D gap: **0.69%**
- 200D gap: **-1.85%**
- MACD hist: 4.9522 / change: -0.7142
- ATR14%: **2.17%**
- 20D high drawdown: **-0.90%**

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

- 데이터 기준일(주가): **2026-12-29**
- 실행시간(UTC): **2026-12-30 02:58:56**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.52 / 4주 변화 -8.0 bp
- IG OAS (BAMLC0A0CM): 0.96 / 4주 변화 0.0 bp
- 10Y Real Yield (DFII10): 2.87 / 4주 변화 9.0 bp
- VIX (VIXCLS): 15.43
- NFCI: -0.438

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.450422
- MA60: 7.243253
- gap: -10.95%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.35948
- MA60: 0.37035
- gap: -2.93%
- MA60_slope_proxy: -0.021821
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-29**
- 실행시간(UTC): **2026-12-30 02:59:09**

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
- close: 602.2
- MA50: 597.924 / gap50: 0.72%
- MA200: 628.3438 / gap200: -4.16%

## Relative Strength
- RS vs FTSE gap: -3.03% / slope_proxy: -0.003474
- RS vs Peers gap: 4.56% / slope_proxy: 0.010128

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-30 02:59:26**

## Commodity Regime

- WTI ref (CL=F): 78.38 / 5D -4.34%
- Brent ref (BZ=F): 86.52 / 5D -4.51%
- Brent Tier: **80-90**
- Brent-WTI spread: 8.14
- Gas ref (NG=F): 2.79 / 5D -20.12%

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

- close: 53.34
- MA20 / MA60 / MA200: 52.23 / 56.49 / 56.66
- gap20 / gap60: 2.13% / -5.58%
- 5D return: 4.63%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.845191
- ratio_MA60: 0.892050
- ratio_gap: -5.25%
- ratio_slope_proxy(20d): -0.023884

### Volume (if available)

- volume: 5280700.00
- volume_MA20: 8080325.00
- volume_ratio: 0.65

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **False**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.67
- MA20 / MA60 / MA200: 15.78 / 18.64 / 18.12
- gap20 / gap60: 5.66% / -10.55%
- 5D return: 4.22%
- 20D high/low: 16.67 / 14.76

### Relative Strength

- ratio: 0.551074
- ratio_MA60: 0.561119
- ratio_gap: -1.79%
- ratio_slope_proxy(20d): -0.006372

### Volume (if available)

- volume: 12978600.00
- volume_MA20: 17642760.00
- volume_ratio: 0.74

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

- close: 4.79
- MA20 / MA60 / MA200: 4.76 / 5.30 / 5.72
- gap20 / gap60: 0.52% / -9.66%
- 5D return: -2.84%
- 20D high/low: 5.21 / 4.29

### Relative Strength

- ratio: 0.013483
- ratio_MA60: 0.014698
- ratio_gap: -8.27%
- ratio_slope_proxy(20d): -0.000054

### Volume (if available)

- volume: 28804200.00
- volume_MA20: 53657120.00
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

- close: 11.69
- MA20 / MA60 / MA200: 11.44 / 12.33 / 12.98
- gap20 / gap60: 2.22% / -5.21%
- 5D return: 4.66%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.036747
- ratio_MA60: 0.041139
- ratio_gap: -10.68%
- ratio_slope_proxy(20d): -0.004896

### Volume (if available)

- volume: 7368000.00
- volume_MA20: 13171215.00
- volume_ratio: 0.56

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

- 데이터 기준일(주가): **2026-12-29**
- 실행시간(UTC): **2026-12-30 02:59:46**

## Verdict
⏸ No entry today

## Regime (공통 게이트)
- RiskGreen: **True**
- SilverUptrend(SI=F): **False**
- GoldUptrend(GC=F): **False**
- MinersLeadership(SILJ/SLV): **True**
- JuniorGoldLeadership(GDXJ/GLD): **False**

### Macro (FRED)
- HY OAS 4주 변화: -8.0 bp / latest 3.52
- IG OAS 4주 변화: 0.0 bp / latest 0.96
- 10Y Real Yield 4주 변화: 9.0 bp / latest 2.87
- VIX: 15.43
- NFCI: -0.438

### Leadership ratios
- SILJ/SLV gap: 6.86% / slope_proxy: 0.013161
- GDXJ/GLD gap: -0.00% / slope_proxy: -0.008917

## VZLA (Vizsla Silver)
- close: 3.06 | RSI14: 45.62088 | ATR14%: 5.87%
- MA20 gap: -4.24% | MA50 gap: -2.34% | MA200 gap: -10.75%
- vol_ratio(Volume/Vol20): 0.815773 | gap_open: 0.31%
- RS vs SILJ gap: 6.94% / slope_proxy: 0.005046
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
- close: 8.26 | RSI14: 53.053683 | ATR14%: 6.57%
- MA20 gap: 1.18% | MA50 gap: 7.83% | MA200 gap: 3.24%
- vol_ratio(Volume/Vol20): 0.631487 | gap_open: 0.18%
- SilverMarginGate: SI=41.380001 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 17.32% / slope_proxy: 0.022468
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
- close: 16.35 | RSI14: 46.768756 | ATR14%: 7.21%
- MA20 gap: -5.21% | MA50 gap: -1.83% | MA200 gap: -34.48%
- vol_ratio(Volume/Vol20): 0.719868 | gap_open: 0.95%
- RS vs SILJ gap: 7.75% / slope_proxy: 0.031181
- RS vs GDXJ gap: 5.96% / slope_proxy: 0.003236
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

- 실행시간(UTC): **2026-12-30 03:00:18**
- 데이터 기준일(주가): **2026-12-29**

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

- HY OAS: 3.52 / 4주 변화 -0.16 bp-ish / 2026-12-28
- IG OAS: 0.96 / 4주 변화 -0.01 bp-ish / 2026-12-28
- 10Y Real Yield: 2.87 / 4주 변화 0.08 bp-ish / 2026-12-28
- VIX: 15.43 / 4주 변화 -8.33 / 2026-12-28
- NFCI: -0.44 / 4주 변화 0.10 / 2026-12-18

### Leadership ratios

- GDX/GLD: gap 1.65% / slope_proxy -1.80%
- GDXJ/GLD: gap -0.04% / slope_proxy -1.45%
- SILJ/SLV: gap 4.13% / slope_proxy -2.84%
- Gold breadth proxy: above50 15.38%, above200 23.08%, count 13
- Silver breadth proxy: above50 15.38%, above200 7.69%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.38 | RSI14: 43.32 | ATR14%: 4.49%
- MA20/50/200 gap: -1.86% / -2.10% / -8.68%
- 5D return: -1.99% | 20D drawdown: -5.87% | vol_ratio: 1.38
- RS vs GDXJ: gap 3.95% / slope_proxy 6.95%
- FundamentalScore: 88 | TechnicalScore: 55 | RegimeScore: 30 | OverallScore: **64.8**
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
- close: 3.67 | RSI14: 39.87 | ATR14%: 4.98%
- MA20/50/200 gap: -4.58% / -18.32% / -39.72%
- 5D return: -2.13% | 20D drawdown: -10.49% | vol_ratio: 1.46
- RS vs GDXJ: gap -17.05% / slope_proxy -5.54%
- FundamentalScore: 82 | TechnicalScore: 30 | RegimeScore: 30 | OverallScore: **53.4**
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
- close: 0.51 | RSI14: 37.50 | ATR14%: 8.26%
- MA20/50/200 gap: -9.61% / -25.36% / -56.24%
- 5D return: -7.27% | 20D drawdown: -17.74% | vol_ratio: 1.02
- RS vs GDXJ: gap -23.31% / slope_proxy -12.49%
- FundamentalScore: 70 | TechnicalScore: 30 | RegimeScore: 30 | OverallScore: **48.0**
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
- close: 1.05 | RSI14: 29.63 | ATR14%: 9.46%
- MA20/50/200 gap: -9.40% / -25.44% / -43.27%
- 5D return: -7.08% | 20D drawdown: -17.97% | vol_ratio: 1.05
- RS vs GDXJ: gap -24.55% / slope_proxy -9.16%
- FundamentalScore: 55 | TechnicalScore: 30 | RegimeScore: 30 | OverallScore: **41.2**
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
- close: 21.42 | RSI14: 37.76 | ATR14%: 4.95%
- MA20/50/200 gap: -5.12% / -6.55% / -1.37%
- 5D return: -4.37% | 20D drawdown: -11.82% | vol_ratio: 0.62
- RS vs SILJ: gap 4.25% / slope_proxy 3.39%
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
- close: 8.13 | RSI14: 62.04 | ATR14%: 5.58%
- MA20/50/200 gap: 6.90% / 9.24% / -7.53%
- 5D return: -7.30% | 20D drawdown: -7.30% | vol_ratio: 0.62
- RS vs SILJ: gap 22.16% / slope_proxy 27.80%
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
- close: 8.26 | RSI14: 49.42 | ATR14%: 6.49%
- MA20/50/200 gap: 1.18% / 7.83% / 3.24%
- 5D return: 0.00% | 20D drawdown: -6.03% | vol_ratio: 0.63
- RS vs SILJ: gap 20.38% / slope_proxy 3.91%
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
- close: 3.06 | RSI14: 46.87 | ATR14%: 5.62%
- MA20/50/200 gap: -4.24% / -2.34% / -10.75%
- 5D return: -6.42% | 20D drawdown: -8.11% | vol_ratio: 0.82
- RS vs SILJ: gap 9.74% / slope_proxy 5.21%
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

### USAS (Americas Gold and Silver)
- Style: **고품위 북미/antimony 옵션** | Static rank: 5 | Risk: Medium-High | Max signal: ENTRY
- close: 2.06 | RSI14: 48.51 | ATR14%: 7.45%
- MA20/50/200 gap: -0.39% / -17.06% / -54.55%
- 5D return: 0.98% | 20D drawdown: -10.04% | vol_ratio: 1.13
- RS vs SILJ: gap -13.02% / slope_proxy 0.50%
- FundamentalScore: 68 | TechnicalScore: 30 | RegimeScore: 30 | OverallScore: **47.1**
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

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 11.31 | RSI14: 25.99 | ATR14%: 4.11%
- MA20/50/200 gap: -6.56% / -12.16% / -30.88%
- 5D return: -1.99% | 20D drawdown: -14.83% | vol_ratio: 0.53
- RS vs SILJ: gap -3.39% / slope_proxy -2.00%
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

### HYMC (Hycroft Mining)
- Style: **네바다 대형 자원 옵션** | Static rank: 8 | Risk: Very High | Max signal: WATCH
- close: 16.35 | RSI14: 41.32 | ATR14%: 6.71%
- MA20/50/200 gap: -5.21% / -1.83% / -34.48%
- 5D return: 0.49% | 20D drawdown: -12.61% | vol_ratio: 0.72
- RS vs SILJ: gap 10.57% / slope_proxy 4.54%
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

### ASM (Avino Silver & Gold)
- Style: **재무 안정형 소형 은광** | Static rank: 6 | Risk: Medium | Max signal: ENTRY
- close: 3.80 | RSI14: 41.46 | ATR14%: 5.73%
- MA20/50/200 gap: -3.69% / -9.77% / -35.57%
- 5D return: -1.30% | 20D drawdown: -9.95% | vol_ratio: 0.78
- RS vs SILJ: gap -0.81% / slope_proxy 3.15%
- FundamentalScore: 60 | TechnicalScore: 15 | RegimeScore: 30 | OverallScore: **38.2**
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
- Why not today: SilverUptrend=FALSE, SilverMinerLeadership(SILJ/SLV)=FALSE, SectorBreadthProxy=FALSE, PriceTrend=FALSE, RelativeStrength(vs SILJ)=FALSE, Trigger(Pullback/Breakout)=FALSE

---

## Rule notes

- 이 보고서는 신규 매수/추가매수 후보를 거르는 체크리스트입니다. 기존 보유분 자동 매도 신호가 아닙니다.
- BPGDM은 직접 조회 대신 금광/은광 후보군의 MA50/MA200 breadth proxy로 대체했습니다.
- VZLA, TSK, ORV, HYMC처럼 허가/보안/공정/관할권 리스크가 큰 종목은 기술적 신호가 좋아도 WATCH_ONLY로 제한했습니다.
- 개별 회사의 실적/허가/보안 이벤트는 가격 데이터만으로 완전히 포착되지 않으므로 분기 실적과 보도자료 확인이 필요합니다.
