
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
Properties (get / get set) & mutating Methods
```
</b></summary>
  

### 1. Protocol Properties (`{ get }` vs. `{ get set }`)
  
  
In a protocol, properties are **always declared with `var`** —never `let`—because a protocol only defines the **minimum access level**, not whether the property is stored or computed.

* **`{ get }` (Read-only minimum):** The property must be *at least* readable. A conforming type can implement it as a `let` constant, a `var` stored property, or a computed property.
* **`{ get set }` (Read & Write):** The property must be both readable and writable. It **cannot** be a `let` constant or a read-only computed property.

```swift
protocol BankAccount {
    var accountNumber: String { get }    // Must be readable
    var balance: Double { get set }      // Must be readable AND writable
}

struct SavingsAccount: BankAccount {
    let accountNumber: String            // ✅ 'let' satisfies '{ get }'
    var balance: Double                  // ✅ 'var' satisfies '{ get set }'
}

struct DemoAccount: BankAccount {
    var accountNumber: String            // ✅ 'var' ALSO satisfies '{ get }' (extra write access is allowed)
    
    // ✅ Computed property with both get & set satisfies '{ get set }'
    private var _balance: Double = 0
    var balance: Double {
        get { _balance }
        set { _balance = max(0, newValue) }
    }
}

```

| Protocol Requirement | `let` Constant | `var` Stored | Read-Only Computed | Read-Write Computed |
| --- | --- | --- | --- | --- |
| **`{ get }`** | ✅ | ✅ | ✅ | ✅ |
| **`{ get set }`** | ❌ | ✅ | ❌ | ✅ |

**Interview Gotcha:** `{ get }` does **not** mean "must be immutable." It means "must be readable." Also, `{ set }` alone is not valid syntax in Swift.

---

### 2. `mutating` Methods in Protocols

Because `struct` and `enum` are **value types**, their properties cannot be modified inside a normal method. If a protocol method needs to modify `self` (the instance's own properties), you must mark it `mutating` in the protocol definition.

* **For `struct` and `enum`:** You **must** write `mutating` when implementing the method.
* **For `class`:** You **do not** write `mutating`, because classes are reference types and can always modify their properties.

```swift
protocol Switchable {
    var isOn: Bool { get set }
    mutating func toggle()
}

// Value type (Struct) -> MUST use 'mutating'
struct LightSwitch: Switchable {
    var isOn: Bool = false
    
    mutating func toggle() {
        isOn.toggle()
    }
}

// Reference type (Class) -> NO 'mutating' keyword needed
class SmartBulb: Switchable {
    var isOn: Bool = false
    
    func toggle() {
        isOn.toggle()
    }
}

```

**Interview Gotcha:** If you call a `mutating` method on a `struct` instance, that instance must be declared with `var`, not `let`:

```swift
let fixedSwitch = LightSwitch()
// fixedSwitch.toggle()  ❌ Compile Error: cannot use mutating member on immutable value

var workingSwitch = LightSwitch()
workingSwitch.toggle()   // ✅ Works (isOn is now true)

```

If an interviewer asks why `mutating` exists in protocols at all, the clean answer is: *"Protocols support both value types and reference types. Marking a method `mutating` lets structs and enums modify their own state when conforming, while classes simply ignore the keyword."*
  

</details>

---

<details>
<summary><b>Explain Bit more about associatedtype</b></summary>

`associatedtype` is a placeholder for a type inside a protocol. It is Swift's way of making **protocols generic**—the protocol defines the *placeholder*, and each conforming type decides what concrete type fills it in.

### Simple Example: Explicit vs. Inferred

```swift
protocol Container {
    associatedtype Item          // Placeholder type
    mutating func add(_ item: Item)
    var count: Int { get }
}

// 1. Explicit: using 'typealias'
struct IntBox: Container {
    typealias Item = Int
    private var items: [Int] = []
    
    mutating func add(_ item: Int) { items.append(item) }
    var count: Int { items.count }
}

// 2. Inferred: Swift automatically knows Item = String
struct StringBox: Container {
    private var items: [String] = []
    
    mutating func add(_ item: String) { items.append(item) }
    var count: Int { items.count }
}

```

---

### Adding Constraints to `associatedtype`

Just like generics, you can restrict what types are allowed by adding a protocol constraint:

```swift
protocol SearchableBox {
    associatedtype Item: Equatable   // Item MUST conform to Equatable
    func contains(_ item: Item) -> Bool
}

```

This guarantees you can use `==` on `Item` inside the protocol or its extensions.

---

### The #1 Interview Gotcha: Using It as a Type (`some` vs `any`)

Unlike a regular protocol, a protocol with an `associatedtype` isn't a complete type on its own because the compiler doesn't know what `Item` is yet.

```swift
// ❌ Compile Error in Swift 5.7+
// func printCount(box: Container) { ... }

```

In modern Swift, you solve this in one of three ways:

1. **`some Container` (Opaque Type — Preferred):** The compiler knows the exact concrete type at compile time (faster, no boxing overhead).
```swift
func printCount(box: some Container) {
    print(box.count)
}

```


2. **`any Container` (Existential Type):** Used when you need to store *different* conforming types together (like `[any Container]`). Slight runtime cost due to boxing.
```swift
let boxes: [any Container] = [IntBox(), StringBox()]

```


3. **Primary Associated Types (`Container<Int>`):** If you declare `protocol Container<Item>`, you can specify the exact type inline:
```swift
func printIntBox(box: some Container<Int>) {
    print(box.count)
}

```



---

### The 15-Second Interview Answer

> "`associatedtype` is how we make protocols generic in Swift. Instead of using `<T>`, a protocol declares a placeholder type, and each conforming type specifies the concrete type—either explicitly with `typealias` or via type inference. When passing these protocols around as parameters, I use `some` for compile-time performance or `any` when I need a heterogeneous collection."
</details>

---
