* 문제상황 :
Suspense와 lazy를 적용하면서 발생하는 react ChunkLoadError. 코드 스플리팅이 원활하게 이루어지지 않아서 발생
* 해결방안 :
React 프로젝트에서 Suspense와 lazy를 사용하여 컴포넌트를 동적으로 로드하면, 성능 최적화를 위해 코드가 작은 청크(chunk)로 분할됩니다. 그러나 이전에 웹사이트에 접근했던 사용자의 브라우저는 더 이상 존재하지 않는 기존의 하나의 JavaScript 파일을 로드하려고 하며, 이로 인해 ChunkLoadError: Loading chunk 0 failed 오류가 발생할 수 있습니다.

이런 경우, 파일을 동적으로 로드할 때 에러가 발생하면 새로고침으로 처리해주는 방법을 사용할 수 있습니다. 이 방법은 페이지 이동이 많지 않고 chunk 파일의 동적 요청을 많이 하지 않는 경우에 적합합니다. 또한, 일괄적으로 새로고침 처리가 되지 않아 서버에 부담이 없다는 장점이 있습니다. 예를 들어, localStorage를 사용하여 이전에 새로고침을 한 적이 있는지 확인하고, 새로고침을 한 경우 localStorage 값을 변경하여 새로고침이 무한 반복되지 않도록 처리할 수 있습니다.

```js
import { lazy } from 'react';
import Storage from './localStorage';

export const retryLazy = componentImport =>
  lazy(async () => {
    const pageAlreadyRefreshed =
      Storage.getLocalStorage('pageRefreshed') || 'false';
    const boolValue = pageAlreadyRefreshed === 'true';

    try {
      const component = await componentImport();
      window.localStorage.setItem('pageRefreshed', 'false');
      return component;
    } catch (error) {
      if (!boolValue) {
        window.localStorage.setItem('pageRefreshed', 'true');
        return window.location.reload();
      }
      throw error;
    }
  });

```

```js
const EmptyPage = retryLazy(() => import('pages/EmptyPage'));
```