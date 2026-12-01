# QQQ / QLD Timing Monitor

- 실행시간(UTC): **2026-12-01 15:01:19**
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

- QQQ close: 664.69
- Weekly RSI14: **46.09**
- 52W MA: 668.32 / gap: **-0.54%**
- 104W MA gap: **10.17%**
- 52W MA 13W slope: **3.59%**
- VXN: **30.46** / 5D change: -14.79

## Daily trigger: 실제 매수 타이밍

- QQQ close: 664.56
- Daily RSI14: **48.09**
- 20D gap: **0.53%**
- 50D gap: **-5.46%**
- 200D gap: **-2.75%**
- MACD hist: 2.2983 / change: 1.5710
- ATR14%: **2.96%**
- 20D high drawdown: **-3.96%**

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
