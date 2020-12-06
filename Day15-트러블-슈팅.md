## FE

### 타입 제레릭 형변환

```tsx
const useUserState = (user: User) => {
  const [userState, setUserState] = useState('unfollowUser');
  const setFollowUser = () => {};
  const setUnfollowUser = () => {};
  return [userState, setFollowUser, setUnfollowUser]; // 리턴되는 형식은 [string , ()=> void , ()=> void ]
};
```

위의 커스텀훅을 만들어서 사용하는데 분명 `return type` 은   `[string , ()=> void , ()=> void ]` 인데 사용하려고 하면 `( string | ()=> void )[] `으로 변환되어서, 

가져다 쓰는 `[userState, setFollowUser, setUnfollowUser]` 모두  `string | () => void ` 로 타입스크립트에서 에러로 처리하는 현상이 발생하였다.

배열안에 `string, ()=>void` 값이 들어있기 때문에 사용할 때 리턴값이 자동으로 `string | () => void `  형변환 되어 발생하는 문제였는데

함수 선언하면서 리턴 value를 명시적으로 선언해주면 이런 문제를 방지 할 수 있다.

```tsx
const useUserState = (user: User): [string, () => void, () => void] => {
  const [userState, setUserState] = useState('unfollowUser');
  const setFollowUser = () => {};
  const setUnfollowUser = () => {};
  return [userState, setFollowUser, setUnfollowUser];
};
```

### 커스텀 훅스를 사용하면서 생긴 문제들

1. #### 커스텀훅스에 아폴로 클라이언트 useQuery를 사용하는데 이때 useQuery에서 받아오는 loading, error, data를 반환해야 할까?

   - 반환을 안할 경우

     로딩 데이터 처리를 해야할 타이밍에 올때 문제가 생길 여지가 다분

   - 반환을 할 경우

     기존 아폴로 클리이언트 useQuery를 쓰는것과 다름이 없어 refactoring의 의미가 크지 않다고 생각됨. 하지만 의미는 있음 팀원과 논의 필요

     ```js
     // hooks/useMyInfo.js
     const useMyInfo = () => {
       const { loading, error, data } = useQuery(GET_MYINFO);
       if (loading) ...
       if (error) ...
       return data || {};
     }
     ```

     멘토님이 권유해 보신 방법으로 일단 해놓은 상태

2. #### 유즈 쿼리를 사용해서 데이터를 받고 그 데이터를 매개변수로 커스텀 훅을 요청 하는 경우, 유즈 쿼리가 비동기적으로 작동하는 것이 아니기 때문에 처음에 데이터가 존재하지 않고 존재 하지 않는 데이터로 커스텀훅을 요청하였을 경우 문제가 발생

   - 중간에 useState와 useEffect를 이용해서 해결

     ```tsx
     const UserDetailContainer: FunctionComponent<Props> = ({ children, userId }) => {
       const queryVariable: QueryVariable = { variables: { userId: userId as string } };
       const { loading, error, data } = useQuery(GET_USERDETAIL, queryVariable);
       const [userState, setFollowUser, setUnfollowUser] = useUserState(data.user);
     }
     ```

     data가 없는 상황에서 data.user 로 매개변수를 넣어주려니까 에러가 계속 발생.

     ```tsx
     const UserDetailContainer: FunctionComponent<Props> = ({ children, userId }) => {
       const queryVariable: QueryVariable = { variables: { userId: userId as string } };
       const { loading, error, data } = useQuery(GET_USERDETAIL, queryVariable);
       const [userValue, setUserValue] = useState({ user_id: 'initial', following_id_list: [''] });
       const [userState, setFollowUser, setUnfollowUser] = useUserState(userValue);
     
       useEffect(() => {
         if (data) setUserValue(data.user);
       }, [data]);
     }
     ```

     초기 userValue를 useState로 넣어주고, 데이터가 다 도착해서 유즈 이펙트를 실행하면 userValue를 변경해서 매개변수에 값이 제대로 들어가도록 처리 

     이 과정에서 커스텀 훅인 useUserState에서도 

     ```tsx
     const useUserState = (user: User): [string, () => void, () => void] => {
       const [userState, setUserState] = useState('unfollowUser');
       const { data, refetch } = useQuery(GET_MYINFO);
     
       useEffect(() => {
         if (data && user) setUserState(getUserType(user, data.myProfile));
       }, [data, user]);
     
       return [userState, setFollowUser, setUnfollowUser];
     };
     ```

      userValue라는 상태를 매개변수로 받고, 매개변수 상태 또는 데이터가 들어왔을 때 새로운 userState를 표시해서 문제가 없도록 했다.

   - ##### 결론

     ##### 문제는 해결하였지만,  상태가 전반적으로 많아지기도 하였으며, useEffect 들의 처리가 필요해서 결과적으로 옳은가와는 팀원들과의 검토가 필요 할 것으로 생각된다.  

3. #### 부가 문제 

   데이터가 받아져온 상태가 아니라 undefined로 내려와 에러가 나오다보니 loading 후에 상태를 선언하도록 분기문을 선언했었는데  

   ```tsx
   const UserDetailContainer: FunctionComponent<Props> = ({ children, userId }) => {
     const queryVariable: QueryVariable = { variables: { userId: userId as string } };
     const { loading, error, data } = useQuery(GET_USERDETAIL, queryVariable);
   	if(loading) return "loading"
     const [userState, setFollowUser, setUnfollowUser] = useUserState(data.user);
   }
   ```

   

   `error: rendered more hooks than during the previous render.` 에러가 발생

   확인했더니 리엑트 훅스 이용 규칙에 어긋남

   [리엑트 규칙](https://ko.reactjs.org/docs/hooks-rules.html)

   이 규칙을 따르면 컴포넌트가 렌더링 될 때마다 항상 동일한 순서로 Hook이 호출되는 것이 보장됩니다. 이러한 점은 React가 `useState` 와 `useEffect` 가 여러 번 호출되는 중에도 Hook의 상태를 올바르게 유지할 수 있도록 해줍니다. 이 점에 대해서 궁금하다면 [아래](https://ko.reactjs.org/docs/hooks-rules.html#explanation)에서 자세히 설명해 드리겠습니다.

    => 여러번 함수형 컴포넌트 호출되더라도 hook의 상태가 올바르게 유지해야 에러가 안일어나는데,  상태 전에 조건문을 두어 렌더링간의 hook을 건너뛰었고 hook의 호출 순서가 달라졌기때문에 에러가 난것이었다.

   ```tsx
   const UserDetailContainer: FunctionComponent<Props> = ({ children, userId }) => {
     const queryVariable: QueryVariable = { variables: { userId: userId as string } };
     const { loading, error, data } = useQuery(GET_USERDETAIL, queryVariable);
     const [userValue, setUserValue] = useState({ user_id: 'initial', following_id_list: [''] });
     const [userState, setFollowUser, setUnfollowUser] = useUserState(userValue);
   
     useEffect(() => {
       if (data) setUserValue(data.user);
     }, [data]);
   }
   ```

   위 처럼 중간 상태를 두어서 해결함.
