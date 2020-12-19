### 타입스크립트(TypeScript)

- Microsoft에서 개발하고 유지/관리 하는 **Apache 라이센스**가 부여된 오픈소스
- 자바스크립트로 컴파일되는 자바스크립트 Superset(상위 호환)

### 자바스크립트(JavaScript)

- 타입 시스템이 없는 동적 프로그램 언어(약한 타입 언어)
- 장점: 비교적 유연하게 개발할 수 있는 환경 제공
- 단점: 런타임 환경에서 쉽게 에러가 발생할 수 있음

⇒ **타입스크립트는 자바스크립트에 강한 타입 시스템을 적용해 대부분의 에러를 컴파일 환경에서 코드를 입력하는 동안 체크할 수 있음**

### 타입스크립트 사용법

- 자바스크립트 확장자:  `.js`
- 타입스크립트 확장자:  `.ts`

타입스크립트 컴파일러를 통해 자바스크립트 파일로 컴파일하여 사용

```jsx
$ tsc sample.ts
# compiled to `sample.js`
```

### 타입스크립트의 기능

- **크로스 플랫폼 지원**: 자바스크립트가 실행되는 모든 플랫폼에서 사용할 수 있음
- **객체 지향 언어**: 클래스, 인터페이스, 모듈 등의 강력한 기능을 제공하며, 순수한 객체 지향 코드를 작성할 수 있음
- **정적 타입**: 정적 타입을 사용하기 때문에 코드를 입력하는 동안에 오류를 체크할 수 있음(단, 에디터 혹은 플러그인의 도움이 필요)
- **DOM 제어**: 자바스크립트와 같이 DOM을 제어해 요소를 추가하거나 삭제할 수 있음
- **최신 ECMAScript 기능 지원**: ES6 이상의 최신 자바스크립트 문법을 손쉽게 지원할 수 있음

### 개발환경

- 타입스크립트 지원
    - VSCode(Visual Studio Code)
    - WebStorm

- 컴파일러 설치

    ```jsx
    npm install typescript
    ```

### 컴파일러 설치

- 전역 설치

    ```jsx
    $ npm install -g typescript
    $ tsc --version
    $ tsc ./src/index.ts
    ```

- 지역 설치

    ```jsx
    $ npm install -D typescript
    $ npx tsc --version
    $ npx tsc ./src/index.ts
    ```

- 컴파일러 옵션
    - 공식 문서: [https://www.typescriptlang.org/docs/handbook/compiler-options.html](https://www.typescriptlang.org/docs/handbook/compiler-options.html)
    - vomvoru's blog: [https://vomvoru.github.io/blog/tsconfig-compiler-options-kr/](https://vomvoru.github.io/blog/tsconfig-compiler-options-kr/)

    - `tsconfig.json` 파일로 옵션 관리
        - 컴파일에 포함할 경로: `"include"`
        - 컴파일에 제외할 경로: `"exclude"`

        ```jsx
        $ tsc --watch
        ```

- TypeScript Playground
    - [https://www.typescriptlang.org/play/index.html](https://www.typescriptlang.org/play/index.html)
    - 타입스크립트 공식 페이지에서 제공하는 REPL
    - 작성한 내용이 컴파일러 옵션에 따라 어떻게 자바스크립트로 변환되는지 바로 확인할 수 있음

- Repl.it
    - [https://repl.it/languages/typescript](https://repl.it/languages/typescript)
    - 파일과 디렉터리로 관리되는 타입스크립트 프로젝트를 손쉽게 구성할 수 있음
    - 간단한 프로젝트로 타입스크립트 테스트

- Parcel
    - Parcel 번들러: [https://ko.parceljs.org/getting_started.html](https://ko.parceljs.org/getting_started.html)
    - 타입 스크립트를 로컬 환경에서 빠르게 테스트

        ```jsx
        $ mkdir typescript-test
        $ cd typescript-test
        $ npm init -y
        $ npm install -D typescript parcel-bundler
        ```

- TS Node
    - TS Node: [https://github.com/TypeStrong/ts-node](https://github.com/TypeStrong/ts-node)
    - NodeJS 환경에서 테스트

        ```jsx
        $ mkdir typescript-test
        $ cd typescript-test
        $ npm init -y
        $ npm install -D typescript @types/node ts-node
        ```

### 타입

- 타입 지정
    - `: TYPE`과 같은 형태로 타입 지정

- 타입 에러
    - 코드를 작성하는 시점에 에러 발생
    - 에러 코드를 볼 수 있으며, 이를 검색하면 쉽게 에러 코드에 대한 정보를 얻을 수 있음

- 타입 선언
    - Boolean
        - 참(`true`)/거짓(`false`) 값을 나타냄

            ```jsx
            let isBoolean: boolean;
            let isDone: boolean = false;
            ```

    - 숫자(Number)
        - 모든 부동 소수접 값을 사용할 수 있음

            ```jsx
            let num: number;
            let integer: number = 6;
            let float: number = 3.14;
            let hex: number = 0xf00d; // 61453
            let binary: number = 0b1010; // 10
            let octal: number = 0o744; // 484
            let infinity: number = Infinity;
            let nan: number = NaN;
            ```

    - 문자열(String)
        - 작은따옴표(`'`), 큰따옴표(`"`), 템플릿 문자열

            ```jsx
            let str: string;
            let red: string = 'Red';
            let green: string = "Green";
            let myColor: string = `My color is ${red}.`;
            let yourColor: string = 'Your color is' + green;
            ```

    - 배열(Array)
        - 순차적으로 값을 가지는 일반 배열

            ```jsx
            // 문자열만 가지는 배열
            let fruits: string[] = ['Apple', 'Banana', 'Mango'];
            // Or
            let fruits: Array<string> = ['Apple', 'Banana', 'Mango'];
            // 숫자만 가지는 배열
            let oneToSeven: number[] = [1, 2, 3, 4, 5, 6, 7];
            // Or
            let oneToSeven: Array<number> = [1, 2, 3, 4, 5, 6, 7];
            ```

        - 유니언 타입(다중 타입)

            ```jsx
            let array: (string | number)[] = ['Apple', 1, 2, 'Banana', 'Mango', 3];
            // Or
            let array: Array<string | number> = ['Apple', 1, 2, 'Banana', 'Mango', 3];
            ```

        - 배열이 가지는 항목의 값을 단언할 수 없다면 `any` 사용

            ```jsx
            let someArr: any[] = [0, 1, {}, [], 'str', false];
            ```

        - 인터페이스(Interface)나 커스텀 타입(Type) 사용

            ```jsx
            interface IUser {
              name: string,
              age: number,
              isValid: boolean
            }
            let userArr: IUser[] = [
              {
                name: 'Neo',
                age: 85,
                isValid: true
              },
              {
                name: 'Lewis',
                age: 52,
                isValid: false
              },
              {
                name: 'Evan',
                age: 36,
                isValid: true
              }
            ];
            ```

        - 읽기 전용 배열: `readonly` 키워드나 `ReadOnlyArray`타입 사용

            ```jsx
            let arrA: readonly number[] = [1, 2, 3, 4];
            let arrB: ReadonlyArray<number> = [0, 9, 8, 7];
            arrA[0] = 123; // Error - TS2542: Index signature in type 'readonly number[]' only permits reading.
            arrA.push(123); // Error - TS2339: Property 'push' does not exist on type 'readonly number[]'.
            arrB[0] = 123; // Error - TS2542: Index signature in type 'readonly number[]' only permits reading.
            arrB.push(123); // Error - TS2339: Property 'push' does not exist on type 'readonly number[]'.
            ```

    - 튜플(Tuple)
        - 정해진 타입의 고정된 길이(length) 배열을 표현

            ```jsx
            let tuple: [string, number];
            tuple = ['a', 1];
            tuple = ['a', 1, 2]; // Error - TS2322
            tuple = [1, 'a']; // Error - TS2322

            // Variables
            let userId: number = 1234;
            let userName: string = 'HEROPY';
            let isValid: boolean = true;

            // Tuple
            let user: [number, string, boolean] = [1234, 'HEROPY', true];
            console.log(user[0]); // 1234
            console.log(user[1]); // 'HEROPY'
            console.log(user[2]); // true

            let users: [number, string, boolean][];
            // Or
            // let users: Array<[number, string, boolean]>;

            users = [[1, 'Neo', true], [2, 'Evan', false], [3, 'Lewis', true]];

            let tuple: [1, number];
            tuple = [1, 2];
            tuple = [1, 3];
            tuple = [2, 3]; // Error - TS2322: Type '2' is not assignable to type '1'.
            ```

        - Tuple은 **정해진 타입의 고정된 길이 배열**을 표현하지만, 할당(Assign)에 국한됨
        - `.push()` 나 `.splice()` 등을 통해 값을 넣는 행위는 막을 수 없음

            ```jsx
            let tuple: [string, number];
            tuple = ['a', 1];
            tuple = ['b', 2];
            tuple.push(3);
            console.log(tuple); // ['b', 2, 3];
            tuple.push(true); // Error - TS2345: Argument of type 'true' is not assignable to parameter of type 'string | number'.
            ```

        - `readonly` 키워드를 사용해 읽기 전용 튜플 생성

            ```jsx
            let a: readonly [string, number] = ['Hello', 123];
            a[0] = 'World'; // Error - TS2540: Cannot assign to '0' because it is a read-only property.
            ```

    - 열거형(Enum)
        - 숫자 혹은 문자열 값 집합에 이름(Member)을 부여할 수 있는 타입
        - 값의 종류가 일정한 범위로 정해져 있는 경우 유용
        - 기본적으로 `0` 부터 시작하며 값은 `1` 씩 증가

            ```jsx
            enum Week { 
            	Sun, 
            	Mon, 
            	Tue, 
            	Wed, 
            	Thu, 
            	Fri, 
            	Sat
            }
            ```

        - 수동으로 값을 변경할 수 있으며, 값을 변경한 부분부터 다시 `1` 씩 증가
        - 역방향 매핑(Reverse Mapping) 지원: 열거된 멤버로 값에, 값으로 멤버에 접근할 수 있음

            ```jsx
            enum Week { // ...
            }
            console.log(Week);
            console.log(Week.Sun); // 0
            console.log(Week['Sun']); // 0
            console.log(Week[0]); // 'Sun'
            ```

        - Enum은 문자열 값으로 초기화할 수 있음(역박향 매핑 지원하지 않으며 개별적으로 초기화해야 함)

            ```jsx
            enum Color { 
            	Red = 'red', 
            	Green = 'green', 
            	Blue = 'blue'
            }
            console.log(Color.Red); // red
            console.log(Color['Green']); // green
            ```

    - 모든 타입(Any)
        - 일반적인 자바스크립트 변수와 동일하게 어떤 타입의 값도 할당할 수 있음
        - 외부 자원을 활용해 개발할 때 불가피하게 타입을 단언할 수 없는 경우, 유용할 수 있음

            ```jsx
            let any: any = 123;
            any = 'Hello world';
            any = {};
            any = null;
            ```

        - 다양한 값을 포함하는 배열을 나타낼 때 사용

            ```jsx
            const list: any[] = [1, true, 'Anything!'];
            ```

        - Any 사용을 엄격하게 금지하려면, 컴파일 옵션 `"noImplicitAny": true`를 통해 Any 사용 시 에러를 발생

    - 알 수 없는 타입(Unknown)
        - Any와 같이 최상위 타입인 Unknown은 알 수 없는 타입을 의미
        - Unknown을 다른 타입에는 할당할 수 없음

            ```jsx
            let a: any = 123;
            let u: unknown = 123;
            let v1: boolean = a; // 모든 타입(any)은 어디든 할당할 수 있습니다.
            let v2: number = u; // 알 수 없는 타입(unknown)은 모든 타입(any)을 제외한 다른 타입에 할당할 수 없습니다.
            let v3: any = u; // OK!
            let v4: number = u as number; // 타입을 단언하면 할당할 수 있습니다.
            ```

        - 다양한 타입을 반환할 수 있는 API에서 유용할 수 있음
        - Unknown 보단 좀 더 명확한 타입을 사용하는 것이 좋음

            ```jsx
            type Result = { 
            	success: true, 
            	value: unknown
            } | { 
            	success: false, 
            	error: Error
            }
            export default function getItems(user: IUser): 
            Result { 
            	// Some logic... 
            	if (id.isValid) { 
            		return { 
            			success: true, 
            			value: ['Apple', 'Banana'] 
            		}; 
            	} 
            	else { 
            		return { 
            			success: false, 
            			error: new Error('Invalid user.') 
            		} 
            	}
            }
            ```

    - 객체(Object)
        - 기본적으로 `typeof` 연산자가 `"Object"`로 반환하는 모든 타입을 나타냄
        - 컴파일러 옵션에서 엄격한 타입 검사(`strict`)를 `true`로 설정하면, `null`은 포함하지 않음

            ```jsx
            let obj: object = {};
            let arr: object = [];
            let func: object = function () {};
            let nullValue: object = null;
            let date: object = new Date();
            // ...
            ```

        - 여러 타입의 상위 타입이기 때문에 그다지 유용하지 않음
        - 보다 정확하게 타입 지정을 하기 위해 객체 속성(Properties)들에 대한 타입을 개별적으로 지정할 수 있음

            ```jsx
            let userA: { name: string, age: number } = { 
            	name: 'HEROPY', 
            	age: 123
            };

            let userB: { name: string, age: number } = { 
            	name: 'HEROPY', 
            	age: false, // Error 
            	email: 'thesecon@gmail.com' // Error
            };
            ```

        - 반복적인 사용을 원하는 경우,  `interface`나 `type`을 사용

            ```jsx
            interface IUser { 
            	name: string,
            	 age: number
            }

            let userA: IUser = { 
            	name: 'HEROPY', 
            	age: 123
            };

            let userB: IUser = { 
            	name: 'HEROPY', 
            	age: false, // Error 
            	email: 'thesecon@gmail.com' // Error
            };
            ```