
<details>
<summary><b>What is high level module and low level module</b></summary>

[Chat-GPT Link](https://chatgpt.com/s/t_6b0d052d8f808191b9002174c79968ac)

Great question, friend! This is the most important part of understanding **Dependency Inversion Principle (DIP)**.

Let's understand it using a simple iOS Login example.

# **1. What is a High-Level Module?**

A **High-Level Module** is a component that contains business logic or decides what needs to happen.

In simple words:

It decides **WHAT to do**.

For example, in an iOS banking application:

- LoginViewModel → Handles login flow.
- PaymentViewModel → Handles payment flow.
- OrderManager → Handles order processing.

These are high-level modules because they manage application functionality.

# **2. What is a Low-Level Module?**

A **Low-Level Module** is a component that performs the actual implementation or technical work.

In simple words:

It decides **HOW to do it**.

Examples:

- APIService → Makes API calls.
- DatabaseManager → Saves data.
- EmailService → Sends emails.
- KeychainManager → Stores secure data.

These are low-level modules because they provide the actual technical implementation.

# **3. Understand with an iOS Login Example**

Imagine a user clicks the Login button.

The flow looks like this:

High-Level Module

**LoginViewModel**

Decides when and why login should happen

Low-Level Module

**APIService**

Actually communicates with the server

**Backend Server**

Processes login request

### **Bad implementation – DIP violation**

```
class APIService {

    func login() {
        print("Calling Login API")
    }
}

class LoginViewModel {

    private let apiService = APIService()

    func login() {
        apiService.login()
    }
}
```

What's the problem?

`LoginViewModel` (high-level) directly depends on `APIService` (low-level).

Tomorrow, if we replace APIService with MockService or another implementation, we may need to modify LoginViewModel.

This creates tight coupling.

# **4. Good implementation – Following DIP**

Instead of depending directly on a concrete implementation, both modules should depend on an abstraction.

**Step 1: Create a protocol**

```
protocol LoginService {
    func login()
}
```

**Step 2: Low-level module implements the protocol**

```
class APIService: LoginService {

    func login() {
        print("Calling Login API")
    }
}
```

**Step 3: High-level module depends on the protocol**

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

**Step 4: Inject the actual implementation**

```
let viewModel = LoginViewModel(
    service: APIService()
)

viewModel.login()
```

Now our dependency looks like this:

**LoginViewModel**

High-Level

**LoginService**

Abstraction / Protocol

**APIService**

Low-Level Implementation

The important difference is that LoginViewModel doesn't know about APIService. It only knows about LoginService.

We can inject another implementation without changing LoginViewModel.

# **5. Quick comparison**

| High-Level Module       | Low-Level Module                  |
| ----------------------- | --------------------------------- |
| Contains business logic | Contains technical implementation |
| Decides what to do      | Decides how to do it              |
| LoginViewModel          | APIService                        |
| PaymentManager          | PaymentGateway                    |
| OrderManager            | DatabaseRepository                |

# **6. Interview answer**

**Question: What are high-level and low-level modules in Dependency Inversion Principle?**

"High-level modules contain business logic and define what the application should do, whereas low-level modules provide the actual technical implementations.

For example, in an iOS application, LoginViewModel is a high-level module, and APIService is a low-level module.

According to Dependency Inversion Principle, both should depend on abstractions rather than concrete implementations. In Swift, we can achieve this using protocols and dependency injection."

Important interview takeaway

Remember these three things:

1. High-level module = What to do (Business Logic).
2. Low-level module = How to do it (Implementation).
3. DIP = Both depend on abstraction (Protocol), not directly on each other.

**One subtle point:** High-level and low-level are relative concepts, not fixed labels. A component can be high-level relative to one dependency and low-level relative to another.

</details>
