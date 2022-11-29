### 기본 명명 규칙

**Component,Interface,Type은 파스칼 표기법을 따릅니다.**

```ts
// React component
const BannersEditForm = () => {
  ...
}

// Typescript interface
interface TodoItem {
  id: number;
  name: string;
  value: string;
}

// Typescript type alias
type TodoList = TodoItem[];
```


**변수,배열,객체,함수와 같은 JS데터 유형은 카멜 표기법을 따릅니다.**
```ts
const getLastDigit = () => { ... }

const userTypes = [ ... ]
```
**폴더 및 non-component 파일이름에는 카멜표기법을 사용하고 Component파일들은 파스칼 표기법을 사용합니다.**

```
src/utils/form.ts 
src/hooks/useForm.ts 
src/components/banners/edit/Form.tsx
```

#### export default 금지
기본 export는 유연성을 제공할 수 있지만 설명없이 동일한 모듈을 가져올수도 있기 때문에
명시적으로 export를 명명해줍시다.
```ts

// ❌
export default MyComponent;

// ✅
export { MyComponent };
export const MyComponent = ...;
export type MyComponentType = ...;
```

#### Component구조
모든 Component파일의 일관성을 유지하기 위해 아래 패턴으로 작업해줍시다.

```tsx
// 1. Imports - Prefer destructuring imports to minimize writen code
import React, { PropsWithChildren, useState, useEffect } from "react";

// 2. Types
type ComponentProps = {
  someProperty: string;
};

// 3. Additional variables
const SOME_CONSTANT = "something";

// 4. Component
function Component({ someProperty }: PropsWithChildren<ComponentProps>) {
  // 4.1 Definitions
  const [state, setState] = useState(true);
  const { something } = useSomething();

  // 4.2 Functions
  function handleToggleState() {
    setState(!state);
  }

  // 4.3 Effects
  // ❌
  React.useEffect(() => {
    // ...
  }, []);

  // ✅
  useEffect(() => {
    // ...
  }, []);

  // 4.5 Additional destructures
  const { property } = something;

  return (
    <div>
      {/* Separate elements if not closed on the same line to make the code clearer */}
      {/* ❌ */}
      <div>
        <div>
          <p>Lorem ipsum</p>
          <p>Pellentesque arcu</p>
        </div>
        <p>Lorem ipsum</p>
        <p>Pellentesque arcu</p>
      </div>
      <div>
        <p>
          Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Pellentesque
          arcu. Et harum quidem rerum facilis est et expedita distinctio.
        </p>
        <p>Pellentesque arcu</p>
        <p>
          Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Pellentesque
          arcu. Et harum quidem rerum facilis est et expedita distinctio.
        </p>
      </div>

      {/* ✅ */}
      <Wrapper>
        <div>
          <p>Lorem ipsum</p>
          <p>Pellentesque arcu</p>
        </div>

        <p>Lorem ipsum</p>
        <p>Pellentesque arcu</p>
      </Wrapper>

      <div>
        <div>
          <p>
            Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
            Pellentesque arcu. Et harum quidem rerum facilis est et expedita
            distinctio.
          </p>

          <p>Pellentesque arcu</p>

          <p>
            Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
            Pellentesque arcu. Et harum quidem rerum facilis est et expedita
            distinctio.
          </p>
        </div>
      </div>
    </div>
  );
}

// 5. Exports
export { Component };
export type { ComponentProps };
```


#### PropsWithChildren타입을 사용해 줍시다.
```tsx
import React, { PropsWithChildren } from "react";

type ComponentProps = {
  someProperty: string;
};

// ✅
function Component({ someProperty, children }: PropsWithChildren<ComponentProps>) {
  // ...
}
```
#### 한줄이상인 inline함수는 분리를 하여줍니다.
```tsx
// ❌
<button
  onClick={() => {
    setState(!state);
    resetForm();
    reloadData();
  }}
/>

// ✅
<button onClick={() => setState(!state)} />

// ✅
const handleButtonClick = () => {
  setState(!state);
  resetForm();
  reloadData();
}

<button onClick={handleButtonClick} />
```

#### key를 index값으로 사용하지 않기
```tsx
// ❌
const List = () => {
  const list = ["item1", "item2", "item3"];

  return (
    <ul>
      {list.map((value, index) => {
        return <li key={index}>{value}</li>;
      })}
    </ul>
  );
};

// ✅
const List = () => {
  const list = [
    { id: "111", value: "item1" },
    { id: "222", value: "item2" },
    { id: "333", value: "item3" }
  ];

  return (
    <ul>
      {list.map((item) => {
        return <li key={item.id}>{item.value}</li>;
      })}
    </ul>
  );
};
```

Fragment사용하기
```tsx
// ❌
const ActionButtons = ({ text1, text2 }) => {
  return (
    <div>
      <button>{text1}</button>
      <button>{text2}</button>
    </div>
  );
};

// ✅
const Button = ({ text1, text2 }) => {
  return (
    <>
      <button>{text1}</button>
      <button>{text2}</button>
    </>
  );
};
```

구조분해 할당 이용하기
```tsx
// ❌
const Button = (props) => {
  return <button>{props.text}</button>;
};

// ✅
const Button = (props) => {
  const { text } = props;

  return <button>{text}</button>;
};

// ✅
const Button = ({ text }) => {
  return <button>{text}</button>;
};
```
#### 가능한한 상태를 그룹화해줍니다.
```tsx

// ❌
const [username, setUsername] = useState('')
const [password, setPassword] = useState('')

// ✅
const [user, setUser] = useState({})
```
#### boolean 속성 빠르게 사용하기

```
// ❌
<Form hasPadding={true} withError={true} />

// ✅
<Form hasPadding withError />
```

#### 문자열에 중괄호 상용하지 않기
```tsx

// ❌
<Title variant={"h1"} value={"Home page"} />

// ✅
<Title variant="h1" value="Home page" />
```

#### 웬만하면 인라인스타일 사용하지 않기
```tsx
// ❌
const Title = (props) => {
  return (
    <h1 style={{ fontWeight: 600, fontSize: '24px' }} {...props}>
      {children}
    </h1>
  );
};

// ✅
const Title = (props) => {

  return (
    <h1 className="text-2xl font-semibold" {...props}>
      {children}
    </h1>
  );
};
```
#### 삼항연산자를 이용한 조건부 렌더링 사용
```tsx
const { role } = user;

// ❌
if (role === ADMIN) {
  return <AdminUser />;
} else {
  return <NormalUser />;
}

// ✅
return role === ADMIN ? <AdminUser /> : <NormalUser />;
```

#### 문자열 값에 상수 또는 열거형 사용
```tsx
// ❌
if (role === 'admin') {
  return <AdminUser />;
}

// ✅
enum Roles {
  admin = 'admin',
  basic = 'basic',
}

if (role === Roles.admin) {
  return <AdminUser />;
}
```
#### 구현 대신 추상화에 의존하기
```tsx
// ❌ directly using momemt
import moment from 'moment';

const updateProduct = (product) => {
  const payload = {
    ...product,
    // ❌ we are bound to the moment interface implementation
    updatedAt: moment().toDate(),
  };

  return await fetch(`/product/${product.id}`, {
    method: 'PUT',
    body: JSON.stringify(payload),
  });
};

// ✅ creating the abstraction, a.k.a. helper function which wraps the functionality

// utils/createDate.ts
import moment from 'moment';

export const createDate = (): Date => moment().toDate();

// updateProduct.ts
import { createDate } from './utils/createDate';

const updateProduct = (product) => {
  const payload = {
    ...product,
    // ✅ using the abstracted helper function
    updatedAt: createDate(),
  };

  return await fetch(`/product/${product.id}`, {
    method: 'PUT',
    body: JSON.stringify(payload),
  });
};
```


#### 선언적 프로그래밍 사용
```tsx
// ❌ imperative: dealing with internals of array iteration
const arr = [1, 2, 3, 4, 5, 6, 7, 8, 9];
let sum = 0;

for (let i = 0; i < arr.length; i++) {
  sum += arr[i];
}

// ✅ declarative: we don't deal with internals of iteration
const arr = [1, 2, 3, 4, 5, 6, 7, 8, 9];
const sum = arr.reduce((acc, v) => acc + v, 0);
```

#### 설명이 포함된 변수 이름 사용하기
```
// ❌ Avoid single letter names
const n = 'Max';
// ✅
const name = 'Max';

// ❌ Avoid abbreviations
const sof = 'Sunday';
// ✅
const startOfWeek = 'Sunday';

// ❌ Avoid meaningless names
const foo = false;
// ✅
const appInit = false;
```

긴 함수의 인수 피하기
```tsx
// ❌
function createPerson(firstName, lastName, height, weight, gender) {
  // ...
}

// ✅
function createPerson({ firstName, lastName, height, weight, gender }) {
  // ...
}

// ✅
function createPerson(person) {
  const { firstName, lastName, height, weight, gender } = person;
  // ...
```

#### 템플릿 리터럴 사용하기
```tsx
// ❌
const userName = user.firstName + " " + user.lastName;

// ✅
const userDetails = `${user.firstName} ${user.lastName}`;
```

#### 작은 함수에는 암시적 반환 사용
```
// ❌
const add = (a, b) => {
  return a + b;
}

// ✅
const add = (a, b) => a + b;
```



