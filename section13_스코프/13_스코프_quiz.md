## section13 스코프

### 1. 블록 안과 밖에서 무엇이 출력되는 지?

```js
let message = "바깥";
{
  let message = "안쪽";
  conosle.log(message);
}
console.log(message);
```

- A. `'안쪽'` -> `'안쪽'`
- B. `'바깥'` -> `'안쪽'`
- C. `'바깥'` -> `'바깥'`
- D. `'안쪽'` -> `'바깥'`

<detail>
<summary>정답과 해설 보기</summary>

**정답 D**

- **A**: 블록 안의 `message`는 바깥 바인딩을 바꾸지 않음.
- **B**: 첫 출력은 블록 안에 있음.
- **C**: 안쪽 선언이 블록 안에서 바깥 이름을 가린다.
- **D**: 두 `message`는 서로 다른 스코프에 속한다.

</detail>

### 2. 함수를 호출했을 때 무엇이 출력되는 지?

```js
const label = "전역";

function outer() {
  const label = "외부 함수";
  function inner() {
    console.log(label);
  }
  inner();
}

outer();
```

- A. `'외부 함수'`
- B. `'전역'`
- C. `undefined`
- D. `ReferenceError` 발생

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: `inner`에 `label`이 없어 가장 가까운 상위 스코프에서 찾게 된다.
- **B**: 상위 함수에 같은 이름이 있으므로 탐색하지 않음
- **C**: 상위 함수 `label`에 이미 문자열이 저장돼 있음
- **D**: 스코프 체인에 접근 가능한 선언을 찾을 수 있음

</detail>

### 3. 외부에서 함수 지역 변수를 읽으면 어떻게 될 지

```js
function show() {
  const local = 42;
}

show();

try {
  console.log(local);
} catch (error) {
  console.log(error.name);
}
```

- A. `42`
- B. `undefined`
- C. `'ReferenceError'`
- D. `TypeError`

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: `42`
- **B**: `undefined`
- **C**: `ReferenceError`
- **D**: `TypeError`

</detail>

### 4. `read()`는 어느 `value`를 읽을까

```js
const value = "정의 위치";

function read() {
  return value;
}

function run() {
  const value = "호출 위치";
  console.log(read());
}

run();
```

- A. `'호출 위치'`
- B. `'정의 위치'`
- C. `undefined`
- D. `ReferenceError` 발생

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: 함수 호출 위치가 상위 스코프를 정하지않음.
- **B**: 렉시컬 스코프에서 함수가 정의된 위치의 상위 스코프를 사용
- **C**: `read`에서 접근 가능한 상위 바인딩에 문자열이 있음
- **D**: `read`가 정의된 범위에 `value`를 찾을 수 있음

</detail>

### 5. 함수가 정의된 블록 밖에서 호출되면 무엇을 읽는지

```js
let read;

{
  const label = "블록 안";
  read = () => label;
}

const label = "블록 밖";
console.log(read());
```

- A. `'블록 안'`
- B. `'블록 밖'`
- C. `undefined`
- D. `ReferenceError`

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 함수는 정의된 블록의 `label`에 계속 접근할 수 있음
- **B**: 호출 위치의 `label`로 참조 대상이 바뀌지 않음
- **C**: 블록 안의 바인딩은 문자열로 초기화됐음.
- **D**: 정의 시점의 환경을 통해 이름을 찾을 수 있음

</detail>

### 6. `var`로 선언한 변수를 그 블록 밖에서 읽으면 무엇이 출력되는 지

```js
function run() {
  if (true) {
    var count = 3;
  }
  console.log(count);
}
run();
```

- A. `undefined`.
- B. `ReferenceError` 발생
- C. 아무것도 출력하지 않음
- D. `3`

<detail>
<summary>정답과 해설 보기</summary>

**정답 D**

- **A**: `if` 본문이 실행 돼 `3`이 할당.
- **B**: `var`는 `if` 블록에 갇히지 않음
- **C**: 함수 호출 뒤 `console.log`까지 실행
- **D**: `var`의 범위는 여기서 `run` 함수 전체다.

</detail>

### 7. 같은 이름의 변수가 안쪽에 없으면 어떤 일이 일어나는지

```js
let total = 10;

function addOne() {
  total += 1;
}
addOne();

console.log(total);
```

- A. `10`
- B. `11`
- C. `1`
- D. `ReferenceError`

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: 안쪽에 새 변수를 선언하지 않았기 때문에 바깥 값이 변경.
- **B**: `total`을 상위 스코프에서 찾아 `11`로 갱신
- **C**: 기존 값 `10`을 `1`을 더한다
- **D**: 상위 스코프에 이미 선언된 이름이다.

</detail>

### 8. 서로 다른 함수가 동일한 이름을 선언하면 무엇이 출력되는 지?

```js
function first() {
  const id = 1;
  return id;
}
function second() {
  const id = 2;
  return id;
}

console.log(first(), second());
```

- A. `1 1`
- B. `2 2`
- C. `1 2`
- D. `SyntaxError` 발생

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: 두 함수가 같은 지역 변수를 공유하지 않음
- **B**: `second`의 선언이 `first` 값을 바꾸지 않음
- **C**: 각 함수에 독립적인 `id`가 있음
- **D**: 스코프가 다르므로 이름을 재사용할 수 있음

</detail>

### 9. 매개변수와 바깥 변수가 같은 이름이면 무엇이 출력되는 지

```js
const price = 100;

function show(price) {
  console.log(price);
}

show(200);
console.log(price);
```

- A. `200` -> `100`
- B. `100` -> `200`
- C. `200` -> `200`
- D. `100` -> `100`

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 함수 안에서 매개변수가 바깥 이름을 가리고, 함수 밖에서 바깥 값을 읽는다.
- **B**: 첫 출력에 읽는 값은 인수로 받은 `200`이다.
- **C**: 매개변수에 값을 전달해도 바깥 `price`는 변하지 않음.
- **D**: 함수 안에서 가장 가까운 `price`를 사용.

</detail>

### 10. 바깥 함수는 안쪽 함수의 지역 변수를 읽을 수 있는지?

```js
function outer() {
  function inner() {
    const secret = 7;
  }
  inner();

  try {
    console.log(secret);
  } catch (error) {
    console.log(error.name);
  }
}

outer();
```

- A. `7`이 출력된다
- B. `undefined`가 출력된다
- C. `'ReferenceError'`가 출력된다
- D. `'TypeError'`가 출력

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: 바깥 함수는 안쪽 함수의 지역 범위를 검색하지 않음
- **B**: 현재 범위에 바인딩 자체를 찾을 수 없다
- **C**: 스코프 체인은 안쪽에서 바깥으로 탐색. `outer`는 `inner`의 지역 이름을 읽지 못한다
- **D**: 존재하는 값에 잘못된 연산을 한 상황이 아니다.

</detail>
