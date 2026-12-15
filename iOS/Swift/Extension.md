
An **Extension** in Swift lets you add new functionality to an existing `class`, `struct`, `enum`, or `protocol` without modifying its original source code or subclassing it. You can even extend types you don't own, like Swift's `String`, `Int`, or Apple's `UIView`.

### Interview-Friendly Definition (The 30-Second Pitch)

> "In Swift, an extension lets me **plug in** new functionality to any existing type—even built-in types like `String`—without touching its original source code. I can **add** computed properties, methods, and initializers, and use extensions to **conform** to protocols for cleaner code organization. The main rule to remember is that extensions **exclude** stored properties and cannot override existing methods, because they can't alter a type's underlying memory layout."

---

### Mnemonic to Remember It: **PACE**

Follow **P → A → C → E** in exact speaking order:

* **P — Plug in functionality:** Extend existing types without modifying source code or subclassing.
* **A — Add behavior:** Add computed properties, methods, initializers, subscripts, and nested types.
* **C — Conform to protocols:** Group protocol conformances in separate extensions to keep code modular.
* **E — Excludes stored properties & overrides:** No instance stored properties, no property observers on existing properties, and no overriding existing methods.

---

### What Extensions Can vs. Cannot Do

| ✅ Can Do | ❌ Cannot Do |
| --- | --- |
| Add **computed** properties (instance & static) | Add **instance stored** properties |
| Add instance & type **methods** | **Override** existing methods |
| Add **protocol conformance** | Add **designated initializers** or `deinit` to a `class` |
| Add **convenience** initializers (for classes) & custom initializers (for structs) | Add property observers (`willSet`/`didSet`) to existing stored properties |
| Add **subscripts** and **nested types** |  |

---

### 3 Common Use Cases with Examples

#### 1. Extending Built-In Types (Computed Property + Method)

Add helper logic directly to types like `String` or `Double` so your code reads naturally:

```swift
extension String {
    // Computed property
    var isBlank: Bool {
        self.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
    }
    
    // Method
    func truncated(to limit: Int) -> String {
        count > limit ? String(prefix(limit)) + "..." : self
    }
}

print("   ".isBlank)                        // true
print("Swift Extensions".truncated(to: 5))  // "Swift..."

```

#### 2. Clean Code Organization via Protocol Conformance

Instead of dumping everything into one massive class or struct, separate each protocol conformance into its own extension:

```swift
struct Product {
    let name: String
    let price: Double
}

extension Product: CustomStringConvertible {
    var description: String {
        "\(name) — ₹\(price)"
    }
}

let item = Product(name: "Coffee", price: 250)
print(item) // Coffee — ₹250.0

```

#### 3. Preserving a Struct's Memberwise Initializer (Interview Bonus Tip)

If you write a custom `init` directly inside a `struct`, you **lose** Swift's auto-generated memberwise initializer. Putting the custom `init` inside an `extension` lets you keep **both**:

```swift
struct User {
    let name: String
    let role: String
}

extension User {
    // Custom initializer
    init(guestName: String) {
        self.name = guestName
        self.role = "Guest"
    }
}

let admin = User(name: "Siddharth", role: "Admin") // Auto-generated init still works
let guest = User(guestName: "Aarav")               // Custom init also works

```

---

### Common Interview Follow-Up: *Why can't extensions have stored properties?*

> "Because an extension can be added in a different file or module after the original type is already compiled. Adding a stored property would change the type's memory size and layout, which the compiler can't safely recalculate across modules. Computed properties don't take up extra memory per instance, so they are allowed."
