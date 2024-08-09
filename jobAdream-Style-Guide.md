# **1. Language-specific Default Style Extention**

## 1.1. Python

- **Formatter** : Black Formatter

## 1.2. JavaScript

- **Formatter** : Prettier
- **Linter : ESLint**

### 1.2.1. Prettier Setting
```
{
  "$schema": "https://json.schemastore.org/prettierrc",
  "semi": false,
  "tabWidth": 2,
  "singleQuote": true,
  "printWidth": 100,
  "trailingComma": "none"
}
```

# **2. Code Style Rule**

## 2.1. Clean Code Naming Rule

### 2.1.1. **변수, 클래스명 : 명사(None)**

```jsx
class: FeatureExtract (X)
class: FeatureExtractor (O)

var: work (X)
var: worker (O)
```

### 2.1.2. 변수, 클래스명 : 관사X, to(2)를 제외한 전치사 가능한 생략

```jsx
var: a_cat (X)
var: cat (O)

var: the_number_of_worker (X)
var: num_workers (O)

class: Seq2seq
function: sentence_to_id()
var: char2id
```

### 2.1.3. iterators : 단수와 복수 구분

```python
items = [1,2,3,4,5]

for item in items: # 아이템들 중에 아이템
    print(item)
```

### 2.1.4. 함수명 : 동사+명사

```jsx
function: id() (X)
function: get_id() (O)
```

### 2.1.5. Boolean 타입 변수 : is_boolean

- is_ 접두사(prefix)를 사용

```python
is_human = True    # 사람인지 아닌지
is_animal = False  # 동물인지 아닌지
is_exist = True    # 존재하는지 안하는지
is_final_data = False  # 마지막 데이터인지 아닌지
...
```

## 2.2. Python ([Google Python Style Guide](https://yosseulsin-job.github.io/Google-Python-Style-Guide-kor/), PEP8)

### 2.2.1. 네이밍 가이드라인

| 타입 | 네이밍 | Example |
| --- | --- | --- |
| 패키지 | snake_case | lower_with_under |
| 모듈 | snake_case | lower_with_under |
| 클래스 | PascalCase | CapWords |
| 예외(Exception) | PascalCase | CapWords |
| 함수 | snake_case | lower_with_under() |
| 상수 | UPPER_CASE | CAPS_WITH_UNDER |
| 변수 | snake_case | lower_with_under |
| 메서드 | snake_case | lower_with_under() |
| 함수/메서드 매개변수 | snake_case | lower_with_under |

### 2.2.2. 피해야 하는 이름

- 아래와 같은 특별한 경우를 제외한 단일 글자는 피한다.
    - counters이나 iterators에서 사용할 때 (예. `i`, `j`, `k`, `v` 등)
    - `try/except`문에서 예외 식별자로 `e`를 사용할 때

### 2.2.3. 문자열 포매팅

- 문자열 포매팅(format)을 할 때 f-string 포매팅을 사용한다.
- 이유 
    - %Operator, str.format, f-string 3가지의 포매팅 속도를 비교하였을 때 f-string 속도가 가장 빠르다.
    - 표현식을 직접 평가하여 문자열에 삽입하기 때문에 추가적인 파싱이나 변환 작업 없이 직접적인 문자열 생성이 가능하다.
- f 접두사를 붙여 사용
```python
name = 'jobAdream'
print(f"Project : {name}")
# 출력 : "Project : jobAdream"
```

### 2.2.4. 매개변수 및 반환값 타입 어노테이션

> 상세설명 참조 : https://yosseulsin-job.github.io/Google-Python-Style-Guide-kor/#s3.19
> 
- 추후 수정이 불필요한 확정적으로 사용되는 타입들은 필히 명시
- 반환값이 None인 경우에는 `return None` 명시 및 `→ None` 타입 명시 필수

## 2.3. JavaScript ([Google JavaScript Style Guide](https://github.com/tipjs/javascript-style-guide?tab=readme-ov-file#%ED%95%A8%EC%88%98functions))

### 2.3.1. Naming Guideline

| 타입 | 네이밍 | Example |
| --- | --- | --- |
| 컴포넌트 | PascalCase | CapWords |
| 패키지  | PascalCase | CapWords |
| 클래스 | PascalCase | CapWords |
| 예외(Exception) | PascalCase | CapWords |
| 함수 | camelCase | camelCase() |
| 상수 | UPPER_CASE | CAPS_WITH_UNDER |
| 변수 | camelCase | camelCase |
| 메서드 | camelCase | camelCase() |
| 함수/메서드 매개변수 | camelCase | camelCase |

### 2.3.2. 변수 선언 : let, const이용, 1by1

- var 보단 let, const를 이용
- 한번의 선언에서 하나의 변수만을 선언
    - 선언도 제대로 안되고 오류가 자주 발생
    
    ```jsx
    const num1 = 0
    const num1 = 0
    const num1 = 0
    (O)
    ==================
    const num1, num2, num3 = 0
    const num1 = num2 = num3 = 0
    const num1 = const num2 = const num3 = 0
    (X)
    ```
    

### 2.3.3. 조건문 : ==과 !=대신에 ===과 !==를 사용

- **명시적 타입 검증**: `===`과 `!==`는 타입 변환을 수행하지 않기 때문에, 코드의 의도를 보다 명확하게 표현할 수 있다. 타입 변환에 의한 예기치 않은 동작을 방지할 수 있다.
- **버그 예방**: 암시적 타입 변환으로 인해 발생할 수 있는 버그를 줄일 수 있다. 예를 들어, `0 == false`는 `true`를 반환하지만, `0 === false`는 `false`를 반환하여 버그를 예방할 수 있다.
- **코드의 가독성**: `===`과 `!==`를 사용하면 비교할 때 의도하지 않은 타입 변환을 방지할 수 있어, 코드가 더 직관적이고 이해하기 쉬워진다.

# **3. git Style Rule**

## **3.1. commit Convention**

```
<type><is breakchange(!)>: <subject> // 제목
<BLANK LINE> // 구분줄\n
<body>       // 내용
```

### 3.1.1. 제목

```
<type><is breakchange(!)>: <subject> // 제목
```

- **제목 타입**: `<type>`
    - feat: 기능 (feature)
    - fix: 버그 수정
    - docs: 문서 작업 (documentation)
    - style: 포맷팅, 세미콜론 누락 등.
    - refactor: 리팩터링
    - test: 테스트
    - chore: 관리(maintain), 핵심 내용은 아닌 잡일 등
- **브레이크 체인지 여부**: `<is breakchange>`
    
    <aside>
    💡 기존 개발하는 방식에 비해 많이 변경된 경우를 알리기 위한 표시.
    
    또한, 브레이크 체인지가 존재하는 경우 변경내용에 대한 설명을 body에 작성
    
    </aside>
    
    - type뒤에 ‘!’ 추가
    - 예시
        - `feat!: 랭킹 점수 계산 공식 변경`
            
            ```
            feat!: 랭킹 점수 계산 공식 변경
            
            원래 해당 계산식을 사용했었지만
            이런 공식으로 코드가 수정되었습니다.
            ```
            
        - `feat: 로그인 기능 구현`
- **제목 내용**: `<subject>`
    - 명령조로 작성
    - 현재 시제 사용
    - 끝에 . 없이 작성

### 3.1.2. 바디: `<body>`

- 커밋에 대한 동기와 이전 코드와의 대조를 설명
- 현재 시제 사용
- 기본은 선택 사항
- 브레이크 포인트가 존재하는 경우, 반드시 변경 사항의 설명을 body에 명시할 것

## 3.2. 이슈(Issue)

- 제목은 제목은 '[#기능 번호] 기능명' 구조로 작성할 것
- 담당자(Assignees)를 명시 할 것
- Task list 기능을 적극 활용할 것
- 기능에 관련된 Issue라면 Github Project와 PR(PullRequest)과 연동하여 진행상황을 공유할 것

## 3.3. Pull Request

- 제목은 '[#기능 번호] 변경 사항' 구조로 작성할 것
- Issue와 연동할 것
- 예시
    - [#2] 로그인 기능
    - [#11] 게시글 업로드 기능 구현