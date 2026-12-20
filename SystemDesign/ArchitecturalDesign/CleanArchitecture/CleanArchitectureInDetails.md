
<details>
<summary><b>In Clean Architecture We have Presentation(View, ViewModels), Domain(Entity, UseCases, Repository protocols etc) and Data(Model, API Services, Repository Implementations, DTOs etc)

Can you help me understand who keeps whoose object/reference and how they are connected?</b></summary>

In Clean Architecture, all references follow one strict law—the **Dependency Rule**: both the **Presentation** and **Data** layers point **inward** toward the **Domain** layer. The Domain layer sits in the center and holds **zero** references to Presentation or Data.

![Image](https://github.com/siddharth201/MyNotes/blob/main/miscellaneous/1.Images/images.png)

Notice the two different arrow directions in the diagram above:

* **Dependency Rule (compile-time references):** Always points inward toward the `Entity` and `Use case`.
* **Data Flow (runtime execution):** Moves freely from the UI down to the Data source and back up, crossing boundaries without breaking the dependency rule.

---

### Who Holds Whose Reference?

Every object only holds a reference to the next piece it needs—never the other way around.

| Layer | Component | Holds Reference To | Knows About |
| --- | --- | --- | --- |
| **Presentation** | **View** | `ViewModel` | UI state, user events |
| **Presentation** | **ViewModel** | `UseCase` (usually via protocol) | `Entities` (to map into UI state) |
| **Domain** | **UseCase** | `Repository Protocol` (interface) | `Entities`, business rules |
| **Domain** | **Repository Protocol** | *Nothing* | `Entities` only |
| **Domain** | **Entity** | *Nothing* | Pure business data/logic |
| **Data** | **Repository Implementation** | `API Service`, `Local DB`, `Mappers` | `Repository Protocol` (conforms to it), `DTOs`, `Entities` |
| **Data** | **API Service** | Networking client (e.g., URLSession, Retrofit) | `DTOs` / Data Models only |

---

### How Are They Connected? (Dependency Inversion)

The most common point of confusion is: **If `UseCase` (Domain) cannot import `Repository Implementation` (Data), how does it call it?**

The answer is **Dependency Inversion** paired with **Dependency Injection (DI)**:

1. **Domain defines the contract:** The Domain layer declares `UserRepositoryProtocol`. The `FetchUserUseCase` holds a reference to that *protocol*, not a concrete class.
2. **Data fulfills the contract:** The Data layer imports Domain and creates `UserRepositoryImpl`, which conforms to `UserRepositoryProtocol`.
3. **The Composition Root wires them together:** At the very top of your app (e.g., `AppDelegate`, `SceneDelegate`, or a DI Container like Hilt/Swinject), there is one place that is allowed to see **all three layers**. It creates the concrete objects from the bottom up and injects them into each other.

```swift
// Composition Root (the ONLY place that knows about all layers)
let apiService = UserAPIService()                                // Data
let repository = UserRepositoryImpl(apiService: apiService)      // Data (conforms to Domain protocol)
let useCase    = FetchUserUseCase(repository: repository)        // Domain (only sees the protocol)
let viewModel  = ProfileViewModel(fetchUserUseCase: useCase)     // Presentation
let view       = ProfileView(viewModel: viewModel)               // Presentation

```

Because `UserRepositoryImpl` is passed in as a `UserRepositoryProtocol`, the `UseCase` can execute data-layer code at runtime without ever having a compile-time reference to the Data layer.

---

### What Happens During a Single User Action?

Here is how a single button tap ("Load Profile") travels through those references and back:

1. **View → ViewModel:** The View calls `viewModel.loadProfile()`.
2. **ViewModel → UseCase:** The ViewModel calls `fetchUserUseCase.execute(id: 42)`.
3. **UseCase → Repository Protocol:** The UseCase calls `repository.getUser(id: 42)` through its protocol reference.
4. **Repository Implementation → API Service:** At runtime, `UserRepositoryImpl` handles the call and asks `apiService.fetchUserDTO(id: 42)` for raw JSON/network data.
5. **Data Mapping (DTO → Entity):** The API Service returns a `UserDTO` to the Repository Implementation. The Repository maps that `UserDTO` into a clean Domain `User` **Entity** so networking details never leak into the Domain.
6. **Return Trip:** The `User` Entity travels back up: `Repository` → `UseCase` → `ViewModel`.
7. **UI Update:** The `ViewModel` formats the `User` Entity into UI-ready state (e.g., formatting dates or currency strings) and updates the `View`.

</details>

---

<details>
<summary><b>I am sharing a URL and its JSON response I want to create a demo app where I will use this url to hit api using modern concurrency and networking , and show the list 

Explain Properly How Clean Architecture is being used so that it can be clear for once an all


- Clean Architecture
- Pagination


url: https://api.github.com/users

</b></summary>


</details>
