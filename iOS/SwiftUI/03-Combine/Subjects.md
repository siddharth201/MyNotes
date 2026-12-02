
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

</details>

---
