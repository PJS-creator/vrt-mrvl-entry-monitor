# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-29 03:02:11**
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

- QQQ close: 678.67
- Weekly RSI14: **49.62**
- 52W MA: 671.23 / gap: **1.11%**
- 104W MA gap: **11.62%**
- 52W MA 13W slope: **2.52%**
- VXN: **20.14** / 5D change: -6.97

## Daily trigger: 실제 매수 타이밍

- QQQ close: 678.67
- Daily RSI14: **55.98**
- 20D gap: **3.21%**
- 50D gap: **1.17%**
- 200D gap: **-1.22%**
- MACD hist: 5.6663 / change: -0.3072
- ATR14%: **2.25%**
- 20D high drawdown: **-0.32%**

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
