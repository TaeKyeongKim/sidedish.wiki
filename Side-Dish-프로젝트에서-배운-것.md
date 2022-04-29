
# 1. Github 이슈, PR, Actions을 활용한 협업

## 1.1 테스트, SwiftLint 자동화 

### 의사결정
Github Action: test 하는 workflow 구성하고, push/PR시 trigger 되도록 함## 

### 결정한 이유
- Kai가 작성할 예정

### 배운 점


## 1.2. 1분 규칙 

### 의사결정
1분 이상 해결 못하는 에러가 있을 경우 이슈에 반드시 공유하자는 규칙을 세웠음 🔗 [예시](https://github.com/TaeKyeongKim/sidedish/issues/22)

### 결정한 이유
* 혼자서 에러를 잡고 씨름하다보면  에너지 소모가 너무 크고, 팀원도 어떤 상황인지 알기 어려움.
* 따로 글로 작성해보지 않으면 에러를 보여주고 이해시키는데 동기적으로 시간이 더 많이 소요되기 때문에.
  
### 배운 점
* 직접 해보니, 에러 이슈를 '잘 작성'하는 게 어렵고 귀찮음. 그냥 화면 공유를 하고 싶은 마음이 들기는 함.
* 하지만 명확한 장점도 있음.에러 이슈를 작성하면서, 다른 사람의 시선으로 문제를 정리해보게 됨. 
* 에러와 관련된 맥락 정보를 정리하면서 **쓰는 사람이 이해에 도움이 됨.**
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




# 2. MVVM 아키텍쳐

## 2-1. View - ViewModel 역할 분리

### 의사결정
- Kai가 작성할 예정

### 결정한 이유
- Kai가 작성할 예정
- MVVM을 왜 사용하는지

### 배운 점
- Kai가 작성할 예정
- VM을 만들 때 어떤 점을 고려해야하는지


## 2-2. 커스텀 Observer Pattern 구현

### 의사결정
- Observable class를 직접 선언해서 viewModel에 필요한 데이터 바인딩을 구현

### 결정한 이유
- KVO도 있지만 class를 써야하고 과도하게 복잡해보였음.
- FRP도 있지만 아직 잘 모름.

```swift
final class Observable <T> {

    typealias Listener = (T?) -> Void

    var listener: Listener?

    var value: T? {
        didSet {
            listener?(value)
        }
    }

    init(_ value: T? = nil) {
        self.value = value
    }

    func bind(listener: Listener?) {
        self.listener = listener
    }
}

```

### 배운 점
- **왜 Observable은 struct가 아니라 class여야할까?** 🔗 [질문](https://github.com/codesquad-members-2022/sidedish/pull/104#discussion_r857087471)
- 결론: 특정한 데이터의 값 변경을 **지속적으로 관찰하려면 해당 데이터가 '식별가능'해야하고**, 값이 바뀌었다고 해서 새로운 인스턴스가 되어서는 안됨. 따라서 '고유성'을 가지는 레퍼런스 타입이 적합. 
- 예전에 Notification Center에서 특정 객체를 관찰할 때도 똑같은 현상 발생했었음.


# 3. Collection View


## 3-1. 독립적인 섹션/이미지 로딩 + Placeholder View

### 의사결정
- contents
- Kai가 작성할 예정

### 결정한 이유
- contents

### 배운 점
- contents
- 나중에 Diffable도 써봐야겠당

## 3-2. Compositional Flow layout

### 의사결정
- Kai가 작성할 예정

### 결정한 이유
- contents

### 배운 점
- contents

## 3-3. 특정 헤더 터치 시 다른 헤더도 영향을 받는 버그 해결

### 의사결정
- Kai가 작성할 예정
- header만 리로드해야하는 문제.

### 결정한 이유
- contents

### 배운 점
- contents



# 4. 재사용가능한 네트워킹 모듈

## 4-1. Requestable 타입 추상화

### 의사결정
- 요청해야할 리소스나 디코딩 방식이 추가될 때 기존 코드를 수정하지 않고 추가할 수 있도록 protocol 및 extension을 사용해서 추상화했다.

### 결정한 이유
- 카테고리 요청, 이미지 요청, 제품 상세 요청 3가지 요청이 있는 상황이다.
- 이때 각각의 base URL, path, decoding type이 모두 다르다.
- 처음에는 매번 메서드를 따로 작성하여 구현했는데, 이것을 공통점만 추상화해서 OCD를 지키도록 만들고 싶었다.

**APIRequestable 프로토콜 선언**
- 원하는 데이터를 요청하고, 응답 데이터를 디코딩하기 위한 정보를 가지고 있어야 함.

```swift
import Foundation
import Alamofire

protocol APIRequestable {
    associatedtype Response

    var url: URL { get }
    var method: HTTPMethod { get }
    var headers: [String: String] { get }
    var queryItems: [String: String] { get }

    func decode(_ data: Data) -> Response?
}

```

**Protocol Extension을 활용한 공통 부분 Default 제공**

```swift
extension APIRequestable {
    // Header, queryItem이 없을 경우 구현하지 않아도 되도록 Default 제공
    var headers: [String: String] { [:] }
    var queryItems: [String: String] { [:] }

    // Request 생성 로직은 모든 구체 타입에서 동일하므로 default 제공
    func buildRequest() -> DataRequest {
        return AF.request(self.url,
                          method: self.method,
                          parameters: self.queryItems,
                          headers: HTTPHeaders(self.headers)
        )
    }
}
```

```swift

extension APIRequestable {
    // execute 로직은 현재 모든 구체 타입에서 동일하므로 default로 구현
    func execute(completion: @escaping (Response?) -> Void) {
        self.buildRequest()
            .validate()
            .responseData { response in
                switch response.result {
                case .success(let data):
                    return completion(decode(data))
                case .failure(let error):
                    SystemLog.fault(error.localizedDescription)
                    return completion(nil)
                }
            }
    }
}
```

**Type 조건을 활용한 Extension**

‘Associated type인 Response를 Decodable로 지정한 구체 타입’에만 decode의 default가 주어짐.

```swift
extension APIRequestable where Response: Decodable {
    // Decoding 로직은 Response type이 Decodable한지, 그냥 Binary Data인지에 따라 달라짐.
    // type constraint를 사용해서 default를 다르게 구현
    func decode(_ data: Data) -> Response? {
        do {
            return try JSONDecoder().decode(Response.self, from: data)
        } catch {
            SystemLog.fault(error.localizedDescription)
            return nil
        }
    }
}

```

‘Associated type인 Response가 Data인 경우’ decode()는 data를 그대로 return.

```swift
extension APIRequestable where Response == Data {
    func decode(_ data: Data) -> Response? {
        return data
    }
}
```

### 배운 점
- 프로토콜 익스텐션의 강력함. Associated type과 type constraint를 써서 모든 중복 구현을 추상화할 수 있다 👍
- Requestable 타입을 따르는 mock 객체를 바꿔치기하면 테스트가 편리해진다.


## 4-2. Alamofire 라이브러리 사용

### 의사결정
- URLSession과 Alamofire를 둘다 사용할 수 있었으나, Alamofire를 사용함.

### 결정한 이유
- Alamofire vs URLSession은 기능 면에서 큰 차이는 없음.
- Alamofire를 일단 한번 써봐야 장단점도 알 것 같아서.


### 배운 점
- Alamofire는 URLSession보다 훨씬 더 API가 추상화/캡슐화가 잘 되어있다.
- 특히, `validate()`, `responseDecodable()` 같은 함수는 매우 편리하다.
- 메소드 체이닝 형태로 되어있어서 가독성이 매우 좋다.
- 직접 재사용가능한 모듈을 설계하고 기능을 쪼개려고 할 때에는, 자유도가 떨어진다. (혹은 내 이해도가 떨어지는 것이거나...)

```swift
AF.request(url)
  .validate()
  .responseDecodable(of: T.self) { (response) in
     // handling response...
   }
```

- 즉, 아직까지는 네트워킹 모듈의 추상화/캡슐화가 익숙하지 않은 상황이어서 Alamofire를 쓰는 게 +가 되지만,
- 장기적으로 URLSession과 Custom type을 사용해서, **Alamofire와 같은 깔끔한 API를 내가 직접 만들 수 있는 수준**이 되는 게 중요하다.
- 그 정도 수준이 된다면 굳이 써드파티 라이브러리에 의존할 필요는 없겠다.


# 5. Caching

## 5-1. NSCache를 사용해 메모리 캐시 구현

### 의사결정
- NSCache<NSURL: NSData> 타입을 사용하여 Image URL와 Image Data를 저장했다.

### 결정한 이유
- 단순한 딕셔너리로 할 수도 있었지만, NSCache에는 Cache 메모리가 과도하게 차거나 너무 오래됐을 때 관리해주는 기능이 있다.
- 요구사항은 Disk Caching 이었지만, 일단 간단한 메모리 캐싱 방식을 먼저 시도해보았다.

### 배운 점
- NSCache와 Dictionary의 차이를 알았다.
- 시간이 없어서 그 이상 깊이 나아가지 못해서 아쉽다. 😭
- NSCache의 고급 기능을 써보지 못했다.
- 캐싱이 특정 ViewModel에 의존하는 게 아니라, 마치 외부 저장소에서 가져오는 데이터 흐름과 통일 시켜야할 것 같다고 느꼈다. 
- 그래서 Caching 역할을 ViewModel이 아닌 Model 쪽에 배치하도록 하고 싶었는데 구현하지 못했다.
- Memory Caching과 Disk caching의 차이점을 알게 되었지만, Disk Caching은 구현하지 못했다.

