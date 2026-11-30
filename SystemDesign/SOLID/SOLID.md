
[Chat-GPT Complete](https://chatgpt.com/share/6b0d163a-cdf4-83ee-b9a6-92720f346e27)
[Chat-GPT Link](https://chatgpt.com/s/t_6b0d094ccb108191abb82e1a1e7d9cb3)


Absolutely, friend! Let's refine our SOLID tutorial with technically accurate definitions. We'll avoid saying that every principle applies only to classes. In Swift, we work with classes, structs, enums, actors, protocols and functions.

# **SOLID Principles in Swift – Simple Explanation**

SOLID is a set of five software design principles that help us write code that is:

- Easy to understand.
- Easy to maintain.
- Easy to extend.
- Easy to test.
- Less tightly coupled.

Let's understand each principle with simple real-world examples and Swift code.

# **1. S – Single Responsibility Principle (SRP)**

One reason to change

**Definition:** A software module should have one, and only one, reason to change.

Here, a module can be a class, struct, enum, actor, function or component.

### **Understand with a real-life example**

Imagine one employee is responsible for:

- Writing code.
- Managing salaries.
- Testing applications.
- Handling customer support.

If any of these responsibilities change, that employee's work is affected.

Similarly, if one software module handles multiple unrelated responsibilities, it becomes difficult to maintain.

### **Bad example**

```
struct UserManager {

    func registerUser() {
        print("Register user")
    }

    func saveUser() {
        print("Save user to database")
    }

    func sendEmail() {
        print("Send welcome email")
    }
}
```

What's wrong?

This struct has three different responsibilities:

1. User registration.
2. Database operations.
3. Email communication.

### **Good example**

Separate responsibilities into focused modules.

```
struct UserRegistration {
    func registerUser() {
        print("User registered")
    }
}

struct UserRepository {
    func saveUser() {
        print("User saved")
    }
}

struct EmailService {
    func sendEmail() {
        print("Email sent")
    }
}
```

Now each module has a clear responsibility.

**Important:** SRP doesn't mean one module can have only one method.

For example:

```
struct UserValidator {

    func validateEmail() {}

    func validatePassword() {}

    func validatePhoneNumber() {}
}
```

This is perfectly fine because all three methods are related to user validation.

**iOS examples:**

- `NetworkManager` – Networking.
- `UserRepository` – Data management.
- `UserValidator` – Input validation.
- `LoginViewModel` – Login screen presentation logic.

**Interview answer:**

"Single Responsibility Principle states that a software module should have one, and only one, reason to change. A module could be a class, struct, actor or function. I follow this principle by separating unrelated responsibilities into focused components."

# **2. O – Open/Closed Principle (OCP)**

Extend without modifying

**Definition:** Software entities should be open for extension but closed for modification.

### **Understand with a real-life example**

Imagine your banking application supports:

- UPI payments.
- Credit Card payments.
- Debit Card payments.

Tomorrow, the business asks you to support Apple Pay.

Should you modify your existing payment logic every time a new payment method is introduced?

Ideally, no.

We should be able to add new functionality without repeatedly changing existing tested code.

### **Bad example**

```
struct PaymentManager {

    func pay(type: String) {

        if type == "UPI" {
            print("UPI payment")
        }
        else if type == "Card" {
            print("Card payment")
        }
    }
}
```

Problem: Every new payment method requires modifying `PaymentManager`.

### **Good example**

First, create a protocol.

```
protocol PaymentMethod {
    func pay()
}
```

Create different implementations.

```
struct UPIPayment: PaymentMethod {
    func pay() {
        print("UPI payment")
    }
}

struct CardPayment: PaymentMethod {
    func pay() {
        print("Card payment")
    }
}

struct ApplePay: PaymentMethod {
    func pay() {
        print("Apple Pay payment")
    }
}
```

Now create a payment manager.

```
struct PaymentManager {

    func makePayment(using method: PaymentMethod) {
        method.pay()
    }
}
```

Usage:

```
let manager = PaymentManager()

manager.makePayment(using: UPIPayment())
manager.makePayment(using: CardPayment())
manager.makePayment(using: ApplePay())
```

Notice that we introduced Apple Pay without modifying `PaymentManager`.

**iOS examples:**

- Different payment providers.
- Multiple authentication methods.
- Different notification providers.
- Supporting new analytics providers.

**Interview answer:**

"Open/Closed Principle states that software entities should be open for extension but closed for modification. In Swift, I use protocols and protocol-oriented design to introduce new functionality without unnecessarily modifying existing implementations."

# **3. L – Liskov Substitution Principle (LSP)**

Replace without breaking

**Definition:** Objects of a subtype should be replaceable with objects of their base type without breaking the expected behaviour of the application.

### **Understand with a real-life example**

Imagine you have a parent type called Bird.

You assume every bird can fly.

But a penguin cannot fly!

If your application expects every Bird to fly, substituting a Penguin will break the expected behaviour.

### **Bad example**

```
class Bird {

    func fly() {
        print("Bird is flying")
    }
}

class Sparrow: Bird {}

class Penguin: Bird {}
```

Now:

```
let bird: Bird = Penguin()
bird.fly()
```

The code compiles, but the behaviour is incorrect.

### **Good example**

Separate common behaviour from optional behaviour.

```
class Bird {

    func eat() {
        print("Bird is eating")
    }
}

protocol Flyable {
    func fly()
}

class Sparrow: Bird, Flyable {

    func fly() {
        print("Sparrow is flying")
    }
}

class Penguin: Bird {}
```

Now:

- Sparrow can eat and fly.
- Penguin can eat but cannot fly.

We no longer force Penguin to support flying.

**iOS examples:**

- Subclasses should honour the behaviour promised by their base class.
- Custom collection types should respect expected collection behaviour.
- Avoid inheritance when the child cannot correctly support the parent's contract.

**Interview answer:**

"Liskov Substitution Principle states that a subtype should be usable wherever its base type is expected without changing the correctness of the application. I follow it by avoiding incorrect inheritance and using protocols to represent optional behaviours."

# **4. I – Interface Segregation Principle (ISP)**

Small and focused interfaces

**Definition:** Clients should not be forced to depend on methods they don't use.

In Swift, we generally implement this principle using protocols.

### **Understand with a real-life example**

Imagine you have a simple printer.

It can print documents but cannot scan or fax.

Should we force it to support all three operations?

No!

### **Bad example**

```
protocol Machine {

    func printDocument()
    func scanDocument()
    func faxDocument()
}
```

Now a simple printer must implement unnecessary methods.

```
struct SimplePrinter: Machine {

    func printDocument() {
        print("Printing")
    }

    func scanDocument() {
        // Not supported
    }

    func faxDocument() {
        // Not supported
    }
}
```

### **Good example**

Divide the large protocol into smaller protocols.

```
protocol Printable {
    func printDocument()
}

protocol Scannable {
    func scanDocument()
}

protocol Faxable {
    func faxDocument()
}
```

Now:

```
struct SimplePrinter: Printable {

    func printDocument() {
        print("Printing")
    }
}
```

A multifunction printer can implement all three protocols.

```
struct MultiFunctionPrinter:
    Printable, Scannable, Faxable {

    func printDocument() {}
    func scanDocument() {}
    func faxDocument() {}
}
```

**iOS examples:**

- Separate `LoginService` and `PaymentService` protocols.
- Separate protocols for reading and writing repository data.
- Avoid huge protocols containing unrelated methods.

**Interview answer:**

"Interface Segregation Principle states that clients should not depend on methods they don't use. In Swift, I follow this by creating small, focused protocols rather than forcing types to conform to large protocols containing unrelated methods."

# **5. D – Dependency Inversion Principle (DIP)**

Depend on abstraction

**Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions.

Let's understand this with an iOS example.

Imagine you have a LoginViewModel that directly creates an APIService.

### **Bad example**

```
class APIService {

    func login() {
        print("API login")
    }
}

class LoginViewModel {

    private let service = APIService()

    func login() {
        service.login()
    }
}
```

Problem:

`LoginViewModel` is tightly coupled to `APIService`.

What if you want to:

- Use a mock service for unit testing?
- Replace the API implementation?
- Use another authentication mechanism?

You will have to modify the ViewModel.

### **Good example**

**Step 1: Create an abstraction.**

```
protocol LoginService {
    func login()
}
```

**Step 2: Create the actual implementation.**

```
class APIService: LoginService {

    func login() {
        print("API login")
    }
}
```

**Step 3: Inject the dependency.**

```
class LoginViewModel {

    private let service: LoginService

    init(service: LoginService) {
        self.service = service
    }

    func login() {
        service.login()
    }
}
```

**Step 4: Provide the dependency from outside.**

```
let viewModel = LoginViewModel(
    service: APIService()
)

viewModel.login()
```

For testing, we can inject a mock.

```
class MockLoginService: LoginService {

    func login() {
        print("Mock login")
    }
}

let testViewModel = LoginViewModel(
    service: MockLoginService()
)
```

Notice that `LoginViewModel` doesn't care whether it receives a real API service or a mock service.

It only depends on the `LoginService` abstraction.

**iOS examples:**

- Dependency Injection in MVVM.
- Clean Architecture.
- Repository pattern.
- Unit testing with mock dependencies.

**Interview answer:**

"Dependency Inversion Principle states that high-level and low-level modules should depend on abstractions rather than concrete implementations. In iOS, I use protocols and dependency injection to achieve loose coupling, flexibility and better testability."

# **SOLID – Quick Interview Revision**

| Principle | Simple meaning             | Swift approach            |
| --------- | -------------------------- | ------------------------- |
| S – SRP   | One reason to change       | Separate responsibilities |
| O – OCP   | Extend without modifying   | Protocols, polymorphism   |
| L – LSP   | Replace without breaking   | Correct inheritance       |
| I – ISP   | Don't force unused methods | Small protocols           |
| D – DIP   | Depend on abstractions     | Protocols, DI             |

# **Important interview distinction**

These three principles are often confused:

| Principle | Main question                                                |
| --------- | ------------------------------------------------------------ |
| SRP       | Is this module doing unrelated jobs?                         |
| ISP       | Is this protocol forcing unnecessary methods?                |
| DIP       | Is this module tightly coupled to a concrete implementation? |

For example, consider a `LoginViewModel`:

- SRP: It shouldn't handle database management and email sending.
- ISP: It shouldn't depend on a huge protocol containing unrelated operations.
- DIP: It should depend on a `LoginService` abstraction rather than directly creating `APIService`.

# **Test your understanding**

Let's check whether you can identify these principles in real iOS scenarios.

**SOLID interview quiz**

0/5

**1. A struct handles API calls, database operations and email sending. Which principle is violated?**

SRP

OCP

LSP

DIP



**2. You introduce a new payment provider without modifying PaymentManager.**

ISP

LSP

OCP

SRP



**3. A subclass changes the expected behaviour of its parent and breaks the application.**

DIP

LSP

ISP

SRP



**4. A type must implement five methods even though it only needs one.**

OCP

DIP

ISP

LSP



**5. A ViewModel receives a service through initializer injection using a protocol.**

SRP

DIP

OCP

LSP



Check answers

**My recommendation for interview preparation:** Learn these five principles through examples rather than memorizing definitions. Interviewers are more interested in whether you can identify a design problem and improve it than whether you can recite SOLID's full form.
