# Swift의 Async/Await 완전 정리

## 비동기 프로그래밍의 문제점

비동기 프로그래밍은 많은 개발자들이 일상적으로 하는 작업입니다. 하지만 비동기 코드를 작성하다 보면 코드가 장황하고, 복잡하며, 심지어 잘못되기 쉽습니다. Swift의 async/await는 이러한 문제를 해결해줍니다.

**"Using it, you can write asynchronous code just as easily as you write regular code."**
→ async/await를 사용하면 일반 코드를 작성하듯이 비동기 코드를 쉽게 작성할 수 있습니다.

SDK는 수백 개의 awaitable 메서드를 제공합니다. 예를 들어, UIKit은 UIImage로부터 썸네일을 만드는 동기/비동기 함수를 모두 제공합니다.

## 동기 vs 비동기 함수

동기 함수를 호출하면 해당 함수가 완료될 때까지 스레드가 차단됩니다. 예를 들어 `preparingThumbnail` 같은 동기 함수를 호출하면 완료될 때까지 스레드는 다른 작업을 할 수 없습니다.

반면 `prepareThumbnail(of:completionHandler:)` 같은 비동기 함수를 호출하면 실행되는 동안 스레드가 다른 작업을 자유롭게 수행할 수 있습니다. 완료되면 completion handler를 통해 알려줍니다.

**"What these asynchronous functions all have in common is this: when you call one, it unblocks your thread quickly, having kicked off its work."**
→ 모든 비동기 함수의 공통점: 함수를 호출하면 작업을 시작하고 빠르게 스레드를 해제한다는 점입니다.

## Completion Handler를 사용한 구현

앱에서 서버에 저장된 이미지의 썸네일을 표시하는 리스트가 있다고 가정해봅시다. 썸네일을 가져올 때 `fetchThumbnail` 메서드가 호출되며, 이는 문자열을 UIImage로 변환하는 여러 단계를 거칩니다:

1. `thumbnailURLRequest` - 문자열에서 URLRequest 생성
2. `URLSession.dataTask` - 요청에 대한 데이터 가져오기
3. `UIImage(data:)` - 데이터로부터 이미지 생성
4. `prepareThumbnail` - 원본 이미지로부터 썸네일 렌더링

```swift
func fetchThumbnail(for id: String, completion: @escaping (UIImage?, Error?) -> Void) {
    let request = thumbnailURLRequest(for: id)
    let task = URLSession.shared.dataTask(with: request) { data, response, error in
        if let error = error {
            completion(nil, error)
        } else if (response as? HTTPURLResponse)?.statusCode != 200 {
            completion(nil, FetchError.badID)
        } else {
            guard let image = UIImage(data: data!) else {
                completion(nil, FetchError.badImage)
                return
            }
            image.prepareThumbnail(of: CGSize(width: 40, height: 40)) { thumbnail in
                guard let thumbnail = thumbnail else {
                    completion(nil, FetchError.badImage)
                    return
                }
                completion(thumbnail, nil)
            }
        }
    }
    task.resume()
}
```

이 코드의 문제점은 모든 경로에서 completion handler를 호출해야 한다는 것입니다. guard 문에서 return만 하고 completion handler를 호출하지 않으면 호출자는 영원히 알림을 받지 못합니다.

**"Swift ensures that no matter how execution proceeds through the function, if a value isn't returned, an error is thrown. But we can't use Swift's usual error handling mechanism here."**
→ 일반 함수에서는 Swift가 값을 반환하거나 에러를 던지는 것을 보장하지만, completion handler에서는 Swift가 이를 검증할 수 없습니다.

## Result 타입 사용

좀 더 안전하게 만들기 위해 Result 타입을 사용할 수 있습니다:

```swift
func fetchThumbnail(for id: String, completion: @escaping (Result<UIImage, Error>) -> Void) {
    let request = thumbnailURLRequest(for: id)
    let task = URLSession.shared.dataTask(with: request) { data, response, error in
        if let error = error {
            completion(.failure(error))
        } else if (response as? HTTPURLResponse)?.statusCode != 200 {
            completion(.failure(FetchError.badID))
        } else {
            guard let image = UIImage(data: data!) else {
                completion(.failure(FetchError.badImage))
                return
            }
            image.prepareThumbnail(of: CGSize(width: 40, height: 40)) { thumbnail in
                guard let thumbnail = thumbnail else {
                    completion(.failure(FetchError.badImage))
                    return
                }
                completion(.success(thumbnail))
            }
        }
    }
    task.resume()
}
```

하지만 이것도 코드를 더 길고 복잡하게 만들 뿐입니다. 20줄의 코드에 5가지 미묘한 버그가 들어갈 수 있는 기회가 있습니다.

## Async/Await로 재작성

이제 async/await를 사용해서 동일한 함수를 다시 작성해봅시다:

```swift
func fetchThumbnail(for id: String) async throws -> UIImage {
    let request = thumbnailURLRequest(for: id)  
    let (data, response) = try await URLSession.shared.data(for: request)
    guard (response as? HTTPURLResponse)?.statusCode == 200 else { throw FetchError.badID }
    let maybeImage = UIImage(data: data)
    guard let thumbnail = await maybeImage?.thumbnail else { throw FetchError.badImage }
    return thumbnail
}
```

**"The function still takes a string as an argument. But while last time, a completion handler was passed as well, this time instead, the function is async."**
→ 함수는 여전히 문자열을 인자로 받지만, 이번에는 completion handler 대신 함수가 async로 표시됩니다.

async 키워드는 함수 시그니처에서 `throws` 바로 앞에 위치하거나, 함수가 throw하지 않으면 화살표 앞에 위치합니다.

### Try와 Await

`URLSession.shared.data(for:)` 메서드는 Foundation에서 제공하는 비동기 메서드입니다. 이전의 `dataTask`와 달리 `data` 메서드는 awaitable입니다.

- `try`: 에러를 던질 수 있는 함수 호출에 필요
- `await`: async로 표시된 함수 호출에 필요

**"Just like 'try' is needed to call functions that are marked 'throws,' 'await' is needed to call functions that are marked 'async.'"**
→ 'throws'로 표시된 함수를 호출하려면 'try'가 필요하듯이, 'async'로 표시된 함수를 호출하려면 'await'가 필요합니다.

표현식에 여러 개의 async 함수 호출이 있어도 `await`는 한 번만 쓰면 되며, 마찬가지로 여러 throwing 함수가 있어도 `try`는 한 번만 필요합니다.

async 표현식이 throw할 수 있다면 `try await` 순서로 작성해야 합니다.

### 코드 비교

이전 버전은 20줄이었지만, async/await 버전은 단 6줄입니다. 그리고 모두 직선적인 코드입니다. 순차적으로 수행해야 하는 네 가지 작업이 차례대로 나열되어 있습니다.

**"Swift makes sure that the function always notifies its caller when it's done, either by returning or by throwing if a problem comes up."**
→ Swift는 함수가 완료되면 값을 반환하거나 에러를 던져서 항상 호출자에게 알림을 보장합니다.

## Async 프로퍼티

함수뿐만 아니라 프로퍼티도 async가 될 수 있습니다. 초기화 메서드도 마찬가지입니다.

```swift
extension UIImage {
    var thumbnail: UIImage? {
        get async {
            let size = CGSize(width: 40, height: 40)
            return await self.byPreparingThumbnail(ofSize: size)
        }
    }
}
```

주목할 점:
1. **명시적인 getter가 필요**: 프로퍼티를 async로 표시하려면 명시적 getter가 필요합니다
2. **읽기 전용**: async 프로퍼티는 읽기 전용이어야 합니다 (setter 없음)
3. **async와 throws 함께 사용**: Swift 5.5부터 프로퍼티 getter도 throw할 수 있으며, 둘 다 사용할 경우 async가 throws 앞에 옵니다

## Async Sequences

for 루프에서도 await를 사용하여 async sequence를 반복할 수 있습니다:

```swift
for await id in staticImageIDsURL.lines {
    let thumbnail = await fetchThumbnail(for: id)
    collage.add(thumbnail)
}
let result = await collage.draw()
```

**"An async sequence is just like a normal sequence except that it vends its elements asynchronously."**
→ async sequence는 일반 시퀀스와 동일하지만 요소를 비동기적으로 제공합니다.

## Suspend와 Resume 이해하기

일반 함수를 호출하면 함수에 스레드 제어권을 넘깁니다. 일반 함수는 완료(return 또는 throw)해야만 제어권을 돌려줄 수 있습니다.

하지만 async 함수는 다릅니다:
- 완료되면 제어권을 반환 (일반 함수와 동일)
- **suspend(중단)를 통해 제어권을 포기** (async만의 특징)

**"When it does, it gives up control of the thread. But rather than giving control back to your function, it instead gives control of the thread to the system."**
→ suspend하면 스레드 제어권을 포기하지만, 호출한 함수가 아닌 시스템에 제어권을 넘깁니다.

### Suspend의 의미

async 함수가 suspend하면:
1. 시스템에 "다른 중요한 작업을 우선 처리하세요"라고 알림
2. 시스템은 스레드를 사용해 다른 작업 수행 가능
3. 시스템이 결정할 때 함수를 resume
4. 필요한 만큼 여러 번 suspend 가능
5. 전혀 suspend하지 않을 수도 있음

**"While an async function may suspend, just because it's marked async doesn't necessarily mean that it will suspend."**
→ async 함수는 suspend할 수 있지만, async로 표시되었다고 해서 반드시 suspend하는 것은 아닙니다.

### Await 키워드의 중요성

```swift
func fetchThumbnail(for id: String) async throws -> UIImage {
    let request = thumbnailURLRequest(for: id)  
    let (data, response) = try await URLSession.shared.data(for: request)
    // 이 사이에 다른 작업이 실행될 수 있음!
    guard (response as? HTTPURLResponse)?.statusCode == 200 else { throw FetchError.badID }
    let maybeImage = UIImage(data: data)
    guard let thumbnail = await maybeImage?.thumbnail else { throw FetchError.badImage }
    return thumbnail
}
```

`await` 키워드가 중요한 이유:
- 함수가 suspend될 수 있는 지점을 표시
- suspend되는 동안 앱의 상태가 크게 변할 수 있음을 알림
- 함수가 완전히 다른 스레드에서 resume될 수 있음

**"The fact that other work can be performed while a function is suspended is why Swift insists that you mark async calls with the await keyword."**
→ 함수가 suspend되는 동안 다른 작업이 수행될 수 있기 때문에 Swift는 async 호출에 await 키워드를 표시하도록 요구합니다.

## Async/Await 핵심 원칙

1. **함수를 async로 표시하면 suspend 허용**: async 함수는 자신을 호출한 함수도 suspend시키므로 호출자도 async여야 함
2. **Await으로 suspend 지점 표시**: async 함수 내에서 여러 번 suspend될 수 있는 지점을 표시
3. **Suspend 중 스레드는 블록되지 않음**: 시스템이 다른 작업을 스케줄링할 수 있음
4. **Resume 시 결과 흐름**: async 함수가 resume되면 호출한 async 함수의 결과가 다시 흐르고 중단된 지점부터 실행 계속

## 테스트에서 Async/Await 사용

XCTest는 기본적으로 async를 지원합니다. 

**이전 방식 (XCTestExpectation):**
```swift
class MockViewModelSpec: XCTestCase {
    func testFetchThumbnails() throws {
        let expectation = XCTestExpectation(description: "mock thumbnails completion")
        self.mockViewModel.fetchThumbnail(for: mockID) { result, error in
            XCTAssertNil(error)
            expectation.fulfill()
        }
        wait(for: [expectation], timeout: 5.0)
    }
}
```

**Async/Await 방식:**
```swift
class MockViewModelSpec: XCTestCase {
    func testFetchThumbnails() async throws {
        XCTAssertNoThrow(try await self.mockViewModel.fetchThumbnail(for: mockID))
    }
}
```

**"What used to be a tedious process of setting up an expectation, calling the API under test, fulfilling the expectation, and then making sure to wait for an arbitrary amount of time becomes as easy as adding the async keyword to the test function."**
→ 기대치를 설정하고, API를 호출하고, 기대치를 충족시키고, 임의의 시간을 기다리는 지루한 과정이 테스트 함수에 async 키워드를 추가하는 것만큼 쉬워졌습니다.

## SwiftUI에서 Async/Await 연결

SwiftUI의 동기 컨텍스트에서 비동기 함수를 호출하려면 `Task`를 사용합니다:

```swift
struct ThumbnailView: View {
    @ObservedObject var viewModel: ViewModel
    var post: Post
    @State private var image: UIImage?

    var body: some View {
        Image(uiImage: self.image ?? placeholder)
            .onAppear {
                Task {
                    self.image = try? await self.viewModel.fetchThumbnail(for: post.id)
                }
            }
    }
}
```

**"An async task packages up the work in the closure and sends it to the system for immediate execution on the next available thread, like the async function on a global dispatch queue."**
→ async task는 클로저의 작업을 패키징하여 시스템에 보내 다음 사용 가능한 스레드에서 즉시 실행합니다.

Task의 주요 이점: 동기 컨텍스트 내에서 async 코드를 호출할 수 있습니다.

## SDK의 Async API

Swift 5.5부터 Swift 컴파일러는 Objective-C에서 가져온 completion handler 코드를 자동으로 async 대안으로 제공합니다.

**Delegate API 예시:**

**이전 방식:**
```swift
import ClockKit

extension ComplicationController: CLKComplicationDataSource {
    func getCurrentTimelineEntry(for complication: CLKComplication, withHandler handler: @escaping (CLKComplicationTimelineEntry?) -> Void) {
        let date = Date()
        self.viewModel.fetchThumbnail(for: post.id) { thumbnail, error in
            guard let thumbnail = thumbnail else {
                handler(nil)
                return
            }
            let entry = self.createTimelineEntry(for: thumbnail, date: date)
            handler(entry)
        }
    }
}
```

**Async 방식:**
```swift
import ClockKit

extension ComplicationController: CLKComplicationDataSource {
    func currentTimelineEntry(for complication: CLKComplication) async -> CLKComplicationTimelineEntry? {
        let date = Date()
        let thumbnail = try? await self.viewModel.fetchThumbnail(for: post.id)
        guard let thumbnail = thumbnail else {
            return nil
        }

        let entry = self.createTimelineEntry(for: thumbnail, date: date)
        return entry
    }
}
```

**"We recommend that async functions omit leading words like 'get' that communicate when the results of a call are not directly returned."**
→ async 함수는 결과가 직접 반환되지 않음을 나타내는 'get' 같은 선행 단어를 생략할 것을 권장합니다.

## Continuation으로 Async 대안 만들기

기존 completion handler 기반 API를 async로 변환해야 할 때 continuation을 사용합니다.

**기존 함수:**
```swift
func getPersistentPosts(completion: @escaping ([Post], Error?) -> Void) {       
    do {
        let req = Post.fetchRequest()
        req.sortDescriptors = [NSSortDescriptor(key: "date", ascending: true)]
        let asyncRequest = NSAsynchronousFetchRequest<Post>(fetchRequest: req) { result in
            completion(result.finalResult ?? [], nil)
        }
        try self.managedObjectContext.execute(asyncRequest)
    } catch {
        completion([], error)
    }
}
```

**Async 대안:**
```swift
func persistentPosts() async throws -> [Post] {       
    typealias PostContinuation = CheckedContinuation<[Post], Error>
    return try await withCheckedThrowingContinuation { (continuation: PostContinuation) in
        self.getPersistentPosts { posts, error in
            if let error = error { 
                continuation.resume(throwing: error) 
            } else {
                continuation.resume(returning: posts)
            }
        }
    }
}
```

**"Continuations provide a powerful way to manually take control over the execution of an async function."**
→ Continuation은 async 함수의 실행을 수동으로 제어할 수 있는 강력한 방법을 제공합니다.

### Continuation의 종류

- `withCheckedThrowingContinuation`: 에러를 던질 수 있는 경우
- `withCheckedContinuation`: 에러를 던지지 않는 경우

### Continuation 계약

**"Resume must be called exactly once on every path."**
→ Resume은 모든 경로에서 정확히 한 번만 호출되어야 합니다.

- Resume을 호출하지 않으면: Swift 런타임이 경고를 로그에 남김 (async 호출이 영원히 suspend 상태로 남음)
- Resume을 여러 번 호출하면: 프로그램 데이터 손상 가능, Swift 런타임이 두 번째 resume 지점에서 치명적 오류 발생

## Delegate 콜백에서 Continuation 저장

이벤트 기반 API에서는 continuation을 저장하고 나중에 resume해야 합니다:

```swift
class ViewController: UIViewController {
    private var activeContinuation: CheckedContinuation<[Post], Error>?
    
    func sharedPostsFromPeer() async throws -> [Post] {
        try await withCheckedThrowingContinuation { continuation in
            self.activeContinuation = continuation
            self.peerManager.syncSharedPosts()
        }
    }
}

extension ViewController: PeerSyncDelegate {
    func peerManager(_ manager: PeerManager, received posts: [Post]) {
        self.activeContinuation?.resume(returning: posts)
        self.activeContinuation = nil // 여러 번 호출 방지
    }

    func peerManager(_ manager: PeerManager, hadError error: Error) {
        self.activeContinuation?.resume(throwing: error)
        self.activeContinuation = nil // 여러 번 호출 방지
    }
}
```

**"If your delegate API is called many times or not at all in certain circumstances, it is critical to resume any active continuations exactly once."**
→ delegate API가 여러 번 호출되거나 특정 상황에서 전혀 호출되지 않는 경우, 활성 continuation을 정확히 한 번만 resume하는 것이 중요합니다.

---

## 💡 핵심 요약

### (1) 개념 요약
- **Async/Await**: Swift의 비동기 프로그래밍을 간결하고 안전하게 만드는 기능
- **Suspend**: async 함수가 스레드를 해제하고 시스템에 제어권을 넘기는 것
- **Resume**: 시스템이 suspend된 함수를 다시 실행시키는 것
- **Continuation**: completion handler 기반 API를 async로 브리징하는 메커니즘

### (2) 핵심 키워드
- `async`: 함수가 비동기적으로 실행될 수 있음을 표시
- `await`: async 함수가 suspend될 수 있는 지점 표시
- `throws`: 에러를 던질 수 있는 함수 표시
- `Task`: 동기 컨텍스트에서 비동기 코드를 실행하는 구조체
- `withCheckedThrowingContinuation`: completion handler를 async로 변환
- `CheckedContinuation`: async 함수의 resume을 수동으로 제어

### (3) 예시 코드

**Completion Handler → Async/Await 변환**
```swift
// Before
func fetchData(completion: @escaping (Result<Data, Error>) -> Void) {
    URLSession.shared.dataTask(with: url) { data, response, error in
        if let error = error {
            completion(.failure(error))
        } else if let data = data {
            completion(.success(data))
        }
    }.resume()
}

// After
func fetchData() async throws -> Data {
    let (data, _) = try await URLSession.shared.data(from: url)
    return data
}
```

**SwiftUI에서 Task 사용**
```swift
.onAppear {
    Task {
        self.data = try? await fetchData()
    }
}
```

**Continuation 사용**
```swift
func legacyToAsync() async throws -> Result {
    try await withCheckedThrowingContinuation { continuation in
        legacyFunction { result, error in
            if let error = error {
                continuation.resume(throwing: error)
            } else {
                continuation.resume(returning: result)
            }
        }
    }
}
```

### (4) 면접 포인트

**Q: async/await와 completion handler의 차이점은?**
- Async/await는 직선적 코드 흐름으로 가독성이 높고, Swift가 컴파일 타임에 에러 처리를 검증
- Completion handler는 중첩되어 복잡하고, 모든 경로에서 호출을 보장하기 어려움

**Q: await 키워드의 역할은?**
- Async 함수가 suspend될 수 있는 지점을 표시
- Suspend 동안 앱 상태가 변할 수 있음을 개발자에게 알림
- 다른 스레드에서 resume될 수 있음을 명시

**Q: Continuation의 resume을 여러 번 호출하면?**
- 프로그램 데이터 손상 가능
- Swift 런타임이 두 번째 resume에서 fatal error 발생
- 반드시 모든 경로에서 정확히 한 번만 호출해야 함

**Q: 동기 함수에서 async 함수를 어떻게 호출하나?**
- `Task { }` 사용하여 비동기 컨텍스트 생성
- Task는 클로저의 작업을 시스템에 전달해 다음 가능한 스레드에서 실행

**Q: Async property의 제약사항은?**
- 명시적 getter 필요
- 읽기 전용이어야 함 (setter 불가)
- Async와 throws를 함께 사용 시 `async throws` 순서

---

## ⭐ 새로 알게 된 정보

### 1. Async 프로퍼티의 세 가지 필수 조건

**"This is required to mark a property async."**
→ 프로퍼티를 async로 표시하려면 반드시 지켜야 하는 조건들입니다.

```swift
extension UIImage {
    // ✅ 올바른 async 프로퍼티
    var thumbnail: UIImage? {
        get async {  // 1. 명시적 getter 필수
            let size = CGSize(width: 40, height: 40)
            return await self.byPreparingThumbnail(ofSize: size)
        }
        // 2. setter 없음 (읽기 전용만 가능)
    }
    
    // ✅ async와 throws 함께 사용
    var processedImage: UIImage? {
        get async throws {  // 3. async가 throws 앞에 위치
            // ...
        }
    }
    
    // ❌ 잘못된 예시들
    var wrongProperty: String {
        async {  // 명시적 get 없음 - 컴파일 에러
            return "value"
        }
    }
    
    var cannotHaveSetter: String {
        get async { "value" }
        set { }  // async 프로퍼티는 setter 불가 - 컴파일 에러
    }
}
```

**핵심 포인트:**
- Computed property만 async 가능 (stored property는 불가)
- Setter가 필요하다면 async 메서드를 별도로 만들어야 함
- `get async throws` 순서를 지켜야 함

### 2. Async 함수 네이밍 컨벤션 - 'get' 접두사 생략

**"We recommend that async functions omit leading words like 'get' that communicate when the results of a call are not directly returned."**
→ async 함수는 결과가 직접 반환되므로 'get' 같은 접두사가 불필요합니다.

```swift
// ❌ Completion handler 시대의 네이밍
func getCurrentTimelineEntry(for complication: CLKComplication, 
                            withHandler handler: @escaping (CLKComplicationTimelineEntry?) -> Void) {
    // 'get'이 필요했던 이유: handler를 통해 "나중에" 값을 전달하기 때문
}

// ✅ Async/await 시대의 네이밍
func currentTimelineEntry(for complication: CLKComplication) async -> CLKComplicationTimelineEntry? {
    // 'get' 불필요: 값을 직접 return하므로
    return entry
}

// 다른 예시들
// ❌ func getUserProfile() async -> Profile
// ✅ func userProfile() async -> Profile

// ❌ func fetchUserData() async throws -> Data
// ✅ func userData() async throws -> Data  // 또는 user() async throws -> User

// 단, 동사가 의미를 명확히 할 때는 사용 가능
// ✅ func downloadImage() async throws -> UIImage  // 'download' 동작이 명확
// ✅ func calculateTotal() async -> Double  // 'calculate' 동작이 명확
```

**네이밍 가이드라인:**
- **생략**: get, fetch, retrieve (단순히 값을 가져오는 경우)
- **유지**: download, upload, calculate, process (명확한 동작을 나타내는 경우)
- **프로퍼티 스타일**: 간단한 데이터 접근은 명사형으로 (`userData()`, `profile()`)

**실제 SDK 예시:**
```swift
// URLSession - 이전
dataTask(with:completionHandler:)  // completion handler로 전달

// URLSession - 현재
data(for:) async throws  // 직접 반환, 'get' 없음

// CloudKit - 이전
fetch(withRecordID:completionHandler:)

// CloudKit - 현재
record(for:) async throws  // 'fetch' 생략
```

### 3. Delegate 패턴에서 Continuation 저장 패턴

**"To respect the API contract of checked continuations, we make sure to resume the active continuation, and finally nil it out so we're protected from calling it more than once."**
→ Delegate 콜백에서 continuation을 안전하게 관리하는 필수 패턴입니다.

```swift
// 패턴: 이벤트 기반 API를 async로 변환
class ViewController: UIViewController {
    private var activeContinuation: CheckedContinuation<[Post], Error>?
    
    func sharedPostsFromPeer() async throws -> [Post] {
        try await withCheckedThrowingContinuation { continuation in
            // 1. Continuation 저장
            self.activeContinuation = continuation
            
            // 2. 비동기 작업 시작
            self.peerManager.syncSharedPosts()
            
            // 3. Delegate 콜백에서 resume 됨 (아래 extension에서)
        }
    }
}

extension ViewController: PeerSyncDelegate {
    func peerManager(_ manager: PeerManager, received posts: [Post]) {
        // 4. 성공 시 resume
        self.activeContinuation?.resume(returning: posts)
        
        // 5. 즉시 nil로 설정 (중복 호출 방지)
        self.activeContinuation = nil
    }

    func peerManager(_ manager: PeerManager, hadError error: Error) {
        // 6. 실패 시 resume
        self.activeContinuation?.resume(throwing: error)
        
        // 7. 즉시 nil로 설정
        self.activeContinuation = nil
    }
}
```

**왜 이 패턴이 필요한가?**

1. **Delegate는 여러 번 호출될 수 있음**: 일반 completion handler와 달리 delegate 메서드는 여러 이벤트에 대해 반복 호출됨
2. **Continuation은 정확히 한 번만 resume**: 두 번 호출하면 fatal error
3. **nil 처리로 안전성 보장**: resume 후 즉시 nil로 설정하여 중복 호출 방지

**실전 활용 예시:**

```swift
// 위치 정보 가져오기 (CLLocationManager delegate)
class LocationService: NSObject {
    private var locationContinuation: CheckedContinuation<CLLocation, Error>?
    private let manager = CLLocationManager()
    
    func currentLocation() async throws -> CLLocation {
        try await withCheckedThrowingContinuation { continuation in
            self.locationContinuation = continuation
            manager.requestLocation()
        }
    }
}

extension LocationService: CLLocationManagerDelegate {
    func locationManager(_ manager: CLLocationManager, 
                        didUpdateLocations locations: [CLLocation]) {
        guard let location = locations.first else { return }
        locationContinuation?.resume(returning: location)
        locationContinuation = nil  // 필수!
    }
    
    func locationManager(_ manager: CLLocationManager, 
                        didFailWithError error: Error) {
        locationContinuation?.resume(throwing: error)
        locationContinuation = nil  // 필수!
    }
}

// URLSessionDelegate도 동일한 패턴
class NetworkService: NSObject {
    private var downloadContinuation: CheckedContinuation<Data, Error>?
    
    func download(from url: URL) async throws -> Data {
        try await withCheckedThrowingContinuation { continuation in
            self.downloadContinuation = continuation
            let task = URLSession.shared.downloadTask(with: url)
            task.resume()
        }
    }
}

extension NetworkService: URLSessionDownloadDelegate {
    func urlSession(_ session: URLSession, 
                   downloadTask: URLSessionDownloadTask, 
                   didFinishDownloadingTo location: URL) {
        do {
            let data = try Data(contentsOf: location)
            downloadContinuation?.resume(returning: data)
        } catch {
            downloadContinuation?.resume(throwing: error)
        }
        downloadContinuation = nil  // 항상 nil 처리!
    }
}
```

**주의사항:**
```swift
// ❌ 잘못된 예시: nil 처리 안 함
func peerManager(_ manager: PeerManager, received posts: [Post]) {
    self.activeContinuation?.resume(returning: posts)
    // nil 처리 안 하면 다음 호출 시 crash 가능!
}

// ❌ 잘못된 예시: 조건문으로 분기
func peerManager(_ manager: PeerManager, received posts: [Post]) {
    if someCondition {
        self.activeContinuation?.resume(returning: posts)
    }
    // 일부 경로에서 resume 안 되면 영원히 suspend!
}

// ✅ 올바른 예시: 모든 경로에서 resume + nil
func peerManager(_ manager: PeerManager, received posts: [Post]) {
    if posts.isEmpty {
        self.activeContinuation?.resume(throwing: CustomError.noPosts)
    } else {
        self.activeContinuation?.resume(returning: posts)
    }
    self.activeContinuation = nil  // 어느 경로든 nil 처리
}
```

**핵심 체크리스트:**
- [ ] Continuation을 프로퍼티로 저장
- [ ] Resume 후 즉시 nil로 설정
- [ ] 모든 delegate 메서드에서 resume 호출
- [ ] Success/Failure 양쪽 모두 처리
- [ ] Optional chaining (`?`) 사용으로 안전성 확보

---

## 참고 자료
- [[WWDC 2021: Meet async/await in Swift](https://developer.apple.com/videos/play/wwdc2021/10132/)](https://developer.apple.com/videos/play/wwdc2021/10132/)
- [[The Swift Programming Language: Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)