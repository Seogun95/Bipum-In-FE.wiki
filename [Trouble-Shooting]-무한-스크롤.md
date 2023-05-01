## 문제상황 1: inView 값이 변경되지 않아 useEffect 가 실행되지 않는 현상

* **원인** : `InfinityContainer`의 높이가 충분하지 않아, `IntersectionObserver`가 요소를 감지하는 영역이 제대로 확장되지 않음

<details>
  <summary>IntersectionObserver?</summary>
IntersectionObserver는 웹 API로, 웹페이지의 요소와 뷰포트 간 교차점을 비동기적으로 관찰한다. 이를 통해 스크롤 및 크기 변경 이벤트의 성능 문제를 해결하며, 무한 스크롤이나 지연 로딩 같은 기능을 효율적으로 구현할 수 있다. 
</details>

* **해결방안**

1. `InfinityContainer`의 높이 조정
   * `InfinityContainer`에 `min-height`를 설정하여 충분한 공간을 차지하도록 수정
2. `useInView`에 `margin` 옵션 추가
   * `IntersectionObserver`가 요소를 감지하는 영역을 확장하기 위해 `usenView`에 `margin` 옵션을 추가

```jsx
const [ref, inView] = useInView({ threshold: 0, margin: "100px" });
```