# Daily Signals (All-in-One)

## Quick Summary

- QQQ/QLD Timing: **✅ QLD/TIGER 레버리지 매수 허용**
- Core (VRT/MRVL): **✅ Entry condition met: VRT**
- NatWest (NWG): **⏸ No entry today**
- Energy (OXY/PBR/RIG/VG): **⏸ No entry today**
- Silver (VZLA/SCZM/HYMC): **⏸ No entry today**
- Precious Miners (Gold/Silver): **🟡 Precious miners watch/add-on candidates: MAKO, AYA, EXK**

---

## QQQ/QLD timing report

# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-30 22:37:26**
- 데이터 기준일(일봉): **2026-12-30**
- 데이터 기준일(주봉): **2026-12-28**
- VXN 기준일: **2026-12-29** / source: `FRED: VXNCLS`

## Verdict

**✅ QLD/TIGER 레버리지 매수 허용**
- Regime: **A: QLD 본격 허용**

## Recommended monthly buy amount

- 월 적립 예산: **2,000,000원**
- TIGER 미국나스닥100 (133690) / QQQ 역할: **1,200,000원** (60%)
- TIGER 미국나스닥100레버리지(합성) (418660) / QLD 역할: **800,000원** (40%)
- 대기자금: **0원** (0%)

## Weekly gate: 큰 환경

- QQQ close: 669.63
- Weekly RSI14: **47.95**
- 52W MA: 671.05 / gap: **-0.21%**
- 104W MA gap: **10.15%**
- 52W MA 13W slope: **2.50%**
- VXN: **21.71** / 5D change: -0.99

## Daily trigger: 실제 매수 타이밍

- QQQ close: 669.63
- Daily RSI14: **52.16**
- 20D gap: **1.69%**
- 50D gap: **0.07%**
- 200D gap: **-2.65%**
- MACD hist: 3.9364 / change: -1.0158
- ATR14%: **2.16%**
- 20D high drawdown: **-1.65%**

## Checks

- weekly_good: **True**
- weekly_small: **False**
- weekly_overheated: **False**
- weekly_panic: **False**
- daily_a: **True**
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

- 데이터 기준일(주가): **2026-12-30**
- 실행시간(UTC): **2026-12-30 22:35:50**

## MacroGreen
- **MacroGreen**: **True**

### 핵심 수치
- HY OAS (BAMLH0A0HYM2): 3.51 / 4주 변화 0.0 bp
- IG OAS (BAMLC0A0CM): 0.96 / 4주 변화 1.0 bp
- 10Y Real Yield (DFII10): 2.89 / 4주 변화 1.0 bp
- VIX (VIXCLS): 15.55
- NFCI: -0.458

## VRT 신규진입 룰
- ratio (VRT/SRVR): 6.453896
- MA60: 7.202112
- gap: -10.39%
- **VRT_ENTRY**: **True**

## MRVL 신규진입 룰 (확인형)
- ratio (MRVL/SMH): 0.361349
- MA60: 0.36922
- gap: -2.13%
- MA60_slope_proxy: -0.02186
- **MRVL_ENTRY**: **False**

## Verdict
✅ Entry condition met: VRT

---

## NatWest report

# NatWest Daily Entry Monitor

- 데이터 기준일(주가): **2026-12-30**
- 실행시간(UTC): **2026-12-30 22:36:04**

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
- close: 600.8
- MA50: 596.98 / gap50: 0.64%
- MA200: 628.4824 / gap200: -4.40%

## Relative Strength
- RS vs FTSE gap: -3.05% / slope_proxy: -0.003465
- RS vs Peers gap: 4.15% / slope_proxy: 0.010142

## Why not today?
- CurveGreen=FALSE
- DemandGreen=FALSE (monthly)
- RelativeTurn=FALSE

---

## Energy report

# Energy Daily Signal Monitor

- 실행시간(UTC): **2026-12-30 22:36:22**

## Commodity Regime

- WTI ref (CL=F): 77.43 / 5D -8.19%
- Brent ref (BZ=F): 85.44 / 5D -9.01%
- Brent Tier: **80-90**
- Brent-WTI spread: 8.01
- Gas ref (NG=F): 2.76 / 5D -22.80%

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

- close: 52.84
- MA20 / MA60 / MA200: 52.09 / 56.41 / 56.64
- gap20 / gap60: 1.44% / -6.32%
- 5D return: 0.90%
- 20D high/low: 55.79 / 47.85

### Relative Strength

- ratio: 0.843147
- ratio_MA60: 0.890763
- ratio_gap: -5.35%
- ratio_slope_proxy(20d): -0.024284

### Volume (if available)

- volume: 4501721.00
- volume_MA20: 7894201.05
- volume_ratio: 0.57

### Checks

- RISK_OK_STRICT: **True**
- WTI_TREND_UP: **False**
- OXY_TREND_UP: **False**
- OXY_PULLBACK_OK: **True**
- OXY_RELATIVE_OK: **False**

## PBR

- **ENTRY**: **False**

### Trend

- close: 16.49
- MA20 / MA60 / MA200: 15.80 / 18.53 / 18.11
- gap20 / gap60: 4.37% / -11.00%
- 5D return: 2.04%
- 20D high/low: 16.67 / 14.76

### Relative Strength

- ratio: 0.550033
- ratio_MA60: 0.561092
- ratio_gap: -1.97%
- ratio_slope_proxy(20d): -0.006168

### Volume (if available)

- volume: 11340744.00
- volume_MA20: 17312412.20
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

- close: 4.64
- MA20 / MA60 / MA200: 4.74 / 5.29 / 5.72
- gap20 / gap60: -2.04% / -12.25%
- 5D return: -4.72%
- 20D high/low: 5.00 / 4.29

### Relative Strength

- ratio: 0.013300
- ratio_MA60: 0.014682
- ratio_gap: -9.41%
- ratio_slope_proxy(20d): -0.000079

### Volume (if available)

- volume: 46275321.00
- volume_MA20: 51484186.05
- volume_ratio: 0.90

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

- close: 11.53
- MA20 / MA60 / MA200: 11.37 / 12.30 / 12.98
- gap20 / gap60: 1.38% / -6.27%
- 5D return: -0.26%
- 20D high/low: 12.99 / 10.15

### Relative Strength

- ratio: 0.036274
- ratio_MA60: 0.040930
- ratio_gap: -11.37%
- ratio_slope_proxy(20d): -0.004951

### Volume (if available)

- volume: 5472645.00
- volume_MA20: 12833017.25
- volume_ratio: 0.43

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

- 데이터 기준일(주가): **2026-12-30**
- 실행시간(UTC): **2026-12-30 22:36:51**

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
- VIX: 15.55
- NFCI: -0.458

### Leadership ratios
- SILJ/SLV gap: 5.93% / slope_proxy: 0.013692
- GDXJ/GLD gap: -1.26% / slope_proxy: -0.008715

## VZLA (Vizsla Silver)
- close: 2.98 | RSI14: 42.875005 | ATR14%: 5.88%
- MA20 gap: -6.50% | MA50 gap: -4.76% | MA200 gap: -13.00%
- vol_ratio(Volume/Vol20): 0.819464 | gap_open: 0.00%
- RS vs SILJ gap: 6.51% / slope_proxy: 0.005048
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
- close: 8.08 | RSI14: 50.727076 | ATR14%: 6.51%
- MA20 gap: -0.70% | MA50 gap: 5.57% | MA200 gap: 1.04%
- vol_ratio(Volume/Vol20): 0.534074 | gap_open: 0.00%
- SilverMarginGate: SI=40.650002 / watch>=32.0:True / entry>=35.0:True
- RS vs SILJ gap: 17.21% / slope_proxy: 0.0223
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
- close: 15.71 | RSI14: 43.305911 | ATR14%: 7.34%
- MA20 gap: -8.59% | MA50 gap: -5.54% | MA200 gap: -36.74%
- vol_ratio(Volume/Vol20): 0.695508 | gap_open: 0.61%
- RS vs SILJ gap: 5.91% / slope_proxy: 0.031607
- RS vs GDXJ gap: 3.78% / slope_proxy: 0.003325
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

- 실행시간(UTC): **2026-12-30 22:37:23**
- 데이터 기준일(주가): **2026-12-30**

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
- VIX: 15.55 / 4주 변화 -6.30 / 2026-12-29
- NFCI: -0.46 / 4주 변화 0.08 / 2026-12-25

### Leadership ratios

- GDX/GLD: gap 0.70% / slope_proxy -3.10%
- GDXJ/GLD: gap -1.30% / slope_proxy -3.41%
- SILJ/SLV: gap 3.28% / slope_proxy -1.09%
- Gold breadth proxy: above50 15.38%, above200 15.38%, count 13
- Silver breadth proxy: above50 15.38%, above200 7.69%, count 13

---

## Gold miners

### MAKO (Mako Mining)
- Style: **생산+성장 핵심 알파** | Static rank: 1 | Risk: Medium-High | Max signal: ENTRY
- close: 7.38 | RSI14: 37.65 | ATR14%: 4.14%
- MA20/50/200 gap: -2.02% / -1.69% / -8.72%
- 5D return: -3.28% | 20D drawdown: -5.87% | vol_ratio: 0.57
- RS vs GDXJ: gap 6.01% / slope_proxy 10.00%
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
- close: 3.64 | RSI14: 41.72 | ATR14%: 4.98%
- MA20/50/200 gap: -4.91% / -17.91% / -40.00%
- 5D return: -1.09% | 20D drawdown: -11.22% | vol_ratio: 1.39
- RS vs GDXJ: gap -15.45% / slope_proxy -3.44%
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
- close: 0.52 | RSI14: 41.94 | ATR14%: 7.76%
- MA20/50/200 gap: -7.18% / -22.93% / -55.19%
- 5D return: -5.45% | 20D drawdown: -16.13% | vol_ratio: 0.74
- RS vs GDXJ: gap -19.64% / slope_proxy -8.50%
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
- close: 0.97 | RSI14: 27.59 | ATR14%: 11.12%
- MA20/50/200 gap: -15.51% / -30.06% / -47.48%
- 5D return: -11.01% | 20D drawdown: -24.22% | vol_ratio: 2.84
- RS vs GDXJ: gap -28.22% / slope_proxy -13.94%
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
- close: 20.77 | RSI14: 26.66 | ATR14%: 4.88%
- MA20/50/200 gap: -7.66% / -8.93% / -4.47%
- 5D return: -5.68% | 20D drawdown: -14.49% | vol_ratio: 0.62
- RS vs SILJ: gap 3.51% / slope_proxy 2.36%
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
- close: 7.91 | RSI14: 56.05 | ATR14%: 5.57%
- MA20/50/200 gap: 3.31% / 6.38% / -9.92%
- 5D return: -5.50% | 20D drawdown: -9.81% | vol_ratio: 0.67
- RS vs SILJ: gap 21.30% / slope_proxy 28.08%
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
- close: 8.08 | RSI14: 44.84 | ATR14%: 6.36%
- MA20/50/200 gap: -0.70% / 5.57% / 1.04%
- 5D return: -1.10% | 20D drawdown: -8.08% | vol_ratio: 0.53
- RS vs SILJ: gap 20.21% / slope_proxy 6.71%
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
- close: 2.98 | RSI14: 39.20 | ATR14%: 5.59%
- MA20/50/200 gap: -6.50% / -4.76% / -13.00%
- 5D return: -7.45% | 20D drawdown: -10.51% | vol_ratio: 0.82
- RS vs SILJ: gap 9.25% / slope_proxy 4.05%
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

### HL (Hecla Mining)
- Style: **방어형 은광 코어** | Static rank: 4 | Risk: Low-Medium | Max signal: ENTRY
- close: 11.03 | RSI14: 18.31 | ATR14%: 3.98%
- MA20/50/200 gap: -8.32% / -13.79% / -32.41%
- 5D return: -3.58% | 20D drawdown: -16.94% | vol_ratio: 0.82
- RS vs SILJ: gap -3.24% / slope_proxy -1.96%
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
- close: 2.01 | RSI14: 43.00 | ATR14%: 7.16%
- MA20/50/200 gap: -2.31% / -17.91% / -55.38%
- 5D return: -1.47% | 20D drawdown: -12.23% | vol_ratio: 0.93
- RS vs SILJ: gap -12.25% / slope_proxy 0.71%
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
- close: 15.71 | RSI14: 32.19 | ATR14%: 6.73%
- MA20/50/200 gap: -8.59% / -5.54% / -36.74%
- 5D return: -2.66% | 20D drawdown: -16.03% | vol_ratio: 0.70
- RS vs SILJ: gap 8.63% / slope_proxy 3.31%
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
- close: 3.73 | RSI14: 34.39 | ATR14%: 5.48%
- MA20/50/200 gap: -5.15% / -10.81% / -36.58%
- 5D return: -2.36% | 20D drawdown: -11.61% | vol_ratio: 0.84
- RS vs SILJ: gap -0.07% / slope_proxy 3.41%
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
