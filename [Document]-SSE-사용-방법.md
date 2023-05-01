1. SSE와 관련된 코드를 모듈화하여 재사용성을 높이기 위해 SSE를 클래스 유틸로 분리

```js
import { EventSourcePolyfill } from 'event-source-polyfill';

export default class SSE {
  #eventSource;
  constructor(url, timeoutMinute) {
    this.#eventSource = new EventSourcePolyfill(url, {
      withCredentials: true,
      heartbeatTimeout: timeoutMinute ? timeoutMinute * 60 * 1000 : 60 * 1000,
    });
  }

  onOpen = callback => {
    this.#eventSource.onopen = event => {
      callback(event);
    };
  };

  onMessage = callback => {
    this.#eventSource.onmessage = event => {
      callback(event);
    };
  };

  onError = callback => {
    this.#eventSource.onerror = event => {
      callback(event);
    };
  };

  close = () => {
    this.#eventSource.close();
  };
}

``` 

2. SSE 클래스를 import
```jsx
import SSE from './SSE.js';
```

3. SSE 클래스의 인스턴스를 생성
```jsx
const sse = new SSE('URLhere', 10); 
```

4. useEffect 내부에서 SSE 클래스 사용
  -  Redux의 dispatch 함수를 사용하여 받은 SSE 데이터를 Redux Store에 저장하고, useEffect에서 반환한 함수에서는 SSE 연결을 끊음
```jsx
  useEffect(() => {
    const url = `domainURL/api/subscribe`;
    const sse = new SSE(url, 20);

    sse.onMessage(event => {
      const checkJSON = event.data.split(' ')[0];
      const data = checkJSON !== 'EventStream' && JSON.parse(event.data);
      data && data.acceptResult && dispatch(setUserSSE(data));
      data && !data.acceptResult && dispatch(setAdminSSE(data));
    });

    return () => {
      sse.close();
    };
  }, [dispatch]);
```