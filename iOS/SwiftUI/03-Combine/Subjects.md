
A **Subject** in Combine is a special type of Publisher that acts as a **bridge between imperative code and reactive code**.

Unlike standard publishers (such as `URLSession` or `Timer`) that generate values on their own, a Subject lets you manually push values into a stream from outside by calling `.send()`. It also has two generic type parameters: `<Output, Failure>` (for example, `<String, Never>` means it emits `String` values and never fails with an error).

Combine provides two built-in Subjects: `PassthroughSubject` and `CurrentValueSubject`.

---

### 1. `PassthroughSubject` (The Doorbell)

A `PassthroughSubject` does **not** hold a value or remember history. When you call `.send(value)`, it broadcasts that value to whoever is currently listening, and then immediately forgets it.

* **Analogy:** A **doorbell** or a **live radio broadcast**. If you aren't listening when it rings, you miss it.
* **Initial value:** None required.
* **Best for:** Discrete, one-time events—button taps, pull-to-refresh triggers, notifications, or navigation actions.

```swift
let doorbell = PassthroughSubject<String, Never>()

doorbell.send("Ding!") // Nobody is listening yet -> lost forever

let sub = doorbell.sink { print("Heard: \($0)") }

doorbell.send("Dong!") // Prints: "Heard: Dong!"

```

---

### 2. `CurrentValueSubject` (The Scoreboard)

A `CurrentValueSubject` wraps a single value and **always remembers the most recent state**. Whenever a new subscriber attaches to it, it immediately emits that current value before waiting for future updates.

* **Analogy:** A **light switch** or a **scoreboard**. Even if you walk into the room late, you can immediately see whether the light is on or what the current score is.
* **Initial value:** Required at creation.
* **Direct access:** You can read or update the current value directly via `.value` (updating `.value = newValue` automatically triggers `.send(newValue)`).
* **Best for:** App state—logged-in user status, dark mode toggle, form text, or loading indicators.

```swift
let scoreboard = CurrentValueSubject<Int, Never>(0)

scoreboard.send(10) // Updates stored value to 10 (even with no subscribers)

// Late subscriber immediately receives the latest stored value (10)
let sub = scoreboard.sink { print("Score: \($0)") } // Prints: "Score: 10"

scoreboard.value = 20 // Same as calling .send(20) -> Prints: "Score: 20"

```

---

### Side-by-Side Comparison

| Feature | `PassthroughSubject` | `CurrentValueSubject` |
| --- | --- | --- |
| **Stores latest value?** | No | Yes (accessible via `.value`) |
| **Requires initial value?** | No | Yes |
| **What a late subscriber gets** | Nothing until the next `.send()` | Immediately gets the current `.value` |
| **Mental model** | Event / Signal | State / Variable |

---

### Two Important Rules in Practice

**1. Completion permanently closes a Subject**
Both Subjects can emit a completion event (`.send(completion: .finished)` or `.send(completion: .failure(error))`). Once a Subject finishes or fails, it is permanently closed—any future `.send()` calls are silently ignored.


**2. Hide Subjects behind `AnyPublisher`**
If you expose a `Subject` publicly on a ViewModel or Service, any other part of your app can call `.send()` and inject unexpected data. The standard Combine pattern is to keep the Subject `private` and expose a read-only publisher:

```swift
class AuthService {
    // Private: only AuthService can call .send()
    private let isLoggedInSubject = CurrentValueSubject<Bool, Never>(false)
    
    // Public: outside code can only subscribe, not send values
    var isLoggedInPublisher: AnyPublisher<Bool, Never> {
        isLoggedInSubject.eraseToAnyPublisher()
    }
    
    func login() {
        isLoggedInSubject.send(true)
    }
}

```

---

<details>
<summary><b>Here you are saying `A Subject in Combine is a special type of Publisher`, so is @published not a publisher ?</b></summary>

`@Published` is a **property wrapper**, not a `Publisher` itself—but it automatically creates a `Publisher` for you under the hood, which you access using the `$` prefix.

```swift
@Published var name: String = "Alex"

// 1. `name`  -> Type is `String` (just the plain value)
// 2. `$name` -> Type is `Published<String>.Publisher` (the actual Combine Publisher)

```

---

### How `@Published`, `Publisher`, and `Subject` Fit Together

Think of **Publisher** as the broad umbrella category—anything that emits values over time.

| Type | Is it a Publisher? | How do you push new values? | Can it emit errors or finish? |
| --- | --- | --- | --- |
| **`Publisher`** | Yes (the base protocol) | Depends on the publisher (e.g., `Timer`, `URLSession`). | Yes |
| **`Subject`** (`Passthrough` / `CurrentValue`) | Yes (a special kind of Publisher) | Call `.send(value)` | Yes (`.send(completion:)`) |
| **`@Published`** | No, it's a property wrapper—**`$property`** is the Publisher | Assign normally (`name = "Sam"`) | No (`Failure` is always `Never`) |

### Why `@Published` Is Not a `Subject`

Even though `$name` behaves a lot like a `CurrentValueSubject`, it is **not** a `Subject` for two reasons:

1. **No `.send()` method:** You update it by assigning a value directly (`name = "Sam"`), not by calling `$name.send("Sam")`.
2. **Never completes or fails:** A `Subject` can send `.finished` or an error to shut down the stream permanently. `@Published` stays alive for as long as its owning class exists.

</details>

---

<details>
<summary><b>`A Subject in Combine is a special type of Publisher that acts as a bridge between imperative code and reactive code.`

How it acts as a bridge between imperative code and reactive code? explain with examplepecial type of Publisher, so is @published not a publisher ?</b></summary>

**Imperative code** runs step-by-step when you explicitly call a function, trigger a button action, or receive a delegate/callback. **Reactive code** listens to a continuous stream of data and transforms it automatically with operators like `.filter`, `.map`, and `.debounce`.

A `Subject` bridges the two because it has **two faces**:

* **Imperative side (Input):** Any regular function, delegate, or callback can manually push data into it using `.send(value)`.
* **Reactive side (Output):** Any Combine pipeline can subscribe to it just like a normal `Publisher`.

---

### Example: Bridging a Legacy Callback to a Combine Pipeline

Imagine you have an older `ChatClient` that delivers incoming messages through a traditional imperative callback (`onMessageReceived`). You want to process those messages reactively—ignoring empty messages and formatting them—using Combine.

```swift
import Combine
import Foundation

// 1. IMPERATIVE CODE (Legacy / Non-Combine)
// Uses a traditional callback closure; knows nothing about Combine.
class LegacyChatClient {
    var onMessageReceived: ((String) -> Void)?
    
    func simulateIncomingMessage(_ text: String) {
        onMessageReceived?(text)
    }
}

// 2. THE BRIDGE (Subject)
// Connects the imperative callback to a reactive Combine stream.
class ChatBridge {
    private let client = LegacyChatClient()
    
    // Private Subject receives imperative pushes via .send()
    private let messageSubject = PassthroughSubject<String, Never>()
    
    // Public Publisher exposes the reactive stream to the rest of the app
    var messagePublisher: AnyPublisher<String, Never> {
        messageSubject.eraseToAnyPublisher()
    }
    
    init() {
        // Imperative callback pushes values into the Subject
        client.onMessageReceived = { [weak self] rawMessage in
            self?.messageSubject.send(rawMessage)
        }
    }
    
    func receiveTestMessage(_ text: String) {
        client.simulateIncomingMessage(text)
    }
}

// 3. REACTIVE CODE (Combine Pipeline)
var cancellables = Set<AnyCancellable>()
let chat = ChatBridge()

chat.messagePublisher
    .filter { !$0.trimmingCharacters(in: .whitespaces).isEmpty } // Ignore blank messages
    .map { "New message: \($0.uppercased())" }                   // Transform the data
    .sink { formattedMessage in
        print(formattedMessage)
    }
    .store(in: &cancellables)

// Trigger imperative events
chat.receiveTestMessage("   ")          // Filtered out
chat.receiveTestMessage("hello world")  // Prints: "New message: HELLO WORLD"

```

---

### What Happens Under the Hood

1. **Imperative world:** `client.onMessageReceived` fires as a plain Swift closure.
2. **The bridge:** Inside that closure, `messageSubject.send(rawMessage)` injects the value into Combine.
3. **Reactive world:** From that moment on, Combine takes over—running `.filter`, `.map`, and `.sink` automatically without the legacy `LegacyChatClient` ever knowing Combine exists.

In real iOS apps, this same pattern is commonly used to wrap **UIKit delegates** (like `CLLocationManagerDelegate` or `UITextFieldDelegate`), **WebSocket callbacks**, and **button tap actions** into clean reactive streams.

</details>

---

<details>
<summary><b>`TextField("Type Something here", text: $viewModel.textInput)` here we are using `$` where as in `Text(viewModel.displayLabel)` not</b></summary>


The **`$`** prefix creates a **two-way connection (`Binding`)**, while omitting `$` passes a **read-only value**.

* **`TextField(..., text: $viewModel.textInput)`** needs to **read** the current text *and* **write** back every character the user types. Because it mutates the property, SwiftUI requires a `Binding<String>` (`$`).
* **`Text(viewModel.displayLabel)`** only **reads** and displays the string on screen. It never modifies the value, so it only needs the plain `String`—no `$`.

| Syntax | Type Passed | Direction | Used By |
| --- | --- | --- | --- |
| `viewModel.displayLabel` | `String` | One-way (Read only) | `Text`, `Image`, `ProgressView` |
| `$viewModel.textInput` | `Binding<String>` | Two-way (Read + Write) | `TextField`, `Toggle`, `Slider`, `Picker` |

---

### One Subtle Detail with Combine

You may have noticed `$` used in **two different places** in the earlier example—they produce two different things depending on *where* you write `$`:

1. **Inside the `View` (`$viewModel.inputText`):** Accessing `$` through `@StateObject` or `@ObservedObject` gives you a **SwiftUI `Binding<String>**` for UI controls.
2. **Inside the `ViewModel` (`$inputText`):** Accessing `$` directly on a `@Published` property gives you a **Combine `Publisher**` so you can attach operators like `.debounce` and `.map`.
</details>

---

<details>
<summary><b>Same Example with CurrentValueSubject and PassthroughSubject ?</b></summary>

You **can** use them—they are core parts of Combine. They weren't used in the previous example only because `@Published` is a SwiftUI-friendly shortcut that already behaves like a `CurrentValueSubject` under the hood and works directly with `TextField` bindings (`$inputText`).

A **Subject** is a special type of Publisher that lets you manually inject values into a Combine pipeline using `.send()`.

### `@Published` vs. Subjects

| Type | Holds Current Value? | Initial Value Required? | Best Used For |
| --- | --- | --- | --- |
| **`@Published`** | Yes | Yes | SwiftUI `ObservableObject` properties bound directly to UI controls. |
| **`CurrentValueSubject`** | Yes | Yes | Managing state outside SwiftUI views, or when you need to read `.value` and call `.send()` manually. |
| **`PassthroughSubject`** | No | No | One-off events like button taps, notifications, or triggers (it forgets the value as soon as it's sent). |

---

### Runnable Example Using Both Subjects

Here is the same project rewritten to use:

1. **`CurrentValueSubject`** to hold and stream the typed text.
2. **`PassthroughSubject`** to broadcast a "Clear" button tap event.

```swift
import SwiftUI
import Combine

class SubjectViewModel: ObservableObject {
    // 1. CurrentValueSubject: Holds state and requires an initial value ("")
    let textSubject = CurrentValueSubject<String, Never>("")
    
    // 2. PassthroughSubject: Broadcasts events, holds no state
    let clearButtonTapped = PassthroughSubject<Void, Never>()
    
    // SwiftUI observes this property to redraw the label
    @Published var displayLabel: String = "Start typing above..."
    
    private var cancellables = Set<AnyCancellable>()
    
    init() {
        // Subscribe to the CurrentValueSubject
        textSubject
            .map { text in
                text.isEmpty ? "Start typing above..." : "You typed: \(text)"
            }
            .assign(to: &$displayLabel)
        
        // Subscribe to the PassthroughSubject
        clearButtonTapped
            .sink { [weak self] in
                // Manually push an empty string into the textSubject
                self?.textSubject.send("")
            }
            .store(in: &cancellables)
    }
}

struct ContentView: View {
    @StateObject private var viewModel = SubjectViewModel()
    @State private var inputText: String = ""
    
    var body: some View {
        VStack(spacing: 20) {
            TextField("Type something...", text: $inputText)
                .textFieldStyle(.roundedBorder)
                .onChange(of: inputText) { _, newValue in
                    // Manually send each keystroke into the CurrentValueSubject
                    viewModel.textSubject.send(newValue)
                }
            
            Text(viewModel.displayLabel)
                .font(.headline)
                .foregroundColor(.blue)
            
            Button("Clear") {
                inputText = ""
                // Fire a one-time event into the PassthroughSubject
                viewModel.clearButtonTapped.send()
            }
            .buttonStyle(.borderedProminent)
        }
        .padding()
    }
}

#Preview {
    ContentView()
}

```

### When to Choose Which

* Use **`@Published`** when a property is directly bound to a SwiftUI view (like `TextField` or `Toggle`).
* Use **`CurrentValueSubject`** in services, repositories, or UIKit code where `@Published` isn't available, or when you need to send completion/error events (`.send(completion:)`).
* Use **`PassthroughSubject`** for actions and events (button clicks, alerts, navigation triggers) where storing the "last state" doesn't make sense.

</details>

---

<details>
<summary><b>For clearButtonTapped subject you have used cancellables not for textSubject why?</b></summary>

It comes down to the **subscriber** used at the end of each pipeline—**`.assign(to: &$displayLabel)`** vs. **`.sink`**—not the type of Subject.

### 1. Why `textSubject` doesn't need `cancellables`

`.assign(to: &$displayLabel)` (passing a `@Published` property with `&$`) **manages its own memory automatically**.

* It ties the subscription directly to the lifecycle of `displayLabel`.
* It stays alive for as long as the ViewModel exists, and cancels itself automatically when the ViewModel is deallocated.
* It returns `Void` (not an `AnyCancellable`), so calling `.store(in: &cancellables)` isn't even possible.
* As a bonus, it doesn't create a retain cycle, so you don't need `[weak self]`.

### 2. Why `clearButtonTapped` needs `cancellables`

`.sink { ... }` returns an `AnyCancellable` token.

* If you don't store that token in `cancellables`, Swift immediately deallocates it as soon as `init()` finishes.
* Deallocating an `AnyCancellable` cancels the subscription, meaning button taps would be ignored.

---

### Quick Comparison

| Subscriber | Returns `AnyCancellable`? | Needs `.store(in: &cancellables)`? | Needs `[weak self]`? |
| --- | --- | --- | --- |
| `.assign(to: &$publishedProp)` | No (`Void`) | No (auto-managed) | No |
| `.sink { ... }` | Yes | Yes | Yes (if referencing `self`) |
| `.assign(to: \.prop, on: self)` | Yes | Yes | *Careful:* strongly captures `self` (can leak) |

</details>


---

<details>
<summary><b>Can we use sink with TextSubject also instead of assign(to:) ?</b></summary>

Yes, you can use `.sink` with `textSubject` (or any Publisher/Subject) instead of `.assign(to:)`.

You just need to add `[weak self]` to avoid a retain cycle and `.store(in: &cancellables)` to keep the subscription alive:

```swift
textSubject
    .map { text in
        text.isEmpty ? "Start typing above..." : "You typed: \(text)"
    }
    .sink { [weak self] formattedText in
        self?.displayLabel = formattedText
    }
    .store(in: &cancellables)

```

### When to use which

* **Use `.assign(to: &$displayLabel)**` when your only goal is to update a single `@Published` property. It's shorter and handles memory management automatically.
* **Use `.sink**` when you need to do more than just set one property—such as printing debug logs, calling another method, or updating multiple properties at once.
</details>

---
