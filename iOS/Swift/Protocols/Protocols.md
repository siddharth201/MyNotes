
<details>
<summary><b>Explain Protocols in Swift</b></summary>


A **Protocol** in Swift is a blueprint (contract) that defines a set of properties, methods, and initializers a type must implement—without providing the actual implementation itself.

### Interview-Friendly Definition (The 30-Second Pitch)

> "In Swift, a protocol is a **contract** that defines *what* properties and methods a type must have, without dictating *how* they are implemented. Unlike class inheritance, **any** type—`struct`, `class`, or `enum`—can adopt multiple protocols. Using protocol extensions, I can also share **reusable** default implementations across types. They are the backbone of Protocol-Oriented Programming and my go-to tool for **decoupling** code in delegation, dependency injection, and unit testing."

---

### Mnemonic to Remember It: **CARD**

Follow **C → A → R → D** in exact speaking order:

* **C — Contract (Blueprint):** Defines required properties and methods (*what*, not *how*).
* **A — Any type:** Works with `struct`, `class`, and `enum`, and supports multiple conformance.
* **R — Reusable defaults:** Protocol extensions provide default implementations (Protocol-Oriented Programming).
* **D — Decoupling:** Powers delegation, dependency injection, and easy mocking in unit tests.

---

### 6 Essential Protocol Components for Interviews

#### 1. Properties (`get` / `get set`) & `mutating` Methods

Protocol properties are always declared with `var`, specifying whether they are read-only (`{ get }`) or read-write (`{ get set }`). Mark a method `mutating` if a `struct` or `enum` needs to modify its own properties.

```swift
protocol Vehicle {
    var speed: Int { get set }       // Read & write
    var brand: String { get }        // Read-only
    mutating func accelerate(by amount: Int)
}

struct Car: Vehicle {
    var speed: Int = 0
    let brand: String                // A 'let' constant satisfies '{ get }'
    
    mutating func accelerate(by amount: Int) {
        speed += amount
    }
}

```

#### 2. Protocol Extensions (Default Implementations)

You can give protocol methods a default body using an `extension`. Conforming types get this behavior for free and can override it if needed.

```swift
protocol Greetable {
    var name: String { get }
    func greet()
}

extension Greetable {
    func greet() {
        print("Hello, \(name)!")
    }
}

struct User: Greetable {
    let name: String
    // No need to implement greet() — uses the default
}

User(name: "Siddharth").greet() // Output: Hello, Siddharth!

```

#### 3. Class-Only Protocols (`AnyObject`)

Adding `: AnyObject` restricts a protocol to **classes only**. This is required when using `weak var delegate` to prevent retain cycles (memory leaks), since `weak` only works on reference types.

```swift
protocol DownloadDelegate: AnyObject {
    func didFinishDownload()
}

class Downloader {
    weak var delegate: DownloadDelegate? // ✅ Works because of AnyObject
}

```

#### 4. Protocol Inheritance & Composition (`&`)

* **Inheritance:** A protocol can inherit requirements from another protocol (`protocol A: B`).
* **Composition:** Combine multiple protocols on the fly using `&` without creating a new protocol.

```swift
protocol Named { var name: String { get } }
protocol Aged { var age: Int { get } }

// Composition: accepts any type conforming to BOTH Named and Aged
func celebrate(person: Named & Aged) {
    print("Happy \(person.age)th birthday, \(person.name)!")
}

```

#### 5. `associatedtype` (Generics for Protocols)

Protocols cannot use `<T>` directly; instead, they use `associatedtype` as a placeholder type that each conforming type defines.

```swift
protocol Cache {
    associatedtype Item
    mutating func save(_ item: Item)
}

struct StringCache: Cache {
    mutating func save(_ item: String) { // Swift infers Item = String
        print("Saved: \(item)")
    }
}

```

#### 6. Real-World Use Case: Dependency Injection & Testing

Protocols let you swap a real network service for a fake mock during unit tests without changing your ViewModel.

```swift
protocol AuthService {
    func login() -> Bool
}

struct MockAuthService: AuthService {
    func login() -> Bool { true } // Instant, predictable result for tests
}

class LoginViewModel {
    private let service: AuthService
    init(service: AuthService) { self.service = service }
}

```

---

### Common Interview Follow-Up: Protocol vs. Class Inheritance

| Feature | Protocol | Class Inheritance |
| --- | --- | --- |
| **Supported types** | `struct`, `class`, `enum` | `class` only |
| **Multiple adoption** | Yes (conform to many) | No (single superclass only) |
| **Stored properties** | No (only requirements) | Yes |
| **Best for** | Sharing capabilities ("can-do") | Sharing identity ("is-a") |
</details>

---

<details>
<summary><b>Explain Bit more about

```Text
Properties (get / get set) & mutating Methods</b></summary>
```



</details>

---

<details>
<summary><b>Explanation</b></summary>

</details>

---
