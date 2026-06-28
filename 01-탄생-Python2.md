# Python의 탄생부터 2.x까지 (1991 ~ 2008)

> 한 사람이 크리스마스 휴가에 취미로 시작한 언어가, 가독성이라는 단일한 신념을 끝까지 밀어붙여 세계에서 가장 널리 쓰이는 언어 중 하나가 되기까지의 첫 17년. ABC의 교훈을 물려받은 0.9.0에서 출발해, 모든 것이 객체가 되는 2.x로 성숙하기까지의 기록이다.

## 시대 개요
- 착수: 1989년 12월, 네덜란드 CWI(Centrum Wiskunde & Informatica)
- 창시자: 귀도 반 로섬(Guido van Rossum) — 훗날 "BDFL(Benevolent Dictator For Life, 자비로운 종신 독재자)"로 불린다
- 첫 공개: 1991년 2월, Python 0.9.0 (alt.sources 뉴스그룹에 게시)
- 이름의 유래: 영국 코미디 그룹 *몬티 파이썬의 비행 서커스(Monty Python's Flying Circus)* — 뱀이 아니다
- 이 문서의 범위: 0.9.0 → 1.x → 2.0(2000) → 2.2(2001) → 2.6(2008). Python 3.0 직전까지.

## 시대적 배경

### ABC라는 실패한 스승
1980년대 후반, 귀도 반 로섬은 CWI에서 **ABC**라는 교육용 언어 프로젝트에 참여하고 있었다. ABC는 초보자도 쉽게 배울 수 있도록 설계된 언어로, 들여쓰기로 블록을 표현하고, 고수준 자료형(리스트·딕셔너리에 해당하는 구조)을 내장하며, 컴파일 없이 바로 실행되는 등 당시로서는 앞선 아이디어를 담고 있었다. 그러나 ABC는 실패했다. 닫힌 설계 탓에 사용자가 확장할 수 없었고(파일 I/O조차 빈약했다), 운영체제나 외부 라이브러리와 연결할 통로가 없었기 때문이다.

귀도는 ABC의 **좋은 아이디어(가독성·들여쓰기·고수준 자료형)는 살리되, 그 치명적 약점(확장 불가·고립)은 버리는** 언어를 원했다. 마침 그는 Amoeba라는 분산 운영체제 프로젝트에서 시스템 관리 도구를 만들 언어가 필요했는데, C는 너무 저수준이었고 셸 스크립트는 너무 빈약했다. 그 사이의 빈자리를 메우는 것이 Python의 출발 동기였다.

### "취미 프로젝트"
1989년 12월 크리스마스 연휴, 귀도는 시간을 보낼 "취미 프로그래밍 프로젝트"로 인터프리터를 만들기 시작했다. ABC에서 물려받은 들여쓰기 기반 문법, 예외 처리, 그리고 C 모듈로 언제든 확장할 수 있는 개방형 구조 — 이 세 가지가 처음부터 설계의 뼈대였다. **확장성**은 ABC가 죽은 이유에 대한 직접적인 응답이었다.

## 주요 추가 기능 (언제·왜)

### Python 0.9.0 — 첫 공개 (1991년 2월)
첫 공개 버전에서 이미 오늘날 Python을 알아볼 수 있는 핵심이 갖춰져 있었다. **상속을 지원하는 클래스, 예외 처리, 함수, 그리고 핵심 자료형 `list`·`dict`·`str`**이 들어 있었다.

```python
# 0.9.0 시점에 이미 가능했던 코드의 모습
class Animal:
    def __init__(self, name):
        self.name = name
    def speak(self):
        raise NotImplementedError   # 예외도 처음부터 있었다

names = ['Eric', 'John', 'Graham']   # list
ages = {'Eric': 40, 'John': 38}      # dict
```

**왜 중요한가**: 대부분의 언어가 절차적 기능부터 시작해 객체지향을 나중에 덧붙인 것과 달리, Python은 첫날부터 클래스·예외·고수준 자료형을 내장했다. ABC의 "고수준 자료형을 언어에 박아 넣는다"는 철학을 계승하되, 모듈 시스템으로 외부 확장 통로를 열어 둔 것이 결정적 차이였다.

### Python 1.0 — 함수형 도구의 합류 (1994년 1월)
1.0에서 **`lambda`·`map`·`filter`·`reduce`**라는 함수형 프로그래밍 도구가 추가되었다. 귀도의 회고에 따르면 이 기능들은 "이것들을 그리워하던 한 Lisp 해커가 동작하는 패치를 제출해 준 덕분에" 들어왔다.

```python
nums = [1, 2, 3, 4, 5]
squares = map(lambda x: x * x, nums)        # 함수형 변환
evens   = filter(lambda x: x % 2 == 0, nums)
total   = reduce(lambda a, b: a + b, nums)  # 1.0에서는 내장 함수
```

**왜 중요한가**: 외부 기여자의 패치가 언어 핵심에 반영된 이 사건은, Python이 한 사람의 폐쇄적 산물이 아니라 **커뮤니티 기여로 자라는 언어**임을 보여 준 초기 신호였다. (다만 귀도 자신은 함수형 스타일을 그리 좋아하지 않았고, 훗날 Python 3에서 `reduce`는 `functools`로 밀려난다.)

### 거주지의 변천 — CWI → CNRI → BeOpen
초기 Python은 만든 사람이 어디에 소속돼 있느냐에 따라 라이선스와 배포 주체가 바뀌는, 다소 불안정한 시기를 거쳤다.

- **CWI 시기 (~1995)**: 네덜란드 CWI에서 1.2까지 릴리스.
- **CNRI 시기 (1995~2000)**: 귀도가 미국 버지니아주 레스턴의 CNRI(Corporation for National Research Initiatives)로 옮겨 1.3~1.6을 릴리스. 이 무렵 `comp.lang.python` 뉴스그룹과 첫 워크숍이 생기며 커뮤니티가 형성된다.
- **BeOpen 시기 (2000)**: 핵심 개발팀이 BeOpen.com으로 옮겨 PythonLabs 팀을 꾸리고 **Python 2.0**을 릴리스. 이후 곧 Digital Creations(훗날 Zope Corporation)로 이동.

**왜 중요한가**: 1.6의 CNRI 라이선스에는 "버지니아주 법을 따른다"는 조항이 있었는데, 자유소프트웨어재단(FSF)은 이것이 GPL과 호환되지 않는다고 보았다. BeOpen·CNRI·FSF의 협상 끝에 GPL 호환 라이선스로 정리되었고, 이 과정이 오늘날 **Python Software Foundation 라이선스**의 토대가 되었다. 언어의 기능사만큼이나 "누가 소유하고 어떤 라이선스로 푸는가"가 초기 Python의 운명을 좌우했다.

### Python 2.0 — 현대 Python의 시작 (2000년 10월 16일)
BeOpen에서 나온 단 하나의 릴리스이자, 오늘날 Python 코드의 관용구가 본격적으로 자리 잡은 분수령이다.

**1) 리스트 컴프리헨션 (List Comprehension)** — Haskell·SETL의 영향을 받아 도입. `map`/`filter`/`lambda`의 조합을 한 줄의 읽기 쉬운 식으로 대체한다.

```python
# 도입 전: 함수형 도구의 조합 또는 명시적 루프
squares = map(lambda x: x * x, range(10))

# 도입 후: 의도가 그대로 드러나는 표현식
squares = [x * x for x in range(10)]
evens   = [x for x in range(10) if x % 2 == 0]
```

**왜**: "읽기 좋은 코드"라는 Python의 핵심 가치를 문법 차원에서 구현한 대표 사례다. 이후 딕셔너리·집합·제너레이터 컴프리헨션으로 확장되며 Python다움(Pythonic)의 상징이 된다.

**2) 순환 참조 탐지 가비지 컬렉터 (Cycle-detecting GC)** — Python은 원래 **참조 카운팅**으로 메모리를 관리했는데, 이 방식은 객체가 서로를 가리키는 **순환 참조**를 회수하지 못해 메모리 누수를 일으켰다. 2.0은 참조 카운팅 위에 순환을 탐지해 끊어 주는 **세대별 보조 수집기**(`gc` 모듈)를 얹었다.

```python
a = {}
b = {}
a['b'] = b
b['a'] = a        # 서로를 가리키는 순환 — 참조 카운트는 0이 되지 않는다
del a, b          # 2.0 이전엔 누수, 2.0부터는 순환 수집기가 회수
```

**왜**: 장기 실행 서버나 GUI처럼 객체 그래프가 복잡해지는 프로그램에서 메모리 누수는 치명적이었다. 이 변경으로 Python은 "오래 켜 두는" 응용에서도 신뢰할 수 있는 언어가 되었다.

**3) 유니코드 문자열 (Unicode)** — 2.0의 가장 큰 신규 기능. ASCII의 8비트를 넘어 다국어 문자를 표현하는 새 기본 자료형 `unicode`가 추가되었다.

```python
u = u"안녕하세요"      # u 접두사로 유니코드 리터럴
print len(u)           # 바이트가 아니라 문자 수로 센다
```

**왜**: 인터넷이 영어권을 넘어 전 세계로 퍼지던 시기, 다국어 텍스트 처리는 필수가 되어 가고 있었다. 다만 2.x는 `str`(바이트)과 `unicode`(문자)를 **별개의 두 타입으로 공존**시켰고, 이 어정쩡한 이원 구조가 끝없는 인코딩 혼란을 낳아 — 훗날 Python 3가 둘을 통합하며 하위 호환을 깨는 가장 큰 이유가 된다.

**그 외**: 증분 대입 연산자(`x += 1`), 본격적인 `string` 메서드 정착, 그리고 **개방형 의사결정 절차인 PEP(Python Enhancement Proposal) 프로세스의 시작**도 이 시기다.

### Python 2.2 — 타입과 클래스의 통합 (2001년 12월)
"정리(cleanup) 릴리스"로 불린다. Python 내부의 오래된 비일관성을 도려내고, 언어의 객체 모델을 근본적으로 다시 세웠다.

**1) 새로운 형식의 클래스 (New-style classes, PEP 252/253)** — 그전까지 `list`·`dict` 같은 **내장 타입**과 사용자가 `class`로 정의한 **클래스**는 서로 다른 종족이었고, 내장 타입을 상속할 수 없었다. 2.2는 둘의 구분을 없애 **모든 것을 `object`에서 출발하는 하나의 타입 계층으로 통합**했다.

```python
# new-style: object를 상속하면 내장 타입도 부모로 삼을 수 있다
class MyList(list):          # 2.2 이전엔 불가능했다
    def second(self):
        return self[1]

# property, __slots__, 일관된 super() 등 new-style에서만 가능한 기능들
class Temperature(object):
    def __init__(self, c):
        self._c = c
    @property
    def fahrenheit(self):
        return self._c * 9 / 5 + 32
```

**왜**: 내장 타입과 사용자 클래스를 차별하던 "어두운 구석"을 없애, 메타클래스·디스크립터·`property` 같은 강력한 객체 모델 기능의 토대를 깔았다. 이 통합은 Python 3에서 완성되어 모든 클래스가 자동으로 new-style이 된다.

**2) 반복자 (Iterators, PEP 234)** — `for` 루프가 동작하는 방식을 `__iter__()`/`next()`라는 명시적 프로토콜로 표준화했다. 이로써 어떤 객체든 반복 가능하게 만들 수 있게 되었다.

**3) 제너레이터 (Generators, PEP 255)** — `yield` 키워드로 값을 하나씩 "지연 생산"하는 함수. 큰 데이터를 한꺼번에 메모리에 올리지 않고 필요할 때마다 흘려보낼 수 있다.

```python
def countdown(n):
    while n > 0:
        yield n          # 값을 내보내고 그 자리에서 멈춘다
        n -= 1

for x in countdown(3):   # 3, 2, 1 을 차례로
    print x
```
2.2에서는 모듈 맨 위에 `from __future__ import generators`를 적어야 활성화됐고, 2.3에서 정식 문법으로 승격된다.

**왜**: 반복자와 제너레이터는 메모리 효율적이고 게으른(lazy) 데이터 처리의 문을 열었다. 이 둘은 훗날 컴프리헨션·`itertools`·코루틴·`async`로 이어지는 Python 데이터 흐름 사고방식의 출발점이 된다.

### Python 2.3 ~ 2.6 — 성숙과 다리 놓기 (2003 ~ 2008)
2.x는 이 시기에 실무 언어로 무르익는다. 매 릴리스가 큼직한 기능을 하나씩 안정시켰다.

- **2.3 (2003)**: 제너레이터 정식화, `sets` 모듈, 더 빠른 import.
- **2.4 (2004)**: **데코레이터(`@`) 문법(PEP 318)** — 함수를 감싸 기능을 덧입히는 선언적 문법. 제너레이터 식, 내장 `set` 타입, `decimal` 모듈.
  ```python
  @staticmethod
  def helper():            # @ 한 줄로 함수를 변형 — 2.4의 대표 문법
      ...
  ```
- **2.5 (2006)**: **`with` 문(PEP 343)** — 파일·락 등 자원을 안전하게 열고 닫는 컨텍스트 매니저. `yield`가 식으로 승격되어 코루틴의 씨앗이 된다.
  ```python
  with open('data.txt') as f:   # 블록을 벗어나면 자동으로 close
      data = f.read()
  ```
- **2.6 (2008년 10월 1일)**: **Python 3로 가는 다리**. `from __future__ import` 기능과 `-3` 경고 플래그로 3.0의 변화를 미리 맛보게 했다. 2.6은 그 자체로 새 기능을 더하기보다, 거대한 비호환 도약을 앞두고 마이그레이션 통로를 닦는 역할이었다.

**왜**: 데코레이터·`with`·제너레이터 식은 오늘날 우리가 매일 쓰는 관용구다. 이 시기에 Python은 스크립트 언어를 넘어 웹(Django·Zope)·과학 계산(NumPy의 전신)·시스템 도구의 주력으로 자리 잡는다.

## 철학 — 가독성이라는 헌법

### "코드는 쓰는 것보다 읽히는 일이 더 많다"
Python의 모든 설계 결정을 관통하는 원칙이다. 중괄호 대신 **들여쓰기로 블록을 강제**한 것이 그 상징이다 — 다른 언어에서는 스타일 권장에 불과한 것을 Python은 문법으로 못 박아, 누가 짜든 비슷한 모양의 코드가 나오게 했다.

### Zen of Python (PEP 20)
팀 피터스(Tim Peters)가 1999년 메일링 리스트에 올린 19개의 격언으로, 2004년 **PEP 20**으로 정식화되었다. 인터프리터에서 `import this`를 치면 부활절 달걀처럼 출력된다.

```python
>>> import this
The Zen of Python, by Tim Peters

Beautiful is better than ugly.          # 아름다운 것이 추한 것보다 낫다
Explicit is better than implicit.       # 명시적인 것이 암시적인 것보다 낫다
Simple is better than complex.          # 단순한 것이 복잡한 것보다 낫다
...
Readability counts.                     # 가독성은 중요하다
There should be one-- and preferably only one --obvious way to do it.
```

**왜 중요한가**: Perl의 "방법은 여러 가지(TMTOWTDI)"와 정반대로, Python은 **"한 가지 명백한 방법이 있어야 한다"**를 지향한다. 격언 20개 중 19개만 적혀 있고 마지막 하나는 "귀도가 채우도록" 비워 둔 농담까지 — 이 문서 자체가 Python 문화의 자기 정체성 선언이다.

## 영향과 의의

1. **"읽기 쉬운 코드"를 산업 표준으로** — 들여쓰기 강제와 Zen of Python은 가독성을 미덕이 아닌 규범으로 만들었다. 이후 많은 언어가 간결한 문법을 지향하게 된 데에 Python의 영향이 크다.

2. **2.x가 깐 토대 위에 생태계가 자랐다** — new-style class(객체 모델), 제너레이터/반복자(데이터 흐름), 데코레이터·`with`(선언적 자원 관리)는 Django·NumPy·SQLAlchemy 같은 후대 프레임워크의 문법적 기반이 되었다.

3. **`str`/`unicode` 이원 구조라는 빚** — 2.0이 유니코드를 "기존 `str` 옆에 새 타입으로" 붙인 타협은 두고두고 인코딩 혼란을 낳았고, 이를 근본부터 고치려는 시도가 곧 Python 3.0(2008년 12월, 비호환 도약)이다. 즉 2.x의 가장 큰 미해결 과제가 다음 시대의 가장 큰 사건을 불렀다.

4. **개방형 거버넌스의 정착** — PEP 프로세스와 BDFL 모델은 한 사람의 취미를 수만 명이 함께 키우는 언어로 전환시킨 제도적 장치였다. 라이선스 분쟁(CNRI)과 그 해결은 오늘날 Python Software Foundation의 전사다.

> 2.x 계열은 이후 2010년 **2.7**을 마지막으로 동결되며, 2020년 1월 1일 공식 지원이 종료된다. 그러나 1991년의 0.9.0에서 굳어진 "가독성이 먼저다"라는 신념은 한 줄도 바뀌지 않은 채 Python 3로 이어진다.

## 참고 출처
- [Python (programming language) — Wikipedia](https://en.wikipedia.org/wiki/Python_(programming_language))
- [History of Python — Wikipedia](https://en.wikipedia.org/wiki/History_of_Python)
- [What's New in Python 2.0 — Python 공식 문서](https://docs.python.org/3/whatsnew/2.0.html)
- [What's New in Python 2.2 — Python 공식 문서](https://docs.python.org/2/whatsnew/2.2.html)
- [Unifying types and classes in Python 2.2 — Python.org](https://www.python.org/download/releases/2.2/descrintro/)
- [PEP 20 – The Zen of Python](https://peps.python.org/pep-0020/)
- [PEP 234 – Iterators](https://peps.python.org/pep-0234/)
- [PEP 255 – Simple Generators](https://peps.python.org/pep-0255/)
- [PEP 318 – Decorators for Functions and Methods](https://peps.python.org/pep-0318/)
- [PEP 343 – The "with" Statement](https://peps.python.org/pep-0343/)
- [History and License — Python 공식 문서](https://docs.python.org/3/license.html)
- [Python 3.0 Release — Python.org](https://www.python.org/download/releases/3.0/)
