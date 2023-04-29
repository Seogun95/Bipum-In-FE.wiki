# ✨ 전역상태관리 `builder` 유틸 다시 기본 구조로 변경
* 목적 : 반복되는 `builder`가 너무 많아 `Util`로 빼놨던 구조를 다시 기본값으로 리팩터링. 
* 의사결정 : 기존에는 반복되는 `builder` 함수들을 모아서 `Util`로 빼놓았다가, 복잡도가 높아져서 기존의 구조로 되돌아가려는 결정을 내렸습니다. 하지만 `extraReducer`가 너무 길어져서 가독성이 좋지 않은 문제가 있었습니다. 따라서 `extraReducer`를 함수로 빼서 가독성을 높이기로 결정하였습니다.

```javascript
const requestStatusExtraReducer = bulider => {
  bulider.addCase(__requestStatus.fulfilled, (state, action) => {
    const { requestStatus } = state;
    requestStatus.isStatusError = false;
    requestStatus.getRequest = action.payload;
  });
  bulider.addCase(__requestStatus.rejected, state => {
    const { requestStatus } = state;
    requestStatus.isStatusError = true;
  });
};

```

```javascript
  extraReducers: bulider => {
    requestStatusExtraReducer(bulider);
    requestDetailExtraReducer(bulider);
  },
```
