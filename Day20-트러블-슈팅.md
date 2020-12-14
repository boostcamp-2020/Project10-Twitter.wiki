## 부제

아폴로 클라이언트와 서버사이드에서 쿠키를 어떻게 주고 받는 방식 

## 개요
Next.js에서 서버사이드로 렌더링을 해서 데이터를 미리 prefetch해서 받고 싶었다.
하지만 기존의 데이터 요청 방식은 로컬 스토리지에서 꺼내서 어소러 헤더로 토큰으로 요청을 한다.
이렇게 할 경우에는 Next.js 에서 서버사이드 렌더링 할때 유저 브라우저 로컬 스토리지에 접근을 못해서 토큰이 없고, 토큰이 없으니 접근 권한이 없어서 문제가 발생했다.
구글링을 해서 찾아보니 쿠키를 이용하면 서버쪽에서도 유저의 쿠키를 받아와서 인증을 해서 데이터를 prefetch 하는데 지장이 없어진다.

=> 쿠키로 방법을 바꿔보자  

하지만 쉽게 되지 않았다...

## 이슈

프론트와 서버간의 포트가 달라서, 도메인이 다른것으로 인식되어 쿠키가 안보내지는 현상이 발생.

### 시도한 방법들
#### 1. credentials : "include" 로 해서 도메인이 다른 것에 요청한다고 처리.
```js
const httpLink = createUploadLink({
  uri: 'http://localhost:3001/graphql',
  credentials: 'include',
});
```

- 문제 발생
    - 크로스 오리진 이슈가 발생
- 어떻게 해결하면 좋을까?
    - 프론트에서만 주는 것이 아니라 서버쪽에서도 접근 가능하도록 설정을 해줘야 한다.

#### 2. 서버에 cors()에 옵션을 주었음

```js
const corsOptions = { origin: 'http://localhost:3000', credentials: true };
app.use(cors(corsOption));
```

- 문제 발생
    - 프론트 주소에 오리진을 설정해 놨고, 쿠키를 받을 수 있도록 credentials 도 트루로 설정해 주었다.
    - 하지만 안된다... 왜 안될까???
    - The value of the 'Access-Control-Allow-Origin' header in the response must not be the wildcard '*' when the request's credentials mode is 'include'. 이런 에러가 난다.
  
- 문제 원인 찾기
```
 => 브라우저는 인증 모드가 include일 경우, 모든 요청을 허용한다는 의미의 *를 Access-Control-Allow-Origin 헤더에 사용하면 안된다고 이야기하고 있다.

이처럼 요청에 인증 정보가 담겨있는 상태에서 다른 출처의 리소스를 요청하게 되면 브라우저는 CORS 정책 위반 여부를 검사하는 룰에 다음 두 가지를 추가하게 된다.

- 1. Access-Control-Allow-Origin에는 *를 사용할 수 없으며, 명시적인 URL이어야한다.
- 2. 응답 헤더에는 반드시 Access-Control-Allow-Credentials: true가 존재해야한다.
```
구글링을 해보니까 결국 다른 도메인에서의 중요한 데이터 교환은 좀 더 엄격한 규칙이 추가된 것이다.
그래서 이 Access-Control-Allow-Origin 와 Access-Control-Allow-Credentials 값은 헤더에 들어가기 때문에 직접 헤더에 설정을 해줬다.

#### 3. 규칙을 만족하기 위해 헤더에 값들을 좀 넣어봤다.
```js
const authLink = setContext((_, { headers }) => {
  return {
    headers: {
      ...headers,
      'Access-Control-Allow-Origin': 'http://localhost:3000',
      'Access-Control-Allow-Credentials': true,
    },
  };
});

const httpLink = createUploadLink({
  uri: 'http://localhost:3001/graphql',
  credentials: 'include',
});

const apolloClient = new ApolloClient({
  link: httpLink, // api 서버 url
})

```

하지만.. 안된다.. 

```js
console.log(authLink.concat(httpLink));
```

콘솔로그로 한번 찍어봤는데, 데이터가 제대로 들어간거 같지 않다.
따로 내가 와일드 카드로 넣은것도 아닌데 *로 오리진이 헤더에 들어가 있는 걸 봐서 
아폴로 클라이언트 자체에서 나중에 상태로 http요청을 보내는 걸로 추측중이다.

어떻게 해결할까?
- 역시 답은 구글링...
- [스택플로우](https://stackoverflow.com/questions/56954070/why-do-i-always-get-a-cors-error-that-wildcard-is-not-allowed-although-i-spec)
- 정확히 내증상과 같은 증상이 올라와 있었다.
- 라이브러리가 많은 걸 해줄 수 있지만, 내부 동작을 정확하게 알 수 없다보니까 이런 문제가 좀 아쉬웠던거 같다. 공식문서 많이 뒤져봤는데 별 설명이 없었다.

#### 4. express 서버에 미들웨어를 얹는게 아니라, 아폴로 서버에 cors 옵션을 지정해 줌으로 해결

```js
const corsOptions = { origin: 'http://localhost:3000', credentials: true };
server.applyMiddleware({ app, cors: corsOptions, path: '/graphql' });
```

지금도 정확한 원인은 좀 알기는 어렵지만, 아폴로 자체에서 cors 관련 내부동작이 존재하는 것 같고, 
cors를 미들웨어로 바로 선언하면 관련 동작을 알지 못하고 막아버려서 생긴 이슈인것 같다.  

```js
// enable cors
var corsOptions = {
  origin: '<insert uri of front-end domain>',
  credentials: true // <-- REQUIRED backend setting
};
app.use(cors(corsOptions));
```

=> 좀 억울한게 공식문서에는 이렇게 하라고 나와있는데 실제로 ... 이렇게 하면 안된다 ㅠ..


## 결론

그래도 프론트 서버 주소가 다른 경우에 어떻게 쿠키 및 중요한 credential 정보를 주고 받는지 알게 되었고, 관련 규칙이 좀 더 필요하단 걸 알게 되었고 CORS에 좀 더 자세하게 알 게 된거 같아서 도움이 되었다.


#### 하지만 또 생긴 이슈

프론트 - > 서버는 쿠키를 잘 받는데 서버쪽에서 쿠키를 줄 수가 없다.

그렇다고 프론트에서 직접 설정해주자니 프론트에 의존적인 부분이 마음에 걸렸다.

뭐가 문제일까 파악을 하다가 접근을 잘못했다는 것을 파악했다.

#### 발생 원인 

프론트에서 익스프레스 서버로 쿠키를 주는데 익스프레스 서버에서 미들웨어로 cors를 안열고 아폴로 클라이언트서버에서만 열어서 이슈 발생

```js
const corsOptions = { origin: 'http://localhost:3000', credentials: true };

server.applyMiddleware({ app, cors: corsOptions, path: '/graphql' });
```

쿠키는 RES의 쿠키파서 익스프레스 미들웨어를 통해서 주는데 , 익스프레스에 CORS가 안열려 있어서 못 주게 된 것이다.

```js
const app = express();
const corsOptions = { origin: 'http://localhost:3000', credentials: true };
app.use(cors(corsOptions));

server.applyMiddleware({ app, cors: corsOptions, path: '/graphql' });

```

####  해결 방안 

처음에는 익스프레스 서버에 아폴로 서버가 익스프레스 미들웨어 위에 올라와 있는 개념으로 생각했었는데 , 그래서 익스프레스 서버 하나만 열어도 지장이 없을 거라고 생각했었다.

하지만 아폴로 쪽 서버를 열지 않으면 CORS 에러가 난다. 그래서 내부 작동이 있다고 위에서 판단했었는데 그런게 아니라, 서버가 말 그래도 두개 작동하는 것인 것이다. 

일종의 독립된 두개의 서버가 연결되어 있는 느낌으로 이해 할 수 있었다.  

그래서 하나만 열면 하나가 닫혀있기 때문에 CORS 이슈가 계속 나고, 두 개 다 열어서 적용을 시켜야 문제가 없이 정상 작동하는 것을 확인 할 수 있었다.

### 최종 결론

저번 결론에는 좀 찝찝했었는데,  이제 두개의 서버가 독자적으로 CORS를 판단하고, 돌아간다는 개념을 이해해 원인을 뚜렷하게 알았다.
