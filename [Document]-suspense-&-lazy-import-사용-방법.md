 ## 사용 목적
성능 최적화와 사용자 경험 개선
1. **코드 분할** (Code Splitting): React.lazy()를 사용하면 애플리케이션의 코드를 작은 번들로 분할할 수 있다.이는 불필요한 코드를 전송하지 않고 애플리케이션의 초기 로딩 시간을 줄일 수 있다.

2. **성능 최적화**: 코드 분할은 애플리케이션의 전체적인 성능을 개선한다. 사용자가 필요한 컴포넌트만 로딩하도록 하여 네트워크 대역폭을 절약하고, 브라우저의 자바스크립트 파싱과 실행 시간을 줄일 수 있다.

3. **사용자 경험 개선**: Suspense를 사용하면 컴포넌트가 로딩되는 동안 사용자에게 로딩 표시나 스켈레톤 UI와 같은 대체 컨텐츠를 제공할 수 있다. 이로 인해 사용자는 애플리케이션에 대한 응답성이 높아지고, 사용자가 애플리케이션을 사용하는 동안 대기 시간이 줄어들게 된다.

## 사용 방법:
  1. 코드 분할을 사용해 컴포넌트를 동적으로 불러오기위해 React.lazy() 함수를 사용.
```jsx
import { lazy, Suspense } from 'react';
const MyComponent = lazy(() => import('./MyComponent'));
```
2. React.lazy()로 불러온 컴포넌트를 렌더링할 때, Suspense 컴포넌트로 감싸줌. 이를 통해 로딩 중인 컴포넌트를 기다리는 동안 보여줄 대체 컴포넌트를 설정 가능
3. Suspense 컴포넌트의 fallback 속성을 사용하여 로딩 중인 컴포넌트가 준비되기 전까지 보여줄 컴포넌트나 요소를 정의 예를 들어, 로딩 인디케이터나 스켈레톤 UI를 사용 가능
```jsx
<Suspense fallback={<div>Loading...</div>}>
  <MyComponent />
</Suspense>
```
비품인 프로젝트에서는 fallback을 null로 처리하여 컴포넌트가 준비될 때까지 아무것도 보여주지 않도록 설정
```jsx
<Suspense fallback={null}>
  <MyComponent />
</Suspense>
```

[suspense & lazy 사용중 ChunkLoadError 트러블 슈팅](https://github.com/Seogun95/Bipum-In-FE/wiki/%5BTrouble-Shooting%5D-ChunkLoadError)