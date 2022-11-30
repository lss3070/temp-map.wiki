
## 폴더 구조
기본적인 nextjs 폴더구조를 따라가며 next13버전에서 나온 app기반의 폴더 구조가 아닌 next12버전에서의 폴더 구조를 따라간다.

```
src
├── components
│   ├── restaurant.tsx
│   hooks
│   ├── useGeolocation.ts
│   pages
│   ├── index.tsx
│   store
│   ├── road.store.ts
```

#### pages
- page안에 파일들이 세그먼트
- 

#### components
- 

#### store
- 전역 상태관리를 하는 저장소이며 zustand 라이브러리를 이용하여 상태관리를 한다.

#### hooks
- 커스텀 hook폴더이며 지원되지않는 훅들을 자체적으로 만들어 제공한다.
