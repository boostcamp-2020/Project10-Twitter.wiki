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