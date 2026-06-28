# Python 3 대전환 (2008~2020)

> Python이 의도적으로 하위 호환을 깨고 언어의 근본 설계 결함을 바로잡은 사건. 2008년 12월 Python 3.0 출시로 시작해, 2 vs 3 양분 시대의 길고 고통스러운 마이그레이션을 거쳐, 2020년 1월 1일 Python 2.7의 수명 종료(EOL)로 마침내 끝난 11년짜리 대전환이다.

## 시대 정보
- 시작: Python 3.0 (코드네임 "Python 3000" / "Py3k") 출시 — 2008년 12월 3일
- 다리(bridge) 릴리스: Python 2.6 (2008년 10월) — 3.0과 같은 시기에 출시되어 마이그레이션 경로 제공
- 마지막 2.x: Python 2.7 — 2010년 7월 3일 출시, 2.x 계열의 최종 버전 (Python 2.8은 만들어지지 않음)
- 종결: Python 2.7 EOL — 2020년 1월 1일 (최종 릴리스 2.7.18은 2020년 4월)
- 개발 주체: Python Software Foundation, BDFL Guido van Rossum 주도
- 성격: Python 역사상 **최초의 의도적 하위 비호환 릴리스**

## 시대적 배경
Python 2는 오랜 시간에 걸쳐 기능이 겹겹이 쌓이면서, "같은 일을 하는 방법이 여러 개"인 영역이 늘어나고 초기 설계 단계의 실수가 굳어져 있었다. 가장 뼈아픈 것은 **문자열 모델**이었다. Python 2의 `str`은 사실상 바이트 열(byte string)이면서 동시에 텍스트로도 취급되었고, 별도의 `unicode` 타입이 따로 있었다. 둘 사이의 암묵적 변환은 ASCII를 가정했기 때문에, 비ASCII 데이터를 만나는 순간 그 악명 높은 `UnicodeDecodeError`가 엉뚱한 곳에서 터졌다. 전 세계가 UTF-8로 옮겨가던 시대에 이 모델은 더 이상 버틸 수 없었다.

Guido van Rossum은 이 문제들을 "호환성을 유지한 채로는 고칠 수 없는, 언어의 근본 설계 버그"로 규정했다. 그래서 그는 완전히 새 언어를 만드는 대신, **딱 한 번 하위 호환을 깨는 것을 허용**하고 그 기회에 묵은 설계 실수를 정리하기로 했다. 이 방침과 변경 목록은 PEP 3000(Python 3.0 Plans)과 PEP 3100(Miscellaneous Python 3.0 Plans)에 정리되었고, 비호환 변경을 다루는 절차 자체는 PEP 3002로 규정되었다. 핵심 원칙은 Python의 선(禪)에 나오는 한 줄, **"There should be one obvious way to do it"** — 중복된 옛 방식을 걷어내자는 것이었다.

## 3.0이 깬 것들 (의도적 비호환)

### print 문 → print() 함수 (PEP 3105)
Python 2에서 `print`는 특별한 **문(statement)** 이었다. Python 3에서는 평범한 **함수**가 되었다.

도입 전 (Python 2):
```python
print "Hello", name        # print는 문법 키워드
print >> sys.stderr, "err"  # 특수한 리다이렉트 문법
```

도입 후 (Python 3):
```python
print("Hello", name)                 # 평범한 함수 호출
print("err", file=sys.stderr)        # 인자로 제어
print("a", "b", sep="-", end="")     # sep/end 같은 키워드 인자 활용
```
함수가 되면서 구분자(`sep`), 끝 문자(`end`), 출력 대상(`file`)을 인자로 깔끔하게 제어할 수 있게 되었다. 동시에 Python 2 코드의 `print "..."`는 Python 3에서 즉시 `SyntaxError`를 내며, 이 변경이 두 버전 비호환의 가장 눈에 띄는 상징이 되었다.

### str / bytes 분리 — 전환의 진짜 핵심
Python 3는 **텍스트와 이진 데이터를 타입 수준에서 완전히 분리**했다. 모든 텍스트는 유니코드 `str`이고, 바이트 데이터는 `bytes`다. 둘 사이에는 암묵적 변환이 없으며, 반드시 인코딩을 명시해야 한다.

도입 전 (Python 2):
```python
s = "café"          # str = 바이트 열 (인코딩에 의존)
u = u"café"         # 별도의 unicode 타입
s + u               # 필요하면 암묵적으로 ASCII 디코드 시도 → 종종 UnicodeError
```

도입 후 (Python 3):
```python
s = "café"                  # 항상 유니코드 텍스트 (str)
b = b"caf\xc3\xa9"          # 바이트는 별도 타입 (bytes)
s.encode("utf-8")           # str -> bytes (인코딩 명시)
b.decode("utf-8")           # bytes -> str (디코딩 명시)
s + b                       # TypeError — 암묵적 변환 없음
```
이 분리는 "ASCII가 기본"이라는 가정을 언어에서 추방했다. 덕분에 인코딩 오류가 데이터가 들어오고 나가는 **경계에서** 명시적으로 드러나게 되었지만, 동시에 마이그레이션이 가장 어려운 지점이기도 했다. `str`이 바이트라는 가정에 기대 짠 코드는 기계적 변환 도구로는 고칠 수 없고 사람이 직접 의미를 따져야 했기 때문이다.

### 정수 나눗셈 (PEP 238)
`/` 연산자가 항상 실수 나눗셈(true division)을 하도록 바뀌었다. 정수 몫이 필요하면 `//`(floor division)를 쓴다.

도입 전 (Python 2):
```python
5 / 2     # 2   (정수끼리는 정수 나눗셈)
5.0 / 2   # 2.5
```

도입 후 (Python 3):
```python
5 / 2     # 2.5  (항상 실수 나눗셈)
5 // 2    # 2    (몫이 필요하면 명시적으로 //)
```
이 변경은 문법 오류를 내지 않고 **조용히 결과 값만 바꾸기 때문에** 특히 위험했다. 같은 코드가 두 버전에서 다른 숫자를 내놓아도 예외가 없으니, 통계·금융 계산 등에서 발견하기 어려운 버그의 단골 원인이 되었다.

### int / long 통합
Python 2의 `int`(고정 크기)와 `long`(임의 정밀도, `100L` 같은 리터럴)이 하나의 `int`로 합쳐졌다. Python 3의 정수는 메모리가 허락하는 한 무한히 커질 수 있으며, 오버플로를 신경 쓸 필요가 없어졌다.

```python
# Python 3: 별도 long 타입도, 100L 리터럴도 없음
2 ** 100   # 1267650600228229401496703205376 — 자동으로 큰 정수
```

### 그 밖의 정리
- `xrange()` 제거 — `range()`가 게으른 이터레이터(Python 2의 xrange)처럼 동작.
- `dict.keys()`/`values()`/`items()`가 리스트가 아닌 **뷰(view)** 반환.
- 비교 연산이 엄격해짐 — `1 < "a"` 같은 서로 다른 타입 간 비교는 `TypeError`.
- 예외 문법 통일 — `except Exception, e:` → `except Exception as e:`.
- `<>` 연산자 폐기 (`!=`만 사용).

## 왜 굳이 깨는 변경을 했나
"호환성을 깨면 사용자가 떠나지 않을까"라는 우려에도 불구하고 Python 진영이 이 길을 택한 이유는 분명했다.

1. **유니코드는 점진적으로 고칠 수 없었다.** `str`이 바이트이면서 텍스트인 이중성은 언어의 가장 깊은 곳에 박혀 있었다. 이를 바로잡으려면 문자열의 의미 자체를 바꿔야 했고, 그것은 정의상 하위 호환을 깰 수밖에 없었다.
2. **중복 제거 — "한 가지 분명한 방법".** `print` 문 vs `print` 함수, `range` vs `xrange`, 정수 vs 실수 나눗셈처럼 같은 일을 하는 옛길과 새길이 공존하면 학습자의 인지 부하가 커진다. Guido는 초심자가 처음 배울 때의 부담을 줄이는 것을 명시적 목표로 삼았다.
3. **초기 설계 실수의 청산.** 예외 문법, 타입 간 비교 규칙 등 오래전 결정이 굳어진 부분을, "딱 한 번 깨는" 이 기회에 한꺼번에 정리했다.

대신 Python 진영은 무책임하게 깨지 않았다. PEP 3002는 **모든 비호환 변경은 PEP로 문서화하고, Python 2 코드의 문제 지점을 식별할 수 있는 도구를 동반해야 한다**고 규정했다. 그 도구가 바로 다음의 마이그레이션 생태계다.

## 2 vs 3 대분열과 마이그레이션의 고통
3.0이 나왔다고 세상이 곧장 옮겨간 것은 아니다. 수많은 라이브러리가 아직 Python 2 전용이었기 때문에, 의존성 하나라도 3을 지원하지 않으면 전체 프로젝트가 옮겨갈 수 없었다. 결과적으로 **두 버전이 10년 넘게 공존하는 대분열**이 벌어졌고, 이를 건너기 위한 도구들이 등장했다.

### Python 2.6 / 2.7 — 다리 역할
2.6과 2.7은 3.0과 같은 시기·이후에 나오면서 **3로 가는 다리** 역할을 하도록 설계되었다. `python -3` 플래그를 주면 3에서 깨질 코드에 경고를 띄워 주었고, 3의 새 기능 일부를 미리 백포트했다.

### `__future__` 임포트
한 파일 단위로 "미래의 동작"을 미리 켜는 장치다. 이것을 쓰면 Python 2.7에서도 Python 3의 의미로 동작하는 코드를 짤 수 있었다.

```python
# 파일 맨 위에서 Python 3 동작을 미리 활성화
from __future__ import print_function   # print를 함수로
from __future__ import division         # / 를 실수 나눗셈으로
from __future__ import unicode_literals # "..." 를 유니코드로
from __future__ import absolute_import  # 절대 임포트 우선
```
이 덕분에 **하나의 코드베이스가 2와 3 양쪽에서 동작**(single-source)하게 만드는 전략이 가능해졌다.

### `six` 라이브러리
2와 3의 차이를 런타임에 흡수해 주는 호환 계층 라이브러리다. 이름은 "2 × 3 = 6". 버전별로 갈라지는 모듈 경로·함수 이름을 통일된 인터페이스로 감쌌다.

```python
import six

if six.PY2:
    ...
text = six.text_type      # 2에서는 unicode, 3에서는 str
six.print_("hello")       # 양쪽에서 동작하는 print
from six.moves import range, zip   # 이동된 표준 라이브러리 경로 흡수
```
(비슷한 목적의 `future` 라이브러리도 널리 쓰였다.)

### `2to3` 자동 변환기
Python 2 소스를 받아 3 문법으로 **기계적으로 변환**해 주는 표준 도구다. `print` 문 → 함수, `except ..., e` → `except ... as e` 같은 정형적 변환을 자동으로 처리했다.

```bash
$ 2to3 -w myscript.py    # 변환 결과를 파일에 직접 기록(-w)
```
다만 `2to3`는 만능이 아니었다. **`str`이 바이트라는 가정에 의존하거나 암묵적 ASCII 인코딩에 기댄 로직은 기계가 판별할 수 없어 반드시 사람이 손봐야 했다.** 마이그레이션 고통의 대부분이 바로 이 "도구로 안 되는" 부분, 즉 텍스트/바이트 경계의 재설계에서 나왔다.

### 생태계의 더딘 이동
NumPy, Django, Twisted 같은 핵심 라이브러리가 3를 지원하기까지 수년이 걸렸고, 커뮤니티는 주요 패키지의 Python 3 지원 현황을 추적표("Python 3 Wall of Superpowers")로 공개하며 이동을 독려했다. 리눅스 배포판들도 오랫동안 `python` = `python2`를 유지했기 때문에, 시스템 차원의 전환은 더욱 더뎠다.

## 종결 — 2.7 EOL (2020년 1월 1일)
Python 2.7은 2.x 계열의 마지막 버전으로 못 박혔다(PEP 404, "Python 2.8은 없다"). 원래 2.7의 수명 종료는 2015년으로 예정되어 있었지만, 아직 3로 옮기지 못한 사용자들의 부담을 덜어 주기 위해 **EOL이 5년 뒤인 2020년으로 연장**되었다(PEP 373).

그리고 마침내 **2020년 1월 1일, Python 2.7은 공식 수명을 다했다.** 이후로는 보안 패치도, 버그 수정도, CVE 대응도 더 이상 제공되지 않는다. 코드 동결은 그날 이루어졌고, 마지막 정리 릴리스 2.7.18이 2020년 4월에 나오며 2 계열의 역사는 완전히 닫혔다. 11년에 걸친 대전환이 끝나는 순간이었다.

## 영향과 의의
Python 3 대전환은 소프트웨어 역사에서 손꼽히는 **장기 호환성 단절 사례**로 남았다. 교훈은 양면적이다.

- **얻은 것**: 일관된 유니코드 텍스트 모델, 중복이 정리된 문법, 임의 정밀도 정수, 그리고 이후 폭발적으로 성장할 `asyncio`·타입 힌트·f-string 같은 현대적 기능을 받아들일 깨끗한 토대를 얻었다. 오늘날 데이터 과학과 AI 시대의 Python은 이 전환 없이는 불가능했다.
- **치른 값**: 분열은 예상보다 훨씬 길었다. "두어 해면 옮겨가겠지"라던 전망과 달리 11년이 걸렸고, 그 사이 양쪽을 모두 지원하느라 들인 커뮤니티의 노력은 막대했다. 이 경험은 이후 다른 언어·프레임워크가 "절대 print 함수 같은 식으로 호환을 깨지 말라"는 반면교사로 두고두고 인용된다.

결국 이 전환의 본질은 단순한 버전 업그레이드가 아니라, **언어가 자신의 근본 설계를 다시 쓰기 위해 치른 대가**였다. 무엇이 언제·왜 갈렸는지를 한 줄로 요약하면 이렇다 — 2008년, 유니코드를 제대로 다루기 위해 Python은 자신의 과거와의 호환을 의도적으로 끊었고, 그 비용을 2020년까지 나눠 치렀다.

## 참고 출처
- [What's New In Python 3.0 — Python 공식 문서](https://docs.python.org/3/whatsnew/3.0.html)
- [Python 3.0 Release — Python.org](https://www.python.org/download/releases/3.0/)
- [PEP 3000 – Python 3.0 Plans](http://ftp.ntua.gr/mirror/python/peps/pep-3000.html)
- [PEP 3100 – Miscellaneous Python 3.0 Plans](https://peps.python.org/pep-3100/)
- [PEP 3002 – Procedure for Backwards-Incompatible Changes](https://peps.python.org/pep-3002/)
- [PEP 3105 – Make print a function](https://peps.python.org/pep-3105/)
- [PEP 238 – Changing the Division Operator](https://peps.python.org/pep-0238/)
- [PEP 373 – Python 2.7 Release Schedule](https://peps.python.org/pep-0373/)
- [History of Python — Wikipedia](https://en.wikipedia.org/wiki/History_of_Python)
- [Python 3 is out – now what? — LWN.net](https://lwn.net/Articles/310438/)
