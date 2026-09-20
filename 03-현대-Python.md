# 현대 Python (3.5 ~ 3.13)

> async/await로 비동기를, 타입 힌트로 정적 분석을, f-string으로 가독성을, 그리고 마침내 GIL 제거로 진정한 병렬성을 향해 나아간 시대. "느리지만 즐거운 언어"가 "빠르고 안전하면서도 즐거운 언어"로 다시 태어나는 10년.

이 문서는 Python 3.5(2015)부터 3.13(2024)까지를 한 권으로 다룬다. 각 버전마다 **무엇이·언제·왜** 추가되었는지를 코드 예시와 함께 정리한다. 2008년에 등장한 Python 3는 오랫동안 "3.x 전환 고통"의 대명사였지만, 3.5를 기점으로 매년 분명한 테마(비동기 → 타입 → 문법 정제 → 패턴 매칭 → 성능 → 동시성)를 들고 빠르게 진화했다.

## 시대적 배경 — 3.5 이전의 두 가지 압력

2014~2015년 무렵 Python은 두 방향에서 압력을 받고 있었다.

첫째, **비동기 I/O**. Node.js가 "단일 스레드 이벤트 루프로 수만 개 동시 연결"이라는 모델을 대중화하면서, 웹 백엔드의 동시성 처리가 화두가 됐다. Python에도 Twisted, gevent, 그리고 3.4의 `asyncio`(이벤트 루프 + `yield from` 기반 코루틴)가 있었지만, 콜백·제너레이터를 비튼 문법이라 진입 장벽이 높았다.

둘째, **대규모 코드베이스의 타입 안전성**. 동적 타이핑은 빠른 프로토타이핑에는 좋지만, Dropbox·Instagram 같은 수백만 줄 코드베이스에서는 리팩토링이 공포가 됐다. "실행해 보기 전에는 타입 오류를 모른다"는 약점이 도구(IDE 자동완성·정적 분석)의 발목을 잡았다.

3.5는 이 둘에 동시에 답했다. 이후의 모든 버전은 이 두 축(비동기·타입)을 다듬고, 거기에 **문법 정제 → 성능 → 병렬성**이라는 새 축을 더해 가는 흐름으로 읽을 수 있다.

---

## Python 3.5 (2015년 9월)

> `async`/`await` 전용 문법, `typing` 표준 모듈, 행렬 곱 `@` 연산자 — 현대 Python의 세 초석이 한꺼번에 놓인 버전.

### 릴리스 정보
- 정식 출시일: 2015년 9월 13일
- 코드 관리: CPython (python.org / PSF)
- 핵심 PEP: 492(async/await), 484(타입 힌트), 465(행렬 곱), 448(언패킹 일반화)

### async / await 전용 문법 (PEP 492)

3.4의 `asyncio`는 코루틴을 "제너레이터 + `@asyncio.coroutine` 데코레이터 + `yield from`"으로 흉내 냈다. 비동기 코드인지 단순 제너레이터인지 문법만으로는 구분되지 않는 게 문제였다. 3.5는 **코루틴을 1급 문법으로 승격**했다.

```python
# Before (3.4): 제너레이터를 빌린 코루틴 — 의미가 문법에 드러나지 않음
import asyncio

@asyncio.coroutine
def fetch(url):
    reader = yield from open_connection(url)
    data = yield from reader.read()
    return data
```

```python
# After (3.5): async def / await — "이것은 비동기다"가 문법에 박힘
import asyncio

async def fetch(url):
    reader = await open_connection(url)
    data = await reader.read()
    return data

async def main():
    results = await asyncio.gather(fetch("a"), fetch("b"))   # 동시 실행
    return results
```

`async for`(비동기 이터레이터), `async with`(비동기 컨텍스트 매니저)도 함께 도입됐다. **언제·왜**: I/O 대기(네트워크·DB)가 많은 서버에서 스레드 없이 수천 개 연결을 한 스레드로 다룰 때. 이 문법은 이후 FastAPI·aiohttp·httpx 같은 생태계 전체의 토대가 됐다.

### 타입 힌트와 typing 모듈 (PEP 484)

함수 인자·반환에 타입을 **주석(annotation)으로 명시**하는 표준이 확정됐다. 핵심은 "런타임 강제는 없다 — 어디까지나 도구를 위한 메타데이터"라는 철학이다. 인터프리터는 타입을 검사하지 않고, `mypy` 같은 외부 정적 검사기·IDE가 이를 활용한다.

```python
from typing import List, Dict, Optional

def greet(name: str, times: int = 1) -> str:
    return f"hi {name}" * times                # (f-string은 3.6부터)

def find_user(uid: int) -> Optional[Dict[str, str]]:
    ...

scores: List[int] = []
```

**언제·왜**: 대규모 코드베이스에서 "이 함수에 뭘 넣고 뭐가 나오나"를 실행 없이 알기 위해. Dropbox가 mypy를 만들며 주도했고, 이 PEP 하나가 Python을 "동적 타입 언어이면서도 점진적 정적 타이핑(gradual typing)이 가능한 언어"로 바꿔 놓았다. 이후 거의 모든 버전이 typing을 보강하는 PEP를 싣는다.

### 행렬 곱 연산자 @ (PEP 465)

NumPy 진영의 오랜 요청이었다. `A * B`는 원소별 곱, 행렬 곱은 `A.dot(B)`로 써야 해서 수식이 코드로 옮겨지면 가독성이 무너졌다. 새 중위 연산자 `@`(`__matmul__`)가 이를 해결했다.

```python
import numpy as np
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

A * B      # 원소별 곱(element-wise)
A @ B      # 행렬 곱(matrix product) — 수식 그대로
```

**언제·왜**: 선형대수가 핵심인 과학·머신러닝 코드의 가독성. 표준 라이브러리에는 `@`를 구현한 타입이 없고, 순수하게 NumPy 등 외부 생태계를 위해 문법만 연 이례적 사례다.

### 그 외
- **추가 언패킹 일반화 (PEP 448)**: `[*a, *b]`, `{**d1, **d2}`, `f(*args1, *args2)`처럼 `*`/`**`를 여러 번·여러 곳에 쓸 수 있게 됨.
- `os.scandir()`로 디렉터리 순회 가속, `bytes % args` 포매팅 복원, `RecursionError` 신설.

---

## Python 3.6 (2016년 12월)

> f-string으로 문자열 포매팅의 종결자를, 변수 어노테이션으로 타입 힌트의 빈칸을 채운 "일상이 편해진" 버전.

### 릴리스 정보
- 정식 출시일: 2016년 12월 23일
- 핵심 PEP: 498(f-string), 526(변수 어노테이션), 515(숫자 리터럴 `_`), 525/530(비동기 제너레이터·컴프리헨션)

### f-string (PEP 498)

문자열 안에 표현식을 직접 박는 리터럴. `%` 포매팅, `str.format()`, `string.Template`을 한 번에 대체했다.

```python
name, age = "Ada", 36

# Before: 세 가지 방식이 난립
"%s is %d" % (name, age)
"{} is {}".format(name, age)
string.Template("$n is $a").substitute(n=name, a=age)

# After (3.6): f-string — 표현식을 그 자리에
f"{name} is {age}"
f"{name.upper()} next year is {age + 1}"
f"pi = {3.14159:.2f}"          # 포맷 스펙도 그대로
f"{age=}"                       # (3.8부터) 'age=36' 디버깅 출력
```

**언제·왜**: 거의 모든 문자열 조립에서. 변수가 표현식 바로 옆에 있어 가독성이 높고, 다른 방식보다 빠르다(컴파일 타임에 파싱). 도입 즉시 사실상 표준 포매팅이 됐다.

### 변수 어노테이션 (PEP 526)

3.5는 *함수* 시그니처에만 타입을 달 수 있었다. 3.6은 **변수·클래스 속성**에도 문법을 열었다.

```python
from typing import ClassVar

count: int = 0
names: list           # 값 없이 타입만 선언하는 것도 가능

class Point:
    x: int             # 인스턴스 속성 어노테이션
    y: int
    origin: ClassVar[bool] = False
```

**언제·왜**: 클래스 속성에 타입을 명시해 IDE·정적 검사기가 이해하게 하려고. 이 문법이 없었다면 다음 해의 `dataclasses`(3.7)는 불가능했다 — 데이터클래스는 바로 이 인스턴스 속성 어노테이션을 읽어 필드를 만든다.

### 그 외
- **숫자 리터럴 언더스코어 (PEP 515)**: `1_000_000`, `0x_FF_FF`처럼 자릿수 구분.
- **비동기 제너레이터·컴프리헨션 (PEP 525/530)**: `async def` 안에서 `yield`, `[x async for x in gen()]`.
- **dict 순서 보존**: 구현 디테일로서 삽입 순서를 유지하기 시작(3.7에서 언어 보장으로 승격).
- **`__init_subclass__`·`__set_name__`**: 클래스 커스터마이즈 훅 추가.

---

## Python 3.7 (2018년 6월)

> `dataclasses`로 보일러플레이트를, 모듈 `__getattr__`로 API 진화를 해결한 "라이브러리 저자가 행복해진" 버전.

### 릴리스 정보
- 정식 출시일: 2018년 6월 27일
- 핵심 PEP: 557(dataclasses), 562(모듈 `__getattr__`), 563(어노테이션 지연 평가), 567(컨텍스트 변수)

### dataclasses (PEP 557)

데이터를 담는 클래스를 만들 때마다 `__init__`, `__repr__`, `__eq__`를 손으로 쓰던 보일러플레이트를 데코레이터 하나로 자동 생성한다. 필드는 3.6의 변수 어노테이션으로 선언한다.

```python
# Before: 반복되는 보일러플레이트
class Point:
    def __init__(self, x, y=0):
        self.x = x
        self.y = y
    def __repr__(self):
        return f"Point(x={self.x!r}, y={self.y!r})"
    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)
```

```python
# After (3.7): 어노테이션만 선언하면 끝
from dataclasses import dataclass, field

@dataclass(frozen=True, order=True)   # 불변·비교가능 옵션
class Point:
    x: int
    y: int = 0
    tags: list = field(default_factory=list)   # 가변 기본값은 factory로

p = Point(1, 2)
print(p)          # Point(x=1, y=2)  ← __repr__ 자동
Point(1, 2) == Point(1, 2)            # True  ← __eq__ 자동
```

**언제·왜**: DTO·설정 객체·값 객체처럼 "데이터 + 약간의 동작"인 클래스에서. `namedtuple`보다 유연하고(가변·상속·기본값·메서드), 외부 라이브러리(attrs) 없이 표준만으로 해결된다.

### 모듈 수준 __getattr__ (PEP 562)

모듈에 `__getattr__(name)`을 정의하면 **존재하지 않는 모듈 속성 접근을 가로챌 수 있다**. 주된 용도는 "지연 임포트(lazy import)"와 "부드러운 deprecation 경고".

```python
# mylib/__init__.py
import warnings

def __getattr__(name):
    if name == "old_api":
        warnings.warn("old_api는 폐기 예정, new_api를 쓰세요", DeprecationWarning)
        return new_api
    raise AttributeError(f"module {__name__!r} has no attribute {name!r}")
```

**언제·왜**: 라이브러리가 공개 API를 깨지 않고 진화시킬 때. 무거운 하위 모듈을 실제로 쓸 때까지 임포트를 미뤄 import 시간을 줄이는 데도 쓴다.

### 그 외
- **dict 순서 보존을 언어 차원에서 보장**: 이제 삽입 순서 유지는 구현 디테일이 아니라 공식 명세.
- **`from __future__ import annotations` (PEP 563)**: 어노테이션을 문자열로 지연 평가 → 순환 참조·전방 참조 해소, import 비용 절감.
- **컨텍스트 변수 `contextvars` (PEP 567)**: async 환경에서 스레드 로컬을 대체하는 컨텍스트 인지 상태.
- **`time.perf_counter_ns()` 등 나노초 시간 함수**, **`breakpoint()`** 내장 디버거 진입점.

---

## Python 3.8 (2019년 10월)

> 대입식 `:=`(바다코끼리)와 위치 전용 매개변수 `/` — 표현식과 함수 시그니처를 더 정밀하게 다듬은 버전.

### 릴리스 정보
- 정식 출시일: 2019년 10월 14일
- 핵심 PEP: 572(대입식 `:=`), 570(위치 전용 매개변수), 591(`Final`), 589(`TypedDict`)
- 비고: 채택 과정의 논쟁(PEP 572)이 귀도 반 로섬의 BDFL 은퇴를 촉발한 것으로도 유명하다.

### 대입식 — 바다코끼리 연산자 := (PEP 572)

**표현식 안에서 변수에 값을 대입**한다. 모양이 바다코끼리의 눈·엄니를 닮았다 해서 walrus operator라 불린다. "계산 → 검사 → 재사용"의 중복을 없앤다.

```python
# Before: 같은 값을 두 번 계산하거나, 루프 밖에서 한 번 더 써야 함
data = f.read(1024)
while data:
    process(data)
    data = f.read(1024)

n = len(a)
if n > 10:
    print(f"리스트가 깁니다: {n}개")
```

```python
# After (3.8): 대입과 사용을 한 표현식에
while (data := f.read(1024)):
    process(data)

if (n := len(a)) > 10:
    print(f"리스트가 깁니다: {n}개")

# 컴프리헨션에서 특히 강력 — 비싼 계산을 한 번만
results = [y for x in data if (y := f(x)) is not None]
```

**언제·왜**: while 루프의 read 패턴, if 조건의 결과 재사용, 컴프리헨션에서 비싼 함수 호출을 한 번만 하고 싶을 때. 남용하면 가독성을 해치므로 "중복을 줄이는 곳"에만.

### 위치 전용 매개변수 / (PEP 570)

함수 시그니처에 `/`를 두면, 그 앞의 매개변수는 **키워드로 호출할 수 없는 위치 전용**이 된다(이미 C 구현 내장 함수들은 그렇게 동작했지만, 순수 Python에선 표현할 문법이 없었다).

```python
def f(a, b, /, c, d, *, e, f):
    ...
#       ^^^^         ^^^
#   a,b는 위치 전용   e,f는 키워드 전용  (c,d는 둘 다 가능)

f(1, 2, 3, d=4, e=5, f=6)     # OK
f(a=1, b=2, ...)               # 에러: a, b는 키워드로 못 줌
```

**언제·왜**: 라이브러리 저자가 매개변수 이름을 공개 계약에서 빼고 싶을 때 — 이름을 나중에 자유롭게 바꿔도 호출자가 깨지지 않는다.

### 그 외
- **f-string `=` 디버깅 (`f"{x=}"`)**: `x=42`처럼 변수명과 값을 함께 출력.
- **`typing.TypedDict` (PEP 589)·`Literal`·`Final` (PEP 591)·`Protocol` (PEP 544)**: 타입 시스템 대폭 강화 — dict의 키별 타입, 리터럴 값, 재대입 금지, 구조적 서브타이핑.
- **`importlib.metadata`**, **`math.prod`**, **`functools.cached_property`**.

---

## Python 3.9 (2020년 10월)

> dict 병합 `|` 연산자와 내장 제네릭(`list[int]`) — 자잘하지만 매일 쓰는 곳을 매끄럽게 만든 버전.

### 릴리스 정보
- 정식 출시일: 2020년 10월 5일
- 핵심 PEP: 584(dict `|` 연산자), 585(내장 컬렉션 제네릭), 614(데코레이터 문법 완화), 615(zoneinfo)

### dict 병합·갱신 연산자 | / |= (PEP 584)

set에는 `|`(합집합)가 있는데 dict에는 없어서, 두 dict를 합치려면 `{**a, **b}`나 `a.copy(); a.update(b)`를 써야 했다. 직관적인 연산자가 추가됐다.

```python
defaults = {"theme": "dark", "lang": "en"}
user     = {"lang": "ko"}

# Before
merged = {**defaults, **user}          # 가능하지만 의도가 덜 드러남

# After (3.9)
merged = defaults | user               # {'theme': 'dark', 'lang': 'ko'} — 오른쪽 우선
defaults |= user                       # 제자리 갱신
```

**언제·왜**: 기본 설정 위에 사용자 설정을 덮어쓰는 패턴처럼 dict를 합칠 때. set과 일관된 연산자라 직관적이다.

### 내장 컬렉션의 제네릭 (PEP 585)

타입 힌트에 `typing.List`, `typing.Dict`를 임포트해 쓰던 것을, **내장 타입에 직접** `list[int]`, `dict[str, int]`로 쓸 수 있게 됐다.

```python
# Before (3.8): typing에서 대문자 별칭을 임포트
from typing import List, Dict
def f(items: List[int]) -> Dict[str, int]: ...

# After (3.9): 내장 타입이 곧 제네릭
def f(items: list[int]) -> dict[str, int]: ...   # 임포트 불필요
```

**언제·왜**: 타입 힌트를 쓰는 모든 곳에서 import 보일러플레이트가 사라진다. `typing.List` 등은 이후 deprecated 경로로 들어간다.

### 그 외
- **`zoneinfo` (PEP 615)**: IANA 타임존 DB를 표준 라이브러리로 — `ZoneInfo("Asia/Seoul")`. 더 이상 `pytz` 외부 의존이 필수가 아니다.
- **`str.removeprefix()` / `removesuffix()` (PEP 616)**: `"foobar".removeprefix("foo")` → `"bar"`. `strip`의 흔한 오용(문자 집합 제거)을 피한다.
- **데코레이터 문법 완화 (PEP 614)**: `@`에 임의 표현식 허용.

---

## Python 3.10 (2021년 10월)

> 구조적 패턴 매칭 `match`/`case` — 다른 언어의 강력한 분기 문법을 Python답게 들여온, 이 시대의 최대 문법 변화.

### 릴리스 정보
- 정식 출시일: 2021년 10월 4일
- 핵심 PEP: 634/635/636(구조적 패턴 매칭), 604(`X | Y` 유니언), 612·613(타입 보강), 친절한 에러 메시지

### 구조적 패턴 매칭 match / case (PEP 634)

단순한 switch가 아니다. **값의 구조를 분해(destructure)하면서 분기**한다 — 시퀀스·매핑·클래스·리터럴을 패턴으로 매칭하고, 동시에 내부 값을 변수로 캡처한다.

```python
def handle(command):
    match command.split():
        case ["go", direction]:                 # 2-요소 시퀀스, 둘째를 캡처
            move(direction)
        case ["drop", *items]:                   # 가변 길이 캡처
            for item in items:
                drop(item)
        case ["quit" | "exit"]:                  # OR 패턴
            sys.exit()
        case _:                                  # 와일드카드(기본값)
            print("알 수 없는 명령")

# 클래스 패턴 — 속성을 분해하며 매칭
def where(point):
    match point:
        case Point(x=0, y=0):
            return "원점"
        case Point(x=0, y=y):                    # y를 캡처
            return f"y축 위 {y}"
        case Point() if point.x == point.y:      # 가드(guard) 조건
            return "대각선"
        case _:
            return "기타"
```

**언제·왜**: 중첩된 if/elif로 자료구조의 모양을 검사·분해하던 코드 — 인터프리터·파서·이벤트 처리·JSON 같은 트리형 데이터 처리에서. 단순 동등 비교라면 if가 낫지만, "모양에 따라 분기 + 값 추출"이 섞이면 패턴 매칭이 압도적으로 읽기 쉽다.

### X | Y 유니언 타입 (PEP 604)

`Optional[int]`, `Union[int, str]`을 `int | None`, `int | str`로 간결하게.

```python
# Before
from typing import Optional, Union
def f(x: Optional[int]) -> Union[int, str]: ...

# After (3.10)
def f(x: int | None) -> int | str: ...

isinstance(x, int | str)        # isinstance에서도 동작
```

### 그 외
- **훨씬 친절한 에러 메시지**: SyntaxError가 정확한 위치와 원인(닫지 않은 괄호 등)을 짚어 주고, `AttributeError`/`NameError`에 "혹시 이걸 의도했나요?(did you mean)" 제안 추가.
- **`zip(strict=True)`**: 길이가 다른 이터러블을 zip하면 에러.
- 패턴 매칭 도입을 위해 CPython 파서가 LL(1)에서 **PEG 파서**로 교체됨(3.9에서 전환, 3.10에서 본격 활용).

---

## Python 3.11 (2022년 10월)

> "Faster CPython"의 첫 결실 — **3.10 대비 평균 1.25배, 최대 10~60% 빠른** 인터프리터. 동시에 예외 그룹으로 동시성 에러 처리를 정비.

### 릴리스 정보
- 정식 출시일: 2022년 10월 24일
- 핵심 PEP: 654(예외 그룹·`except*`), 657(정밀 에러 위치), 678(예외 노트), 646(가변 제네릭)
- 핵심 프로젝트: **Faster CPython**(Microsoft 후원, 마크 섀넌 주도)

### 성능 — Faster CPython (10~60% 속도 향상)

3.11은 언어 문법보다 **속도**가 헤드라인이다. 표준 벤치마크 스위트에서 3.10 대비 평균 **1.25배** 빠르고, 워크로드에 따라 10~60% 향상된다. 주된 기법은 세 가지다.

- **Adaptive Specializing Interpreter (PEP 659)**: 실행 중 자주 도는 바이트코드를 관찰해, 타입이 안정적이면 더 빠른 특화(specialized) 명령으로 교체한다(인라인 캐싱). 예컨대 `a + b`가 매번 int면 일반 `BINARY_OP` 대신 int 전용 연산으로 바꾼다.
- **Zero-cost exceptions**: `try` 블록 진입 비용을 없앴다. 예외가 발생하지 않는 한 `try`는 공짜에 가깝고, 예외 처리 자체도 약 10% 빨라졌다.
- **더 빠른 함수 호출**: 프레임 객체를 경량화하고 파이썬→파이썬 호출에서 C 스택 재귀를 제거.

```python
# 같은 코드인데 그냥 더 빠르다 — 재작성이 필요 없는 게 핵심
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)
```

**언제·왜**: 코드를 한 줄도 바꾸지 않고 인터프리터 업그레이드만으로 빨라진다. CPython이 "느리다"는 오랜 약점에 본격적으로 대응하기 시작한 전환점이며, 이 흐름은 3.12·3.13으로 이어진다.

### 예외 그룹과 except* (PEP 654)

여러 개의 **서로 무관한 예외를 동시에** 발생·처리한다. 동기 코드에선 드물지만, `asyncio.gather`처럼 여러 작업을 병렬 실행하면 동시에 여러 예외가 터질 수 있는데 기존 `except`로는 하나밖에 못 잡았다.

```python
# 여러 예외를 묶어서 던지고, except* 로 종류별로 골라 잡는다
try:
    raise ExceptionGroup("동시 작업 실패", [
        ValueError("잘못된 값"),
        TypeError("타입 오류"),
        KeyError("없는 키"),
    ])
except* ValueError as eg:
    print("값 오류 처리:", eg.exceptions)
except* (TypeError, KeyError) as eg:
    print("타입/키 오류 처리:", eg.exceptions)
```

함께 도입된 `asyncio.TaskGroup`이 이 위에서 동작한다 — 그룹 안 여러 태스크의 실패를 ExceptionGroup으로 모아 준다.

```python
async def main():
    async with asyncio.TaskGroup() as tg:       # 3.11 신설
        tg.create_task(fetch("a"))
        tg.create_task(fetch("b"))
    # 블록을 벗어나면 모든 태스크 완료 보장, 실패는 ExceptionGroup으로
```

### 그 외
- **정밀 에러 위치 (PEP 657)**: 트레이스백이 줄뿐 아니라 그 줄에서 **정확히 어느 표현식**이 터졌는지 `^^^^`로 가리킨다.
- **예외 노트 `add_note()` (PEP 678)**: 발생한 예외에 문맥 정보를 덧붙여 다시 던지기.
- **`typing.Self`·`LiteralString`·가변 제네릭(PEP 646)**, **`tomllib`**(TOML 파서 표준 탑재).

---

## Python 3.12 (2023년 10월)

> f-string의 마지막 제약을 풀고(PEP 701), 제네릭·타입 별칭을 위한 전용 문법(PEP 695)을 들인 "타입과 문자열의 완성도" 버전.

### 릴리스 정보
- 정식 출시일: 2023년 10월 2일
- 핵심 PEP: 701(f-string 정식 문법화), 695(타입 매개변수 문법), 698(`@override`), 709(컴프리헨션 인라인)

### f-string 문법 정식화 (PEP 701)

3.6의 f-string은 파서에 특수 처리된 "반쪽 문법"이라 제약이 많았다. 같은 종류의 따옴표 재사용 불가, 백슬래시 불가, 여러 줄·주석 불가. 3.12는 f-string을 **정식 문법으로 끌어올려** 이 모든 제약을 없앴다.

```python
# Before (~3.11): 안쪽에서 같은 따옴표를 못 써서 우회해야 함
data = {"name": "Ada"}
f"{data['name']}"          # OK지만 바깥이 작은따옴표면 충돌
# f"{data["name"]}"        # SyntaxError

# After (3.12): 따옴표 재사용·여러 줄·주석·백슬래시 모두 허용
f"{data["name"]}"                       # 같은 따옴표 OK
f"{ '\n'.join(items) }"                 # 백슬래시 OK
f"""{
    value                               # 여러 줄 + 주석 OK
}"""
```

### 타입 매개변수 문법 (PEP 695)

제네릭 클래스·함수와 타입 별칭을 위한 **전용 문법**이 생겼다. 기존에는 `TypeVar`를 따로 선언하고 `Generic`을 상속해야 했다.

```python
# Before: TypeVar 선언 + Generic 상속, 별칭은 명시적 TypeAlias
from typing import TypeVar, Generic, TypeAlias
T = TypeVar("T")
class Stack(Generic[T]):
    def push(self, item: T) -> None: ...
Vector: TypeAlias = list[float]

# After (3.12): 대괄호로 타입 매개변수를 그 자리에 선언
class Stack[T]:                         # TypeVar·Generic 불필요
    def push(self, item: T) -> None: ...

def first[T](items: list[T]) -> T:      # 제네릭 함수
    return items[0]

type Vector = list[float]               # type 문 — 1급 타입 별칭
```

**언제·왜**: 제네릭을 쓰는 라이브러리에서 보일러플레이트(TypeVar 선언)를 없애고, 스코프 규칙도 명확해진다. 다른 정적 타입 언어(TypeScript·Java)와 비슷한 모양이 되어 진입 장벽이 낮아졌다.

### 그 외
- **Per-interpreter GIL (PEP 684)**: 서브인터프리터마다 독립 GIL을 가질 수 있는 기반(C-API 수준) — 3.13의 동시성 작업으로 이어지는 토대.
- **`@override` 데코레이터 (PEP 698)**: 부모 메서드를 오버라이드한다는 의도를 명시 → 오타나 시그니처 변경 시 정적 검사기가 잡음.
- **컴프리헨션 인라인화 (PEP 709)**: 리스트/딕트/셋 컴프리헨션이 별도 함수 프레임 없이 인라인 실행 → 최대 2배 빠름.
- **개선된 에러 메시지**: `import` 오타, `self.` 누락 등에 구체적 제안.

---

## Python 3.13 (2024년 10월)

> **GIL 제거(experimental free-threading)와 JIT 컴파일러** — Python의 30년 숙원 두 개에 동시에 손댄, 이 시대의 정점이자 다음 시대의 문.

### 릴리스 정보
- 정식 출시일: 2024년 10월 7일
- 핵심 PEP: 703(free-threaded·GIL 비활성화), 744(JIT 컴파일러), 667(`locals()` 의미 명확화)
- 비고: free-threading과 JIT 모두 **실험적(experimental)** — 기본 빌드에는 꺼져 있고, 별도 빌드/옵션으로 활성화한다.

### GIL 제거 — Free-Threaded CPython (PEP 703, 실험적)

**GIL(Global Interpreter Lock)**은 "한 번에 한 스레드만 바이트코드를 실행"하게 강제하는 락으로, CPython이 메모리 관리를 단순·안전하게 유지해 온 장치다. 대가로 **CPU 바운드 멀티스레딩에서 멀티코어를 못 살린다**는 게 30년 묵은 약점이었다(그래서 다들 `multiprocessing`으로 우회했다).

3.13은 GIL을 **끌 수 있는** 특수 빌드(`python3.13t`, free-threaded build)를 실험적으로 제공한다.

```python
import sys
# free-threaded 빌드인지 확인
print(sys._is_gil_enabled())     # free-threaded 빌드에선 False

from concurrent.futures import ThreadPoolExecutor

def cpu_heavy(n):
    return sum(i * i for i in range(n))

# GIL 없는 빌드에서는 이 스레드들이 진짜로 여러 코어에서 병렬 실행된다
with ThreadPoolExecutor(max_workers=8) as ex:
    results = list(ex.map(cpu_heavy, [10_000_000] * 8))
```

**언제·왜**: CPU 바운드 작업(수치 계산·이미지 처리)을 프로세스 분리 없이 스레드로 병렬화하고 싶을 때. 다만 단일 스레드 성능은 다소 떨어지고, C 확장 호환성·생태계 대응이 남아 있어 **아직 실험적**이다. 그럼에도 "Python에서 GIL은 영원하다"는 통념을 깬, 방향을 바꾼 사건이다.

### JIT 컴파일러 (PEP 744, 실험적)

자주 실행되는 코드 경로를 런타임에 기계어로 컴파일하는 **JIT(Just-In-Time)**가 처음 들어왔다. **copy-and-patch** 방식의 가벼운 JIT으로, 3.11의 특화 인터프리터가 만든 마이크로옵 추적을 기반으로 한다.

```python
# 코드 변경 없음 — 핫 루프를 런타임에 기계어로 컴파일
# 빌드 시 --enable-experimental-jit 로 켠다
def hot_loop():
    total = 0
    for i in range(10_000_000):
        total += i * i
    return total
```

**언제·왜**: 3.13 시점의 성능 향상은 **미미하다(modest)** — 당장의 속도보다, 앞으로 몇 개 버전에 걸쳐 키워 갈 **인프라의 첫 삽**이라는 의미가 크다. 기본 비활성·옵트인.

### 새 대화형 인터프리터 (REPL)

PyPy의 코드를 기반으로 REPL을 새로 썼다. **여러 줄 편집·히스토리 보존·컬러 출력·블록 단위 들여쓰기**를 지원한다 — 이전엔 여러 줄 함수 정의를 위로 올려 고쳐 다시 실행하는 게 불가능했다.

### 그 외
- **개선된 에러 메시지**에 컬러 트레이스백, **`locals()` 의미 명확화 (PEP 667)**.
- **타입 보강**: `typing.TypeIs` (PEP 742, 타입 좁히기), 제네릭 타입 매개변수의 **기본값** (PEP 696), `warnings.deprecated` 데코레이터 (PEP 702).
- **점진적 표준 라이브러리 정리 (PEP 594, "dead batteries")**: 오래된 모듈 다수 제거.

---

## 시대를 관통하는 흐름 — 정리

| 버전 | 연도 | 한 줄 테마 | 대표 기능 |
|------|------|-----------|-----------|
| 3.5 | 2015 | 비동기·타입의 초석 | `async`/`await`, `typing`, `@` |
| 3.6 | 2016 | 일상 가독성 | f-string, 변수 어노테이션 |
| 3.7 | 2018 | 보일러플레이트 제거 | `dataclasses`, 모듈 `__getattr__` |
| 3.8 | 2019 | 문법 정밀화 | 바다코끼리 `:=`, 위치 전용 `/` |
| 3.9 | 2020 | 매끄러운 다듬기 | dict `\|`, 내장 제네릭 `list[int]` |
| 3.10 | 2021 | 구조적 분기 | `match`/`case`, `X \| Y` 유니언 |
| 3.11 | 2022 | 속도 | Faster CPython(+10~60%), 예외 그룹 |
| 3.12 | 2023 | 타입·문자열 완성 | f-string 정식화, `class C[T]` |
| 3.13 | 2024 | 병렬성의 문 | GIL 제거(실험), JIT(실험), 새 REPL |

세 개의 큰 물줄기가 보인다.

1. **타입 시스템의 점진적 완성** (3.5 → 3.13): `typing` 도입(3.5) → 변수 어노테이션(3.6) → 내장 제네릭(3.9) → `X | Y`(3.10) → 전용 문법 `class C[T]`(3.12) → 제네릭 기본값(3.13). "동적 타입이지만 원하면 정적으로 검증되는" 언어로 일관되게 진화했다.
2. **비동기 → 동시성의 완성** (3.5 → 3.13): `async`/`await`(3.5) → 예외 그룹·TaskGroup(3.11) → GIL 제거(3.13). I/O 동시성에서 시작해 마침내 진짜 CPU 병렬성까지.
3. **성능의 부상** (3.11 →): Faster CPython(3.11) → 컴프리헨션 인라인(3.12) → JIT(3.13). "Python은 느리다"는 명제에 정면으로 답하기 시작했다.

읽는 사람이 가져갈 핵심: **새 문법은 대부분 "기존에 어색하던 패턴을 정식 문법으로 승격"한 것**이다(콜백→`async`, `%`→f-string, 보일러플레이트→`dataclass`, 중첩 if→`match`). 그래서 "이 기능을 왜 쓰나"는 거의 항상 "그 전에 무엇이 불편했나"를 보면 답이 나온다.

---

## 참고 출처

### 공식 What's New
- [What's New In Python 3.5 (docs.python.org)](https://docs.python.org/3/whatsnew/3.5.html)
- [What's New In Python 3.6](https://docs.python.org/3/whatsnew/3.6.html)
- [What's New In Python 3.7](https://docs.python.org/3/whatsnew/3.7.html)
- [What's New In Python 3.8](https://docs.python.org/3/whatsnew/3.8.html)
- [What's New In Python 3.9](https://docs.python.org/3/whatsnew/3.9.html)
- [What's New In Python 3.10](https://docs.python.org/3/whatsnew/3.10.html)
- [What's New In Python 3.11](https://docs.python.org/3/whatsnew/3.11.html)
- [What's New In Python 3.12](https://docs.python.org/3/whatsnew/3.12.html)
- [What's New In Python 3.13](https://docs.python.org/3/whatsnew/3.13.html)

### 핵심 PEP
- [PEP 492 – Coroutines with async and await syntax](https://peps.python.org/pep-0492/)
- [PEP 484 – Type Hints](https://peps.python.org/pep-0484/)
- [PEP 465 – A dedicated infix operator for matrix multiplication](https://peps.python.org/pep-0465/)
- [PEP 498 – Literal String Interpolation (f-strings)](https://peps.python.org/pep-0498/)
- [PEP 526 – Syntax for Variable Annotations](https://peps.python.org/pep-0526/)
- [PEP 557 – Data Classes](https://peps.python.org/pep-0557/)
- [PEP 562 – Module __getattr__ and __dir__](https://peps.python.org/pep-0562/)
- [PEP 572 – Assignment Expressions (walrus)](https://peps.python.org/pep-0572/)
- [PEP 570 – Python Positional-Only Parameters](https://peps.python.org/pep-0570/)
- [PEP 584 – Add Union Operators To dict](https://peps.python.org/pep-0584/)
- [PEP 585 – Type Hinting Generics In Standard Collections](https://peps.python.org/pep-0585/)
- [PEP 634 – Structural Pattern Matching: Specification](https://peps.python.org/pep-0634/)
- [PEP 604 – Allow writing union types as X | Y](https://peps.python.org/pep-0604/)
- [PEP 654 – Exception Groups and except*](https://peps.python.org/pep-0654/)
- [PEP 659 – Specializing Adaptive Interpreter](https://peps.python.org/pep-0659/)
- [PEP 701 – Syntactic formalization of f-strings](https://peps.python.org/pep-0701/)
- [PEP 695 – Type Parameter Syntax](https://peps.python.org/pep-0695/)
- [PEP 703 – Making the Global Interpreter Lock Optional in CPython](https://peps.python.org/pep-0703/)
- [PEP 744 – JIT Compilation](https://peps.python.org/pep-0744/)
