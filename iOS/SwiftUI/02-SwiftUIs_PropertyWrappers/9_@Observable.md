The `@Observable` macro (introduced in Swift 5.9 / iOS 17 via the `Observation` framework) automatically adds property-level change tracking to a Swift class so SwiftUI views only re-render when the **specific properties** they actually read inside `body` change.

It replaces the older Combine-based `ObservableObject` protocol, which triggers a full view redraw whenever **any** `@Published` property changes—even if the view does not read that property.

---

!["Observable"](https://github.com/siddharth201/MyNotes/blob/main/miscellaneous/1.Images/Observable.png)

### How `@Observable` Works Under the Hood

When you annotate a class with `@Observable`, the Swift compiler expands the macro at compile time to:

1. **Conform the class to the `Observable` protocol.**
2. **Wrap stored properties** with `@ObservationTracked`, converting them into computed properties backed by an internal `ObservationRegistrar`.
3. **Track reads (`access(keyPath:)`):** When a SwiftUI `View` evaluates its `body`, `withObservationTracking` records which exact key paths are accessed during that pass.
4. **Notify writes (`withMutation(keyPath:)`):** When a tracked property mutates, the registrar notifies *only* the views subscribed to that specific key path.
5. **Opt-out with `@ObservationIgnored`:** Any stored property you do not want tracked (such as internal caches, loggers, or cancellables) is marked `@ObservationIgnored`.

```swift
import Observation
import SwiftUI

@Observable
final class UserProfileViewModel {
    var username: String = "Siddharth"
    var unreadNotifications: Int = 3
    @ObservationIgnored var internalCacheID: String = UUID().uuidString
}

struct HeaderView: View {
    // No @StateObject or @ObservedObject needed for plain reading
    var viewModel: UserProfileViewModel

    var body: some View {
        // Only tracks `username`. Changing `unreadNotifications` will NOT redraw HeaderView.
        Text(viewModel.username)
    }
}

```

---

### Key Differences: `@Observable` vs. `ObservableObject`

| Feature | `@Observable` (Observation Framework) | `ObservableObject` (Combine Framework) |
| --- | --- | --- |
| **Minimum OS** | iOS 17+, macOS 14+, watchOS 10+, tvOS 17+ | iOS 13+, macOS 10.15+, watchOS 6+, tvOS 13+ |
| **Tracking Granularity** | **Property-level** — redraws only views reading the mutated property | **Object-level** — `objectWillChange` fires for *any* `@Published` change |
| **Property Wrappers on Model** | None required for tracked properties (opt out via `@ObservationIgnored`) | Must opt in with `@Published` on every reactive property |
| **View Ownership Wrapper** | `@State` (for lifecycle ownership) | `@StateObject` (for lifecycle ownership) |
| **Passed-In Reference** | Plain property (`var model: MyModel`) or `@Environment` | `@ObservedObject` or `@EnvironmentObject` |
| **Creating Two-Way Bindings** | `@Bindable var model` (or `$model` directly on `@State`) | `$model.property` automatically via `@ObservedObject` / `@StateObject` |
| **Nested Observable Models** | **Works natively** — SwiftUI tracks through nested `@Observable` objects | **Breaks updates** unless manually forwarded via Combine |
| **Collections / Optionals** | Tracks properties inside arrays or optional `@Observable` objects | Requires extra Combine wiring to observe nested mutations |
| **Underlying Mechanism** | Compile-time Swift macros + `ObservationRegistrar` | Combine `ObservableObjectPublisher` (`objectWillChange`) |

---

### Side-by-Side Migration Comparison

**Before (`ObservableObject`):**

```swift
final class CounterViewModel: ObservableObject {
    @Published var count = 0
    @Published var title = "Counter" // Mutating this still invalidates CounterView!
}

struct CounterView: View {
    @StateObject private var viewModel = CounterViewModel()

    var body: some View {
        Button("Count: \(viewModel.count)") {
            viewModel.count += 1
        }
    }
}

```

**After (`@Observable`):**

```swift
@Observable
final class CounterViewModel {
    var count = 0
    var title = "Counter" // Mutating this will NOT invalidate CounterView
}

struct CounterView: View {
    @State private var viewModel = CounterViewModel()

    var body: some View {
        Button("Count: \(viewModel.count)") {
            viewModel.count += 1
        }
    }
}

```

### Practical Rules of Thumb

* **Use `@Observable`** for all new iOS 17+ SwiftUI apps—it eliminates unnecessary view invalidations, removes boilerplate (`@Published`, `@StateObject`, `@ObservedObject`), and supports nested models out of the box.
* **Use `@Bindable`** when a child view receives a plain `@Observable` instance and needs a `$` binding (for example, `TextField("Name", text: $viewModel.username)`).
* **Stick with `ObservableObject`** only if you must support iOS 16 or earlier, or if your ViewModel relies heavily on Combine pipelines (`@Published` publishers feeding `.debounce`, `.combineLatest`, etc.).
