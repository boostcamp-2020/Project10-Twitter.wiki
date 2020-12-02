# SWR

- SWR은 원격 데이터 가져 오기 위한 React Hooks 라이브러리 (React Hooks for Remote Data Fetching)

## 설치
```
npm install swr
```

## 사용법
`````js
const fetcher = (...args) => fetch(...args).then(res => res.json())
`````

`````js
import useSWR from 'swr'
function Profile() {
  const { data, error } = useSWR('/api/user', fetcher)
  if (error) return <div>failed to load</div>
  if (!data) return <div>loading...</div>
  return <div>hello {data.name}!</div>
}
`````

### useSWR(key, fetcher)
- key(string): 데이터 식별 값 (API URL 등)
- fetcher(비동기 함수): 데이터 반환
- 반환 값: request 상태에 따른 data, error
    - loading, ready, error의 세 가지 상태 처리 가능

## 재사용

### data hooks 선언

```
function useUser (id) {
  const { data, error } = useSWR(`/api/user/${id}`, fetcher)
  return {
    user: data,
    isLoading: !error && !data,
    isError: error
  }
}
```

### component 재사용

```
function Avatar ({ id }) {
  const { user, isLoading, isError } = useUser(id)
  if (isLoading) return <Spinner />
  if (isError) return <Error />
  return <img src={user.avatar} />
}
```

## 장점

### 기존 방식

- 최상위 구성 요소에서 useEffect를 사용하여 데이터를 한 번 가져 와서 props를 통해 자식 구성 요소에 전달
    - 페이지에 더 많은 데이터 종속성을 추가하면 코드를 유지하기가 더 어려워짐
    - Context를 사용하여 props를 전달하는 것을 피할 수 있지만 페이지 콘텐츠 내부의 구성 요소는 동적 일 수 있으며 최상위 구성 요소는 하위 구성 요소에 필요한 데이터를 모를 수 있음

### swr 방식

`````js
// page component
function Page () {
  return <div>
    <Navbar />
    <Content />
  </div>
}
// child components
function Navbar () {
  return <div>
    ...
    <Avatar />
  </div>
}
function Content () {
  const { user, isLoading } = useUser()
  if (isLoading) return <Spinner />
  return <h1>Welcome back, {user.name}</h1>
}
function Avatar () {
  const { user, isLoading } = useUser()
  if (isLoading) return <Spinner />
  return <img src={user.avatar} alt={user.name} />
}
`````
- 데이터가 필요한 구성 요소에 바인딩되고 모든 구성 요소가 서로 독립적
- 모든 상위 구성 요소는 데이터 또는 데이터 전달에 대해 알 필요가 없음
- SWR 키를 사용하고 요청이 자동으로 중복 제거, 캐시 및 공유되기 때문에 API에 요청이 하나만 전송
- 사용자 초점 또는 네트워크 재 연결에 대한 데이터를 다시 가져올 수 있음

## 전역 구성
```SWRConfig```는 글로벌 구성 (옵션)을 제공

`````js
<SWRConfig value={options}>
  <Component/>
</SWRConfig>
`````

예제
`````js
import useSWR, { SWRConfig } from 'swr'
function Dashboard () {
  const { data: events } = useSWR('/api/events')
  const { data: projects } = useSWR('/api/projects')
  const { data: user } = useSWR('/api/user', { refreshInterval: 0 }) // override
  // ...
}
function App () {
  return (
    <SWRConfig 
      value={{
        refreshInterval: 3000,
        fetcher: (resource, init) => fetch(resource, init).then(res => res.json())
      }}
    >
      <Dashboard />
    </SWRConfig>
  )
}
`````
## GraphQl

```
import { request } from 'graphql-request'
const fetcher = query => request('https://api.graph.cool/simple/v1/movies', query)
function App () {
  const { data, error } = useSWR(
    `{
      Movie(title: "Inception") {
        releaseDate
        actors {
          name
        }
      }
    }`,
    fetcher
  )
  // ...
}
```

# Prisma
- Prisma는 애플리케이션 구조의 전통적인 ORM을 대체하고 데이터베이스 작업을 단순화 한 도구
- GraphQL 타입으로 DB 쿼리, 테이블을 자동으로 생성
- 사용자가 GraphQL Schema만 설계하면 DB는 GraphQL Schema를 기반으로 자동 생성해주고 GraphQL 및 Admin 화면을 통해서 DB의 Schema와 데이터를 조작할 수 있다.


## 자동 재 검증

### 초점 재 검증

- 페이지의 초점을 다시 맞추거나 탭간에 전환하면 SWR이 자동으로 데이터의 유효성을 다시 검사

### 간격 재 검증 

- 여러 장치, 여러 사용자, 여러 탭으로 인해 데이터가 변경 시 데이터를 자동으로 다시 가져 오는 옵션을 제공
```
useSWR('/api/todos', fetcher, { refreshInterval: 1000 })
```

## 의존성
- 다른 데이터에 의존하는 데이터를 가져올 수도 있음
- 병렬 처리를 보장
```
function MyProjects () {
  const { data: user } = useSWR('/api/user')
  const { data: projects } = useSWR(() => '/api/projects?uid=' + user.id)
  // When passing a function, SWR will use the return
  // value as `key`. If the function throws or returns
  // falsy, SWR will know that some dependencies are not
  // ready. In this case `user.id` throws when `user`
  // isn't loaded.
  if (!projects) return 'loading...'
  return 'You have ' + projects.length + ' projects'
}
```

## 인수

`````js
useSWR('/api/user', url => fetchWithToken(url, token)) // incorrect

const { data: user } = useSWR(['/api/user', token], fetchWithToken) // correct

// Don’t do this! Deps will be changed on every render.
useSWR(['/api/user', { id }], query)

// Instead, you should only pass “stable” values.
useSWR(['/api/user', id], (url, id) => query(url, { id }))
`````

## Mutation and POST Request

- mutate를 사용하면 프로그래밍 방식으로 로컬 데이터를 업데이트하는 동시에 유효성을 다시 검사하고 마지막으로 최신 데이터로 바꿀 수 있음

`````js
import useSWR, { mutate } from 'swr'
function Profile () {
  const { data } = useSWR('/api/user', fetcher)
  return (
    <div>
      <h1>My name is {data.name}.</h1>
      <button onClick={async () => {
        const newName = data.name.toUpperCase()
        
        // update the local data immediately, but disable the revalidation
        mutate('/api/user', { ...data, name: newName }, false)
        
        // send a request to the API to update the source
        await requestUpdateUsername(newName)
        
        // trigger a revalidation (refetch) to make sure our local data is correct
        mutate('/api/user')
      }}>Uppercase my name!</button>
    </div>
  )
}
`````

`````js
mutate('/api/user', newUser, false)      // use `false` to mutate without revalidation
mutate('/api/user', updateUser(newUser)) // `updateUser` is a Promise of the request,
                                         // which returns the updated document                       
`````
### useSWRInfinite

`````js
const { data, error, isValidating, mutate, size, setSize } = useSWRInfinite(
  getKey, fetcher?, options?
)
`````
- options: accepts all the options that useSWR supports, with 3 extra options:
    - initialSize = 1: number of pages should be loaded initially
    - revalidateAll = false: always try to revalidate all pages
    - persistSize = false: don't reset the page size to 1 (or initialSize if set) when the first page's key changes
- size: the number of pages that will be fetched and returned
- setSize: set the number of pages that need to be fetched

`````js
// A function to get the SWR key of each page,
// its return value will be accepted by `fetcher`.
// If `null` is returned, the request of that page won't start.
const getKey = (pageIndex, previousPageData) => {
  if (previousPageData && !previousPageData.length) return null // reached the end
  return `/users?page=${pageIndex}&limit=10`                    // SWR key
}
function App () {
  const { data, size, setSize } = useSWRInfinite(getKey, fetcher)
  if (!data) return 'loading'
  // We can now calculate the number of all users
  let totalUsers = 0
  for (let i = 0; i < data.length; i++) {
    totalUsers += data[i].length
  }
  return <div>
    <p>{totalUsers} users listed</p>
    {data.map((users, index) => {
      // `data` is an array of each page's API response.
      return users.map(user => <div key={user.id}>{user.name}</div>)
    })}
    <button onClick={() => setSize(size + 1)}>Load More</button>
  </div>
}
`````

### apollo-client 보다 swr을 사용 할 때의 이점
- cache된 데이터 값을 관리하기 편하다.
- 무한 스크롤 구현이 더 편리하다.
- 코드가 간결해진다.

[참고자료1](https://swr.vercel.app/)
[참고자료2](https://dev.to/aryanjnyc/i-migrated-away-from-apollo-client-to-vercel-swr-and-prisma-graphql-request-and-you-can-too-245b)
[참고자료3](https://medium.com/@yoohl/graphql-apollo-prisma-8d2eff3315e3)