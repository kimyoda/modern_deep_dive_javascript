## section11 원시 값과 객체의 비교

### 1. 두 변수의 값은 각각 무엇인지?

```js
let first = 10;
let second = first;
second = 20;

console.log(first, second);
```

- A. `20 20`
- B. `10 20`
- C. `10 10`
- D. `20 10`

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: 원시 값을 대입하면 두 변수가 같은 바인딩을 공유하지 않는다.
- **B**: `second`에 복사된 값을 바꿔도 `first`는 `10`이다.
- **C**: `second`는 마지막에 `20`으로 재할당한다.
- **D**: 재할당한 변수는 `first`가 아니라 `second`이다.

</detail>

### 2. 문자열을 이어 붙인 뒤 무엇이 출력인지

```js
let first = "JS";
let second = first;
first += "!";

console.log(first, second);
```

- A. `'JS'`, `'JS'`
- B. `'JS!'`, `'JS!'`
- C. `'JS'`, `'JS!'`
- D. `'JS!'`, `'JS'`

<detail>
<summary>정답과 해설 보기</summary>

**정답 D**

- **A**: `+=`는 문자열 연결 결과를 `first`에 재할당한다.
- **B**: `second`에는 이전 문자열 값이 남는다.
- **C**: 연결 결과를 저장한 변수는 `first`이다.
- **D**: 새 문자열 `'JS!'`가 `first`에 들어가고 `second`는 `'JS'`를 유지.

</detail>

### 3. 두 변수가 같은 객체를 가리키면 어떤 결과가 나오는지?

```js
const original = { count: 1 };
const alias = original;
alias.count = 2;

console.log(original.count, original === alias);
```

- A. `2`, `true`
- B. `1`, `true`
- C. `2`, `false`
- D. `1`, `false`

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 참조 값이 복사돼 둘 다 같은 객체를 가리킨다.
- **B**: `alias`로 수정한 프로퍼티를 `original`로 읽어도 `2`이다.
- **C**: 프로퍼티를 수정해도 객체의 동일성은 바뀌지 않는다.
- **D**: `alias = original`에서 새 객체를 만들지 않는다.

</detail>

### 4. `modified`에 새 객체를 넣은 뒤 무엇이 출력되는지

```js
const original = { level: 1 };
let modified = original;
modified = { level: 2 };

console.log(original.level, modified.level);
```

- A. `2 2`
- B. `1 1`
- C. `1 2`
- D. `2 1`

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: `modified`의 재할당은 원본 객체를 수정하지 않는다.
- **B**: `modified`는 이제 `level`이 `2`인 객체를 가리킨다.
- **C**: 새 참조 값은 `modified`에만 저장한다.
- **D**: `original.level`은 처음부터 `1`이다.

</detail>

### 5. 두 비교의 결과는 각각 무엇인지

```js
const left = { id: 1 };
const right = { id: 1 };

console.log(left === right, left.id === right.id);
```

- A. `true true`
- B. `false true`
- C. `false false`
- D. `true false`

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: 프로퍼티가 같아도 두 리터럴은 별개의 객체이다.
- **B**: 객체의 동일성은 다르지만 `id`의 숫자 값은 같음.
- **C**: 숫자 `1`과 `1`을 비교하면 `true`이다.
- **D**: 첫 비교는 객체 자체를, 둘째는 각 객체의 숫자 값을 비교한다.

</detail>

### 6. 문자열 인덱스에 값을 대입하면 어떻게 될지

```js
"use strict";

let text = "cat";

try {
  text[0] = "b";
  console.log(text);
} catch (error) {
  console.log(error.name);
}
```

- A. `'bat'`
- B. `'cat'`
- C. `'ReferenceError'`
- D. `'TypeError'`

<detail>
<summary>정답과 해설 보기</summary>

**정답 D**

- **A**: 문자열의 기존 문자 위치를 직접 바꿀 수 없다.
- **B**: 원본 값은 그대로지만 엄격 모드에 할당이 실패해 `catch`로 이동.
- **C**: `text`는 이미 선언돼 있어 참조 오류가 아니다.
- **D**: 엄격 모드에서 문자열 읽기 전용 인덱스에 대입하면 `TypeError`가 발생한다.

</detail>

### 7. 전개 문법으로 복사한 뒤 중첩 값은 어떻게 되는 지

```js
const original = { settings: { volume: 3 } };
const copy = { ...original };
copy.settings.volume = 8;

console.log(original === copy, original.settings.volume);
```

- A. `false`, `8`
- B. `false`, `3`
- C. `true`, `8`
- D. `true`, `3`

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 바깥 객체만 새로만들어지고 `settings` 참조는 공유한다.
- **B**: 얕은 복사는 중첩 객체까지 따로 만들지 않는다.
- **C**: 전개 문법은 새 바깥 객체를 생성한다.
- **D**: 바깥 객체는 다르지만 공유한 중첩 프로퍼티는 변경된다.

</detail>

### 8. 복사본의 중첩 객체도 따로 복사하면 무엇이 출력되는지

```js
const original = { settings: { volume: 3 } };
const copy = { ...original };
copy.settings.volume = 8;

console.log(original === copy, original.settings.volume);
```

- A. `8 8`
- B. `3 3`
- C. `3 8`
- D. `8 3`

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: 예제는 `settings`도 별도로 복사한다.
- **B**: 복사본의 `volume`에 `8`이 할당된다.
- **C**: `settings`가 다른 객체라 복사본의 변경이 원본에 반영되지 않음.
- **D**: 변경한 쪽은 원본이 아닌 복사본이다.

</detail>

### 9. 함수 안에서 원시 값과 객체를 다루면 무엇이 출력되는지

```js
function update(number, item) {
  number += 1;
  item.count += 1;
}

let count = 1;
const item = { count: 1 };
update(count, item);

console.log(count, item.count);
```

- A. `2 2`
- B. `1 2`
- C. `1 1`
- D. `2 1`

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: `number`의 재할당은 호출한 곳의 `count`에 영향을 주지 않음.
- **B**: 숫자 값과 객체 참조 값이 각각 전달된다. 객체 프로퍼티 변경만 밖에서도 보인다.
- **C**: 같은 객체를 가리키므로 `item.count`는 `2`로 바뀐다.
- **D**: 원시 값은 그대로이고 객체 프로퍼티가 증가한다.

</detail>

### 10. 함수 안에서 매개변수에 새 객체를 할당하면 어떻게 되는지

```js
function replace(item) {
  item = { count: 9 };
  return item;
}

const original = { count: 1 };
const result = replace(original);

console.log(original.count, result.count);
```

- A. `9 9`
- B. `1 1`
- C. `9 1`
- D. `1 9`

<detail>
<summary>정답과 해설 보기</summary>

**정답 D**

- **A**: 매개변수 재할당은 호출 쪽의 바인딩에 영향을 주지 않음
- **B**: `return`으로 돌려준 값은 새 객체이다.
- **C**: 원본 프로퍼티는 수정하지 않았음.
- **D**: 원본은 `1`을 유지하고 반환된 새 객체에 `9`가 들어 있음.

</detail>
