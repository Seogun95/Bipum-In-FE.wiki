1. `react-intersection-observer` 설치
```bash
yarn add react-intersection-observer
```
2. `react-intersection-observer`에서 `useInView` import
```jsx
import { useInView } from 'react-intersection-observer';
```
3. `useInView` 훅을 사용하여 뷰 내에 요소가 있는지 확인하고, `ref`를 반환
* threshold는 요소가 보여야 inView가 참이 될지 결정한다. 0은 요소가 한 픽셀이라도 보이면 true
```jsx
const [page, setPage] = useState(1);
const [ref, inView] = useInView({ threshold: 0 });
```
4. 반환된 `ref`를 무한 스크롤의 마지막 요소에 할당. 해당 요소가 화면에 표시될 때마다 `inView` 값이 업데이트
```jsx
const InfinityContainer = styled.div`
  ...
`;

return (
  ...
  <InfinityContainer ref={ref}>
    ...
  </InfinityContainer>
);

```

5. `useEffect`를 사용하여 `inView` 값이 변경될 때마다 동작을 수행. `isLastPage`가 `false`이고 요소가 보일 때마다 새 데이터를 로드
```jsx
useEffect(() => {
   if (!isLastPage && inView) {
     dispatch(__adminSseAlert({ page, size: 5 }));
     setPage(page + 1);
   }
}, [dispatch, inView]);
```

<details>
  <summary>SSE 관련 리덕스 코드</summary>

```js
const initialState = {
  adminSseAlert: {
    getAdminSseAlert: { content: [], lastPage: false },
  },
}

export const __adminSseAlert = createAsyncThunk(
  'ADMIN_SSE_ALERT',
  async (payload, thunkAPI) => {
    return await api
      .get('/api/admin/main/alarm?page=${page}&size=${size}')
      .then(response => thunkAPI.fulfillWithValue(response.data.data))
      .catch(() => thunkAPI.rejectWithValue());
  }
);

const adminSseAlertExtraReducer = builder => {
  builder.addCase(__adminSseAlert.fulfilled, (state, action) => {
    const { adminSseAlert } = state;
    adminSseAlert.getAdminSseAlert = {
      ...adminSseAlert.getAdminSseAlert,
      content: [...adminSseAlert.getAdminSseAlert.content].concat(
        action.payload.content
      ),
      lastPage: action.payload.last,
    };
  });
};

... 

```
</details>


+ [무한 스크롤 트러블 슈팅](https://github.com/Seogun95/Bipum-In-FE/wiki/%5BTrouble-Shooting%5D-%EB%AC%B4%ED%95%9C-%EC%8A%A4%ED%81%AC%EB%A1%A4)
