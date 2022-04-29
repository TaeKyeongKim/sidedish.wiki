[초안]

# 1. Github 이슈, PR, Actions을 활용한 협업

## 1.1 테스트, SwiftLint 자동화 

### 의사결정
- Github Action: test 하는 workflow 구성하고, push/PR시 trigger 되도록 함## 

### 결정한 이유
- Kai가 작성할 예정

### 배운 점


## 1.2. 1분 규칙 

### 의사결정
1분 이상 해결 못하는 에러가 있을 경우 이슈에 반드시 공유하자는 규칙을 세웠음

### 결정한 이유
* 혼자서 에러를 잡고 씨름하다보면  에너지 소모가 너무 크고, 팀원도 어떤 상황인지 알기 어려움.
* 따로 글로 작성해보지 않으면 에러를 보여주고 이해시키는데 동기적으로 시간이 더 많이 소요되기 때문에.
  
### 배운 점
* 직접 해보니, 에러 이슈를 '잘 작성'하는 게 어렵고 귀찮음. 그냥 화면 공유를 하고 싶은 마음이 들기는 함.
* 하지만 명확한 장점도 있음.에러 이슈를 작성하면서, 다른 사람의 시선으로 문제를 정리해보게 됨. 
* 에러와 관련된 맥락 정보를 정리하면서 쓰는 사람도 이해에 도움이 됨.
* 강제하는 규칙을 만드는데 충분히 가치가 있었다고 생각함.

## 1.3 팀원간 코드 리뷰 

### 의사결정
코드스쿼드 Upstream PR 전, 팀끼리 서로 PR을 올리고 '상대방'이 머지한다는 규칙을 세움.

### 결정한 이유
* PR 과정이 없으면 상대방의 코드를 제대로 이해하지 못하는 경우가 많음.
* 팀원들끼리도 한번 더 피드백을 주고받으면 더 나은 퀄리티의 코드를 만들 수 있음.
  
### 배운 점
* 사실 팀끼리 하는 PR에서 코드 리뷰를 빡세게 하는 것이 잘 안 되긴 함.
* 상대방의 코드를 읽는다고 해도 내가 그런 일을 하는 코드를 실제로 써본 적이 없으면, 개념 자체를 몰라서 잘 와닿지가 않음. (ex. Compositional flow)
* 다음 번에는 주석을 좀 더 달아보는 것을 시도해보면 어떨까 싶음.
* 하지만 경험을 해보니 확실히 상대방 코드를 한번 읽고 머지하는 경험은 꼭 필요하다고 생각.




## 2. MVVM 아키텍쳐

### 한 것
- ViewModel을 구성해서 VC와 Binding함.
- 커스텀 Observable로 Observer pattern을 구현함

### 왜 그렇게 했고, 어떤 장단점이 있었는가?
- MVVM을 왜 사용하는지
- VM을 만들 때 어떤 점을 고려해야하는지
- Observer pattern을 구현할 때 어떤 점을 고려해야하는지

| 이름  | 한 것  | 그렇게 한 이유, 느꼈던 장단점, 배운 점 | 추가로 더 배워야한다고 느낀 것
| ------------- | ------------- | ------------- | ------------- |
| Kai  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Eddy  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |



## 3. Collection View
### 한 것
- 서로 독립적인 섹션, 셀, 이미지 로딩
- Placeholder Cell
- Header 다같이 움직이는 버그 해결 
- Compositional Flow Layout
- Diffable DataSource

### 왜 그렇게 했고, 어떤 장단점이 있었는가?

| 이름  | 한 것  | 그렇게 한 이유, 느꼈던 장단점, 배운 점 | 추가로 더 배워야한다고 느낀 것
| ------------- | ------------- | ------------- | ------------- |
| Kai  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Eddy  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |


## 4. Reusable Networking
### 한 것
- Alamofire를 사용
- APIRequestable 타입 사용

### 왜 그렇게 했고, 어떤 장단점이 있었는가?
- Protocol Extension을 썼을 때의 장점
- 외부 라이브러리를 썼을 때의 장단점

| 이름  | 한 것  | 그렇게 한 이유, 느꼈던 장단점, 배운 점 | 추가로 더 배워야한다고 느낀 것
| ------------- | ------------- | ------------- | ------------- |
| Kai  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Eddy  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |


## 5. Caching
### 한 것
- NSCache를 사용해 메모리 캐시 구현
- (아직 못함) Category 정보 로딩이 끝나면 자동으로 이미지 다운로드
- (아직 못함) Disk caching

### 왜 그렇게 했고, 어떤 장단점이 있었는가?

| 이름  | 한 것  | 그렇게 한 이유, 느꼈던 장단점, 배운 점 | 추가로 더 배워야한다고 느낀 것
| ------------- | ------------- | ------------- | ------------- |
| Kai  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Eddy  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
