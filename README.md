# Python 변천사 아카이브

Python의 역사를 **시대순 + 생태계 + 개념사**로 정리한 문서 모음이다. 어떤 기능이 언제·왜 들어왔고, 2→3 분열은 무엇이었으며, Python이 어떻게 데이터·ML의 표준이 됐는지를 다룬다. 모든 문서는 한국어. (자매: `java-history`·`database-history`)

## 구성

| # | 문서 | 시대/주제 |
|---|------|-----------|
| 01 | [탄생 ~ Python 2.x](01-탄생-Python2.md) | 1991 Guido·ABC 영향·Zen·2.0(list comp·GC·유니코드) |
| 02 | [Python 3 대전환](02-Python3-전환.md) | 3.0(2008) 비호환·str/bytes·2 vs 3 분열·2.7 EOL(2020) |
| 03 | [현대 Python](03-현대-Python.md) | 3.5~3.13: async/await·type hints·f-string·match·속도·GIL 제거 |
| 04 | [패키징·도구](04-패키징-생태계.md) | pip→poetry→uv·pyproject.toml·왜 파편화됐나 |
| 05 | [데이터·ML 생태계](05-데이터-ML-생태계.md) | NumPy·pandas·scikit·PyTorch — 왜 Python이 ML 표준인가 |
| 06 | [핵심 개념 진화](06-핵심-개념-진화.md) | GIL·점진적 타이핑·async 혈통·GC·인터프리터 최적화 |

## 읽는 법

01→06으로 읽으면 **단순·가독성(탄생) → 3 전환의 고통 → 타입·async·속도의 현대화**가 보인다. 04·05는 *왜 Python이 살아남고 지배했나*(생태계·글루)를, 06은 *그 바탕의 구현*(GIL·타이핑·async)을 다룬다.

> 큰 줄기: **가독성 우선 스크립트 언어 → 2→3 청산 → 타입·동시성·성능 완성 → 데이터·ML·LLM 시대의 글루 언어.**
