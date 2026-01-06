# Beyond the Basics of Structured Concurrency (WWDC 2023)

## 개요

이 세션에서는 구조화된 동시성(Structured Concurrency)의 기본을 넘어, 구조화된 태스크가 어떻게 유용한 동작들을 단순화하는지 탐구합니다.

> **"Structured concurrency enables you to reason about concurrent code using well-defined points where execution branches off and runs concurrently, and where results from that execution rejoin."**  
> 구조화된 동시성은 실행이 분기되어 동시에 실행되는 지점과 그 실행의 결과가 다시 합쳐지는 지점을 명확하게 정의하여, 동시성 코드를 추론할 수 있게 해줍니다.

구조화된 동시성을 처음 접하거나 복습하고 싶다면 WWDC 2021의 "Explore structured concurrency in Swift"와 "Swift concurrency: Behind the scenes" 세션을 참고하세요.

---

## 태스크 계층 구조 (Task Hierarchy)

### 구조화된 태스크 vs 비구조화된 태스크

동시 실행은 `async let`, 태스크 그룹(task group), 또는 `Task`나 `Task.detached`를 생성할 때 트리거됩니다. 결과는 `await`로 표시된 일시 중단 지점에서 현재 실행과 다시 합류합니다.

> **"Not all tasks are structured. Structured tasks are created using 'async let' and task groups, while unstructured tasks are created using Task and Task.detached."**  
> 모든 태스크가 구조화된 것은 아닙니다. 구조화된 태스크는 `async let`과 태스크 그룹을 사용하여 생성되고, 비구조화된 태스크는 `Task`와 `Task.detached`를 사용하여 생성됩니다.

구조화된 태스크는 선언된 스코프의 끝까지 살아있으며(지역 변수처럼), 스코프를 벗어나면 자동으로 취소됩니다. 이로 인해 태스크의 수명이 명확해집니다.

> **"Whenever possible, prefer structured Tasks. The benefits of structured concurrency discussed later do not always apply to unstructured tasks."**  
> 가능하면 구조화된 태스크를 선호하세요. 나중에 논의할 구조화된 동시성의 이점은 비구조화된 태스크에는 항상 적용되지 않습니다.

---

## 수프 만들기 예제

주방에서 여러 셰프가 수프를 준비하는 예를 들어보겠습니다. 수프 준비는 여러 단계로 구성됩니다: 재료 자르기, 닭고기 재우기, 육수 끓이기, 그리고 마지막으로 수프 요리. 일부 작업은 병렬로 수행할 수 있고, 다른 작업은 특정 순서로 해야 합니다.

### 비구조화된 동시성 (권장하지 않음)

```swift
func makeSoup(order: Order) async throws -> Soup {
    let boilingPot = Task { try await stove.boilBroth() }
    let choppedIngredients = Task { try await chopIngredients(order.ingredients) }
    let meat = Task { await marinate(meat: .chicken) }
    let soup = await Soup(meat: meat.value, ingredients: choppedIngredients.value)
    return await stove.cook(pot: boilingPot.value, soup: soup, duration: .minutes(10))
}
```

함수에 동시성을 추가하기 위해 비구조화된 `Task`를 생성하고 필요할 때 값을 await할 수 있습니다. 이것은 어떤 태스크가 동시에 실행될 수 있고 어떤 것이 안 되는지를 표현하지만, **Swift에서 동시성을 사용하는 권장 방법이 아닙니다**.

### 구조화된 동시성 (권장)

```swift
func makeSoup(order: Order) async throws -> Soup {
    async let pot = stove.boilBroth()
    async let choppedIngredients = chopIngredients(order.ingredients)
    async let meat = marinate(meat: .chicken)
    let soup = try await Soup(meat: meat, ingredients: choppedIngredients)
    return try await stove.cook(pot: pot, soup: soup, duration: .minutes(10))
}
```

알려진 수의 자식 태스크를 생성해야 하므로 편리한 `async let` 구문을 사용할 수 있습니다. 이 태스크들은 부모 태스크와 구조화된 관계를 형성합니다.

### 태스크 그룹을 사용한 구조화된 동시성

`makeSoup`은 여러 비동기 함수를 호출합니다. 그 중 하나인 `chopIngredients`는 재료 목록을 받아 태스크 그룹을 사용하여 모든 재료를 동시에 자릅니다:

```swift
func chopIngredients(_ ingredients: [any Ingredient]) async -> [any ChoppedIngredient] {
    return await withTaskGroup(of: (ChoppedIngredient?).self,
                               returning: [any ChoppedIngredient].self) { group in
         // 재료를 동시에 자르기
         for ingredient in ingredients {
             group.addTask { await chop(ingredient) }
         }
         // 잘린 야채 수집
         var choppedIngredients: [any ChoppedIngredient] = []
         for await choppedIngredient in group {
             if choppedIngredient != nil {
                choppedIngredients.append(choppedIngredient!)
             }
         }
         return choppedIngredients
    }
}
```

### 태스크 트리

`makeSoup`은 재료 자르기, 닭고기 재우기, 육수 끓이기를 위한 세 개의 자식 태스크를 가집니다. `chopIngredients`는 태스크 그룹을 사용하여 각 재료에 대한 자식 태스크를 생성합니다. 재료가 세 개라면 세 개의 자식을 생성합니다.

이 부모-자식 계층 구조는 **태스크 트리(task tree)**를 형성합니다.

---

## 태스크 취소 (Task Cancellation)

> **"Task cancellation is used to signal that the app no longer needs the result of a task and the task should stop and either return a partial result or throw an error."**  
> 태스크 취소는 앱이 더 이상 태스크의 결과를 필요로 하지 않으며 태스크가 중지되어 부분 결과를 반환하거나 에러를 던져야 함을 신호합니다.

수프 예제에서 고객이 떠났거나, 다른 것을 주문하기로 했거나, 영업 종료 시간이 되면 수프 만들기를 중지하고 싶을 수 있습니다.

### 취소의 원인

- **구조화된 태스크**: 스코프를 벗어나면 암묵적으로 취소됨. 태스크 그룹에서 `cancelAll`을 호출하여 모든 활성 자식과 미래의 자식 태스크를 취소할 수도 있음
- **비구조화된 태스크**: `cancel` 함수로 명시적으로 취소됨

> **"Cancelling the parent task results in the cancellation of all child tasks. Cancellation is cooperative, so child tasks aren't immediately stopped."**  
> 부모 태스크를 취소하면 모든 자식 태스크가 취소됩니다. 취소는 협력적이므로 자식 태스크가 즉시 중지되지 않습니다.

취소는 단순히 해당 태스크의 `isCancelled` 플래그를 설정할 뿐입니다. 실제로 취소에 대해 행동하는 것은 여러분의 코드에서 수행됩니다.

### 취소 확인하기

```swift
func makeSoup(order: Order) async throws -> Soup {
    async let pot = stove.boilBroth()

    guard !Task.isCancelled else {
        throw SoupCancellationError()
    }

    async let choppedIngredients = chopIngredients(order.ingredients)
    async let meat = marinate(meat: .chicken)
    let soup = try await Soup(meat: meat, ingredients: choppedIngredients)
    return try await stove.cook(pot: pot, soup: soup, duration: .minutes(10))
}
```

> **"Cancellation is a race."**  
> 취소는 경쟁(race)입니다.

- 태스크가 확인 전에 취소되면 `makeSoup`은 `SoupCancellationError`를 던집니다
- 태스크가 guard 실행 후에 취소되면 프로그램은 수프 준비를 계속합니다

### Task.checkCancellation()

부분 결과를 반환하는 대신 취소 에러를 던지려면 `Task.checkCancellation()`을 호출할 수 있습니다. 이 메서드는 태스크가 취소되었다면 `CancellationError`를 던집니다:

```swift
func chopIngredients(_ ingredients: [any Ingredient]) async throws -> [any ChoppedIngredient] {
    return try await withThrowingTaskGroup(of: (ChoppedIngredient?).self,
                                   returning: [any ChoppedIngredient].self) { group in
        try Task.checkCancellation()
        
        // 재료를 동시에 자르기
        for ingredient in ingredients {
            group.addTask { await chop(ingredient) }
        }

        // 잘린 야채 수집
        var choppedIngredients: [any ChoppedIngredient] = []
        for try await choppedIngredient in group {
            if let choppedIngredient {
                choppedIngredients.append(choppedIngredient)
            }
        }
        return choppedIngredients
    }
}
```

> **"It's important to check the task cancellation status before starting any expensive work to verify that the result is still necessary."**  
> 비용이 많이 드는 작업을 시작하기 전에 태스크 취소 상태를 확인하여 결과가 여전히 필요한지 검증하는 것이 중요합니다.

취소 확인은 동기적이므로, 취소에 반응해야 하는 모든 함수(비동기든 동기든)는 계속하기 전에 태스크 취소 상태를 확인해야 합니다.

---

## AsyncSequence와 취소

`isCancelled`나 `checkCancellation`으로 취소를 폴링하는 것은 태스크가 실행 중일 때 유용하지만, AsyncSequence를 구현할 때처럼 태스크가 일시 중단되어 코드가 실행되지 않는 동안 취소에 응답해야 할 때가 있습니다. 이때 `withTaskCancellationHandler`가 유용합니다.

### 교대 근무 함수

셰프는 교대 근무가 끝날 때까지(태스크 취소로 신호됨) 주문이 들어오는 대로 수프를 만들어야 합니다:

```swift
actor Cook {
    func handleShift<Orders>(orders: Orders) async throws
       where Orders: AsyncSequence,
             Orders.Element == Order {

        for try await order in orders {
            let soup = try await makeSoup(order)
            // ...
        }
    }
}
```

한 취소 시나리오에서는 비동기 for 루프가 취소되기 전에 새 주문을 받습니다. `makeSoup` 함수가 앞서 정의한 대로 취소를 처리하고 에러를 던집니다.

또 다른 시나리오에서는 태스크가 일시 중단되어 다음 주문을 기다리는 동안 취소가 발생할 수 있습니다. 이 경우가 더 흥미로운데, 태스크가 실행 중이 아니므로 취소 이벤트를 명시적으로 폴링할 수 없습니다.

대신, 취소 핸들러를 사용하여 취소 이벤트를 감지하고 비동기 for 루프를 빠져나와야 합니다.

### withTaskCancellationHandler 사용

```swift
public func next() async -> Order? {
    return await withTaskCancellationHandler {
        let result = await kitchen.generateOrder()
        guard state.isRunning else {
            return nil
        }
        return result
    } onCancel: {
        state.cancel()
    }
}
```

주문은 AsyncSequence에서 생성됩니다. AsyncSequence는 비동기 `next` 함수를 정의하는 AsyncIterator에 의해 구동됩니다. 동기 이터레이터와 마찬가지로 `next` 함수는 시퀀스의 다음 요소를 반환하거나, 시퀀스의 끝임을 나타내기 위해 nil을 반환합니다.

많은 AsyncSequence는 상태 머신으로 구현되며, 이를 사용하여 실행 중인 시퀀스를 중지합니다. 예제에서 `isRunning`이 true이면 시퀀스는 주문을 계속 발행해야 합니다. 태스크가 취소되면 시퀀스가 완료되었음을 나타내고 종료해야 합니다. 시퀀스 상태 머신의 `cancel` 함수를 동기적으로 호출하여 이를 수행합니다.

### 상태 머신 보호하기

> **"Note that because the cancellation handler runs immediately, the state machine is shared mutable state between the cancellation handler and main body, which can run concurrently. We'll need to protect our state machine."**  
> 취소 핸들러가 즉시 실행되기 때문에 상태 머신은 취소 핸들러와 본문 사이에서 공유되는 가변 상태이며, 이들은 동시에 실행될 수 있습니다. 상태 머신을 보호해야 합니다.

Actor는 캡슐화된 상태를 보호하는 데 훌륭하지만, 상태 머신의 개별 속성을 수정하고 읽고 싶으므로 actor는 적합한 도구가 아닙니다. 또한 actor에서 작업이 실행되는 순서를 보장할 수 없으므로 취소가 먼저 실행되도록 보장할 수 없습니다.

```swift
private final class OrderState: Sendable {
    let protectedIsRunning = ManagedAtomic<Bool>(true)
    var isRunning: Bool {
        get { protectedIsRunning.load(ordering: .acquiring) }
        set { protectedIsRunning.store(newValue, ordering: .relaxed) }
    }
    func cancel() { isRunning = false }
}
```

Swift Atomics 패키지의 atomics를 사용하기로 했지만, dispatch queue나 locks도 사용할 수 있습니다. 이러한 메커니즘을 통해 공유 상태를 동기화하여 경쟁 조건을 피하면서, 취소 핸들러에서 비구조화된 태스크를 도입하지 않고 실행 중인 상태 머신을 취소할 수 있습니다.

> **"The task tree automatically propagates task cancellation information. Instead of having to worry about a cancellation token and synchronization, we let the Swift runtime handle it for us safely."**  
> 태스크 트리는 자동으로 태스크 취소 정보를 전파합니다. 취소 토큰과 동기화에 대해 걱정하는 대신 Swift 런타임이 안전하게 처리하도록 합니다.

기억하세요, **취소는 태스크의 실행을 멈추지 않습니다**. 단지 태스크가 취소되었으며 가능한 빨리 실행을 멈춰야 함을 신호할 뿐입니다. 취소를 확인하는 것은 여러분의 코드에 달려 있습니다.

---

## 우선순위 전파 (Priority Propagation)

### 우선순위란 무엇인가?

> **"Priority is your way to communicate to the system how urgent a given task is."**  
> 우선순위는 주어진 태스크가 얼마나 긴급한지 시스템에 전달하는 방법입니다.

버튼 누름에 응답하는 것과 같은 특정 태스크는 즉시 실행되어야 합니다. 그렇지 않으면 앱이 멈춘 것처럼 보입니다. 한편, 서버에서 콘텐츠를 미리 가져오는 것과 같은 다른 태스크는 아무도 눈치채지 못하게 백그라운드에서 실행될 수 있습니다.

### 우선순위 역전이란?

> **"A priority inversion happens when a high-priority task is waiting on the result of a lower-priority task."**  
> 우선순위 역전은 높은 우선순위 태스크가 낮은 우선순위 태스크의 결과를 기다릴 때 발생합니다.

기본적으로 자식 태스크는 부모로부터 우선순위를 상속받습니다. `makeSoup`이 중간 우선순위의 태스크에서 실행된다고 가정하면, 모든 자식 태스크도 중간 우선순위로 실행됩니다.

VIP 손님이 수프를 찾아 레스토랑에 온다고 가정해 봅시다. 좋은 리뷰를 받기 위해 그들의 수프에 더 높은 우선순위를 줍니다. 그들이 수프를 await하면 **모든 자식 태스크의 우선순위가 상승(escalated)**되어, 높은 우선순위 태스크가 낮은 우선순위 태스크를 기다리지 않도록 하여 우선순위 역전을 방지합니다.

> **"Awaiting a result from a task with a higher priority escalates the priority of all child tasks in the task tree."**  
> 더 높은 우선순위를 가진 태스크의 결과를 await하면 태스크 트리의 모든 자식 태스크의 우선순위가 상승합니다.

태스크 그룹의 다음 결과를 await하면 그룹의 모든 자식 태스크가 상승됩니다. 어떤 것이 다음에 완료될지 모르기 때문입니다.

동시성 런타임은 우선순위 큐를 사용하여 태스크를 스케줄링하므로, 더 높은 우선순위 태스크가 낮은 우선순위 태스크보다 먼저 실행되도록 선택됩니다.

> **"The task keeps the escalated priority for the remainder of its lifetime. It's not possible to undo a priority escalation."**  
> 태스크는 남은 수명 동안 상승된 우선순위를 유지합니다. 우선순위 상승을 취소하는 것은 불가능합니다.

---

## 태스크 그룹으로 동시성 제한하기

VIP 손님에게 빠른 수프 배달로 만족시키고 좋은 리뷰를 받았으니, 주방이 인기를 얻기 시작했습니다. 리소스를 효과적으로 사용하고 있는지 확인하고 싶고, 많은 자르기 태스크를 생성하고 있다는 것을 알아챘습니다.

도마는 한정되어 있습니다. 너무 많은 재료를 동시에 자르면 다른 태스크를 위한 공간이 부족해집니다. 따라서 동시에 자르는 재료 수를 제한하고 싶습니다.

### 기본 구현

```swift
func chopIngredients(_ ingredients: [any Ingredient]) async -> [any ChoppedIngredient] {
    return await withTaskGroup(of: (ChoppedIngredient?).self,
                               returning: [any ChoppedIngredient].self) { group in
        // 재료를 동시에 자르기
        for ingredient in ingredients {
            group.addTask { await chop(ingredient) }
        }

        // 잘린 야채 수집
        var choppedIngredients: [any ChoppedIngredient] = []
        for await choppedIngredient in group {
            if let choppedIngredient {
                choppedIngredients.append(choppedIngredient)
            }
        }
        return choppedIngredients
    }
}
```

### 최대 태스크 수 제한하기 (1단계)

각 재료에 대한 원래 루프를 최대 자르기 태스크 수까지만 시작하는 루프로 교체합니다:

```swift
func chopIngredients(_ ingredients: [any Ingredient]) async -> [any ChoppedIngredient] {
    return await withTaskGroup(of: (ChoppedIngredient?).self,
                               returning: [any ChoppedIngredient].self) { group in
        // 재료를 동시에 자르기
        let maxChopTasks = min(3, ingredients.count)
        for ingredientIndex in 0..<maxChopTasks {
            group.addTask { await chop(ingredients[ingredientIndex]) }
        }

        // 잘린 야채 수집
        var choppedIngredients: [any ChoppedIngredient] = []
        for await choppedIngredient in group {
            if let choppedIngredient {
                choppedIngredients.append(choppedIngredient)
            }
        }
        return choppedIngredients
    }
}
```

### 완료될 때마다 새 태스크 시작하기 (2단계)

결과를 수집하는 루프가 이전 태스크가 완료될 때마다 새 태스크를 시작하도록 합니다:

```swift
func chopIngredients(_ ingredients: [any Ingredient]) async -> [any ChoppedIngredient] {
    return await withTaskGroup(of: (ChoppedIngredient?).self,
                               returning: [any ChoppedIngredient].self) { group in
        // 재료를 동시에 자르기
        let maxChopTasks = min(3, ingredients.count)
        for ingredientIndex in 0..<maxChopTasks {
            group.addTask { await chop(ingredients[ingredientIndex]) }
        }

        // 잘린 야채 수집
        var choppedIngredients: [any ChoppedIngredient] = []
        var nextIngredientIndex = maxChopTasks
        for await choppedIngredient in group {
            if nextIngredientIndex < ingredients.count {
                group.addTask { await chop(ingredients[nextIngredientIndex]) }
                nextIngredientIndex += 1
            }
            if let choppedIngredient {
                choppedIngredients.append(choppedIngredient)
            }
        }
        return choppedIngredients
    }
}
```

### 동시성 제한 패턴

이 아이디어를 더 명확하게 보기 위해 패턴을 추출해 보겠습니다:

```swift
withTaskGroup(of: Something.self) { group in
    for _ in 0..<maxConcurrentTasks {
        group.addTask { }
    }
    while let <partial result> = await group.next() {
        if !shouldStop { 
            group.addTask { }
        }
    }
}
```

> **"This limits the number of concurrent tasks in the group since we won't start new work until earlier tasks finish."**  
> 이것은 그룹 내 동시 태스크 수를 제한합니다. 이전 태스크가 완료될 때까지 새 작업을 시작하지 않기 때문입니다.

초기 루프는 최대 동시 태스크 수까지 생성하여 너무 많이 생성하지 않도록 합니다. 최대 수의 태스크가 실행되면 하나가 완료될 때까지 기다립니다. 완료된 후 중지 조건에 도달하지 않았다면 진행을 계속하기 위해 새 태스크를 생성합니다.

---

## Discarding Task Groups (Swift 5.9)

앞서 셰프들이 교대 근무하고 취소를 사용하여 교대가 끝났음을 나타내는 것에 대해 이야기했습니다. 이것은 교대를 처리하는 Kitchen Service 코드입니다:

```swift
func run() async throws {
    try await withThrowingTaskGroup(of: Void.self) { group in
        for cook in staff.keys {
            group.addTask { try await cook.handleShift() }
        }

        group.addTask {
            // 영업 종료 시간까지 레스토랑 운영 유지
            try await Task.sleep(for: shiftDuration)
        }

        try await group.next()
        // 진행 중인 모든 교대 취소
        group.cancelAll()
    }
}
```

각 셰프는 별도의 태스크에서 교대를 시작합니다. 셰프들이 일하기 시작하면 타이머를 시작합니다. 타이머가 끝나면 진행 중인 모든 교대를 취소합니다.

**어떤 태스크도 값을 반환하지 않는다는 점**에 주목하세요.

### withDiscardingTaskGroup API

> **"New in Swift 5.9 is the withDiscardingTaskGroup API. Discarding task groups don't hold onto the results of completed child tasks. Resources used by tasks are freed immediately after the task finishes."**  
> Swift 5.9에 새로 도입된 withDiscardingTaskGroup API가 있습니다. Discarding 태스크 그룹은 완료된 자식 태스크의 결과를 보유하지 않습니다. 태스크가 사용한 리소스는 태스크가 완료된 직후 즉시 해제됩니다.

```swift
func run() async throws {
    try await withThrowingDiscardingTaskGroup { group in
        for cook in staff.keys {
            group.addTask { try await cook.handleShift() }
        }

        group.addTask { // 영업 종료 시간까지 레스토랑 운영 유지
            try await Task.sleep(for: shiftDuration)
            throw TimeToCloseError()
        }
    }
}
```

Discarding 태스크 그룹은 자동으로 자식들을 정리하므로 그룹을 명시적으로 취소하고 정리할 필요가 없습니다.

> **"The discarding task group also has automatic sibling cancellation. If any of the child tasks throw an error, all remaining tasks are automatically cancelled."**  
> Discarding 태스크 그룹은 자동 형제 취소(sibling cancellation) 기능도 있습니다. 자식 태스크 중 하나가 에러를 던지면 나머지 모든 태스크가 자동으로 취소됩니다.

교대가 끝나면 `TimeToCloseError`를 던질 수 있고, 모든 셰프의 교대가 자동으로 종료됩니다.

새로운 Discarding 태스크 그룹은 태스크가 완료되면 자동으로 리소스를 해제합니다. 결과를 수집해야 하는 일반 태스크 그룹과 달리, 이는 아무것도 반환할 필요가 없는 많은 태스크가 있을 때(예: 요청 스트림을 처리할 때) 메모리 소비를 줄이는 데 도움이 됩니다.

---

## Task-Local 값

태스크 트리가 제공하는 도구를 살펴보며 서버 환경에서 주문이 처리되는 과정을 추적해 보겠습니다.

> **"A task-local value is a piece of data associated with a given task, or more precisely, a task hierarchy. It's like a global variable, but the value bound to the task-local value is only available from the current task hierarchy."**  
> Task-local 값은 주어진 태스크, 더 정확히는 태스크 계층 구조와 연관된 데이터 조각입니다. 전역 변수와 비슷하지만, task-local 값에 바인딩된 값은 현재 태스크 계층 구조에서만 사용할 수 있습니다.

### Task-Local 선언

```swift
actor Kitchen {
    @TaskLocal static var orderID: Int?
    @TaskLocal static var cook: String?
    func logStatus() {
        print("Current cook: \(Kitchen.cook ?? "none")")
    }
}

let kitchen = Kitchen()
await kitchen.logStatus()
await Kitchen.$cook.withValue("Sakura") {
    await kitchen.logStatus()
}
await kitchen.logStatus()
```

Task-local 값은 `TaskLocal` 프로퍼티 래퍼가 있는 static 프로퍼티로 선언됩니다.

> **"It's a good practice to make the task local optional."**  
> Task local을 옵셔널로 만드는 것이 좋은 관행입니다.

값이 설정되지 않은 태스크는 기본값을 반환해야 하며, 이는 nil 옵셔널로 쉽게 표현됩니다. 바인딩되지 않은 task local은 기본값을 포함합니다.

> **"Task-local values can't be assigned to explicitly, but must be bound for a specific scope."**  
> Task-local 값은 명시적으로 할당할 수 없으며, 특정 스코프에 대해 바인딩되어야 합니다.

바인딩은 스코프의 기간 동안 지속되며 스코프가 끝나면 원래 값으로 되돌아갑니다.

### Task-Local 값의 태스크 트리 전파

![Task-local values](./images/task-local-values.png)

태스크 트리에서 각 태스크는 task-local 값을 위한 연관된 공간을 가집니다. 수프를 만들기 전에 "Sakura"라는 이름을 "cook" task-local 변수에 바인딩했습니다. `makeSoup`만 바인딩된 값을 저장합니다. 자식들은 자신의 task-local 저장소에 저장된 값이 없습니다.

task-local 변수에 바인딩된 값을 찾는 것은 해당 값을 가진 태스크를 찾을 때까지 각 부모를 재귀적으로 걷는 것을 포함합니다. 값이 바인딩된 태스크를 찾으면 task local은 해당 값을 가정합니다. 루트에 도달하면(태스크에 부모가 없음을 나타냄) task local이 바인딩되지 않았으며 원래 기본값을 얻습니다.

Swift 런타임은 이러한 쿼리를 더 빠르게 실행하도록 최적화되어 있습니다. 트리를 걷는 대신 찾고 있는 키를 가진 태스크에 대한 직접 참조가 있습니다.

> **"The recursive nature of the task tree lends itself nicely to shadowing values without losing the former value."**  
> 태스크 트리의 재귀적 특성은 이전 값을 잃지 않으면서 값을 섀도잉하는 데 잘 맞습니다.

수프 만들기 과정에서 현재 단계를 추적하고 싶다면, `makeSoup`에서 "step" 변수를 "soup"에 바인딩한 다음 `chopIngredients`에서 "chop"으로 다시 바인딩할 수 있습니다. `chopIngredients`에서 바인딩된 값은 `chopIngredients`에서 반환할 때까지 이전 값을 섀도잉하며, 그 후에 원래 값을 관찰합니다.

---

## 서버 환경에서의 로깅

서버 환경은 많은 요청을 동시에 처리하므로, 주어진 주문을 추적할 수 있는 정보를 포함해야 합니다.

### 수동 로깅의 문제점

```swift
func makeSoup(order: Order) async throws -> Soup {
     log.debug("Preparing dinner", [
       "cook": "\(self.name)",
       "order-id": "\(order.id)",
       "vegetable": "\(vegetable)",
     ])
     // ... 
}

 func chopVegetables(order: Order) async throws -> [Vegetable] {
     log.debug("Chopping ingredients", [
       "cook": "\(self.name)",
       "order-id": "\(order.id)",
       "vegetable": "\(vegetable)",
     ])
     
     async let choppedCarrot = try chop(.carrot)
     async let choppedPotato = try chop(.potato)
     return try await [choppedCarrot, choppedPotato]
}

func chop(_ vegetable: Vegetable, order: Order) async throws -> Vegetable {
    log.debug("Chopping vegetable", [
      "cook": "\(self.name)",
      "order-id": "\(order)",
      "vegetable": "\(vegetable)",
    ])
    // ...
}
```

> **"Logging by hand is repetitive and verbose, which leads to subtle bugs and typos."**  
> 수동 로깅은 반복적이고 장황하여 미묘한 버그와 오타로 이어집니다.

실수로 주문 ID 대신 전체 주문을 로깅해 버렸습니다.

### SwiftLog와 MetadataProvider

Apple 기기에서는 OSLog API를 직접 계속 사용하지만, 애플리케이션의 일부가 클라우드로 이동하면 다른 솔루션이 필요합니다.

SwiftLog는 여러 백엔드 구현이 있는 로깅 API 패키지로, 서버에 변경 없이 필요에 맞는 로깅 백엔드를 추가할 수 있습니다.

> **"MetadataProvider is a new API in SwiftLog 1.5. Implementing a metadata provider makes it easy to abstract your logging logic to ensure that you're emitting consistent information about relevant values."**  
> MetadataProvider는 SwiftLog 1.5의 새 API입니다. 메타데이터 제공자를 구현하면 관련 값에 대한 일관된 정보를 내보내도록 로깅 로직을 추상화하기 쉬워집니다.

```swift
let orderMetadataProvider = Logger.MetadataProvider {
    var metadata: Logger.Metadata = [:]
    if let orderID = Kitchen.orderID {
        metadata["orderID"] = "\(orderID)"
    }
    return metadata
}
```

메타데이터 제공자는 이름을 로깅되는 값에 매핑하는 딕셔너리와 유사한 구조를 사용합니다. orderID task-local 변수를 자동으로 로깅하고 싶으므로 정의되었는지 확인하고, 정의되었다면 딕셔너리에 추가합니다.

### 여러 MetadataProvider 결합

```swift
let orderMetadataProvider = Logger.MetadataProvider {
    var metadata: Logger.Metadata = [:]
    if let orderID = Kitchen.orderID {
        metadata["orderID"] = "\(orderID)"
    }
    return metadata
}

let chefMetadataProvider = Logger.MetadataProvider {
    var metadata: Logger.Metadata = [:]
    if let chef = Kitchen.chef {
        metadata["chef"] = "\(chef)"
    }
    return metadata
}

let metadataProvider = Logger.MetadataProvider.multiplex([orderMetadataProvider,
                                                          chefMetadataProvider])

LoggingSystem.bootstrap(StreamLogHandler.standardOutput, metadataProvider: metadataProvider)

let logger = Logger(label: "KitchenService")
```

여러 라이브러리가 라이브러리별 정보를 찾기 위해 자체 메타데이터 제공자를 정의할 수 있으므로, `MetadataProvider`는 여러 메타데이터 제공자를 받아 단일 객체로 결합하는 `multiplex` 함수를 정의합니다.

### 개선된 로깅

```swift
func makeSoup(order: Order) async throws -> Soup {
    logger.info("Preparing soup order")
    async let pot = stove.boilBroth()
    async let choppedIngredients = chopIngredients(order.ingredients)
    async let meat = marinate(meat: .chicken)
    let soup = try await Soup(meat: meat, ingredients: choppedIngredients)
    return try await stove.cook(pot: pot, soup: soup, duration: .minutes(10))
}
```

로그에는 메타데이터 제공자에 지정된 정보가 자동으로 포함되므로 로그 메시지에 포함할 걱정을 할 필요가 없습니다.

---

## 분산 추적 (Distributed Tracing)

### Swift Distributed Tracing 패키지

> **"Introducing the new Swift Distributed Tracing package. The task tree is great for managing child tasks in a single task hierarchy. Distributed tracing allows you to leverage the benefits of the task tree across multiple systems to gain insight into performance characteristics and task relationships."**  
> 새로운 Swift Distributed Tracing 패키지를 소개합니다. 태스크 트리는 단일 태스크 계층 구조에서 자식 태스크를 관리하는 데 훌륭합니다. 분산 추적을 통해 여러 시스템에서 태스크 트리의 이점을 활용하여 성능 특성과 태스크 관계에 대한 통찰력을 얻을 수 있습니다.

Swift Distributed Tracing 패키지에는 OpenTelemetry 프로토콜 구현이 있으므로 Zipkin 및 Jaeger와 같은 기존 추적 솔루션이 즉시 작동합니다.

### Span을 사용한 코드 계측

```swift
func makeSoup(order: Order) async throws -> Soup {
    try await withSpan("makeSoup(\(order.id)") { span in
        async let pot = stove.boilWater()
        async let choppedIngredients = chopIngredients(order.ingredients)
        async let meat = marinate(meat: .chicken)
        let soup = try await Soup(meat: meat, ingredients: choppedIngredients)
        return try await stove.cook(pot: pot, soup: soup, duration: .minutes(10))
    }
}
```

분산 추적은 로컬에서 프로세스를 추적하는 것과 약간 다릅니다. 함수당 추적을 얻는 대신 `withSpan` API를 사용하여 span으로 코드를 계측합니다.

> **"Spans allow us to assign names to regions of code that are reported in the tracing system. Spans don't need to cover an entire function. They can provide more insight on specific pieces of a given function."**  
> Span을 통해 추적 시스템에 보고되는 코드 영역에 이름을 할당할 수 있습니다. Span은 전체 함수를 다룰 필요가 없습니다. 주어진 함수의 특정 부분에 대해 더 많은 통찰력을 제공할 수 있습니다.

`withSpan`은 추가 추적 ID 및 기타 메타데이터로 태스크에 주석을 달아 추적 시스템이 태스크 트리를 단일 추적으로 병합할 수 있게 합니다.

### Span 속성 사용하기

```swift
func makeSoup(order: Order) async throws -> Soup {
    try await withSpan(#function) { span in
        span.attributes["kitchen.order.id"] = order.id
        async let pot = stove.boilWater()
        async let choppedIngredients = chopIngredients(order.ingredients)
        async let meat = marinate(meat: .chicken)
        let soup = try await Soup(meat: meat, ingredients: choppedIngredients)
        return try await stove.cook(pot: pot, soup: soup, duration: .minutes(10))
    }
}
```

span 속성을 사용하여 추가 메타데이터를 첨부할 수 있으므로 span 이름을 주문 ID로 어지럽힐 필요가 없습니다. 여기서는 span 이름을 `#function` 지시어로 대체하여 함수 이름으로 자동 채우고, span 속성을 사용하여 현재 주문 ID를 추적기에 보고되는 span 정보에 첨부했습니다.

추적 시스템은 일반적으로 주어진 span을 검사할 때 속성을 표시합니다. 대부분의 span에는 HTTP 상태 코드, 요청 및 응답 크기, 시작 및 종료 시간, 기타 메타데이터가 포함되어 시스템을 통과하는 정보를 더 쉽게 추적할 수 있습니다.

> **"If a task fails and throws an error, that information is also presented in the span and reported in the tracing system."**  
> 태스크가 실패하고 에러를 던지면 해당 정보도 span에 표시되고 추적 시스템에 보고됩니다.

span에는 타이밍 정보와 트리의 태스크 관계가 모두 포함되므로 타이밍 경쟁으로 인한 오류를 추적하고 다른 태스크에 미치는 영향을 식별하는 데 유용한 방법입니다.

### 분산 시스템에서의 자동 추적

분산 시스템에서 추적 시스템의 아름다움은 더 이상 해야 할 것이 없다는 것입니다. Kitchen Service에서 chopping service를 분리하더라도 동일한 코드를 유지하면 추적 시스템이 자동으로 추적을 선택하고 분산 시스템의 다른 머신들 간에 관련짓습니다.

> **"Distributed tracing is most powerful when all parts of the system embrace traces, including the HTTP clients, servers, and other RPC systems."**  
> 분산 추적은 HTTP 클라이언트, 서버 및 기타 RPC 시스템을 포함한 시스템의 모든 부분이 추적을 수용할 때 가장 강력합니다.

> **"Swift Distributed Tracing leverages task-local values, built on the task trees, to automatically propagate all of the information necessary to produce reliable cross-node traces."**  
> Swift Distributed Tracing은 태스크 트리 위에 구축된 task-local 값을 활용하여 신뢰할 수 있는 크로스 노드 추적을 생성하는 데 필요한 모든 정보를 자동으로 전파합니다.

---

## 결론

> **"Structured tasks unlock the secrets of your concurrent systems, providing you with tools to automatically cancel operations, automatically propagate priority information, and facilitate tracing complex distributed workloads."**  
> 구조화된 태스크는 동시성 시스템의 비밀을 열어주며, 작업을 자동으로 취소하고, 우선순위 정보를 자동으로 전파하고, 복잡한 분산 워크로드 추적을 용이하게 하는 도구를 제공합니다.

이 모든 것은 Swift의 구조화된 동시성의 특성 덕분에 작동합니다.

---

## 💡 핵심 요약

### 1. Structured vs Unstructured Task의 차이점은 무엇인가요?

**개념 요약:**
- Structured Task(`async let`, `TaskGroup`)는 스코프에 바인딩되어 자동 취소되고 부모-자식 계층을 형성
- Unstructured Task(`Task`, `Task.detached`)는 명시적 관리가 필요하며 자동 취소, 우선순위 전파 등의 이점을 받지 못함

**핵심 키워드:** `async let` / `TaskGroup` / `Task` / `Task.detached` / Task Tree / 자동 취소

**예시 코드:**
```swift
// Structured (권장)
async let result = someAsyncWork()

// Unstructured (필요시만)
let task = Task { await someAsyncWork() }
```

**면접 포인트:** 언제 Structured Task를 사용하고 언제 Unstructured Task가 필요한지 구분할 수 있는가? Task Tree의 이점(취소 전파, 우선순위 상승)을 설명할 수 있는가?

---

### 2. 협력적 취소(Cooperative Cancellation)란 무엇인가요?

**개념 요약:**
- 취소는 태스크를 즉시 멈추지 않고 `isCancelled` 플래그만 설정
- 코드에서 명시적으로 취소를 확인하고 적절히 대응해야 함
- `Task.checkCancellation()`은 취소 시 `CancellationError`를 자동으로 throw

**핵심 키워드:** `Task.isCancelled` / `Task.checkCancellation()` / `withTaskCancellationHandler` / Cooperative

**예시 코드:**
```swift
// 폴링 방식
guard !Task.isCancelled else { throw CancellationError() }

// 자동 throw 방식
try Task.checkCancellation()

// 핸들러 방식 (일시 중단 중 취소 감지)
await withTaskCancellationHandler {
    // 본문
} onCancel: {
    state.cancel()  // 동기적으로 실행됨
}
```

**면접 포인트:** 취소가 왜 협력적이어야 하는지, 취소 확인을 언제 해야 하는지, 일시 중단 중 취소를 감지하는 방법을 설명할 수 있는가?

---

### 3. 우선순위 역전(Priority Inversion)이란 무엇이고 Swift는 어떻게 해결하나요?

**개념 요약:**
- 높은 우선순위 태스크가 낮은 우선순위 태스크의 결과를 기다릴 때 발생
- 자식 태스크는 부모의 우선순위를 상속받고, await 시 자동으로 우선순위가 상승(escalation)
- 상승된 우선순위는 태스크 수명 동안 유지되며 취소 불가

**핵심 키워드:** Priority Inversion / Priority Escalation / 상속 / Task Tree

**예시 코드:**
```swift
// 높은 우선순위로 await하면 자식들도 자동 상승
Task(priority: .high) {
    let result = await makeSoup(order)  // makeSoup의 모든 자식도 .high로 상승
}
```

**면접 포인트:** 우선순위 역전이 왜 문제인지, Swift 런타임이 이를 어떻게 자동으로 해결하는지 설명할 수 있는가?

---

### 4. TaskGroup에서 동시 태스크 수를 제한하는 방법은?

**개념 요약:**
- 초기 루프에서 최대 N개의 태스크만 생성
- 태스크 완료 시 새 태스크 추가하여 항상 N개 이하 유지
- 리소스 고갈 방지 및 백프레셔(backpressure) 구현

**핵심 키워드:** Limiting Concurrency / Backpressure / `group.addTask` / `group.next()`

**예시 코드:**
```swift
withTaskGroup(of: Result.self) { group in
    // 최대 N개 태스크로 시작
    for i in 0..<maxConcurrentTasks {
        group.addTask { await process(items[i]) }
    }
    
    var nextIndex = maxConcurrentTasks
    while let result = await group.next() {
        if nextIndex < items.count {
            group.addTask { await process(items[nextIndex]) }
            nextIndex += 1
        }
    }
}
```

**면접 포인트:** 왜 동시성 제한이 필요한지, 이 패턴이 어떻게 작동하는지 설명할 수 있는가?

---

### 5. DiscardingTaskGroup과 일반 TaskGroup의 차이점은?

**개념 요약:**
- `withDiscardingTaskGroup`은 결과를 보유하지 않아 메모리 즉시 해제
- 자식 태스크가 에러를 던지면 나머지 형제 태스크 자동 취소 (sibling cancellation)
- 값을 반환하지 않는 다수의 태스크 처리에 적합

**핵심 키워드:** `withDiscardingTaskGroup` / Sibling Cancellation / 메모리 효율 / Swift 5.9

**예시 코드:**
```swift
try await withThrowingDiscardingTaskGroup { group in
    for worker in workers {
        group.addTask { try await worker.run() }
    }
    group.addTask {
        try await Task.sleep(for: timeout)
        throw TimeoutError()  // 모든 형제 태스크 자동 취소
    }
}
```

**면접 포인트:** 언제 DiscardingTaskGroup을 사용해야 하는지, sibling cancellation이 왜 유용한지 설명할 수 있는가?

---

### 6. Task-Local 값이란 무엇이고 언제 사용하나요?

**개념 요약:**
- 특정 태스크 계층에만 바인딩되는 값 (전역 변수와 유사하나 태스크 계층에 한정)
- `withValue`로 스코프에 바인딩하며, 자식 태스크에 자동 전파
- 로깅, 추적, 컨텍스트 전파에 유용

**핵심 키워드:** `@TaskLocal` / `withValue` / 섀도잉 / Context Propagation

**예시 코드:**
```swift
actor Kitchen {
    @TaskLocal static var orderID: Int?
}

// 바인딩
await Kitchen.$orderID.withValue(42) {
    // 이 스코프와 모든 자식에서 orderID == 42
    await processOrder()
}
```

**면접 포인트:** Task-Local 값과 전역 변수의 차이, 왜 직접 할당 대신 `withValue`를 사용하는지 설명할 수 있는가?

---

### 7. Swift Distributed Tracing에서 Span이란?

**개념 요약:**
- 추적 시스템에 보고되는 코드 영역에 이름을 할당
- 추적 ID와 메타데이터로 태스크에 주석을 달아 분산 시스템 간 추적 연결
- task-local 값을 활용하여 크로스 노드 추적 정보 자동 전파

**핵심 키워드:** `withSpan` / OpenTelemetry / Span Attributes / Distributed Tracing

**예시 코드:**
```swift
try await withSpan(#function) { span in
    span.attributes["order.id"] = order.id
    // 추적되는 작업
    return try await processOrder(order)
}
```

**면접 포인트:** 분산 추적이 왜 필요한지, Span이 어떻게 태스크 트리와 연결되는지 설명할 수 있는가?