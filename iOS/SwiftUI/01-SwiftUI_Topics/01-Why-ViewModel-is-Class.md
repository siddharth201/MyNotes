
A ViewModel is preferred as a `class` in SwiftUI because it must act as a **persistent, shared reference** that survives frequent view redraws and supports SwiftUI's state-observation mechanisms.

* **Observation framework requirements:** Both the modern `@Observable` macro (iOS 17+) and the older `ObservableObject` protocol strictly require reference types (`class`). Swift structs cannot conform to them.
* **Shared state across views:** Classes are reference types, so passing a ViewModel from a parent view to child views—or injecting it into the environment—lets every view read and mutate the exact same instance. A `struct` would be copied on assignment, causing views to fall out of sync.
* **Persistence across view redraws:** SwiftUI views are lightweight `struct` values that the framework destroys and recreates constantly. Keeping presentation logic in a `class` (owned via `@State` with `@Observable`, or `@StateObject` with `ObservableObject`) ensures the data and ongoing work survive those redraws.
* **Asynchronous mutations:** ViewModels commonly run network requests, timers, or async `Task` blocks. Updating properties when an async call finishes requires mutating a stable reference (`self`); capturing a `struct` inside a closure only modifies a local copy.
* **Resource cleanup (`deinit`):** Only classes support `deinit`, which lets a ViewModel cancel in-flight tasks, invalidate timers, or remove observers when it leaves memory.

```swift
@Observable
final class ProfileViewModel {
    var username: String = ""
    var isLoading: Bool = false

    func loadProfile() async {
        isLoading = true
        defer { isLoading = false }
        // Async work mutates this single instance directly
    }
}

```

In short, SwiftUI views are ephemeral value types designed to describe UI, while ViewModels are reference types designed to hold identity, manage side effects, and serve as a single source of truth.

---

The easiest way to remember those 5 points is the acronym **SPARO** (think of a **Sparrow**):

* **S** — **S**hared state across views
* **P** — **P**ersistence across view redraws
* **A** — **A**synchronous mutations
* **R** — **R**esource cleanup (`deinit`)
* **O** — **O**bservation framework requirements (`@Observable` / `ObservableObject`)

**Memory hook:** Picture a **Sparrow** flying steadily above the constantly redrawing SwiftUI views—keeping your **S**hared, **P**ersistent, **A**sync, **R**esource-safe, **O**bservable state alive.
