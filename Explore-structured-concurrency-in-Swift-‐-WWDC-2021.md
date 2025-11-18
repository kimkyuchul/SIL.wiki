# WWDC 2021 - Explore structured concurrency in Swift

## 구조화된 프로그래밍 (Structured Programming)

Swift 5.5는 **structured concurrency(구조화된 동시성)**라는 새로운 개념을 도입했습니다. 이는 structured programming(구조화된 프로그래밍)의 원리를 기반으로 하고 있습니다.

초기 컴퓨팅 시대에는 프로그램이 읽기 어려웠습니다. 제어 흐름이 코드 전체를 무작위로 점프할 수 있었기 때문입니다. 오늘날에는 이런 코드를 보지 못하는데, 언어들이 구조화된 프로그래밍을 사용하여 제어 흐름을 더 일관되게 만들기 때문입니다.

예를 들어, if-then 문은 구조화된 제어 흐름을 사용합니다. 중첩된 코드 블록이 조건부로만 실행되며, 위에서 아래로 이동하도록 명시합니다. Swift에서 이 블록은 정적 스코핑(static scoping)도 준수합니다. 즉, 이름은 포함하는 블록에서 정의된 경우에만 표시됩니다. 이는 또한 블록에서 정의된 변수의 수명이 블록을 벗어날 때 종료됨을 의미합니다.

**"Structured programming with static scope makes control-flow and variable lifetime easy to understand."**  
*(정적 스코프를 가진 구조화된 프로그래밍은 제어 흐름과 변수 수명을 이해하기 쉽게 만듭니다.)*

더 일반적으로, 구조화된 제어 흐름은 자연스럽게 순차적으로 배열되고 중첩될 수 있습니다. 이를 통해 전체 프로그램을 위에서 아래로 읽을 수 있습니다.

## 비동기 코드: Completion Handler vs Async/Await

### Completion Handler의 문제점

인터넷에서 여러 이미지를 가져와 순차적으로 썸네일 크기로 조정해야 한다고 가정해봅시다. 다음은 이 작업을 비동기적으로 수행하는 코드입니다:
```swift
func fetchThumbnails(
    for ids: [String],
    completion handler: @escaping ([String: UIImage]?, Error?) -> Void
) {
    guard let id = ids.first else { return handler([:], nil) }
    let request = thumbnailURLRequest(for: id)
    let dataTask = URLSession.shared.dataTask(with: request) { data, response, error in
        guard let response = response,
              let data = data
        else {
            return handler(nil, error)
        }
        // ... check response ...
        UIImage(data: data)?.prepareThumbnail(of: thumbSize) { image in
            guard let image = image else {
                return handler(nil, ThumbnailFailedError())
            }
            fetchThumbnails(for: Array(ids.dropFirst())) { thumbnails, error in
                // ... add image to thumbnails ...
            }
        }
    }
    dataTask.resume()
}
```

이 함수는 호출될 때 값을 반환하지 않습니다. 대신 함수가 완료 핸들러(completion handler)에 결과나 에러를 전달합니다. 이 패턴은 호출자가 나중에 답변을 받을 수 있도록 합니다.

**이 패턴의 결과로, 이 함수는 에러 처리를 위해 구조화된 제어 흐름을 사용할 수 없습니다.** 함수에서 던져진 에러를 처리하는 것은 의미가 있지만, 함수로 들어오는 에러를 처리하는 것은 의미가 없기 때문입니다. 또한 이 패턴은 각 썸네일을 처리하기 위해 루프를 사용하는 것을 방지합니다. 함수가 완료된 후 실행되는 코드는 핸들러 내에 중첩되어야 하므로 재귀가 필요합니다.

### Async/Await로 개선

이제 같은 코드를 새로운 async/await 구문을 사용하여 다시 작성해봅시다:
```swift
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    for id in ids {
        let request = thumbnailURLRequest(for: id)
        let (data, response) = try await URLSession.shared.data(for: request)
        try validateResponse(response)
        guard let image = await UIImage(data: data)?.byPreparingThumbnail(ofSize: thumbSize) else {
            throw ThumbnailFailedError()
        }
        thumbnails[id] = image
    }
    return thumbnails
}
```

함수에서 completion handler 인자를 제거했습니다. 대신 타입 시그니처에 `async`와 `throws`로 주석을 달았습니다. 또한 아무것도 반환하지 않는 대신 값을 반환합니다.

함수 본문에서 `await`를 사용하여 비동기 작업이 발생함을 나타냅니다. 그 작업 후 실행되는 코드에는 중첩이 필요하지 않습니다. 이는 이제 썸네일을 순차적으로 처리하기 위해 루프를 사용할 수 있음을 의미합니다. 또한 에러를 던지고 잡을 수 있으며, 컴파일러가 잊지 않았는지 확인합니다.

**"Asynchronous code with async/await is structured."**  
*(async/await를 사용한 비동기 코드는 구조화되어 있습니다.)*

## Task 개념

수천 개의 이미지에 대한 썸네일을 생성한다면, 한 번에 하나의 썸네일을 처리하는 것은 더 이상 이상적이지 않습니다. 또한 각 썸네일의 치수를 고정 크기가 아닌 다른 URL에서 다운로드해야 한다면, 여러 다운로드가 병렬로 발생할 수 있도록 동시성을 추가할 기회가 있습니다.

**추가 작업(task)을 생성하여 프로그램에 동시성을 추가할 수 있습니다.** Task는 Swift의 새로운 기능으로, async 함수와 함께 작동합니다.

**"A task provides a fresh execution context to run asynchronous code."**  
*(Task는 비동기 코드를 실행하기 위한 새로운 실행 컨텍스트를 제공합니다.)*

각 task는 다른 실행 컨텍스트와 동시에 실행됩니다. 안전하고 효율적일 때 자동으로 병렬로 실행되도록 예약됩니다. Task는 Swift에 깊이 통합되어 있어 컴파일러가 일부 동시성 버그를 방지하는 데 도움을 줄 수 있습니다.

**중요한 점은 async 함수를 호출해도 호출에 대한 새 task가 생성되지 않는다는 것입니다. Task를 명시적으로 생성해야 합니다.**

Swift에는 여러 종류의 task가 있습니다. 구조화된 동시성은 유연성과 단순성 사이의 균형에 관한 것이기 때문입니다.

## Async-Let: 정적 폭의 동시성

가장 간단한 task는 **async-let 바인딩**이라는 새로운 구문 형식으로 생성됩니다.

### 일반 Let 바인딩의 평가

먼저 일반 let 바인딩의 평가를 이해해봅시다. 두 부분이 있습니다:
1. 등호 오른쪽의 초기화 표현식
2. 왼쪽의 변수 이름

Swift가 let 바인딩에 도달하면, 초기화 프로그램이 값을 생성하기 위해 평가됩니다. 이 예에서는 URL에서 데이터를 다운로드하는 것을 의미하며, 시간이 걸릴 수 있습니다. 데이터가 다운로드된 후, Swift는 그 값을 변수 이름에 바인딩한 후 다음 문으로 진행합니다.

### Async-Let의 평가

데이터 다운로드를 시작하고 데이터가 실제로 필요할 때까지 다른 작업을 계속하고 싶다면, 기존 let 바인딩 앞에 `async` 단어를 추가하면 됩니다. 이것은 **async-let**이라는 동시 바인딩이 됩니다.

동시 바인딩의 평가는 순차 바인딩과 상당히 다릅니다:

1. Swift는 먼저 **새로운 child task**를 생성합니다. 이것은 생성한 task의 하위 작업(subtask)입니다.
2. 두 개의 화살표가 동시에 이 단계에서 나옵니다:
   - 첫 번째 화살표는 child task용으로, 즉시 데이터 다운로드를 시작합니다
   - 두 번째 화살표는 parent task용으로, 변수 `result`를 **placeholder 값**에 즉시 바인딩합니다

parent task가 동시 바인딩 다음의 문을 계속 실행하는 동안, child가 데이터를 동시에 다운로드합니다. 그러나 `result`의 실제 값이 필요한 표현식에 도달하면, parent는 child task의 완료를 await하고, 그러면 `result`의 placeholder가 채워집니다.
```swift
func fetchOneThumbnail(withID id: String) async throws -> UIImage {
    let imageReq = imageRequest(for: id), metadataReq = metadataRequest(for: id)
    async let (data, _) = URLSession.shared.data(for: imageReq)
    async let (metadata, _) = URLSession.shared.data(for: metadataReq)
    guard let size = parseSize(from: try await metadata),
          let image = try await UIImage(data: data)?.byPreparingThumbnail(ofSize: size)
    else {
        throw ThumbnailFailedError()
    }
    return image
}
```

**순차 바인딩에서는 에러나 일시 중단이 관찰되는 곳이기 때문에 let 오른쪽에 `try await`를 씁니다.** 두 다운로드를 동시에 수행하려면 두 let 앞에 `async`를 씁니다. 다운로드가 이제 child task에서 발생하므로, 동시 바인딩의 오른쪽에는 더 이상 `try await`를 쓰지 않습니다. 이러한 효과는 동시적으로 바인딩된 변수를 사용할 때 parent task에서만 관찰됩니다.

**"With async-let, you write 'try await' before the expressions reading the concurrently bound variables."**  
*(async-let에서는 동시적으로 바인딩된 변수를 읽는 표현식 앞에 'try await'를 씁니다.)*

## Task Tree: 작업 계층 구조

제가 이야기한 child task는 실제로 **task tree(작업 트리)**라는 계층 구조의 일부입니다. 이 트리는 단순한 구현 세부 사항이 아닙니다. 구조화된 동시성의 중요한 부분입니다.

하나의 async 함수에서 다른 함수로 호출할 때마다, 동일한 task가 호출을 실행하는 데 사용됩니다. 따라서 `fetchOneThumbnail` 함수는 해당 task의 모든 속성을 상속받습니다.

**async-let과 같은 새로운 구조화된 task를 생성할 때, 현재 함수가 실행 중인 task의 child가 됩니다.** Task는 특정 함수의 child가 아니지만, 수명이 함수에 제한될 수 있습니다.

트리는 각 parent와 child task 간의 링크로 구성됩니다. **링크는 parent task가 모든 child task가 완료된 경우에만 작업을 완료할 수 있다는 규칙을 적용합니다.** 이 규칙은 child task가 await되지 못하게 하는 비정상적인 제어 흐름에도 적용됩니다.

예를 들어, 다음 코드에서:
```swift
func fetchOneThumbnail(withID id: String) async throws -> UIImage {
    let imageReq = imageRequest(for: id), metadataReq = metadataRequest(for: id)
    async let (data, _) = URLSession.shared.data(for: imageReq)
    async let (metadata, _) = URLSession.shared.data(for: metadataReq)
    guard let size = parseSize(from: try await metadata),
          let image = try await UIImage(data: data)?.byPreparingThumbnail(ofSize: size)
    else {
        throw ThumbnailFailedError()
    }
    return image
}
```

먼저 image data task 전에 metadata task를 await합니다. 첫 번째로 await된 task가 에러를 던져 완료되면, `fetchOneThumbnail` 함수는 그 에러를 던져 즉시 종료해야 합니다. 하지만 두 번째 다운로드를 수행하는 task는 어떻게 될까요?

**비정상 종료 중에 Swift는 await되지 않은 task를 자동으로 취소됨으로 표시한 다음, 함수를 종료하기 전에 완료될 때까지 await합니다.**

**"Marking a task as canceled does not stop the task. It simply informs the task that its results are no longer needed."**  
*(Task를 취소됨으로 표시해도 task가 중단되지는 않습니다. 단순히 task에 결과가 더 이상 필요하지 않다고 알립니다.)*

실제로 task가 취소되면, 해당 task의 하위 항목인 모든 subtask도 자동으로 취소됩니다. 함수 `fetchOneThumbnail`은 직접 또는 간접적으로 생성한 모든 구조화된 task가 완료되면 에러를 던져 최종적으로 종료됩니다.

**이 보장은 구조화된 동시성의 기본입니다. ARC가 메모리 수명을 자동으로 관리하는 것처럼, task의 수명을 관리하는 데 도움을 줌으로써 실수로 task를 누수시키는 것을 방지합니다.**

## 협력적 취소 (Cooperative Cancellation)

취소가 어떻게 전파되는지 개요를 설명했지만, task가 언제 최종적으로 중단될까요? task가 중요한 트랜잭션 중이거나 열린 네트워크 연결이 있다면, task를 그냥 중단하는 것은 올바르지 않을 것입니다.

**그래서 Swift의 task 취소는 협력적입니다.** 코드는 명시적으로 취소를 확인하고 적절한 방식으로 실행을 종료해야 합니다.

async 함수든 아니든 모든 함수에서 현재 task의 취소 상태를 확인할 수 있습니다. 이는 특히 장기 실행 계산이 포함된 경우 취소를 염두에 두고 API를 구현해야 함을 의미합니다.

### 취소 확인 방법
```swift
// 방법 1: 메서드 호출로 확인 (에러 던짐)
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    for id in ids {
        try Task.checkCancellation()
        thumbnails[id] = try await fetchOneThumbnail(withID: id)
    }
    return thumbnails
}

// 방법 2: Boolean 값으로 확인
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    for id in ids {
        if Task.isCancelled { break }
        thumbnails[id] = try await fetchOneThumbnail(withID: id)
    }
    return thumbnails
}
```

각 루프 반복 시작 시 `checkCancellation`에 대한 호출을 추가할 수 있습니다. 이 호출은 현재 task가 취소된 경우에만 에러를 던집니다.

또는 현재 task의 취소 상태를 Boolean 값으로 얻을 수도 있습니다. 이 버전에서는 부분 결과, 즉 요청된 썸네일의 일부만 포함하는 딕셔너리를 반환합니다.

**"Task cancellation in Swift is cooperative. Your code must check for cancellation explicitly."**  
*(Swift의 task 취소는 협력적입니다. 코드는 명시적으로 취소를 확인해야 합니다.)*

**이렇게 할 때 API가 부분 결과가 반환될 수 있음을 명확하게 명시해야 합니다.** 그렇지 않으면 사용자의 코드가 취소 중에도 완전한 결과를 요구하기 때문에 task 취소가 치명적인 에러를 트리거할 수 있습니다.

## Task Group: 동적 폭의 동시성

지금까지 async-let이 프로그램에 동시성을 추가하는 가벼운 구문을 제공하면서 구조화된 프로그래밍의 본질을 포착하는 것을 봤습니다. 이제 **task group**이라는 다른 종류의 task에 대해 이야기하겠습니다.

**"Async-let is for concurrency with static width."**  
*(Async-let은 정적 폭의 동시성을 위한 것입니다.)*
```swift
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    for id in ids {
        thumbnails[id] = try await fetchOneThumbnail(withID: id)
    }
    return thumbnails
}

func fetchOneThumbnail(withID id: String) async throws -> UIImage {
    // ...
    async let (data, _) = URLSession.shared.data(for: imageReq)
    async let (metadata, _) = URLSession.shared.data(for: metadataReq)
    // ...
}
```

Async-let은 고정된 양의 동시성이 있을 때 잘 작동합니다. 루프의 각 썸네일 ID에 대해 `fetchOneThumbnail`을 호출하여 처리하는데, 이는 정확히 두 개의 child task를 생성합니다.

그러나 이 루프가 모든 썸네일을 동시에 가져오기 위해 task를 시작하게 하려면 어떻게 해야 할까요? 그러면 동시성의 양이 정적으로 알려지지 않습니다. 배열의 ID 수에 따라 달라지기 때문입니다.

**"A task group is for concurrency with dynamic width."**  
*(Task group은 동적 폭의 동시성을 위한 것입니다.)*

### Task Group 사용
```swift
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    try await withThrowingTaskGroup(of: Void.self) { group in
        for id in ids {
            group.async {
                // Error: Mutation of captured var 'thumbnails' in concurrently executing code
                thumbnails[id] = try await fetchOneThumbnail(withID: id)
            }
        }
    }
    return thumbnails
}
```

`withThrowingTaskGroup` 함수를 호출하여 task group을 도입할 수 있습니다. 이 함수는 에러를 던질 수 있는 child task를 생성하기 위한 범위가 지정된 group 객체를 제공합니다.

Group에 추가된 task는 group이 정의된 블록의 범위를 벗어날 수 없습니다. 전체 for-loop를 블록 안에 배치했으므로, 이제 group을 사용하여 동적 개수의 task를 생성할 수 있습니다.

Group에서 child task를 생성하려면 `async` 메서드를 호출합니다. Group에 추가되면 child task는 즉시 임의의 순서로 실행을 시작합니다. Group 객체가 범위를 벗어나면, 그 안의 모든 task의 완료가 암시적으로 await됩니다.

**이 시점에서 우리가 원하는 동시성을 이미 달성했습니다**: `fetchOneThumbnail`에 대한 각 호출마다 하나의 task, 그리고 그 자체가 async-let을 사용하여 두 개의 task를 더 생성합니다. 이것은 구조화된 동시성의 또 다른 좋은 특성입니다. group task 내에서 async-let을 사용하거나 async-let task 내에서 task group을 생성할 수 있으며, 트리의 동시성 수준이 자연스럽게 구성됩니다.

### Data Race 문제와 해결

이제 이 코드를 실행하려고 하면, 컴파일러가 data race 문제를 친절하게 알려줍니다. 문제는 각 child task에서 단일 딕셔너리에 썸네일을 삽입하려고 한다는 것입니다.

**"This is a common mistake when increasing the amount of concurrency in your program. Data races are accidentally created."**  
*(이것은 프로그램의 동시성 양을 늘릴 때 흔히 하는 실수입니다. Data race가 실수로 생성됩니다.)*

이 딕셔너리는 한 번에 하나 이상의 액세스를 처리할 수 없으며, 두 개의 child task가 동시에 썸네일을 삽입하려고 하면 크래시나 데이터 손상이 발생할 수 있습니다.

과거에는 이러한 버그를 직접 조사해야 했지만, **Swift는 이러한 버그가 처음부터 발생하는 것을 방지하기 위해 정적 검사를 제공합니다.**

새 task를 생성할 때마다, task가 수행하는 작업은 **@Sendable 클로저**라는 새로운 클로저 타입 내에 있습니다. @Sendable 클로저의 본문은 lexical context에서 가변 변수를 캡처하는 것이 제한됩니다. task가 시작된 후에 이러한 변수가 수정될 수 있기 때문입니다.

**이는 task에서 캡처하는 값이 공유하기에 안전해야 함을 의미합니다.** 예를 들어, Int 및 String과 같은 값 타입이거나, actor와 같이 여러 스레드에서 액세스하도록 설계된 객체이거나, 자체 동기화를 구현하는 클래스이기 때문입니다.

### Data Race 해결 방법
```swift
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    try await withThrowingTaskGroup(of: (String, UIImage).self) { group in
        for id in ids {
            group.async {
                return (id, try await fetchOneThumbnail(withID: id))
            }
        }
        // Obtain results from the child tasks, sequentially, in order of completion.
        for try await (id, thumbnail) in group {
            thumbnails[id] = thumbnail
        }
    }
    return thumbnails
}
```

예제의 data race를 피하려면, 각 child task가 값을 반환하도록 할 수 있습니다. 이 설계는 parent task에게 결과를 처리하는 단독 책임을 부여합니다.

이 경우 각 child task가 썸네일에 대한 String ID와 UIImage를 포함하는 튜플을 반환하도록 지정했습니다. 그런 다음 각 child task 내부에서 딕셔너리에 직접 쓰는 대신, parent가 처리할 키-값 튜플을 반환하도록 했습니다.

**"The parent task can iterate through the results from each child task using the new for-await loop."**  
*(Parent task는 새로운 for-await 루프를 사용하여 각 child task의 결과를 반복할 수 있습니다.)*

**for-await 루프는 완료 순서대로 child task의 결과를 얻습니다.** 이 루프는 순차적으로 실행되므로, parent task는 각 키-값 쌍을 안전하게 딕셔너리에 추가할 수 있습니다.

## Task Group의 취소 동작

Task group은 구조화된 동시성의 한 형태이지만, group task와 async-let task에 대해 task tree 규칙이 구현되는 방식에는 약간의 차이가 있습니다.

이 group의 결과를 반복하면서, 에러로 완료된 child task를 만난다고 가정해봅시다. 그 에러가 group의 블록 밖으로 던져지기 때문에, group의 모든 task는 암시적으로 취소된 다음 await됩니다. 이것은 async-let과 똑같이 작동합니다.

**차이점은 group이 블록에서 정상적으로 종료될 때 나타납니다. 그러면 취소는 암시적이지 않습니다.** 이 동작은 task group을 사용하여 fork-join 패턴을 표현하기 쉽게 만듭니다. job은 await되기만 하고 취소되지 않기 때문입니다.

Group의 `cancelAll` 메서드를 사용하여 블록을 종료하기 전에 모든 task를 수동으로 취소할 수도 있습니다. task를 취소하는 방법에 관계없이 **취소는 자동으로 트리 아래로 전파됩니다.**

## Unstructured Tasks: 비구조화된 작업

Async-let과 group task는 Swift에서 범위가 지정된 구조화된 task를 제공하는 두 가지 종류의 task입니다. 이제 **unstructured tasks**에 대해 이야기하겠습니다.

구조화된 동시성은 명확한 계층 구조가 있는 task에 동시성을 추가할 때 에러 전파, 취소 및 기타 부기 작업을 단순화합니다. 하지만 프로그램에 task를 추가할 때 항상 계층 구조가 있는 것은 아닙니다.

**"Swift also provides unstructured task APIs, which give you a lot more flexibility at the expense of needing a lot more manual management."**  
*(Swift는 또한 비구조화된 task API를 제공하며, 이는 훨씬 더 많은 수동 관리가 필요한 대가로 훨씬 더 많은 유연성을 제공합니다.)*

Task가 명확한 계층 구조에 맞지 않는 상황이 많이 있습니다:
- 비async 코드에서 async 계산을 수행하기 위해 task를 시작하려는 경우 parent task가 전혀 없을 수 있습니다
- Task에 원하는 수명이 단일 범위나 단일 함수의 범위에 맞지 않을 수 있습니다
- 예를 들어, 객체를 활성 상태로 만드는 메서드 호출에 대한 응답으로 task를 시작하고, 객체를 비활성화하는 다른 메서드 호출에 대한 응답으로 실행을 취소하고 싶을 수 있습니다

이것은 AppKit 및 UIKit에서 delegate 객체를 구현할 때 많이 발생합니다.

### UICollectionView Delegate 예제
```swift
@MainActor
class MyDelegate: UICollectionViewDelegate {
    func collectionView(_ view: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt item: IndexPath) {
        let ids = getThumbnailIDs(for: item)
        Task {
            let thumbnails = await fetchThumbnails(for: ids)
            display(thumbnails, in: cell)
        }
    }
}
```

UI 작업은 메인 스레드에서 수행되어야 하며, Swift actors 세션에서 논의한 바와 같이 Swift는 UI 클래스가 main actor에 속한다고 선언하여 이를 보장합니다.

Collection view가 있고, 아직 collection view data source API를 사용할 수 없다고 가정해봅시다. 대신 방금 작성한 `fetchThumbnails` 함수를 사용하여 collection view의 항목이 표시될 때 네트워크에서 썸네일을 가져오고 싶습니다.

그러나 delegate 메서드는 async가 아니므로 async 함수 호출을 await할 수 없습니다. 이를 위해 task를 시작해야 하지만, 그 task는 실제로 delegate 작업에 대한 응답으로 시작한 작업의 확장입니다.

**이 새 task가 UI 우선 순위로 main actor에서 계속 실행되기를 원합니다.** 단지 task의 수명을 이 단일 delegate 메서드의 범위에 제한하고 싶지 않을 뿐입니다.

이와 같은 상황에서 Swift는 **unstructured task를 구성할 수 있도록** 합니다. 비동기 부분의 코드를 클로저로 이동하고 그 클로저를 전달하여 async task를 구성합니다.

**런타임에 다음과 같은 일이 발생합니다:**
- Task를 생성하는 지점에 도달하면 Swift는 originating scope와 동일한 actor에서 실행되도록 예약합니다 (이 경우 main actor)
- 동시에 제어는 즉시 호출자에게 반환됩니다
- Thumbnail task는 delegate 메서드에서 메인 스레드를 즉시 차단하지 않고, 그렇게 할 수 있는 기회가 있을 때 메인 스레드에서 실행됩니다

**"A directly constructed task still inherits the actor, priority, and other traits of the origin task, just like a group task or an async-let would."**  
*(직접 구성된 task는 여전히 origin task의 actor, 우선 순위 및 기타 특성을 상속받습니다. group task나 async-let처럼요.)*

그러나 **새 task는 범위가 지정되지 않습니다(unscoped).** 수명이 시작된 범위에 제한되지 않습니다. Origin은 async일 필요조차 없습니다. 어디서나 범위가 지정되지 않은 task를 생성할 수 있습니다.

**이 모든 유연성의 대가로, 구조화된 동시성이 자동으로 처리했을 것들을 수동으로 관리해야 합니다.** 취소와 에러는 자동으로 전파되지 않으며, 명시적 조치를 취하지 않는 한 task의 결과가 암시적으로 await되지 않습니다.

### Unstructured Task 취소하기
```swift
@MainActor
class MyDelegate: UICollectionViewDelegate {
    var thumbnailTasks: [IndexPath: Task<Void, Never>] = [:]
    
    func collectionView(_ view: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt item: IndexPath) {
        let ids = getThumbnailIDs(for: item)
        thumbnailTasks[item] = Task {
            defer { thumbnailTasks[item] = nil }
            let thumbnails = await fetchThumbnails(for: ids)
            display(thumbnails, in: cell)
        }
    }
    
    func collectionView(_ view: UICollectionView, didEndDisplay cell: UICollectionViewCell, forItemAt item: IndexPath) {
        thumbnailTasks[item]?.cancel()
    }
}
```

Collection view 항목이 표시될 때 썸네일을 가져오기 위해 task를 시작했으므로, 썸네일이 준비되기 전에 항목이 스크롤되어 화면 밖으로 나가면 해당 task를 취소해야 합니다.

범위가 지정되지 않은 task로 작업하고 있으므로, 취소는 자동이 아닙니다. Task를 구성한 후 얻은 값을 저장합니다. Task를 생성할 때 행 인덱스를 키로 하는 딕셔너리에 이 값을 넣어 나중에 해당 task를 취소하는 데 사용할 수 있습니다.

또한 task가 완료되면 딕셔너리에서 제거하여 이미 완료된 task를 취소하려고 시도하지 않도록 해야 합니다.

**여기서 컴파일러에 의해 data race가 플래그되지 않고 async task 내부와 외부에서 동일한 딕셔너리에 액세스할 수 있음을 주목하세요.** Delegate 클래스가 main actor에 바인딩되어 있고 새 task가 이를 상속하므로, 병렬로 함께 실행되지 않습니다. Data race에 대해 걱정하지 않고 이 task 내부에서 main actor에 바인딩된 클래스의 저장 프로퍼티에 안전하게 액세스할 수 있습니다.

그 동안 delegate가 나중에 동일한 테이블 행이 디스플레이에서 제거되었다는 알림을 받으면, 값에 대해 `cancel` 메서드를 호출하여 task를 취소할 수 있습니다.

## Detached Tasks: 분리된 작업

지금까지 originating context에서 특성을 상속받으면서 범위와 독립적으로 실행되는 unstructured task를 생성하는 방법을 봤습니다. 하지만 때로는 originating context에서 아무것도 상속받고 싶지 않을 수 있습니다.

**"For maximum flexibility, Swift provides detached tasks."**  
*(최대 유연성을 위해 Swift는 detached task를 제공합니다.)*

이름에서 알 수 있듯이 **detached task는 context와 독립적입니다.** 여전히 unstructured task입니다. 수명이 originating scope에 제한되지 않습니다. 그러나 detached task는 originating scope에서 다른 것도 가져오지 않습니다.

**기본적으로 동일한 actor에 제한되지 않으며, 시작된 곳과 동일한 우선 순위로 실행할 필요가 없습니다.** Detached task는 우선 순위와 같은 것에 대해 일반적인 기본값으로 독립적으로 실행되지만, 새 task가 실행되는 방식과 위치를 제어하기 위해 선택적 매개변수로 시작할 수도 있습니다.

### Detached Task 사용 예제
```swift
@MainActor
class MyDelegate: UICollectionViewDelegate {
    var thumbnailTasks: [IndexPath: Task<Void, Never>] = [:]
    
    func collectionView(_ view: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt item: IndexPath) {
        let ids = getThumbnailIDs(for: item)
        thumbnailTasks[item] = Task {
            defer { thumbnailTasks[item] = nil }
            let thumbnails = await fetchThumbnails(for: ids)
            Task.detached(priority: .background) {
                writeToLocalCache(thumbnails)
            }
            display(thumbnails, in: cell)
        }
    }
}
```

서버에서 썸네일을 가져온 후, 나중에 다시 가져오려고 할 때 네트워크를 치지 않도록 로컬 디스크 캐시에 쓰고 싶다고 가정해봅시다.

캐싱은 main actor에서 수행될 필요가 없으며, 모든 썸네일 가져오기를 취소하더라도 가져온 썸네일을 캐시하는 것은 여전히 유용합니다. 따라서 **detached task를 사용하여 캐싱을 시작합니다.**

Task를 분리할 때, 새 task가 실행되는 방식을 설정하는 데 훨씬 더 많은 유연성을 얻습니다. **캐싱은 메인 UI를 방해하지 않는 더 낮은 우선 순위로 수행되어야 하며, 이 새 task를 분리할 때 백그라운드 우선 순위를 지정할 수 있습니다.**

### Detached Task 내에서 Task Group 사용
```swift
@MainActor
class MyDelegate: UICollectionViewDelegate {
    var thumbnailTasks: [IndexPath: Task<Void, Never>] = [:]
    
    func collectionView(_ view: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt item: IndexPath) {
        let ids = getThumbnailIDs(for: item)
        thumbnailTasks[item] = Task {
            defer { thumbnailTasks[item] = nil }
            let thumbnails = await fetchThumbnails(for: ids)
            Task.detached(priority: .background) {
                withTaskGroup(of: Void.self) { g in
                    g.async { writeToLocalCache(thumbnails) }
                    g.async { log(thumbnails) }
                    g.async { ... }
                }
            }
            display(thumbnails, in: cell)
        }
    }
}
```

미래에 썸네일에 대해 수행하고 싶은 여러 백그라운드 task가 있다면 어떻게 해야 할까요? 더 많은 백그라운드 task를 분리할 수도 있지만, **detached task 내부에서 구조화된 동시성을 활용할 수도 있습니다.**

**서로 다른 종류의 task를 결합하여 각각의 장점을 활용할 수 있습니다.** 모든 백그라운드 job에 대해 독립적인 task를 분리하는 대신, task group을 설정하고 각 백그라운드 job을 해당 group에 child task로 생성할 수 있습니다.

**이렇게 하면 여러 가지 이점이 있습니다:**
- 미래에 백그라운드 task를 취소해야 하는 경우, task group을 사용하면 최상위 detached task만 취소하여 모든 child task를 취소할 수 있습니다
- 그 취소는 child task로 자동으로 전파되며, 핸들 배열을 추적할 필요가 없습니다
- 또한 child task는 자동으로 parent의 우선 순위를 상속받습니다
- 이 모든 작업을 백그라운드에 유지하려면 detached task만 백그라운드로 만들면 되며, 이는 자동으로 모든 child task로 전파됩니다
- 백그라운드 우선 순위를 전이적으로 설정하는 것을 잊어버려 실수로 UI 작업을 starve시키는 것에 대해 걱정할 필요가 없습니다

**"We can combine all of the different kinds of tasks together to exploit each of their strengths."**  
*(서로 다른 종류의 task를 모두 결합하여 각각의 장점을 활용할 수 있습니다.)*

---

## :bulb: 핵심 요약

### (1) 개념 요약
Swift의 구조화된 동시성은 async/await를 기반으로 하며, Task 계층 구조를 통해 자동 취소 전파와 수명 관리를 제공합니다. 네 가지 Task 유형이 있습니다:
- **Async-let**: 정적 폭의 동시성 (고정된 수의 child task)
- **Task Group**: 동적 폭의 동시성 (런타임에 결정되는 수의 child task)
- **Unstructured Task**: 범위를 벗어나지만 originating context의 특성을 상속
- **Detached Task**: 완전히 독립적이며 수동 관리 필요

### (2) 핵심 키워드
- **Structured Concurrency (구조화된 동시성)**: 제어 흐름과 task 수명을 구조적으로 관리
- **Task Tree (작업 트리)**: Parent-child 관계로 이루어진 task 계층 구조
- **Cooperative Cancellation (협력적 취소)**: Task가 스스로 취소를 확인하고 종료
- **@Sendable Closure**: Data race를 방지하기 위해 가변 변수 캡처를 제한하는 클로저
- **async-let**: 동시 바인딩을 통한 정적 동시성
- **withThrowingTaskGroup**: 동적 개수의 child task 생성
- **Task.checkCancellation()**: 취소 상태를 확인하고 에러를 던짐
- **for await**: AsyncSequence를 순회하는 루프

### (3) 예시 코드

**Async-let으로 병렬 다운로드:**
```swift
func fetchOneThumbnail(withID id: String) async throws -> UIImage {
    let imageReq = imageRequest(for: id), metadataReq = metadataRequest(for: id)
    // 두 다운로드를 동시에 시작
    async let (data, _) = URLSession.shared.data(for: imageReq)
    async let (metadata, _) = URLSession.shared.data(for: metadataReq)
    // 결과가 필요한 시점에 await
    guard let size = parseSize(from: try await metadata),
          let image = try await UIImage(data: data)?.byPreparingThumbnail(ofSize: size)
    else {
        throw ThumbnailFailedError()
    }
    return image
}
```

**Task Group으로 동적 동시성:**
```swift
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    try await withThrowingTaskGroup(of: (String, UIImage).self) { group in
        // 동적 개수의 task 생성
        for id in ids {
            group.async {
                return (id, try await fetchOneThumbnail(withID: id))
            }
        }
        // 완료 순서대로 결과 처리
        for try await (id, thumbnail) in group {
            thumbnails[id] = thumbnail
        }
    }
    return thumbnails
}
```

**협력적 취소 구현:**
```swift
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    for id in ids {
        // 취소 확인
        try Task.checkCancellation()
        thumbnails[id] = try await fetchOneThumbnail(withID: id)
    }
    return thumbnails
}
```

**Unstructured Task와 수동 취소:**
```swift
@MainActor
class MyDelegate: UICollectionViewDelegate {
    var thumbnailTasks: [IndexPath: Task<Void, Never>] = [:]
    
    func collectionView(_ view: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt item: IndexPath) {
        let ids = getThumbnailIDs(for: item)
        // Unstructured task 생성 및 저장
        thumbnailTasks[item] = Task {
            defer { thumbnailTasks[item] = nil }
            let thumbnails = await fetchThumbnails(for: ids)
            display(thumbnails, in: cell)
        }
    }
    
    func collectionView(_ view: UICollectionView, didEndDisplay cell: UICollectionViewCell, forItemAt item: IndexPath) {
        // 수동으로 취소
        thumbnailTasks[item]?.cancel()
    }
}
```

### (4) 면접 포인트

**Q: Async-let과 Task Group의 차이점은 무엇인가요?**
- **Async-let**: 정적으로 결정된 고정 개수의 child task를 생성할 때 사용 (예: 항상 2개의 API 호출). 변수 바인딩처럼 간단한 구문.
- **Task Group**: 런타임에 결정되는 동적 개수의 child task를 생성할 때 사용 (예: 배열 크기에 따라 달라지는 경우). `withThrowingTaskGroup`으로 생성.

**Q: Swift의 task 취소는 왜 협력적(cooperative)인가요?**
- Task가 중요한 트랜잭션 중이거나 열린 네트워크 연결이 있을 때 강제 중단하면 데이터 손상이나 리소스 누수가 발생할 수 있습니다. 따라서 취소는 task에게 결과가 더 이상 필요하지 않다고 알리기만 하며, task는 `Task.checkCancellation()` 또는 `Task.isCancelled`를 통해 스스로 확인하고 적절하게 종료해야 합니다.

**Q: Task Tree에서 parent task와 child task의 관계는 무엇인가요?**
- Parent task는 모든 child task가 완료될 때까지 완료될 수 없습니다. Parent task가 취소되면 모든 child task도 자동으로 취소됩니다. 이는 ARC가 메모리 수명을 관리하듯이 task 수명을 자동으로 관리하여 task 누수를 방지합니다.

**Q: @Sendable 클로저는 무엇이며 왜 필요한가요?**
- 새 task를 생성할 때 사용되는 클로저 타입으로, lexical context에서 가변 변수 캡처를 제한합니다. 이는 여러 task가 동시에 같은 가변 상태에 접근하는 data race를 컴파일 타임에 방지합니다. 캡처된 값은 값 타입이거나 actor와 같이 thread-safe한 타입이어야 합니다.

**Q: Unstructured Task와 Detached Task의 차이점은 무엇인가요?**
- **Unstructured Task (`Task {}`)**: 범위가 지정되지 않지만 originating context의 actor, 우선 순위, task-local 값을 상속받습니다. 수동 취소 관리 필요.
- **Detached Task (`Task.detached {}`)**: 완전히 독립적이며 originating context에서 아무것도 상속받지 않습니다. 우선 순위 등을 매개변수로 직접 지정 가능. 최대 유연성이지만 모든 것을 수동 관리해야 합니다.

**Q: Task Group에서 data race를 어떻게 방지하나요?**
- Child task에서 공유 가변 상태(예: 딕셔너리)에 직접 접근하면 컴파일러가 data race 에러를 발생시킵니다. 대신 각 child task가 값을 반환하도록 하고, parent task가 `for await` 루프로 순차적으로 결과를 처리하여 단일 접근 지점을 보장합니다.

**Q: 구조화된 동시성의 주요 이점은 무엇인가요?**
1. **자동 수명 관리**: Task 누수 방지 (ARC와 유사)
2. **자동 취소 전파**: Parent 취소 시 모든 child 자동 취소
3. **컴파일 타임 안전성**: Data race를 컴파일러가 감지
4. **구성 가능성**: Async-let, Task Group, Detached Task를 자유롭게 조합 가능
5. **명확한 제어 흐름**: 위에서 아래로 읽을 수 있는 구조적 코드

---

## ⭐ 새로 알게 된 정보

### 1. 협력적 취소(Cooperative Cancellation)와 부분 결과 처리

**"Task cancellation in Swift is cooperative. Your code must check for cancellation explicitly."** → Task 취소는 자동으로 멈추지 않고, 코드가 직접 확인해야 합니다.
```swift
// ❌ 부분 결과 가능성을 알리지 않은 위험한 API
func fetchThumbnails(for ids: [String]) async -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    for id in ids {
        if Task.isCancelled { break }  // 여기서 조기 종료
        thumbnails[id] = try await fetchOneThumbnail(withID: id)
    }
    return thumbnails  // 일부만 채워진 딕셔너리 반환
}

// 사용하는 쪽에서 크래시 발생 가능
let result = await fetchThumbnails(for: ["1", "2", "3", "4", "5"])
let image5 = result["5"]!  // 💥 nil인데 강제 언래핑 - 크래시!

// ✅ 방법 1: 에러를 던져서 완전한 결과 보장
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    for id in ids {
        try Task.checkCancellation()  // 취소되면 CancellationError 던짐
        thumbnails[id] = try await fetchOneThumbnail(withID: id)
    }
    return thumbnails  // 여기 도달 = 모든 썸네일 완성
}

// 사용: 완전한 결과만 받거나 에러 처리
do {
    let result = try await fetchThumbnails(for: ids)
    let image5 = result["5"]!  // ✅ 안전 - 모든 데이터 보장
} catch {
    print("취소되거나 실패함")
}

// ✅ 방법 2: API 문서에 부분 결과 가능성 명시
/// 썸네일을 순차적으로 가져옵니다.
/// - Warning: Task가 취소되면 부분 결과를 반환할 수 있습니다.
///            모든 ID가 딕셔너리에 있다고 가정하지 마세요.
func fetchThumbnails(for ids: [String]) async -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    for id in ids {
        if Task.isCancelled { break }
        thumbnails[id] = try await fetchOneThumbnail(withID: id)
    }
    return thumbnails
}

// 안전한 사용
let result = await fetchThumbnails(for: ids)
if let image5 = result["5"] {  // ✅ 옵셔널 바인딩
    display(image5)
}
```

**핵심 포인트:**
- `Task.checkCancellation()`: 취소 시 에러를 던짐 → 완전한 결과 보장
- `Task.isCancelled`: Boolean 체크 → 부분 결과 가능 → **반드시 문서화**
- 사용자가 부분 결과를 예상하지 못하면 크래시 위험

---

### 2. @Sendable 클로저 - Data Race 컴파일 타임 방지

**"The body of a @Sendable closure is restricted from capturing mutable variables in its lexical context."** → Task 내부에서 외부 가변 변수를 캡처할 수 없어 data race를 미리 방지합니다.
```swift
// ❌ Data race가 발생하는 위험한 코드
func dangerousConcurrency() async {
    var counter = 0  // 가변 변수
    
    Task {
        counter += 1  // 💥 컴파일 에러! @Sendable 클로저는 var 캡처 불가
    }
    
    Task {
        counter += 1  // 동시에 접근 시도
    }
    
    counter += 1  // 메인 코드에서도 접근
    // 세 곳에서 동시 접근 → 예측 불가능한 결과
}

// ✅ 안전한 방법 1: 불변 복사본 캡처
func safeConcurrency() async {
    var counter = 0
    let snapshot = counter  // 불변 복사본
    
    Task {
        print(snapshot)  // ✅ 읽기 전용 - 안전
    }
    
    counter += 1  // 원본은 메인 코드에서만 수정
}

// ✅ 안전한 방법 2: Actor 사용 (thread-safe)
actor Counter {
    private var value = 0
    
    func increment() {
        value += 1
    }
}

func actorConcurrency() async {
    let counter = Counter()
    
    Task {
        await counter.increment()  // ✅ Actor가 동기화 보장
    }
    
    Task {
        await counter.increment()  // ✅ 안전
    }
}

// Lexical context 예시
func example() async {
    let outerValue = 10      // ← Lexical context의 변수
    var mutableValue = 20    // ← 이것도
    
    Task {
        // 이 클로저 내부에서 outerValue를 "캡처"한다고 표현
        print(outerValue)      // ✅ let은 캡처 가능
        // print(mutableValue)  // ❌ var은 캡처 불가
    }
}
```

**핵심 포인트:**
- **Lexical context**: 클로저 바깥 스코프 (외부 변수들이 있는 곳)
- **@Sendable 제약**: 외부 `var` 캡처 금지 → data race 컴파일 에러
- **안전한 값**: 불변 값(`let`), 값 타입 복사본, Actor, thread-safe 클래스

---

### 3. Task Group에서 Data Race 방지 - 값 반환 패턴

**"To avoid the data race in our example, you can have each child task return a value. This design gives the parent task the sole responsibility of processing the results."** → Child task는 값만 반환하고, Parent task가 순차적으로 수집하여 data race를 방지합니다.
```swift
// ❌ 여러 Task가 동시에 딕셔너리 수정 - Data Race!
func unsafeFetch(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]  // 공유 가변 상태
    
    try await withThrowingTaskGroup(of: Void.self) { group in
        for id in ids {
            group.async {
                let image = try await fetchOneThumbnail(withID: id)
                // 💥 컴파일 에러! 여러 Task가 동시에 딕셔너리 수정
                thumbnails[id] = image
            }
        }
    }
    return thumbnails
}

// ✅ 안전한 패턴: 값 반환 + 순차 수집
func safeFetch(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    
    // 반환 타입을 (String, UIImage) 튜플로 지정
    try await withThrowingTaskGroup(of: (String, UIImage).self) { group in
        
        // 1단계: Child tasks - 값만 반환 (공유 상태 수정 안 함)
        for id in ids {
            group.async {
                let image = try await fetchOneThumbnail(withID: id)
                return (id, image)  // ✅ 값만 반환
            }
        }
        
        // 2단계: Parent task - 완료 순서대로 순차 수집
        for try await (id, image) in group {
            thumbnails[id] = image  // ✅ 한 번에 하나씩만 접근
        }
    }
    return thumbnails
}

// 실행 흐름 시각화
/*
[Child Tasks - 병렬 실행]
Task 1: fetchOneThumbnail("A") → ("A", imageA) 반환
Task 2: fetchOneThumbnail("B") → ("B", imageB) 반환
Task 3: fetchOneThumbnail("C") → ("C", imageC) 반환
     ↓ 독립적으로 작업, 공유 상태 접근 안 함

[Parent Task - 순차 처리]
for await (id, image) in group:
    완료된 순서대로 하나씩:
    1. thumbnails["A"] = imageA  ✅ 단독 접근
    2. thumbnails["B"] = imageB  ✅ 단독 접근
    3. thumbnails["C"] = imageC  ✅ 단독 접근
*/
```

**핵심 포인트:**
- **문제**: 여러 Task가 동시에 같은 딕셔너리 수정 → 크래시 또는 데이터 손상
- **해결**: Child는 값만 반환, Parent가 `for await`로 순차 수집
- **장점**: 컴파일러가 data race 감지, 안전성 보장

---

### 4. Unstructured Task의 Actor 상속

**"A directly constructed task still inherits the actor, if any, of its launched context."** → Unstructured Task는 생성된 위치의 Actor를 자동으로 상속받습니다.
```swift
// Main Actor를 상속받는 Unstructured Task
@MainActor
class MyDelegate: UICollectionViewDelegate {
    
    func collectionView(_ view: UICollectionView, 
                       willDisplay cell: UICollectionViewCell, 
                       forItemAt item: IndexPath) {
        // 이 메서드는 MainActor에 속함 (메인 스레드)
        
        let ids = getThumbnailIDs(for: item)
        
        // Unstructured Task 생성
        Task {
            // ✅ 이 Task도 자동으로 MainActor 상속
            // = 메인 스레드에서 실행됨
            
            let thumbnails = await fetchThumbnails(for: ids)
            // await 후에도 여전히 메인 스레드
            
            display(thumbnails, in: cell)  // ✅ UI 업데이트 안전
        }
        
        // 메서드는 즉시 반환 (Task는 백그라운드에서 계속 실행)
        print("Task 시작됨!")
    }
}

// 실행 흐름
/*
시간 순서:

[메인 스레드]
1. willDisplay 메서드 호출
2. Task { } 생성 → "나중에 실행"으로 예약 (MainActor 속성 기록)
3. print("Task 시작됨!") 즉시 실행
4. willDisplay 메서드 종료
5. 메인 스레드가 다른 일 처리 (예: 스크롤)

[조금 후 - 메인 스레드]
6. Task 내부 코드 실행 차례
7. fetchThumbnails 시작 → await에서 일시 중단

[백그라운드 스레드]
8. 네트워크 다운로드 진행 (메인 스레드 블록 안 됨)

[다시 메인 스레드]
9. 다운로드 완료, Task 재개
10. display() 실행 (MainActor 덕분에 자동으로 메인 스레드)
11. Task 종료
*/

// ❌ Detached Task는 상속 안 함
@MainActor
class MyViewController: UIViewController {
    func saveData() {
        Task.detached {
            // 이건 MainActor 상속 안 함 (백그라운드 스레드)
            let data = await processData()
            
            // updateUI()  // 💥 크래시! 메인 스레드가 아님
            
            // 명시적으로 MainActor 지정 필요
            await MainActor.run {
                updateUI()  // ✅ 안전
            }
        }
    }
}
```

**핵심 포인트:**
- `Task {}`: 생성 위치의 Actor 상속 (MainActor, 우선순위, task-local 값)
- `Task.detached {}`: 아무것도 상속 안 함, 완전히 독립적
- MainActor 상속 → UI 업데이트 안전

---

### 5. Unstructured Task 수동 취소 관리

**"Since we're working with an unscoped task, that cancellation isn't automatic."** → Unstructured Task는 범위가 없어서 취소를 수동으로 관리해야 합니다.
```swift
@MainActor
class MyDelegate: UICollectionViewDelegate {
    // Task 참조를 저장할 딕셔너리
    var thumbnailTasks: [IndexPath: Task<Void, Never>] = [:]
    
    // 셀이 화면에 표시될 때
    func collectionView(_ view: UICollectionView, 
                       willDisplay cell: UICollectionViewCell, 
                       forItemAt item: IndexPath) {
        
        let ids = getThumbnailIDs(for: item)
        
        // Task 생성하고 반환값을 저장
        thumbnailTasks[item] = Task {
            // defer: Task가 어떻게 끝나든 항상 실행
            defer { thumbnailTasks[item] = nil }
            
            let thumbnails = await fetchThumbnails(for: ids)
            display(thumbnails, in: cell)
        }
    }
    
    // 셀이 화면에서 사라질 때
    func collectionView(_ view: UICollectionView, 
                       didEndDisplay cell: UICollectionViewCell, 
                       forItemAt item: IndexPath) {
        
        // 저장된 Task를 찾아서 취소
        thumbnailTasks[item]?.cancel()
        // 취소 신호만 보냄 - Task는 checkCancellation()에서 확인
    }
}

// 실행 시나리오 1: 정상 완료
/*
1. Row 0 표시 → Task 0 생성 및 저장
2. Task 0가 3초 후 완료
3. defer 블록 실행: thumbnailTasks[0] = nil
4. 딕셔너리에서 자동 제거
*/

// 실행 시나리오 2: 취소
/*
1. Row 0 표시 → Task 0 생성 및 저장
2. 1초 후 Row 0이 화면에서 사라짐
3. didEndDisplay 호출
4. thumbnailTasks[0]?.cancel() 실행
5. Task 0 내부에서:
   try Task.checkCancellation() → CancellationError 던짐
6. defer 블록 실행: thumbnailTasks[0] = nil
7. Task 0 종료
*/

// defer가 필요한 이유
Task {
    // defer 없이 명시적으로 정리하면?
    let thumbnails = await fetchThumbnails(for: ids)
    thumbnailTasks[item] = nil  // 여기서 제거
    display(thumbnails, in: cell)
}

// 문제: fetchThumbnails에서 에러 발생 시
// thumbnailTasks[item] = nil이 실행 안 됨
// → 딕셔너리에 완료된 Task가 계속 남음 (메모리 누수)

// defer 사용하면:
Task {
    defer { 
        // 에러든, 취소든, 정상 완료든 무조건 실행!
        thumbnailTasks[item] = nil 
    }
    let thumbnails = await fetchThumbnails(for: ids)
    display(thumbnails, in: cell)
}
```

**핵심 포인트:**
- Unstructured Task는 범위가 없어 자동 취소 안 됨
- Task 참조를 변수에 저장해야 나중에 `.cancel()` 가능
- `defer`로 정리 보장 (에러/취소/완료 모든 경우)
- MainActor 바인딩 덕분에 딕셔너리 접근이 안전 (data race 없음)

---

### 6. Task Tree와 자동 수명 관리

**"This guarantee is fundamental to structured concurrency. It prevents you from accidentally leaking tasks by helping you manage their lifetimes, much like how ARC automatically manages the lifetime of memory."** → Task Tree는 ARC처럼 자동으로 task 수명을 관리합니다.
```swift
// Task Tree의 규칙
func fetchOneThumbnail(withID id: String) async throws -> UIImage {
    let imageReq = imageRequest(for: id)
    let metadataReq = metadataRequest(for: id)
    
    // 두 개의 child task 생성
    async let (data, _) = URLSession.shared.data(for: imageReq)
    async let (metadata, _) = URLSession.shared.data(for: metadataReq)
    
    // metadata task가 에러를 던지면?
    guard let size = parseSize(from: try await metadata) else {
        throw ThumbnailFailedError()
    }
    
    // 함수가 에러로 조기 종료되어도:
    // 1. data task는 자동으로 취소됨
    // 2. data task가 완료될 때까지 자동으로 await됨
    // 3. 그 후에야 함수가 최종 종료됨
    
    guard let image = try await UIImage(data: data)?.byPreparingThumbnail(ofSize: size) else {
        throw ThumbnailFailedError()
    }
    return image
}

// Task Tree 구조
/*
Parent Task (fetchOneThumbnail)
    ├─ Child Task 1 (image download)
    └─ Child Task 2 (metadata download)

규칙:
- Parent는 모든 Child가 완료되어야 종료 가능
- Parent 취소 시 모든 Child 자동 취소
- 에러 발생 시 await 안 된 Child도 자동 취소 후 완료 대기
*/

// 취소 전파 예시
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    
    try await withThrowingTaskGroup(of: (String, UIImage).self) { group in
        // 10개의 child task 생성
        for id in ids {
            group.async {
                return (id, try await fetchOneThumbnail(withID: id))
            }
        }
        
        // 첫 번째 에러 발생 시:
        for try await (id, thumbnail) in group {
            thumbnails[id] = thumbnail
            // 여기서 에러 던지면?
            // 1. 나머지 9개 task 자동 취소
            // 2. 모두 완료될 때까지 await
            // 3. 그 후 에러 전파
        }
    }
    return thumbnails
}
```

**핵심 포인트:**
- Parent task는 모든 child task 완료 시에만 종료 가능
- 취소는 트리 아래로 자동 전파
- 비정상 종료 시에도 child task 정리 보장 (누수 방지)
- ARC와 유사한 자동 수명 관리

---

### 7. Task Group의 취소 동작 차이

**"The difference comes when your group goes out of scope through a normal exit from the block. Then, cancellation is not implicit."** → Task Group은 정상 종료 시 자동 취소하지 않습니다.
```swift
// Async-let의 취소 동작
func withAsyncLet() async throws {
    async let result1 = download1()
    async let result2 = download2()
    
    // 정상 종료든 에러 종료든:
    // - 모든 task 자동 취소
    // - 완료 대기 후 종료
    
    return try await (result1, result2)
}

// Task Group의 취소 동작
func withTaskGroup() async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    
    try await withThrowingTaskGroup(of: (String, UIImage).self) { group in
        for id in ids {
            group.async {
                return (id, try await fetchOneThumbnail(withID: id))
            }
        }
        
        // Case 1: 정상 종료
        for try await (id, thumbnail) in group {
            thumbnails[id] = thumbnail
        }
        // 모든 task가 완료될 때까지 await만 함
        // 취소는 안 함 (fork-join 패턴)
        
    }  // ← 블록 종료: 취소 없이 완료 대기만
    
    return thumbnails
}

// Case 2: 에러로 조기 종료
func withTaskGroupError() async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    
    try await withThrowingTaskGroup(of: (String, UIImage).self) { group in
        for id in ids {
            group.async {
                return (id, try await fetchOneThumbnail(withID: id))
            }
        }
        
        for try await (id, thumbnail) in group {
            if thumbnail.size.width > 1000 {
                throw TooLargeError()  // 에러 발생!
                // → 나머지 모든 task 자동 취소
                // → 완료 대기 후 에러 전파
            }
            thumbnails[id] = thumbnail
        }
    }
    
    return thumbnails
}

// 수동 취소
func manualCancellation() async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]
    
    try await withThrowingTaskGroup(of: (String, UIImage).self) { group in
        for id in ids {
            group.async {
                return (id, try await fetchOneThumbnail(withID: id))
            }
        }
        
        // 처음 5개만 필요한 경우
        var count = 0
        for try await (id, thumbnail) in group {
            thumbnails[id] = thumbnail
            count += 1
            
            if count >= 5 {
                group.cancelAll()  // 수동 취소
                break
            }
        }
    }
    
    return thumbnails
}
```

**핵심 포인트:**
- **정상 종료**: Task Group은 자동 취소 안 함 (완료 대기만)
- **에러 종료**: 자동 취소 + 완료 대기 (async-let과 동일)
- **수동 취소**: `group.cancelAll()` 사용 가능
- Fork-join 패턴 지원 (작업 완료 대기)

---

## 📌 한 줄 요약

| 개념 | 핵심 |
|------|------|
| **협력적 취소** | `checkCancellation()` = 완전한 결과 보장, `isCancelled` = 부분 결과 (문서화 필수) |
| **@Sendable** | Task 내부에서 외부 `var` 캡처 금지 → data race 컴파일 타임 방지 |
| **값 반환 패턴** | Child는 값만 반환, Parent가 `for await`로 순차 수집 → 동시 접근 방지 |
| **Actor 상속** | `Task {}`는 생성 위치의 Actor 상속, `Task.detached {}`는 독립적 |
| **수동 취소** | Unstructured Task는 변수에 저장 → `.cancel()` 호출, `defer`로 정리 보장 |
| **Task Tree** | Parent는 모든 Child 완료 후 종료, 취소는 트리 아래로 자동 전파 (ARC와 유사) |
| **Group 취소** | 정상 종료 시 자동 취소 안 함, 에러 시에만 자동 취소 (fork-join 패턴) |