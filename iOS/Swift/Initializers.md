
[Chat-GPT Link](https://chatgpt.com/s/t_6b210ce2c9488191ba3ba275c8879476)

# **Initializers in Swift – Complete Guide with Runnable Examples**

An **initializer** in Swift is a special method responsible for preparing an instance of a class, structure or enumeration for use.

In simple words:

Whenever we create an object or value, its stored properties must have valid initial values. An initializer ensures that this happens.

In Swift, initializers are written using the `init` keyword.

## **1. Why do we need Initializers?**

Imagine we are creating a banking application and have a `BankAccount` structure.

```
struct BankAccount {
    var accountHolder: String
    var balance: Double
}
```

We can create an instance like this:

```
let account = BankAccount(
    accountHolder: "Siddharth",
    balance: 5000
)
```

Here, Swift automatically provides a memberwise initializer.

But what if we want to initialize the account with a default balance?

Or validate the initial balance?

Or require an account holder's name?

That's where custom initializers become useful.

## **2. Default Initializer**

If all stored properties have default values, Swift can provide a default initializer.

```
struct User {

    var name = "Guest"
    var age = 18
}

let user = User()

print(user.name) // Guest
print(user.age)  // 18
```

Here, `User()` creates an instance without passing any arguments.

**Important:** A default initializer is available when all stored properties have default values and no custom initializer has suppressed it.

## **3. Memberwise Initializer**

For structures, Swift automatically provides a memberwise initializer when applicable.

```
struct Employee {

    var name: String
    var age: Int
    var salary: Double
}

let employee = Employee(
    name: "Rahul",
    age: 28,
    salary: 50000
)

print(employee.name)
print(employee.age)
print(employee.salary)
```

Swift generates an initializer conceptually similar to:

```
init(
    name: String,
    age: Int,
    salary: Double
)
```

You don't have to write it yourself.

### **What if we provide default values?**

```
struct Employee {

    var name: String
    var age: Int = 25
    var department: String = "IT"
}

let employee = Employee(name: "Rahul")

print(employee.name)       // Rahul
print(employee.age)        // 25
print(employee.department) // IT
```

The memberwise initializer can use default values for omitted properties.

**Interview point:** Classes do not automatically receive the same memberwise initializer that structures receive.

## **4. Custom Initializer**

We can create our own initializer to control how an instance is initialized.

```
struct BankAccount {

    var accountHolder: String
    var balance: Double

    init(accountHolder: String) {
        self.accountHolder = accountHolder
        self.balance = 0
    }
}

let account = BankAccount(accountHolder: "Siddharth")

print(account.accountHolder) // Siddharth
print(account.balance)       // 0.0
```

Here:

```
init(accountHolder: String)
```

is our custom initializer.

We are initializing `balance` to zero automatically.

### **What is&#x20;**`self`**&#x20;in an initializer?**

`self` refers to the current instance being initialized.

Consider:

```
init(name: String) {
    self.name = name
}
```

- `name` on the right side is the initializer parameter.
- `self.name` on the left side is the stored property.

We use `self` to distinguish between a property and a parameter with the same name.

## **5. Initializer with Argument Labels**

Swift allows us to define external argument labels and internal parameter names.

```
struct Employee {

    var name: String
    var salary: Double

    init(employeeName name: String, salary: Double) {
        self.name = name
        self.salary = salary
    }
}

let employee = Employee(
    employeeName: "Rahul",
    salary: 50000
)

print(employee.name)
```

Here:

```
employeeName name: String
```

- `employeeName` is the external argument label.
- `name` is the internal parameter name.

We can also use `_` to remove an external argument label.

```
struct Rectangle {

    var width: Double
    var height: Double

    init(_ width: Double, _ height: Double) {
        self.width = width
        self.height = height
    }
}

let rectangle = Rectangle(10, 20)
```

This is useful when you want to make initialization syntax concise.

## **6. Failable Initializer (**`init?`**)**

Important for interviews

Sometimes initialization may fail because the provided input is invalid.

In such situations, Swift provides failable initializers.

A failable initializer uses `init?` and returns an optional instance.

### **Example: Bank Account**

```
struct BankAccount {

    let accountNumber: String

    init?(accountNumber: String) {

        guard accountNumber.count == 10 else {
            return nil
        }

        self.accountNumber = accountNumber
    }
}

let account1 = BankAccount(
    accountNumber: "1234567890"
)

let account2 = BankAccount(
    accountNumber: "12345"
)

print(account1 as Any)
print(account2 as Any)
```

Output conceptually:

```
Optional(BankAccount(accountNumber: "1234567890"))
nil
```

Why?

- First account has 10 characters, so initialization succeeds.
- Second account has only 5 characters, so initialization fails.

### **Why does it return Optional?**

Because the instance may or may not be created.

```
let account = BankAccount(accountNumber: "12345")

if let account {
    print("Account created: \(account.accountNumber)")
} else {
    print("Invalid account number")
}
```

### **Interview question: Can a failable initializer return nil?**

Yes. A failable initializer returns `nil` when the object cannot be initialized successfully.

## **7. Non-Failable vs Failable Initializers**

| Non-failable                                                   | Failable                       |
| -------------------------------------------------------------- | ------------------------------ |
| `init()`                                                       | `init?()`                      |
| Always completes initialization or throws if declared `throws` | Can fail by returning `nil`    |
| Returns an instance                                            | Returns an optional instance   |
| Used when initialization is expected to succeed                | Used when input may be invalid |

There is also `init!`, called an implicitly unwrapped failable initializer. It can fail, but its result is implicitly unwrapped. Use it cautiously because failure can cause a runtime error.

## **8. Throwing Initializer (**`init throws`**)**

A throwing initializer is useful when initialization can fail with a meaningful error.

Unlike `init?`, it provides a specific error describing the failure.

```
enum AccountError: Error {
    case invalidBalance
}

struct BankAccount {

    var balance: Double

    init(balance: Double) throws {

        guard balance >= 0 else {
            throw AccountError.invalidBalance
        }

        self.balance = balance
    }
}

do {
    let account = try BankAccount(balance: -500)
    print(account.balance)
} catch {
    print("Account initialization failed: \(error)")
}
```

**Remember:**

- `init?` → Failure represented by `nil`.
- `init throws` → Failure represented by an error.

## **9. Convenience Initializer**

A convenience initializer is an additional initializer that delegates initialization to another initializer of the same class.

Important for class-based initialization

It is available only for classes.

Example:

```
class Employee {

    var name: String
    var department: String
    var salary: Double

    // Designated initializer
    init(
        name: String,
        department: String,
        salary: Double
    ) {
        self.name = name
        self.department = department
        self.salary = salary
    }

    // Convenience initializer
    convenience init(name: String) {

        self.init(
            name: name,
            department: "IT",
            salary: 30000
        )
    }
}

let employee1 = Employee(
    name: "Rahul",
    department: "Finance",
    salary: 50000
)

let employee2 = Employee(name: "Siddharth")

print(employee1.department) // Finance
print(employee2.department) // IT
```

### **Why do we need convenience initializers?**

Suppose we have a class with five properties.

We may want to provide:

- A full initializer where the caller supplies all values.
- A simpler initializer that supplies default values for some properties.

Instead of duplicating initialization logic, the convenience initializer calls the designated initializer using `self.init()`.

### **Designated vs Convenience Initializer**

| Designated Initializer                                | Convenience Initializer                         |
| ----------------------------------------------------- | ----------------------------------------------- |
| Primary initializer of a class                        | Secondary initializer                           |
| Initializes all properties introduced by its class    | Delegates to another initializer                |
| Calls superclass designated initializer when required | Must call another initializer of the same class |
| Written using `init`                                  | Written using `convenience init`                |

**Remember:** A convenience initializer must delegate to another initializer in the same class, ultimately reaching a designated initializer.

## **10. Designated Initializer and Inheritance**

Let's understand this with inheritance.

```
class Person {

    var name: String

    init(name: String) {
        self.name = name
    }
}

class Employee: Person {

    var employeeID: Int

    init(name: String, employeeID: Int) {

        self.employeeID = employeeID

        super.init(name: name)
    }
}

let employee = Employee(
    name: "Rahul",
    employeeID: 101
)

print(employee.name)
print(employee.employeeID)
```

Here:

- `Person` is the superclass.
- `Employee` is the subclass.
- `Employee` initializes its own stored property.
- Then it calls `super.init(name:)` to initialize the inherited property.

### **Why do we call&#x20;**`super.init()`**?**

Because the superclass is also responsible for initializing its own stored properties.

The complete object must be initialized, including inherited properties.

## **11. Two-Phase Initialization in Swift**

Very important interview concept

Swift uses a two-phase initialization process for class instances.

The purpose is to ensure that every stored property is initialized before the instance is used.

### **Phase 1 – Initialize Stored Properties**

Each class initializes the properties it introduces.

The subclass initializes its own properties, then delegates to its superclass.

This continues until the root superclass has initialized its properties.

### **Phase 2 – Customize the Initialized Instance**

Once phase 1 is complete, each class can further customize its instance.

For example:

- Modify properties.
- Call instance methods.
- Access `self`.
- Perform additional setup.

### **Example**

```
class Person {

    var name: String

    init(name: String) {

        self.name = name

        print("Person initialized")
    }
}

class Employee: Person {

    var employeeID: Int

    init(name: String, employeeID: Int) {

        // Phase 1: Initialize subclass property
        self.employeeID = employeeID

        // Delegate to superclass
        super.init(name: name)

        // Phase 2: Customize instance
        print("Employee initialized: \(self.name)")
    }
}

let employee = Employee(
    name: "Rahul",
    employeeID: 101
)
```

Output:

```
Person initialized
Employee initialized: Rahul
```

### **Why does Swift have two phases?**

It prevents an object from being used before all its stored properties have valid initial values.

For example, accessing `self` or calling an instance method before initialization is complete can be unsafe.

## **12. Required Initializer**

A `required` initializer is an initializer that every subclass must implement or inherit.

Example:

```
class Vehicle {

    var brand: String

    required init(brand: String) {
        self.brand = brand
    }
}

class Car: Vehicle {

    var model: String

    init(brand: String, model: String) {

        self.model = model

        super.init(brand: brand)
    }

    required init(brand: String) {

        self.model = "Unknown"

        super.init(brand: brand)
    }
}

let car = Car(brand: "Toyota", model: "Camry")
let anotherCar = Car(brand: "Honda")

print(car.model)         // Camry
print(anotherCar.model)  // Unknown
```

Notice that `Car` must implement the required initializer because it doesn't inherit it automatically.

**Interview question: Why do we use&#x20;**`required`**?**

To ensure that every subclass provides or inherits the required initializer, maintaining a consistent initialization interface across the inheritance hierarchy.

## **13. Overriding Initializers**

A subclass can override a superclass designated initializer to provide its own implementation.

```
class Person {

    var name: String

    init(name: String) {
        self.name = name
    }
}

class Employee: Person {

    override init(name: String) {

        super.init(name: name)

        self.name = "Employee: \(name)"
    }
}

let employee = Employee(name: "Rahul")

print(employee.name)
```

Output:

```
Employee: Rahul
```

Notice the `override` keyword.

It tells Swift that we are replacing the implementation inherited from the superclass.

**Important distinction:**

- `override init(...)`: Overrides an inherited initializer.
- `required init(...)`: Requires subclasses to implement or inherit an initializer.

An initializer can be both `required` and `override` when the situation requires it.

## **14. Initializer Delegation in Structures**

Structures also support initializer delegation, but they don't use designated and convenience initializers.

Example:

```
struct Rectangle {

    var width: Double
    var height: Double

    init(width: Double, height: Double) {

        self.width = width
        self.height = height
    }

    init(side: Double) {

        self.init(
            width: side,
            height: side
        )
    }
}

let rectangle1 = Rectangle(width: 10, height: 20)
let rectangle2 = Rectangle(side: 10)

print(rectangle1.width)  // 10.0
print(rectangle2.height) // 10.0
```

Here:

```
self.init(width: side, height: side)
```

delegates initialization to another initializer of the same structure.

**Remember:** In structures and enumerations, initializers delegate using `self.init()`. The `convenience` keyword is only for class initializers.

## **15. Initialization in Enums**

Enums can also have initializers.

Example:

```
enum PaymentStatus {

    case success
    case pending
    case failed

    init?(statusCode: Int) {

        switch statusCode {

        case 200:
            self = .success

        case 202:
            self = .pending

        case 400:
            self = .failed

        default:
            return nil
        }
    }
}

let status = PaymentStatus(statusCode: 200)

print(status as Any)
```

Here, the failable initializer maps a server status code to an enum case.

This is a useful pattern when converting API values into strongly typed Swift enums.

## **16. Quick Comparison – All Important Initializers**

| Initializer | Syntax                         | Purpose                                  |
| ----------- | ------------------------------ | ---------------------------------------- |
| Default     | `init()`                       | Create with default values               |
| Memberwise  | Generated for eligible structs | Initialize properties through parameters |
| Custom      | `init(...)`                    | Custom initialization logic              |
| Failable    | `init?()`                      | May return nil                           |
| Throwing    | `init(...) throws`             | May throw an error                       |
| Convenience | `convenience init(...)`        | Additional class initializer             |
| Required    | `required init(...)`           | Subclasses must implement or inherit     |
| Overriding  | `override init(...)`           | Override superclass initializer          |

# **17. Important Rules to Remember**

These are useful for interview questions.

**Rule 1: All stored properties must be initialized before initialization completes.**

```
struct User {
    var name: String
    var age: Int

    init(name: String) {
        self.name = name
        self.age = 18
    }
}
```

**Rule 2: A designated initializer in a subclass must initialize its own properties before calling&#x20;**`super.init()`**.**

**Rule 3: A convenience initializer must call another initializer from the same class using&#x20;**`self.init()`**.**

**Rule 4: Structures and enumerations can delegate to their own initializers using&#x20;**`self.init()`**.**

**Rule 5: Classes don't automatically receive memberwise initializers.**

**Rule 6: Defining a custom initializer inside a structure's main declaration suppresses its automatically generated memberwise initializer.**

However, defining the custom initializer in an extension does not suppress the memberwise initializer.

Example:

```
struct User {
    var name: String
    var age: Int
}

extension User {
    init() {
        self.init(name: "Guest", age: 18)
    }
}

let user = User(name: "Rahul", age: 25)
let guest = User()
```

Both initializers are available here.

# **18. Interview Questions – Test Your Understanding**

**Swift Initializers Quiz**

8 questions

**1. Which keyword is used to define an initializer in Swift?**

create

init

initialize

new

**2. Which type automatically receives a memberwise initializer?**

Class

Structure

Protocol

All of these

**3. What does init? return when initialization fails?**

false

0

nil

An error

**4. Which initializer can throw an error?**

init?

convenience init

init throws

required init

**5. Which keyword is used for a secondary class initializer?**

required

convenience

override

static

**6. Where must a convenience initializer delegate?**

super.init() only

self.init()

Both always

Nowhere

**7. What is the purpose of required init?**

Prevent object creation

Require subclasses to implement or inherit it

Make an initializer private

Make initialization asynchronous

**8. How many phases are involved in Swift class initialization?**

One

Two

Three

Four

Submit answers

## **19. What I would prioritize for your iOS interview**

Focus on these six concepts:

1. Default vs Memberwise vs Custom Initializer.
2. Failable Initializer (`init?`) vs Throwing Initializer (`init throws`).
3. Designated vs Convenience Initializer.
4. `required` vs `override`.
5. Two-Phase Initialization.
6. Initializer inheritance and delegation.

**One final interview question worth practicing:**

Suppose a superclass has a designated initializer and a convenience initializer. A subclass inherits from it. Under what conditions will the subclass automatically inherit those initializers?

This tests whether you understand Swift's initializer inheritance rules rather than just memorizing initializer definitions.
