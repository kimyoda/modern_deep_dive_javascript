## section12 함수

### 1. 함수를 호출할 때 무엇이 출력되는 지?

```js
function add(a, b) {
  return a + b;
}
console.log(add(2, 3));
```

- A. `2`
- B. `3`
- C. `5`
- D. `undefined`

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: `2`는 첫 인수다. 함수는 두 매개변수의 합을 반환한다.
- **B**: `3`은 둘째 인수다. 그대로 반환하지 않는다.
- **C**: 매개변수에 `2`와 `3`이 전달되고 합 `5`를 반환한다.
- **D**: 명시적인 `return`이 있으므로 결과값을 받을 수 있다.

</detail>

### 2. 함수 선언문보다 먼저 호출하면 어떻게 될 지?

```js
console.log(double(3));

function double(value) {
  return value * 2;
}
```

- A. `6`이 출력된다
- B. `undefined`가 출력된다
- C. `ReferenceError`가 발생
- D. `TypeError`가 발생

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 본문 실행 전에 함수 선언이 처리되어 첫 줄에서 호출할 수 있음
- **B**: `double`은 호출 시점에 이미 함수에 연결돼 있다.
- **C**: 선언문을 뒤에 적었지만 첫 줄에서 식별자를 참조할 수 있음
- **D**: 해당 시점의 `double`은 호출 가능한 함수다.

</detail>

### 3. `var`에 함수 표현식을 할당하기 전에 호출하면 어떻게 되는 지?

```js
try {
  double(3);
} catch (error) {
  console.log(error.name);
}

var double = function (value) {
  return value * 2;
};
```

- A. `6`을 출력한다
- B. `ReferenceError`을 출력
- C. 아무것도 출력하지 않음
- D. `TypeError`을 출력한다

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 함수 객체는 대입문이 실행되기 전이라 `double`에 아직 없다.
- **B**: `var` 선언은 먼저 처리 돼 식별자 자체는 존재.
- **C**: `undefined`를 함수처럼 호출해 `catch`가 실행됨
- **D**: 호출 시점에 `double`의 값은 `undefined`이므로 `TypeError`가 발생.

</detail>

### 4. 인수가 하나 부족할 때 무엇이 출력되는 지?

```js
function describe(name, role) {
  console.log(name, role);
}
describe("민지");
```

- A. `'민지'`, `null`
- B. `'민지'`, `undefined`
- C. `undefined`, `'민지'`
- D. `TypeError` 발생

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: 생략된 매개변수에 `null`이 들어가는 것은 아님
- **B**: 첫 인수만 전달했으므로 기본값 없는 `role`은 `undefined`이다.
- **C**: 인수는 매개변수의 순서에 맞춰 전달.
- **D**: 함수는 인수 개수가 다르다는 이유만으로 오류를 던지지 않음.

</detail>

### 5. 인수가 하나 더 많으면 어떤 결과가 나오는지?

```js
function first(value) {
  return value;
}
console.log(first(10, 20));
```

- A. `20`
- B. `30`
- C. `10`
- D. `undefined`

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: 둘째 인수는 첫 매개변수의 값을 덮어쓰지 않음.
- **B**: 함수에 두 값을 더하는 코드가 없음.
- **C**: `value`에 첫 인수 `10`이 전달됨. 함수는 추가 인수를 사용하지 않음
- **D**: `value`는 첫 번째 인수로 초기화됨

</detail>

### 6. 반환문을 만난 뒤 어떤 결과가 나오는 지?

```js
function run() {
  return 7;
  console.log("다음");
}
console.log(run());
```

- A. `7`만 출력된다.
- B. `'다음'` -> `7`
- C. `7` -> `'다음'`
- D. `undefined`만 출력된다

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: `return`이 함수를 종료하고 바깥 출력문이 반호나값 `7`을 읽음
- **B**: 반환문 뒤에 있는 출력문에 도달하지 않음.
- **C**: `return` 이후 함수 실행이 이어지지 않음.
- **D**: 반환문에 명시한 값은 `7`이다.

</detail>

### 7. 즉시 실행 함수 표현식 결과는 무엇인지?

```js
const result = (function (value) {
  return value * 2;
})(4);

console.log(result);
```

- A. 함수객체
- B. `4`
- C. `undefined`
- D. `8`

<detail>
<summary>정답과 해설 보기</summary>

**정답 D**

- **A**: 뒤의 `(4)`가 함수 객체를 즉시 호출한다.
- **B**: `4`는 인수이고 함수는 그 두 배를 반환한다.
- **C**: 반환문에서 숫자 값을 돌려준다
- **D**: 정의한 함수를 곧바로 호출해 결과 `8`을 저장

</detail>

### 8. 재귀 함수의 출력은 무엇인지?

```js
function sum(n) {
  if (n === 0) {
    return 0;
  }
  return n + sum(n - 1);
}
console.log(sum(3));
```

- A. `3`
- B. `6`
- C. `0`
- D. 무한히 호출된다

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: 첫 호출의 `3`에 재귀 호출 결과가 더해진다
- **B**: `sum(0)`이 `0`을 반환하며 `3 + 2 + 1 + 0`으로 계산된다.
- **C**: `0`은 종료 조건에 도달한 호출의 결과다.
- **D**: 호출할 때마다 `n`이 줄어 `0`에서 멈춘다

</detail>

### 9. 콜백을 전달하면 어떤 값이 반환되는 지?

```js
function apply(value, callback) {
  return callback(value);
}
console.log(apply(4, (n) => n + 3));
```

- A. `4`
- B. `3`
- C. `7`
- D. `undefined`

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: `4`는 콜백에 들어가는 인수다.
- **B**: `3`는 콜백이 더하는 값이다.
- **C**: `apply`가 콜백을 호출하고 그 반환값 `7`을 돌려준다.
- **D**: `apply`와 콜백 모두 결과를 반환한다.

</detail>

### 10. 이 함수가 두 번 호출될 때 결과는 무엇인지?

```js
function addTax(price, tax) {
  return price + tax;
}
console.log(addTax(1000, 100), addTax(1000, 100));
```

- A. `1100 1100`
- B. `1100 1100`
- C. `1000 1100`
- D. `100 100`

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 두 호출에 모두 `1000 + 100`으로 `1100`을 계산한다. 같은 입력에 같은 값을 반환하고 외부 상태를 바꾸지 않는 순수 함수의 예다
- **B**: 앞선 호출 결과가 다음 호출의 `price`에 누적되지 않음.
- **C**: 첫 호출에 `tax`를 더한다.
- **D**: `tax`만 반환하지 않고 두 인수의 합을 반환한다.

</detail>
