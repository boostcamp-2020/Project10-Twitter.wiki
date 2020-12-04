### Apollo Client를 사용하는 이유

- 기본적으로 브라우저 캐시는 GET 요청만 캐시하는데, graphQL은 모든 요청을 POST로 하므로, 브라우저 캐시를 사용할 수 없기 때문에 Apollo client 를 사용한다.

### Apollo client cache 옵션

### cache-first

이 옵션이 기본값이고 다음 단계로 동작하는데, 2단계에서 멈출 수도 있다.

1. 쿼리를 사용할 때 캐시를 확인한다.
2. 캐시 데이터가 있으면 이를 반환한다. 없으면 3단계로 넘어간다.
3. 서버에 쿼리를 사용해서 데이터를 요청한다.
4. 캐시 데이터를 업데이트한다.
5. 받아온 데이터를 반환한다.

### cache-and-network

이 옵션은 다음 5단계가 무조건 실행된다.

1. 쿼리를 사용할 때 캐시를 확인한다.
2. 캐시 데이터가 있으면 일단 이를 반환한다.
3. 2단계의 캐시 데이터 유무와 무관하게 서버에 쿼리를 사용해서 데이터를 요청한다.
4. 캐시 데이터를 업데이트한다.
5. 받아온 데이터를 반환한다.

### network-only

이 옵션은 다음 3단계로 동작한다.

1. 서버에 쿼리를 사용해서 데이터를 요청한다.
2. 캐시 데이터를 업데이트한다.
3. 받아온 데이터를 반환한다.

### no-cache

이 옵션도 간단하게 2단계로 동작한다.

1. 서버에 쿼리를 사용해서 데이터를 요청한다.
2. 받아온 데이터를 반환한다.

### start

```java
npm i graphql @apollo/client
```

`@apollo/client`는 캐시, 상태관리, 에러 핸들링 등을 사용할 수 있는 패키지이다.

`graphql`은 graphql을 사용하기 위해 쿼리문을 파싱하는 패키지 

### Apollo Client 연결

_app.tsx 에 클라이언트 연결 생성

```tsx
import { ApolloClient, InMemoryCache } from '@apollo/client';

const client = new ApolloClient({
  uri: 'http://127.0.0.1:3000/graphql', // api 서버 url
  cache: new InMemoryCache()
});
```

[https://github.com/login/oauth/authorize?client_id=03880f7398f255239678&redirect_uri=http://localhost:3000/callback](https://github.com/login/oauth/authorize?client_id=03880f7398f255239678&redirect_uri=http://localhost:3000/callback)

### useQuery 로 데이터 받아오기

```tsx
const QUERY_COUNTRIES = gql`
  query {
    list: following_tweet_list(id: "test1") {
      content
      author {
        user_id
      }
    }
  }
`;
const index = () => {
	const { data, loading, error, refetch } = useQuery(QUERY_COUNTRIES);
}
```

위의 방식에서는 id를 test1로 고정하였지만 useQuery의 2번째 인자로 `{variables: {id:"test1"}}` 과 같이 변수를 전달할 수 있다.

### update 방식

1. pulling 사용
    - useQuery의 두번째 인자값으로 pollInterval 옵션을 주면 이시간마다 쿼리문을 재실행한다
    - ex) `useQuery(QUERY_COUNTRIES,{pollInterval: 1000});`
2. refetch 방식
    - 사용자의 행동에 의해 데이터를 받아오는 방식
    - `const {data, refetch} = useQuery(QUERY_COUNRIES)`
    - refetch를 사용하여 새로운 데이터를 받아온다.

### useLazeQuery

- useQuery는 페이지 로딩시 동작하지만, useLazeQuery는 이벤트에 대한 응답으로 쿼리를 실행하기에 적합하다. 쿼리를 즉시 실행하지 않고 이벤트 발생시 쿼리를 실행한다

```tsx
const [get, { loading, data }] = useLazyQuery(GET);

return(
<div>
      {data && data.list&& <div>{data.list}</div>}
      <button onClick={() => getDog({ variables: { id:"test1" } })}>
        Click me!
      </button>
    </div>
)
```

### useMutation

```tsx
const UPDATE = gql`
  mutation GithubLogin($code: String!) {
    github_login(code: $code) {
      token
    }
  }
`;

const [update] = useMutation(UPDATE);
update({ variables: { code: "1234" } });
```

위처럼 요청을 보낼시 code에 값이 들어가 요청이 날라간다.

mutation시 서버의 데이터 뿐 아니라 클라이트의 값도 변경시켜주어야 한다. 따라서 mutation function 은 변경된 데이터와 함께 반드시 id 값을 리턴해주어야 한다. Apollo client 는 id를 기반으로 자동 업데이트 시켜준다

그러나 여러건의 entity를 수정, 생성, 삭제하게 되면 자동으로 업데이트가 되지않는다. 이 경우 useMutation hook의 update function을 정의해주어야한다

```tsx
const [addTodo] = useMutation(
    ADD_TODO,
    {
      update(cache, { data: { addTodo } }) {
        const { todos } = cache.readQuery({ query: GET_TODOS });
        cache.writeQuery({
          query: GET_TODOS,
          data: { todos: todos.concat([addTodo]) },
        });
      }
    }
  );
```

[아폴로 클라이언트 문서](https://www.apollographql.com/docs/react/data/queries/)