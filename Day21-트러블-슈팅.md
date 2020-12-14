### 서버사이드 랜더링 시 아폴로 클라이언트의 캐시가 업데이트 되지 않는 상황 발생

- next js의 서버에는 캐시가 갱신되지만 브라우저에서는 캐시가 갱신되지 않음
- 서버사이드 랜더링을 하지만 캐시가 업데이트 되지 않아 브라우저에서 다시 요청을 보내서 서버사이드 랜더링으로 받아온 데이터를 사용하지 못하였음.

### 해결 방법

- _app.tsx에서 apolloclient에 pageProps로 받아온 캐시 상태를 업데이트 시켜줌

```tsx
const App = ({ Component, pageProps }: AppProps) => {
  const apolloClient = initializeApollo(pageProps.initialState);

  return (
    <ApolloProvider client={apolloClient}>
      <MuiThemeProvider theme={theme}>
        <AuthProvider>
          <Component {...pageProps} />
        </AuthProvider>
      </MuiThemeProvider>
    </ApolloProvider>
  );
};

const initializeApollo = (initialState: NormalizedCacheObject = {}) => {
  const _apolloClient = apolloClient || createApolloClient();

  if (initialState) {
    const existingCache = _apolloClient.extract();
    const data = merge(initialState, existingCache);
    _apolloClient.cache.restore(data);
  }
  if (typeof window === 'undefined') return _apolloClient;
  if (!apolloClient) apolloClient = _apolloClient;
  return _apolloClient;
};
```

### initializeApollo

```tsx
const initializeApollo = (initialState: NormalizedCacheObject = {}) => {
  const _apolloClient = apolloClient || createApolloClient();

  if (initialState) {
    const existingCache = _apolloClient.extract();
    const data = merge(initialState, existingCache);
    _apolloClient.cache.restore(data);
  }
  if (typeof window === 'undefined') return _apolloClient;
  if (!apolloClient) apolloClient = _apolloClient;
  return _apolloClient;
};
```

1. 위의 함수에서 싱글톤 패턴과 마찬가지로 없으면 생성, 있으면 가져와서 사용한다
2. 새로운 캐시 상태가 잇으면 합쳐주고 apolloClient 를 반환해준다

### getServerSideProps 사용법

```tsx
const apolloClient = initializeApollo()
await apolloClient.query({query,variables,context});
const initialState = apolloClient.cache.extract();
return {
    props: {
      initialState,
    },
  };
```

1. 위처럼 apolloClient를 선언해주고 query문을 통해 데이터를 받아온다.
2. props로 initalState객체를 return해주면 된다 (리턴되는 initalState는 _app.tsx에서 받아오는pageProps와 변수만 맞추어 주면 된다)

[참조 블로그](https://geonlee.tistory.com/222?category=371229)



### 리트윗 캐시 업데이트시 개수 속성들 null로 변경되어 렌더링이 이상하게 되는 현상  

#### 생긴 이슈 

기본적으로 아폴로 클라이 언트 캐시의 데이터는 ref 를 키로 이용해 테이블 안에  값을 저장하고 사용할때 루트 쿼리에서 ref를 찾아 사용하고 값을 업데이트한다.

1. 상태를 업데이트 하면서 캐시를 수정했다
2. 근데 캐시를 업데이트 하면서 모든 데이터가 ref형태로 테이블안에 관리가 되어 다른 캐시에도 영향을 미치게 된다. 
3. 트윗 내부의 리트윗 id 캐시가 자동 업데이트 되면서 그 데이터가 null로 변경되는 이슈을 발견

#### 생긴 원인

테이블 구조때문에 그 리트윗 캐시 업데이트 하면서 원 트윗 캐시도 건들이는데 리트윗에서는 개수들을 반환하지 않아서 null로 받는 상황이 발생

#### 해결 방안

리트윗에도 하트 갯수 , 리트윗 개수 , 자식 갯수를 줘서 null값을 안가지게 해주자

- 그러면 근데 DB를 건들여야한다.
- 지금 DB JOIN을 리트윗 아이디로 해서 주는데 거기에 어레이 숫자를 세야한다

#### 다시 생긴 이슈

리트윗 id로 조인해서 리트윗을 데이터로 가지고 있는데 여기서 $size로 갯수를 구하려고 하니 리트윗이 없는 트윗이 존재해서, Null은 셀 수 없습니다라는 이슈가 발생

#### 생긴 원인

리트윗이 존재 하지 않을 수 있는데 join하면 리트윗 자체가 null인데 여기서 어레이가 있을리가 없고 그 어레이를 접근해서 사이즈를 구하려고 하니 계속 에러가 나는것

#### 해결 방안

컨디셔널 하게 어레이가 null일 경우 [] 을 넣어줘서 size를 계산

```js
'retweet.child_user_id_list': 1,
'retweet.child_tweet_number': {
$size: { $ifNull: ['$retweet.child_tweet_number', []] },
},
'retweet.retweet_user_id_list': 1,
'retweet.retweet_user_number': {
$size: { $ifNull: ['$retweet.retweet_user_number', []] },
},
'retweet.heart_user_id_list': 1,
'retweet.heart_user_number': {
$size: { $ifNull: ['$retweet.heart_user_number', []] },
},
```

없으면 0 으로 리턴, 있을 시 숫자를 잘 세준다. 





