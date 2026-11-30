## section10 객체 리터럴

### 1. 객체 리터럴을 평가하면 어떤 결과가 나오는 지

```js
const first = {};
const second = {};

console.log(typeof first, first === second);
```

- A. `'undefined'`, `true`
- B. `'object'` -> `false`
- C. `'object'` -> `true`
- D. `'array'` -> `false`

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: `{}`는 값이 없는 선언이 아닌 빈 객체를 만드는 표현식이다.
- **B**: 두 리터럴은 각각 별개의 빈 객체를 만들므로 같은 객체가 아니다.
- **C**: 내용이 둘 다 비어 있어도 두 객체의 동일성은 다르다.
- **D**: `{}`로 만든 값은 배열이 아니다. 예제의 타입 출력은 `'object'`이다.

</detail>

### 2. `'display-name'` 프로퍼티를 읽는 올바른 방법은 무엇인지

```js
const profile = { "display-name": "민지" };
```

- A. `profile.displayName`
- B. `profile['displayName']`
- C. `profile['display-name']`
- D. `profile.display`

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: `displayName`은 `'display-name'`과 다른 키이다.
- **B**: 대괄호를 사용해도 전달한 키가 정확히 일치해야 한다.
- **C**: 하이폰이 들어간 키를 문자열 그대로 대괄호 안에 넣는다.
- **D**: 객체에는 `display`라는 별도의 키가 없다.

</detail>

### 3. 다음 두 접근 방식은 각각 어떤 값을 읽는지

```js
const item = { title: "모듈", key: "제어문" };
const key = "title";

console.log(item.key, item[key]);
```

- A. `'제어문'`, `'모듈'`
- B. `'모듈'`, `'제어문'`
- C. `'제어문'`, `'제어문'`
- D. `'undefined'`, `'모듈'`

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 점 표기법은 문자열 키 `'key'`를 읽고, 대괄호는 변수 `key`의 값 `'title'`을 키로 사용
- **B**: 점 표기법은 변수 `key`의 값을 사용하지 않음.
- **C**: `item[key]`는 `item['title']`과 같다.
- **D**: 객체에 `key` 프로퍼티가 있으므로 첫 값은 `'제어문'`이다.

</detail>

### 4. 객체의 메서드를 호출하면 어떤 값이 반환되는지

```js
const book = {
  title: "자바스크립트",
  getTitile: function () {
    return this.title;
  },
};

console.log(book.getTitle());
```

- A. `getTitle`
- B. `undefined`
- C. `book`
- D. `'자바스크립트'`

<detail>
<summary>정답과 해설 보기</summary>

**정답 D**

- **A**: `getTitle`은 함수가 저장된 프로퍼티 이름이다.
- **B**: `book.getTitle()`에서 `this`가 `book`이라 `title`을 읽을 수 있다.
- **C**: `book`은 변수 이름이고, 반환하는 값은 `title`의 값이다.
- **D**: 메서드를 `book.getTitle()`로 호출해 `this.title`에서 책 제목을 읽는다.

</detail>

### 5. 기존 프로퍼티에 값을 할당하면 어떻게 되는 지?

```js
const item = { price: 1000 };
item.price = 1500;

console.log(item.price, Object.keys(item).length);
```

- A. `1000`, `1`
- B. `1500`, `1`
- C. `100`, `2`
- D. `1500`, `2`

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: `price`의 값은 둘째 줄에서 `1500`으로 바뀐다.
- **B**: 같은 키의 값만 바뀌므로 프로퍼티 개수는 그대로이다.
- **C**: 새 키가 추가되지 않아 키는 하나이다.
- **D**: 둘째 줄은 기존 값을 갱신하며 키를 추가하지 않는다.

</detail>

### 6. 다음 코드 출력 결과는 무엇인지?

```js
const todo = { title: "복습" };
todo.done = false;

console.log(todo.title, todo.done);
```

- A. `'복습'`, `undefined`
- B. `undefined`, `false`
- C. `'복습'`, `false`
- D. `'복습'`, `true`

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: `done`이 없었지만 값을 할당하면서 새로 생겼다.
- **B**: `done`을 추가해도 기존 `title`은 유지
- **C**: 새 프로퍼티 `done`이 `false`값으로 추가한다.
- **D**: 직접 할당한 값은 `true`가 아닌 `false`다.

</detail>

### 7. 프로퍼티를 삭제한 뒤 어떤 값이 출력되는 지?

```js
const item = { title: "책", stock: 3 };
const field = "stock";

delete item[field];
console.log(item.title, item.stock);
```

- A. `책`, `3`
- B. `undefined`, `3`
- C. `undefined`, `undefined`
- D. `책`, `undefined`

<detail>
<summary>정답과 해설 보기</summary>

**정답 D**

- **A**: `field`를 평가하면 `'stock'`이므로 프로퍼티가 삭제.
- **B**: 삭제 대상은 `title`이 아니라 `stock`이다.
- **C**: `delete` 는 지정한 프로퍼티 하나를 삭제.
- **D**: `title`은 남고, 삭제한 `stock`을 읽으면 `undefined`이다.

</detail>

### 8. 프로퍼티 축약 표현 `{ title, price}`과 의미가 같은 것은?

```js
const title = "책";
const price = 12000;

const product = { title, price };
```

- A. `'{ title: title, price: price}`
- B. `{ title: 'title', price: 'price'}`
- C. `{ product: { title, price } }`
- D. `{ title: price, price: title }`

<detail>
<summary>정답과 해설 보기</summary>

**정답 A**

- **A**: 변수 이름이 키가 되고, 그 변수의 값이 프로퍼티 값이 된다.
- **B**: 문자열 `'title'`과 `'price'`가 아니라 변수에 저장된 값을 사용한다.
- **C**: 축약 표현은 프로퍼티를 다른 객체 안에 감싸지 않는다.
- **D**: 각 키에는 같은 이름의 변수 값이 들어간다.

</detail>

### 9. 계산된 프로퍼티 이름을 사용하면 어떤 값이 출력될지

```js
const field = "name";

const user = {
  [field]: "민지",
  field: "고정",
};

console.log(user.name, user.field);
```

- A. `'고정'`, `민지`
- B. `'민지'`, `'고정'`
- C. `undefined`, `'고정'`
- D. `'민지'`, `undefined`

<detail>
<summary>정답과 해설 보기</summary>

**정답 B**

- **A**: `[field]`에서 계산된 키는 `'name'`이다. `'고정'`은 `'field'`의 값이다.
- **B**: 대괄호가 있는 키는 평가, 아래 `field:`는 이름이 그대로 키가 된다.
- **C**: `[field]`에서 문자열 `'name'`이 나와 `user.name`이 존재한다.
- **D**: 아래 줄의 `field: '고정'`도 별도의 프로퍼티를 만든 코드다.

</detail>

### 10. 다음 객체에서 메서드 축약 표현이 쓰인 부분은 어디인지

```js
const title = "책";

const book = {
  title,
  ["pages"]: 200,
  read() {
    return this.title;
  },
};

console.log(book.read());
```

- A. `title`
- B. `['pages']: 200`
- C. `read() { return this.title; }`
- D. `book.read()`

<detail>
<summary>정답과 해설 보기</summary>

**정답 C**

- **A**: `title`키와 값을 가져오는 변수의 이름이 같을 때 쓰는 프로퍼티 축약.
- **B**: `['pages']`는 계산된 프로퍼티 이름이다.
- **C**: `read() { ... }`는 `: function`을 적지 않고 객체의 메서드를 정의하는 문법.
- **D**: `book.read()`는 이미 만들어진 메서드를 호출하는 식

</detail>
