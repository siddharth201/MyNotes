
[Chat-GPT Link](https://chatgpt.com/s/t_6b0d6a0d487081919a9e96f1cfff761b)

Hello friend! Let's understand **Generics in Swift** from the basics, with simple examples and then connect them to our previous SwiftUI `ReusableList` example.

Generics are one of the most important Swift concepts, especially when building reusable components, repositories, networking layers, and data structures.

# **1. What are Generics in Swift?**

Generics allow us to write **reusable code that works with different data types without duplicating implementation.**

Let's understand with a simple example.

Suppose we want to create a function that swaps two values.

Without Generics, we might write separate functions:

```
func swapInt(_ a: inout Int, _ b: inout Int) {
    let temp = a
    a = b
    b = temp
}

func swapString(_ a: inout String, _ b: inout String) {
    let temp = a
    a = b
    b = temp
}
```

What's the problem?

The logic is exactly the same. Only the data type is different.

Imagine writing separate functions for:

- Int
- String
- Double
- Float
- Bool
- Custom Models

This creates unnecessary code duplication.

**Can we write one function that works with all these types?**

Yes! That's where Generics come into the picture.

# **2. Your first Generic function**

Let's rewrite the previous example using Generics.

```

func swapValues<T>(_ a: inout T, _ b: inout T) {

    let temp = a
    a = b
    b = temp
}

// Integer example
var first = 10
var second = 20

swapValues(&first, &second)

print(first)  // 20
print(second) // 10

// String example
var name1 = "Rahul"
var name2 = "Amit"

swapValues(&name1, &name2)

print(name1) // Amit
print(name2) // Rahul

```

One function, multiple data types

### **Let's understand&#x20;**`<T>`

```
func swapValues<T>
```

Here:

- `T` is a placeholder for a data type.
- When we call the function, Swift determines the actual type.
- The same function works with different types.
- Swift ensures type safety at compile time.

For example:

```
swapValues(&first, &second)
```

Swift infers `T` as `Int`.

When we call:

```
swapValues(&name1, &name2)
```

Swift infers `T` as `String`.

**Important:** `T` is not a keyword. You can use any valid type parameter name, although `T` is a common convention.

# **3. Generic Function vs Normal Function**

| Normal function                       | Generic function            |
| ------------------------------------- | --------------------------- |
| Works with specific types             | Works with multiple types   |
| May require duplicate implementations | One reusable implementation |
| Type is explicitly defined            | Type can be inferred        |
| Type-safe                             | Type-safe                   |

# **4. Generic Types (Generic Classes and Structs)**

Generics are not limited to functions.

We can also create generic classes, structs and enums.

Let's create a simple reusable container.

**Example: Generic Box**

```

struct Box<T> {

    var value: T

    func getValue() -> T {
        return value
    }
}

// Integer Box
let intBox = Box(value: 100)

print(intBox.getValue()) // 100

// String Box
let stringBox = Box(value: "Hello Swift")

print(stringBox.getValue()) // Hello Swift

// Double Box
let doubleBox = Box(value: 99.99)

print(doubleBox.getValue()) // 99.99

```

Here, `Box<T>` can hold any type of value.

When we create:

```
let intBox = Box(value: 100)
```

Swift understands that `T = Int`.

When we create:

```
let stringBox = Box(value: "Hello Swift")
```

Swift understands that `T = String`.

The important point is that once the type is inferred, the box is type-safe. An integer box cannot suddenly hold a string.

# **5. Generic Constraints**

Now let's understand a very important concept.

Can we perform addition on two generic values?

Consider:

```
func add<T>(_ a: T, _ b: T) -> T {
    return a + b
}
```

Compilation error

Why?

Because Swift doesn't know whether `T` supports the `+` operator.

For example, some custom types might not support addition.

We need to tell Swift that our generic type must conform to a particular protocol.

This is called **Generic Constraints**.

### **Example**

```
func add<T: Numeric>(_ a: T, _ b: T) -> T {
    return a + b
}

print(add(10, 20))       // 30
print(add(10.5, 20.5))   // 31.0
```

Here:

```
T: Numeric
```

Means `T` must conform to the `Numeric` protocol.

Now Swift knows that the `+` operator is supported.

Other examples of constraints:

| Constraint        | Purpose                                       |
| ----------------- | --------------------------------------------- |
| `T: Equatable`    | Compare values using `==`                     |
| `T: Comparable`   | Compare values using `<`, `>`                 |
| `T: Hashable`     | Use values as dictionary keys or set elements |
| `T: Identifiable` | Provide unique identity                       |
| `T: Codable`      | Support encoding and decoding                 |

# **6. Generic Types in Real-World iOS Development**

Now let's connect Generics with something you will commonly encounter in production iOS applications.

Suppose you are developing a banking application.

You have multiple API responses:

- User response
- Transaction response
- Account response
- Card response

Instead of creating separate networking response wrappers, you can create one generic API response.

### **Example: Generic API Response**

```

struct APIResponse<T: Decodable>: Decodable {

    let success: Bool
    let message: String
    let data: T
}

// User Model
struct User: Decodable {
    let id: Int
    let name: String
}

// Transaction Model
struct Transaction: Decodable {
    let id: Int
    let amount: Double
}

```

Now the same API response structure can represent different models.

```
let userResponse: APIResponse<User>

let transactionResponse: APIResponse<Transaction>
```

Both use the same generic structure.

Only the actual data type changes.

This is extremely useful when designing networking layers and repository abstractions.

# **7. Connecting Generics to our previous SwiftUI ReusableList**

Remember our previous example?

We created:

```
struct ReusableList<Data, RowContent>: View
where Data: RandomAccessCollection,
      Data.Element: Identifiable,
      RowContent: View {

    let data: Data
    let rowContent: (Data.Element) -> RowContent

    var body: some View {
        List(data) { item in
            rowContent(item)
        }
    }
}
```

Let's understand why Generics were necessary here.

Suppose we have five screens:

**Users Screen**

Rahul Sharma

Active

Amit Verma

Active

**Products Screen**

iPhone

**₹80,000**

MacBook

**₹1,50,000**

**Transactions Screen**

UPI Payment

**₹500**

Shopping

**₹2,000**

Different models and row designs, same underlying List component.

Without Generics, we would likely need different List components for different model types.

With Generics:

- `Data` accepts different collections.
- `Data.Element` represents the individual model.
- `RowContent` represents the UI returned for each row.
- `Identifiable` ensures every row has a stable identity.

That's why Generics are so powerful in SwiftUI.

# **8. Interview questions to remember**

**Q1. What are Generics in Swift?**

Generics allow us to write flexible and reusable functions, structures, classes and enums that work with different data types while maintaining compile-time type safety.

**Q2. What is the advantage of Generic Constraints?**

They restrict generic types to specific protocols or types, allowing us to use only the operations supported by those constraints.

**Q3. Is&#x20;**`T`**&#x20;a reserved keyword?**

No. It is a conventional name for a generic type parameter.

**Q4. Can we use Generics with protocols?**

Protocols can declare associated types, which provide generic-like flexibility. However, protocols themselves cannot directly be declared as generic types in Swift.

# **9. Practice exercise**

Try implementing this yourself.

Create a generic function named `findElement` that:

1. Accepts an array of values.
2. Accepts a value to search for.
3. Returns `true` if the value exists.
4. Returns `false` otherwise.

Hint: Use `Equatable` as a generic constraint.

Expected usage:

```
print(findElement([10, 20, 30], 20))
// true

print(findElement(["Swift", "UIKit"], "Flutter"))
// false
```

**Your challenge**

SWIFT CODE EDITOR

func findElement\<T: Equatable>(\_ array: [T], \_ value: T) -> Bool {\<br>    // Write your implementation\<br>}

Review my solution

**My suggestion:** Before moving to advanced SwiftUI reusable components, make sure you understand these four things: Generic Functions, Generic Types, Generic Constraints, and Protocol Associated Types. These concepts will help you understand production-level SwiftUI architecture much more easily.
