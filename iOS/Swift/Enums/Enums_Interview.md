

<details>
<summary><b>What is Enums in Swift ? How to explain it in interview in Simple way ?</b></summary>

Use **FARMS** — it follows the **exact speaking order** of your answer from start to finish:

* **F — Fixed value type:** Groups a fixed set of related options so the compiler guarantees type safety (no invalid values).
* **A — Associated values:** Can attach custom data directly to each case.
* **R — Raw values:** Can back cases with fixed default values (like `String` or `Int`).
* **M — Methods & computed properties:** Not just simple labels—they can hold behavior and calculated properties.
* **S — State modeling:** Go-to tool for modeling state cleanly and avoiding bug-prone strings or booleans.

---

### How It Flows in the Interview (Left to Right)

Just walk through **F → A → R → M → S** in three natural beats:

1. **What it is (F):** *"In Swift, an enum is a **F**ixed value type that groups related options, so the compiler blocks invalid values."*
2. **What makes it special (A-R-M):** *"They aren't just labels—they support **A**ssociated values, **R**aw values, and **M**ethods or computed properties."*
3. **Why you use it (S):** *"They're my go-to tool for clean **S**tate modeling instead of bug-prone strings or booleans."*

An **Enum** (short for *enumeration*) in Swift defines a common type for a group of related values, allowing you to work with those values in a type-safe way. Unlike enums in C or Java, Swift enums are **first-class value types**—they can hold data, have methods, compute properties, and conform to protocols.

### How to Explain It in an Interview (The 30-Second Pitch)

> "In Swift, an enum is a value type that groups a fixed set of related options—like compass directions or network states—so the compiler guarantees you can't pass an invalid value. What makes Swift enums stand out is that they aren't just simple labels; they can store **associated values** (custom data attached to each case), have **raw values**, and even include **methods and computed properties**. They are my go-to tool for modeling state cleanly and avoiding bug-prone strings or booleans."

---

### 4 Key Points Interviewers Listen For

* **Type Safety:** Instead of passing a string like `"loading"` (which can have typos), you pass `.loading`. The compiler also forces `switch` statements to be exhaustive, so you never miss a case.
* **Value Type:** Just like `struct`, enums are copied when passed around, which makes them thread-safe and predictable.
* **Raw Values:** Every case can be backed by a fixed default value of the same type (like `String` or `Int`), which is useful for JSON parsing or API status codes.
* **Associated Values:** Each case can carry its own custom data of different types. This is the most powerful feature of Swift enums.

---

### A Clean Example to Mention or Write

A great real-world example is modeling a network request state using **associated values**:

```swift
enum NetworkState {
    case loading
    case success(data: String)
    case failure(errorCode: Int, message: String)
}

let currentState = NetworkState.failure(errorCode: 404, message: "Not Found")

switch currentState {
case .loading:
    print("Fetching data...")
case .success(let data):
    print("Received: \(data)")
case .failure(let code, let message):
    print("Error \(code): \(message)")
}

```

### Quick Bonus Tips to Stand Out

* **Mention `CaseIterable`:** Conforming an enum to `CaseIterable` gives you `.allCases`, allowing you to loop through every option easily.
* **Enum vs. Struct:** If an interviewer asks when to use an enum over a struct, say: *"Use a **struct** when an object has multiple properties at the same time (an 'AND' relationship). Use an **enum** when something can only be one of several mutually exclusive states (an 'OR' relationship)."*

</details>

---

<details>
<summary><b>Explain below with small example -
 If an interviewer asks when to use an enum over a struct, say: "Use a struct when an object has multiple properties at the same time (an 'AND' relationship). Use an enum when something can only be one of several mutually exclusive states (an 'OR' relationship).</b></summary>
   
   
 Think of an e-commerce checkout to see the difference clearly.

### Struct = "AND" (All properties exist together)

A `User` needs a name **AND** an email **AND** a shipping address all at the same time.

```swift
struct User {
    let name: String
    let email: String
    let address: String
}

// Holds all 3 values simultaneously
let customer = User(name: "Aarav", email: "aarav@example.com", address: "Mumbai")

```

### Enum = "OR" (Only one state at a time)

A `PaymentMethod` for an order can be a credit card **OR** UPI **OR** cash on delivery—never all three at once.

```swift
enum PaymentMethod {
    case creditCard(number: String)
    case upi(id: String)
    case cashOnDelivery
}

// Holds strictly ONE option at a time
let payment = PaymentMethod.upi(id: "aarav@upi")

```

---

### Why Interviewers Love This Distinction

If you mistakenly use a `struct` for an "OR" relationship, you can accidentally create impossible states:

```swift
// Bad design using a Struct
struct OrderStatus {
    var isPending: Bool
    var isShipped: Bool
    var isCancelled: Bool
}

// Bug: An order can be both shipped AND cancelled at the same time
let badOrder = OrderStatus(isPending: false, isShipped: true, isCancelled: true)

```

Using an `enum` makes that bug impossible at compile time because an order can only be `.pending`, `.shipped`, **OR** `.cancelled`.

</details>

---

<details>
<summary><b>Explain CaseIterable with example</b></summary>

`CaseIterable` is a Swift protocol that automatically generates a collection of all the cases in an enum. By conforming to it, you get a static property called `.allCases`, which lets you loop through every case or count how many cases exist without manually listing them in an array.

### Simple Example

```swift
enum CoffeeSize: String, CaseIterable {
    case small = "Small"
    case medium = "Medium"
    case large = "Large"
}

// 1. Count the total number of cases
print("Total sizes: \(CoffeeSize.allCases.count)") // Output: Total sizes: 3

// 2. Loop through all cases (great for UI pickers or menus)
for size in CoffeeSize.allCases {
    print(size.rawValue)
}
// Output:
// Small
// Medium
// Large

```

### Real-World Use Case (SwiftUI)

`CaseIterable` is commonly used to populate dropdowns, segmented controls, or lists dynamically. If you add `.extraLarge` to the enum later, the UI updates automatically:

```swift
Picker("Select Size", selection: $selectedSize) {
    ForEach(CoffeeSize.allCases, id: \.self) { size in
        Text(size.rawValue)
    }
}

```

### Interview Gotcha to Know

Swift **cannot** automatically synthesize `CaseIterable` for enums that have **associated values** (like `case failure(errorCode: Int)`), because the compiler has no way of knowing every possible value to generate. If you still want `CaseIterable` on such an enum, you must implement `static var allCases` manually.
</details>

---

<details>
<summary><b>Explain AssociatedValues with example</b></summary>

**Associated Values** let you attach custom data directly to individual cases of an enum. Unlike raw values (where every case shares the same fixed type and value), each case with associated values can hold **different types of data**, and that data can change every time you create an instance.

### Simple Example

Continuing with the e-commerce theme, each delivery status needs different information:

```swift
enum DeliveryStatus {
    case processing                                    // No extra data needed
    case shipped(courier: String, trackingId: Int)     // Holds a String and an Int
    case delivered(signedBy: String)                   // Holds a String
}

// Each instance carries its own specific data
let order1 = DeliveryStatus.shipped(courier: "BlueDart", trackingId: 98234)
let order2 = DeliveryStatus.delivered(signedBy: "Aarav")

```

### Reading Associated Values

You extract the attached values using `let` (or `var`) inside a `switch` statement:

```swift
switch order1 {
case .processing:
    print("Order is being packed.")
case .shipped(let courier, let trackingId):
    print("Shipped via \(courier). Tracking ID: \(trackingId)")
case .delivered(let receiver):
    print("Delivered to \(receiver).")
}
// Output: Shipped via BlueDart. Tracking ID: 98234

```

*(Tip: If you only care about one specific case, you can use `if case .delivered(let receiver) = order2 { ... }` instead of a full `switch`.)*

---

### Interview Distinction: Associated Values vs. Raw Values

| Feature | Raw Values | Associated Values |
| --- | --- | --- |
| **When set** | Predefined in the enum declaration | Passed dynamically when creating an instance |
| **Data types** | Must be the **same** type for all cases | Can be **different** types for each case |
| **Use case** | Fixed constants (API keys, status codes) | Dynamic state with payloads (network results, UI states) |

</details>

---

<details>
<summary><b>Why Enums don't have Stored Properties?</b></summary>

Enums in Swift cannot have **instance stored properties** because they are designed to represent a single choice from mutually exclusive states (an **"OR"** relationship), not a container that holds multiple independent values at once (an **"AND"** relationship).

### 3 Reasons to Mention in an Interview

1. **Memory Layout:** Under the hood, an enum is a *tagged union*. Its memory footprint is just big enough to hold a small tag (identifying the active case) plus the largest case's associated value. Unlike a `struct` or `class`, it does not allocate fixed memory slots for shared instance fields.
2. **Design Separation:** If an object needs shared stored data *and* a state, Swift enforces clean separation by having you wrap the `enum` inside a `struct`.
3. **Associated Values Already Handle Case Data:** If data only applies to a specific case, associated values store it without forcing unrelated cases to carry unused properties.

---

### What Enums *Can* Have (Common Interview Gotcha)

While **instance** stored properties are not allowed, enums *can* have:

* **Computed properties:** Calculated dynamically based on `self`.
* **Static stored properties:** Belong to the enum type itself, not to individual instances.

```swift
enum OrderStatus {
    case pending
    case shipped
    
    // ❌ Error: Enums must not contain stored properties
    // var orderId: Int
    
    // ✅ Allowed: Static stored property (belongs to the type)
    static let defaultStatus = OrderStatus.pending
    
    // ✅ Allowed: Computed property (calculated on the fly)
    var isComplete: Bool {
        self == .shipped
    }
}

```

### The Idiomatic Solution: `struct` + `enum`

When you need stored properties alongside enum states, combine them in a `struct`:

```swift
struct Order {
    let orderId: Int          // Stored property (always present)
    var status: OrderStatus   // Enum (mutually exclusive state)
}

```

### The 15-Second Interview Answer

> "Enums can't have instance stored properties because they represent mutually exclusive states rather than a collection of fields. Under the hood, an enum's memory only holds the active case and its associated values. If I need stored data alongside states, I wrap the enum inside a `struct`—and if I just need derived values, I use computed properties or `static` properties."
</details>

---

<details>
<summary><b> Explain 

```swift
enum CoffeeSize: String {
    case small = "Small"
    case medium = "Medium"
    case large = "Large"
}
```
vs

```Swift
enum CoffeeSize {
    case small = "Small"
    case medium = "Medium"
    case large = "Large"
}
```
</b></summary>
  

The first version **compiles**; the second version throws a **compile-time error**.

### Why the Second Version Fails

Swift does not infer a raw value type from the cases. Whenever you assign raw values using `=`, you must explicitly declare the raw type (`String`, `Int`, `Double`, etc.) in the enum header.

```swift
// ❌ Compile Error: Enum case cannot have a raw value if the enum does not have a raw type
enum CoffeeSize {
    case small = "Small"
    case medium = "Medium"
    case large = "Large"
}

```

---

### What `: String` Actually Gives You

Adding `: String` tells the compiler to automatically conform the enum to the `RawRepresentable` protocol, which unlocks two built-in features:

1. **`.rawValue` property:** Read the underlying string from any case.
```swift
let size = CoffeeSize.small
print(size.rawValue) // "Small"

```


2. **Failable initializer `init?(rawValue:)`:** Safely convert a string (like JSON from an API) back into an enum case.
```swift
let valid = CoffeeSize(rawValue: "Medium") // Optional(CoffeeSize.medium)
let invalid = CoffeeSize(rawValue: "Venti") // nil

```



*(Bonus: With `: String`, if you omit `= "..."`, Swift automatically uses the case name itself as the raw value—e.g., `case small` defaults to `"small"`. You only need `= "Small"` here because you want it capitalized.)*

</details>

---
