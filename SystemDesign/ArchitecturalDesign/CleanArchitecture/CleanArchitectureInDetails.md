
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

Notice a key detail in your JSON response: the `id` values jump from `7` to `17`, and `38` to `45`. Because deleted accounts leave gaps in IDs, GitHub's `/users` endpoint does **not** use `page=1, 2, 3`. It uses **cursor-based pagination** with `since` and `per_page`:

```text
Page 1: https://api.github.com/users?since=0&per_page=30
Page 2: https://api.github.com/users?since=47&per_page=30   // 47 = last user's id from Page 1

```

---

## Architecture Blueprint for This App

Every file belongs to one of three layers plus a **Composition Root** that wires them together:

```text
├── Domain/                     <-- Pure Swift (no SwiftUI, no URLSession, no JSON)
│   ├── Entities/GitHubUser.swift
│   ├── Repositories/UserRepositoryProtocol.swift
│   └── UseCases/FetchUsersUseCase.swift
├── Data/                       <-- Imports Domain; owns JSON, URLSession, Mapping
│   ├── DTOs/GitHubUserDTO.swift
│   ├── Network/GitHubAPIService.swift
│   └── Repositories/UserRepositoryImpl.swift
├── Presentation/               <-- Imports Domain; owns SwiftUI & UI State
│   ├── ViewModels/UsersViewModel.swift
│   └── Views/UsersListView.swift
└── App/                        <-- Composition Root (knows all 3 layers)
    └── GitHubUsersApp.swift

```

---

## 1. Domain Layer (The Center)

The Domain layer only cares about **what your app does**, not where data comes from or how it is drawn.

* **Entity (`GitHubUser`):** Notice your JSON has 19 fields (`gists_url`, `gravatar_id`, `node_id`, etc.), but our UI only needs 4. The Entity strips away API noise and stays `Sendable` so it can safely cross concurrency boundaries.
* **Repository Protocol:** Defines the contract the Domain needs.
* **Use Case:** Encapsulates a single user action (`FetchUsersUseCase`). Even if it looks thin right now, it is where business rules (e.g., filtering out bots, enforcing minimum page size, or combining cache + remote) live without polluting the ViewModel.

```swift
import Foundation

// MARK: - Entity
struct GitHubUser: Identifiable, Equatable, Sendable {
    let id: Int
    let username: String
    let avatarURL: URL?
    let profileURL: URL?
    let isAdmin: Bool
}

// MARK: - Repository Protocol (Boundary to Data Layer)
protocol UserRepositoryProtocol: Sendable {
    func fetchUsers(since lastUserID: Int, perPage: Int) async throws -> [GitHubUser]
}

// MARK: - Use Case
protocol FetchUsersUseCaseProtocol: Sendable {
    func execute(since lastUserID: Int, perPage: Int) async throws -> [GitHubUser]
}

struct FetchUsersUseCase: FetchUsersUseCaseProtocol {
    private let repository: UserRepositoryProtocol

    init(repository: UserRepositoryProtocol) {
        self.repository = repository
    }

    func execute(since lastUserID: Int, perPage: Int = 30) async throws -> [GitHubUser] {
        // Business rule example: clamp page size to valid API limits
        let safePageSize = min(max(perPage, 1), 100)
        return try await repository.fetchUsers(since: lastUserID, perPage: safePageSize)
    }
}

```

**Dependency check:** `Domain` imports only `Foundation`. It has zero knowledge of `Decodable`, `URLSession`, or `SwiftUI`.

---

## 2. Data Layer (Networking, DTOs & Mapping)

The Data layer handles messy real-world details—snake_case JSON keys, HTTP status codes, and query parameters—and translates them into clean Domain entities.

* **Why have both `GitHubUserDTO` and `GitHubUser`?** If GitHub renames `login` to `username` tomorrow, you only update `GitHubUserDTO` and its `toDomain()` mapper. Your Domain and Presentation layers never break.
* **`UserRepositoryImpl`** conforms to `UserRepositoryProtocol` (Dependency Inversion).

```swift
import Foundation

// MARK: - DTO (Matches exact API JSON structure)
struct GitHubUserDTO: Decodable, Sendable {
    let id: Int
    let login: String
    let avatarUrl: String
    let htmlUrl: String
    let siteAdmin: Bool

    enum CodingKeys: String, CodingKey {
        case id
        case login
        case avatarUrl = "avatar_url"
        case htmlUrl = "html_url"
        case siteAdmin = "site_admin"
    }

    // Mapper: Data -> Domain
    func toDomain() -> GitHubUser {
        GitHubUser(
            id: id,
            username: login,
            avatarURL: URL(string: avatarUrl),
            profileURL: URL(string: htmlUrl),
            isAdmin: siteAdmin
        )
    }
}

// MARK: - Network Error
enum NetworkError: LocalizedError, Sendable {
    case invalidURL
    case invalidResponse(statusCode: Int)
    case decodingFailed

    var errorDescription: String? {
        switch self {
        case .invalidURL: return "Failed to construct request URL."
        case .invalidResponse(let code): return "Server returned status code \(code)."
        case .decodingFailed: return "Failed to decode user data."
        }
    }
}

// MARK: - API Service (Modern async/await Networking)
protocol GitHubAPIServiceProtocol: Sendable {
    func fetchUsers(since lastUserID: Int, perPage: Int) async throws -> [GitHubUserDTO]
}

struct GitHubAPIService: GitHubAPIServiceProtocol {
    private let session: URLSession

    init(session: URLSession = .shared) {
        self.session = session
    }

    func fetchUsers(since lastUserID: Int, perPage: Int) async throws -> [GitHubUserDTO] {
        var components = URLComponents(string: "https://api.github.com/users")
        components?.queryItems = [
            URLQueryItem(name: "since", value: String(lastUserID)),
            URLQueryItem(name: "per_page", value: String(perPage))
        ]

        guard let url = components?.url else {
            throw NetworkError.invalidURL
        }

        var request = URLRequest(url: url)
        request.setValue("application/vnd.github+json", forHTTPHeaderField: "Accept")

        let (data, response) = try await session.data(for: request)

        guard let httpResponse = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse(statusCode: -1)
        }
        guard (200...299).contains(httpResponse.statusCode) else {
            throw NetworkError.invalidResponse(statusCode: httpResponse.statusCode)
        }

        do {
            return try JSONDecoder().decode([GitHubUserDTO].self, from: data)
        } catch {
            throw NetworkError.decodingFailed
        }
    }
}

// MARK: - Repository Implementation (Fulfills Domain Contract)
struct UserRepositoryImpl: UserRepositoryProtocol {
    private let apiService: GitHubAPIServiceProtocol

    init(apiService: GitHubAPIServiceProtocol) {
        self.apiService = apiService
    }

    func fetchUsers(since lastUserID: Int, perPage: Int) async throws -> [GitHubUser] {
        let dtos = try await apiService.fetchUsers(since: lastUserID, perPage: perPage)
        return dtos.map { $0.toDomain() }
    }
}

```

**Dependency check:** `Data` references `Domain` (`UserRepositoryProtocol`, `GitHubUser`), never `Presentation`.

---

## 3. Presentation Layer (ViewModel & SwiftUI View)

The Presentation layer turns Domain entities into UI state and handles user interactions like scrolling and pull-to-refresh.

* **`@MainActor` on `UsersViewModel`:** Guarantees all UI state mutations (`users`, `isLoading`, `errorMessage`) happen safely on the main thread, while the `await fetchUsersUseCase.execute(...)` call suspends and runs networking off the main thread.
* **Pagination Guard:** `isFetching` prevents firing 5 duplicate network requests if the user scrolls rapidly near the bottom.

```swift
import SwiftUI
import Observation

// MARK: - ViewModel
@Observable
@MainActor
final class UsersViewModel {
    private(set) var users: [GitHubUser] = []
    private(set) var isLoadingInitial = false
    private(set) var isLoadingMore = false
    private(set) var errorMessage: String?
    private(set) var hasMorePages = true

    private let fetchUsersUseCase: FetchUsersUseCaseProtocol
    private let pageSize = 30

    init(fetchUsersUseCase: FetchUsersUseCaseProtocol) {
        self.fetchUsersUseCase = fetchUsersUseCase
    }

    func loadInitialUsers() async {
        guard !isLoadingInitial else { return }
        isLoadingInitial = true
        errorMessage = nil
        hasMorePages = true

        do {
            let fetched = try await fetchUsersUseCase.execute(since: 0, perPage: pageSize)
            users = fetched
            hasMorePages = fetched.count == pageSize
        } catch {
            errorMessage = error.localizedDescription
        }

        isLoadingInitial = false
    }

    func loadMoreIfNeeded(currentUser user: GitHubUser) async {
        // Trigger pagination when user reaches the last 5 items
        guard let index = users.firstIndex(where: { $0.id == user.id }),
              index >= users.count - 5 else { return }

        guard !isLoadingInitial, !isLoadingMore, hasMorePages,
              let lastID = users.last?.id else { return }

        isLoadingMore = true
        defer { isLoadingMore = false }

        do {
            let nextBatch = try await fetchUsersUseCase.execute(since: lastID, perPage: pageSize)
            if nextBatch.isEmpty {
                hasMorePages = false
            } else {
                users.append(contentsOf: nextBatch)
                hasMorePages = nextBatch.count == pageSize
            }
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}

```

```swift
import SwiftUI

// MARK: - View
struct UsersListView: View {
    @State private var viewModel: UsersViewModel

    init(viewModel: UsersViewModel) {
        _viewModel = State(initialValue: viewModel)
    }

    var body: some View {
        NavigationStack {
            Group {
                if viewModel.isLoadingInitial && viewModel.users.isEmpty {
                    ProgressView("Loading GitHub Users...")
                } else if let error = viewModel.errorMessage, viewModel.users.isEmpty {
                    ContentUnavailableView {
                        Label("Failed to Load", systemImage: "wifi.exclamationmark")
                    } description: {
                        Text(error)
                    } actions: {
                        Button("Retry") {
                            Task { await viewModel.loadInitialUsers() }
                        }
                        .buttonStyle(.borderedProminent)
                    }
                } else {
                    userList
                }
            }
            .navigationTitle("GitHub Users")
        }
        .task {
            if viewModel.users.isEmpty {
                await viewModel.loadInitialUsers()
            }
        }
    }

    private var userList: some View {
        List {
            ForEach(viewModel.users) { user in
                UserRowView(user: user)
                    .onAppear {
                        Task {
                            await viewModel.loadMoreIfNeeded(currentUser: user)
                        }
                    }
            }

            if viewModel.isLoadingMore {
                HStack {
                    Spacer()
                    ProgressView()
                    Spacer()
                }
                .listRowSeparator(.hidden)
            }
        }
        .refreshable {
            await viewModel.loadInitialUsers()
        }
    }
}

private struct UserRowView: View {
    let user: GitHubUser

    var body: some View {
        HStack(spacing: 12) {
            AsyncImage(url: user.avatarURL) { image in
                image.resizable().scaledToFill()
            } placeholder: {
                Color.gray.opacity(0.2)
            }
            .frame(width: 48, height: 48)
            .clipShape(Circle())

            VStack(alignment: .leading, spacing: 4) {
                Text(user.username)
                    .font(.headline)
                Text("ID: #\(user.id)")
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
        }
        .padding(.vertical, 4)
    }
}

```

**Dependency check:** `Presentation` only imports `Domain` (`FetchUsersUseCaseProtocol`, `GitHubUser`). It has no idea `GitHubAPIService`, `GitHubUserDTO`, or `URLSession` exist.

---

## 4. Composition Root (Wiring Everything Together)

This is the **only** place in the entire app that instantiates concrete types from all three layers and plugs them together.

```swift
import SwiftUI

@main
struct GitHubUsersApp: App {
    var body: some Scene {
        WindowGroup {
            makeUsersListView()
        }
    }

    @MainActor
    private func makeUsersListView() -> UsersListView {
        // 1. Data Layer
        let apiService = GitHubAPIService(session: .shared)
        let repository = UserRepositoryImpl(apiService: apiService)

        // 2. Domain Layer (inject concrete Data repo behind Domain protocol)
        let fetchUsersUseCase = FetchUsersUseCase(repository: repository)

        // 3. Presentation Layer (inject Use Case behind Domain protocol)
        let viewModel = UsersViewModel(fetchUsersUseCase: fetchUsersUseCase)
        return UsersListView(viewModel: viewModel)
    }
}

```

---

## Tracing One Pagination Scroll End-to-End

To lock in how references and data flow work together, trace what happens when the user scrolls near `jnewland` (`id: 47`):

1. **View → ViewModel:** `UserRowView`'s `.onAppear` calls `viewModel.loadMoreIfNeeded(currentUser: user)`.
2. **ViewModel → UseCase:** `UsersViewModel` checks that `index >= users.count - 5` and `!isLoadingMore`, grabs `lastID = 47`, and calls `fetchUsersUseCase.execute(since: 47, perPage: 30)`.
3. **UseCase → Repository Protocol:** `FetchUsersUseCase` clamps `perPage` and calls `repository.fetchUsers(since: 47, perPage: 30)`. At compile time, it only knows about `UserRepositoryProtocol`.
4. **Repository Impl → API Service:** At runtime, `UserRepositoryImpl` receives the call and asks `GitHubAPIService` to fetch `[https://api.github.com/users?since=47&per_page=30](https://api.github.com/users?since=47&per_page=30)`.
5. **DTO → Entity Mapping:** `GitHubAPIService` decodes the raw JSON into `[GitHubUserDTO]`. `UserRepositoryImpl` maps them via `.toDomain()` into `[GitHubUser]` so raw JSON models never leak upward.
6. **Return to UI:** `[GitHubUser]` flows back up `Repository` → `UseCase` → `ViewModel`. Because `UsersViewModel` is `@MainActor`, `users.append(contentsOf: nextBatch)` safely updates the SwiftUI `List`.

### Why This Pays Off Immediately

* **Unit Testing:** You can test `UsersViewModel` pagination logic in milliseconds by passing a `MockFetchUsersUseCase`—zero network calls needed.
* **SwiftUI Previews:** You can pass a mock Use Case returning 3 hardcoded `GitHubUser` structs right into `#Preview`.
* **Offline/Caching Later:** If you later add SwiftData caching, you only touch `UserRepositoryImpl` (Data Layer). Your `UseCase`, `ViewModel`, and `View` do not change a single line.

Would you like to add a unit test example for `UsersViewModel` pagination or see how a `MockFetchUsersUseCase` plugs into SwiftUI `#Preview`?
</details>

---

<details>
<summary><b>As you told Entity Should not import anything but here you have written like this. Why?

```Swift
import Foundation

// MARK: - Entity
struct GitHubUser: Identifiable, Equatable, Sendable {
    let id: Int
    let username: String
    let avatarURL: URL?
    let profileURL: URL?
    let isAdmin: Bool
}
```
</b></summary>

`import Foundation` is only there because of **`URL`**. Everything else in that struct (`Int`, `String`, `Bool`, `Identifiable`, `Equatable`, `Sendable`) comes from the Swift Standard Library and needs no import at all.

### Why `Foundation` Is Allowed in the Domain Layer

In Clean Architecture, the rule is **not** "zero imports"—it is **"zero framework dependencies"** (no UI, no database, no networking libraries).

In Swift, `Foundation` is treated as an extension of the standard library because it provides basic value types that Swift's core library doesn't include:

* `URL`
* `Date`
* `UUID`
* `Decimal`

Importing `Foundation` does not couple your Domain to iOS UI, networking, or storage—`Foundation` works on iOS, macOS, watchOS, and even Linux.

| Import in Domain | Allowed? | Why |
| --- | --- | --- |
| `Foundation` | **Yes** | Provides basic value types (`URL`, `Date`, `UUID`, `Decimal`). |
| `SwiftUI` / `UIKit` | **No** | Couples business logic to a UI framework. |
| `CoreData` / `SwiftData` | **No** | Couples business logic to a persistence framework. |
| `Alamofire` / `Moya` | **No** | Couples business logic to a networking library. |

---

### Can You Remove `import Foundation` Completely?

Yes. If you want a **100% pure Swift** Entity with zero imports, you can store `avatarURL` and `profileURL` as `String`:

```swift
// Zero imports — pure Swift Standard Library
struct GitHubUser: Identifiable, Equatable, Sendable {
    let id: Int
    let username: String
    let avatarURLString: String
    let profileURLString: String
    let isAdmin: Bool
}

```

**The trade-off:** You lose type safety. Using `URL?` guarantees the Data layer already validated the URL string during mapping (`toDomain()`), so your View doesn't have to repeatedly call `URL(string: user.avatarURLString)`.

In production iOS apps, importing `Foundation` in the Domain layer for `URL`, `Date`, `UUID`, and `Decimal` is standard practice—just never import `Foundation` to use `URLSession` or `UserDefaults` inside Domain.
</details>

---

<details>
<summary><b>Should UseCase be a Struct or a class

```Swift
struct FetchUsersUseCase: FetchUsersUseCaseProtocol {
    private let repository: UserRepositoryProtocol

    init(repository: UserRepositoryProtocol) {
        self.repository = repository
    }

    func execute(since lastUserID: Int, perPage: Int = 30) async throws -> [GitHubUser] {
        // Business rule example: clamp page size to valid API limits
        let safePageSize = min(max(perPage, 1), 100)
        return try await repository.fetchUsers(since: lastUserID, perPage: safePageSize)
    }
}
```
</b></summary>

Use a **`struct` by default**. Most Use Cases—like `FetchUsersUseCase`—are stateless: they only hold immutable dependencies (`let repository`) and run a function.

### Why `struct` Is the Best Default

* **Automatic `Sendable` conformance:** In Swift Concurrency, a `struct` whose properties are `Sendable` is automatically `Sendable`. A `class` requires `final` and strictly immutable `let` properties just to satisfy the compiler.
* **No retain cycles:** Because a `struct` is a value type, capturing it inside a `Task` or closure won't create ARC retain cycles.
* **Lightweight:** No heap allocation or reference-counting overhead.
* **Protocol-based testing still works identically:** Because your `ViewModel` depends on `FetchUsersUseCaseProtocol`, you can inject a `struct` or `class` mock in tests either way.

---

### When Should You Use `actor` or `class` Instead?

| Type | When to Use It | Example |
| --- | --- | --- |
| **`struct`** *(Default)* | Stateless logic with immutable dependencies. | `FetchUsersUseCase`, `ValidateEmailUseCase` |
| **`actor`** | The Use Case manages mutable state accessed concurrently. | In-flight request deduplication, rate limiting, or an in-memory cache inside the Use Case. |
| **`final class`** | You need `deinit` for cleanup or reference semantics. | Holding a Combine `AnyCancellable` or an observer that must tear down when the Use Case is deallocated. |

*(Note: If you find yourself needing shared mutable state across multiple screens, that state usually belongs in the **Repository** or a dedicated **Store**, keeping your Use Cases thin, stateless `struct`s.)*

---

### Side-by-Side Comparison

```swift
// Preferred: Stateless, value type, trivially Sendable
struct FetchUsersUseCase: FetchUsersUseCaseProtocol {
    private let repository: UserRepositoryProtocol
    // ...
}

// Only if you need reference semantics (extra boilerplate for Sendable)
final class FetchUsersUseCase: FetchUsersUseCaseProtocol {
    private let repository: UserRepositoryProtocol
    // Must be `final` with only `let` Sendable properties to be Sendable
}

```

For your `FetchUsersUseCase`, keeping it as a `struct` is the cleanest, most idiomatic Swift choice.
</details>

---

<details>
<summary><b>explain CodingKeys more

```Swift
enum CodingKeys: String, CodingKey {
        case id
        case login
        case avatarUrl = "avatar_url"
        case htmlUrl = "html_url"
        case siteAdmin = "site_admin"
    }
```
</b></summary>

`CodingKeys` is a special nested `enum` that acts as a **translation map** between JSON keys and your Swift property names when using `Decodable` or `Encodable`.

Without it, Swift automatically generates a hidden `CodingKeys` enum behind the scenes that expects every JSON key to match your Swift property name **exactly**. The moment a JSON key differs (like `"avatar_url"` vs `avatarUrl`), you write `CodingKeys` yourself to override that mapping.

---

### Line-by-Line Breakdown

```swift
enum CodingKeys: String, CodingKey {
    case id
    case login
    case avatarUrl = "avatar_url"
    case htmlUrl = "html_url"
    case siteAdmin = "site_admin"
}

```

* **`enum CodingKeys`**: The name **must** be `CodingKeys` (exact spelling and capitalization). The Swift compiler specifically looks for this name to auto-synthesize `init(from decoder:)` and `encode(to encoder:)`.
* **`: String`**: Sets the raw value type to `String`, because JSON keys are strings.
* **`, CodingKey`**: The protocol that lets Swift's `JSONDecoder` / `JSONEncoder` use these enum cases as lookup keys.
* **`case id` & `case login`**: When the Swift property name matches the JSON key, you don't need to write `= "id"`. Swift automatically assigns the case name as its `String` raw value.
* **`case avatarUrl = "avatar_url"`**: Maps the JSON key `"avatar_url"` (snake_case) to your Swift property `avatarUrl` (camelCase).

---

### 2 Important Rules to Remember

**1. The "All-or-Nothing" Rule**
The moment you declare `CodingKeys`, you must list **every** stored property you want decoded—even the ones that already match (`id`, `login`).

* If you forget `case id`, the compiler will throw an error because `id` has no default value and is no longer being decoded.

**2. Omitting a Property (Ignoring Local Fields)**
Because of the rule above, you can intentionally omit a stored property from `CodingKeys` if it doesn't come from the API—as long as you give it a default value:

```swift
struct GitHubUserDTO: Decodable {
    let id: Int
    let login: String
    var isSelected: Bool = false // Not in JSON, ignored by decoder

    enum CodingKeys: String, CodingKey {
        case id, login // isSelected is omitted safely
    }
}

```

---

### Shortcut: `convertFromSnakeCase` vs. `CodingKeys`

In `GitHubUserDTO`, every mismatch is purely `snake_case` → `camelCase` (`avatar_url` → `avatarUrl`). For that specific case, you can skip `CodingKeys` altogether and let `JSONDecoder` handle it:

```swift
let decoder = JSONDecoder()
decoder.keyDecodingStrategy = .convertFromSnakeCase

```

**When you still need `CodingKeys`:**

* **Renaming fields:** Mapping `"login"` directly to `username` (`case username = "login"`).
* **Handling weird keys:** Keys with hyphens (`"user-id"`), reserved Swift keywords (`"class"`), or inconsistent casing (`"UserID"`).
* **Ignoring properties:** Excluding local-only properties from decoding/encoding.
</details>

---

<details>
<summary><b>Can you provide Folder Structure for this project</b></summary>

Here is the complete Xcode folder structure for this demo app, using a **Layer-First** layout (the cleanest approach for a single-feature or demo project):

```text
GitHubUsers/
├── App/
│   └── GitHubUsersApp.swift            # Composition Root (wires DI)
│
├── Domain/                             # Pure Swift (Foundation only for URL)
│   ├── Entities/
│   │   └── GitHubUser.swift
│   ├── Repositories/
│   │   └── UserRepositoryProtocol.swift
│   └── UseCases/
│       └── FetchUsersUseCase.swift
│
├── Data/                               # Networking, JSON, & Mapping
│   ├── DTOs/
│   │   └── GitHubUserDTO.swift         # Decodable + toDomain() mapper
│   ├── Network/
│   │   ├── GitHubAPIService.swift
│   │   └── NetworkError.swift
│   └── Repositories/
│       └── UserRepositoryImpl.swift
│
├── Presentation/                       # SwiftUI Views & UI State
│   ├── ViewModels/
│   │   └── UsersViewModel.swift
│   └── Views/
│       ├── UsersListView.swift
│       └── Components/
│           └── UserRowView.swift       # Reusable row view
│
└── Resources/
    └── Assets.xcassets

GitHubUsersTests/                       # Mirrors the main target
├── Domain/
│   └── FetchUsersUseCaseTests.swift
├── Data/
│   ├── GitHubUserDTOTests.swift
│   └── UserRepositoryImplTests.swift
├── Presentation/
│   └── UsersViewModelTests.swift
└── Mocks/
    ├── MockGitHubAPIService.swift
    ├── MockUserRepository.swift
    └── MockFetchUsersUseCase.swift

```

---

### Scaling Tip: Layer-First vs. Feature-First

* **For this demo app (1–2 screens):** Stick with the **Layer-First** structure above. Everything is easy to find and immediately shows the Clean Architecture boundaries.
* **For a larger production app (5+ features):** Group by **Feature** first, then put `Domain`, `Data`, and `Presentation` inside each feature—with shared networking/components in a `Core/` folder:

```text
GitHubUsers/
├── App/
├── Core/
│   └── Network/                        # Shared HTTPClient, NetworkError
└── Features/
    ├── UsersList/
    │   ├── Domain/
    │   ├── Data/
    │   └── Presentation/
    └── UserDetail/
        ├── Domain/
        ├── Data/
        └── Presentation/

```

</details>

---

<details>
<summary><b>Should not GitHubAPIService be a final class? since ServiceManagers should be reference type I guess?</b></summary>

It doesn't *have* to be a `final class`—in modern Swift, a **`struct`** is actually preferred when the service is **stateless**, an **`actor`** when it has **mutable state**, and a **`final class`** only when you specifically need `deinit` or `URLSessionDelegate`.

### Why Your Instinct Makes Sense (And What Changed)

The "ServiceManager must be a class" rule comes from older UIKit/Objective-C patterns where network managers were singletons, held mutable properties (like auth tokens or active `URLSessionDataTask` arrays), or conformed to `URLSessionDelegate` (which requires inheriting from `NSObject`).

In our `GitHubAPIService`, notice what it actually holds:

```swift
struct GitHubAPIService: GitHubAPIServiceProtocol {
    private let session: URLSession
}

```

A common worry is: *"If it's a `struct`, won't copying it duplicate the networking stack?"*
**No.** `URLSession` is already a reference type (`class`). Copying `GitHubAPIService` only copies the 8-byte pointer to the exact same `URLSession` instance—zero extra connections or memory overhead.

---

### `struct` vs. `actor` vs. `final class` for API Services

| Type | When to Use It | Example |
| --- | --- | --- |
| **`struct`** *(Default)* | Stateless wrapper around `URLSession` (or an `HTTPClient`). Automatically `Sendable`, zero ARC overhead. | `GitHubAPIService` calling REST endpoints with `async/await`. |
| **`actor`** | The service manages **mutable state** across concurrent calls. Protects against data races at compile time. | Storing/refreshing an OAuth access token, tracking rate limits, or deduplicating in-flight requests. |
| **`final class`** | You need **`deinit`**, **Objective-C interop**, or **delegate callbacks**. | Creating a custom `URLSession` that must call `invalidateAndCancel()` in `deinit`, or conforming to `URLSessionTaskDelegate` (e.g., SSL pinning). |

---

### When `final class` *Is* the Right Call

If your `GitHubAPIService` creates its own private `URLSession` with a delegate (for example, to handle SSL certificate pinning or background downloads), it **must** be a `final class` so it can clean up the session in `deinit` and avoid a memory leak:

```swift
final class PinningAPIService: NSObject, URLSessionDelegate, GitHubAPIServiceProtocol {
    private lazy var session: URLSession = {
        URLSession(configuration: .default, delegate: self, delegateQueue: nil)
    }()

    deinit {
        session.invalidateAndCancel()
    }
    // ...
}

```

If you're just injecting `URLSession.shared` (or a configured `URLSession` from the Composition Root) with no mutable state, keeping `GitHubAPIService` as a `struct` is cleaner and plays nicer with Swift Concurrency's `Sendable` checks. That said, using `final class` with `private let session: URLSession` is also completely valid—you just don't gain anything from making it a reference type here.

</details>

---

<details>
<summary><b>In general a production grade app usually have a SSL pinning , so in that case   our service should be final class or with structure we can handle this?</b></summary>

You can **still keep `GitHubAPIService` as a `struct`**—and in a production app, that is actually the cleaner design.

While SSL pinning via `URLSessionDelegate` requires a **`final class`** (because `URLSessionDelegate` is an Objective-C protocol that requires inheriting from `NSObject`), your **API service** shouldn't be the delegate. Separating the two keeps your networking layer modular and follows the Single Responsibility Principle.

---

### Option 1: Separate Delegate + `struct` Service (Recommended)

Isolate SSL pinning in its own `final class`, attach it to a `URLSession` in your Composition Root, and inject that pinned session into your stateless `struct` services.

```swift
// 1. Dedicated pinning delegate (MUST be a final class + NSObject)
final class SSLPinningDelegate: NSObject, URLSessionDelegate, Sendable {
    func urlSession(
        _ session: URLSession,
        didReceive challenge: URLAuthenticationChallenge
    ) async -> (URLSession.AuthChallengeDisposition, URLCredential?) {
        // Validate server trust / public key hash here
        // ...
        return (.performDefaultHandling, nil)
    }
}

// 2. API Service stays a clean, stateless struct
struct GitHubAPIService: GitHubAPIServiceProtocol {
    private let session: URLSession

    init(session: URLSession) {
        self.session = session
    }
    // ...
}

```

Then wire them together once in your **Composition Root**:

```swift
// App / DI Container (lives for the lifetime of the app)
let pinningDelegate = SSLPinningDelegate()
let pinnedSession = URLSession(
    configuration: .default,
    delegate: pinningDelegate,
    delegateQueue: nil
)

// Every feature's API service gets the same pinned session
let usersService = GitHubAPIService(session: pinnedSession)
let reposService = GitHubReposService(session: pinnedSession)

```

**Why this beats making `GitHubAPIService` a `final class`:**

* **Reusable:** When your app grows to 15 API services, you don't duplicate SSL pinning logic or `NSObject` inheritance across all 15 classes.
* **Memory safe:** `URLSession` holds a **strong reference** to its delegate until `invalidateAndCancel()` is called. Creating one app-wide `pinnedSession` in the Composition Root avoids retain cycles and leaks. (If you ever create short-lived sessions per screen, wrap the `URLSession` in a `final class HTTPClient` that calls `session.finishTasksAndInvalidate()` in `deinit`, and still keep your endpoint services as `struct`s.)

---

### Option 2: Zero-Code SSL Pinning (`NSPinnedDomains`)

On iOS 14+, you don't even need a `URLSessionDelegate` class for standard public-key pinning. You can declare your pinned SHA-256 public key hashes directly in `Info.plist` under `NSAppTransportSecurity` → `NSPinnedDomains`.

With `NSPinnedDomains`, iOS handles the certificate validation automatically at the OS level—meaning you can use `URLSession.shared` and keep your entire networking stack as pure Swift `struct`s, unless you need custom fallback logic or dynamic pin rotation.

</details>

---

<details>
<summary><b>in modern Swift, a struct is actually preferred when the service is stateless, an actor when it has mutable state, and a final class only when you specifically need deinit or URLSessionDelegate.


How do we know Service is stateless?</b></summary>

A service is **stateless** if it has **no mutable stored properties (`var`)** and **remembers nothing** from one method call to the next.

### The 3-Question Litmus Test

Check your service against these three questions:

1. **Are all stored properties `let`?** (No `var` properties that change after `init`.)
2. **Are calls independent?** Does calling `fetchUsers(since: 0)` behave the same way whether it's the 1st call or the 50th call?
3. **Does it avoid tracking history or progress?** (No caches, no counters, no stored tokens, no active task dictionaries.)

If the answer is **yes** to all three, the service is **stateless** → make it a **`struct`**.

---

### Side-by-Side: Stateless vs. Stateful

#### Stateless (`struct`)

Every call takes inputs, runs the network request, and returns the result. Nothing inside the service ever changes.

```swift
struct GitHubAPIService: GitHubAPIServiceProtocol {
    private let session: URLSession      // Immutable dependency
    private let baseURL: URL             // Immutable configuration

    func fetchUsers(since lastUserID: Int, perPage: Int) async throws -> [GitHubUserDTO] {
        // Purely uses parameters + immutable properties
        // Leaves zero trace behind when it finishes
    }
}

```

#### Stateful (`actor`)

One method call **mutates** a property that changes how future calls behave.

```swift
actor AuthAPIService {
    private let session: URLSession
    private var accessToken: String?                     // Mutable state!
    private var refreshTask: Task<String, Error>?        // Mutable state!
    private var cachedUsers: [Int: [GitHubUserDTO]] = [:] // Mutable state!

    func fetchUsers(since id: Int) async throws -> [GitHubUserDTO] {
        if let cached = cachedUsers[id] { return cached } // Reads state
        let users = try await performRequest(since: id)
        cachedUsers[id] = users                           // Mutates state
        return users
    }
}

```

If two SwiftUI views call `fetchUsers` at the exact same time on a stateful service, they could race to read/write `cachedUsers` or `accessToken`. Making it an **`actor`** serializes access automatically and prevents data races at compile time.

---

### Common Gotcha: "Isn't `URLSession` Stateful?"

Yes—`URLSession` internally manages cookies, connection pools, and HTTP caches. However, `URLSession` is already **thread-safe** and manages its own internal state.

Your `GitHubAPIService` only holds an immutable pointer (`let session: URLSession`) to it and never mutates any of its own properties. From your service's perspective, it has **zero state of its own**, so a `struct` is completely safe and idiomatic.

</details>

---

<details>
<summary><b>Let suppose In some situation our Service should be Class type but accidentally we made it structure, than what issue we can face?</b></summary>

If a service actually needs reference semantics (or lifecycle cleanup) and you accidentally make it a `struct`, you will run into a mix of **silent runtime bugs** and **immediate compiler errors**.

Here are the 4 concrete issues you will face:

### 1. Split State (The Silent Runtime Bug)

Because a `struct` is copied every time it is passed around, injecting the same service into two different repositories or ViewModels gives them **two separate copies** of its state.

```swift
struct AuthService {
    var accessToken: String?
}

let authService = AuthService(accessToken: nil)
let userRepo = UserRepository(auth: authService)     // Copy #1
let profileRepo = ProfileRepository(auth: authService) // Copy #2

// Even if userRepo refreshes and updates its token:
// Copy #1 has "new_token", Copy #2 STILL has nil!

```

In production, this causes bizarre bugs like one screen thinking the user is logged in while another screen keeps getting `401 Unauthorized`, or an in-memory cache that never hits.

---

### 2. The `mutating` & Closure Wall (Compiler Errors)

To change any `var` property inside a `struct`, the method must be marked `mutating`. That immediately breaks standard Clean Architecture wiring:

* **Blocked by `let` injection:** In your Repository, you hold `private let apiService: AuthServiceProtocol`. You cannot call a `mutating` method on a `let` property.
* **Blocked by async/closures:** You cannot capture `mutating self` inside an escaping closure or `Task { ... }`—the compiler throws: `Escaping closure captures 'mutating' self parameter`.

---

### 3. Resource & Memory Leaks (No `deinit`)

A `struct` has **no `deinit`**. If your service owns a resource that requires explicit teardown, you have no automatic way to clean it up when the service goes out of scope:

* A custom `URLSession` with a delegate needs `session.invalidateAndCancel()` (otherwise the session retains its delegate forever and leaks).
* A WebSocket, gRPC stream, or Combine `AnyCancellable` subscription needs to be closed/cancelled on teardown.

---

### 4. Cannot Conform to Apple's Delegate Protocols (Compiler Error)

If the service needs to act as a delegate for Apple frameworks—such as `URLSessionDelegate` (SSL pinning), `CLLocationManagerDelegate`, or `CBCentralManagerDelegate`—it must inherit from `NSObject`. A `struct` cannot inherit from any class, so the compiler will immediately reject it.

---

### Quick Rule of Thumb

| Symptom You Hit | Fix |
| --- | --- |
| Need shared mutable state (`accessToken`, cache, request deduplication) | Switch `struct` → **`actor`** (thread-safe reference type) |
| Need `deinit` cleanup or `NSObject` delegate conformance | Switch `struct` → **`final class`** |
| None of the above (just calls `URLSession` and returns data) | Keep it as a **`struct`** |

</details>

---

<details>
<summary><b>Is it not safe to make Service always Reference Type to avoid accidental issues?</b></summary>

Yes, making every service a reference type is a common, workable convention in many production iOS teams—**as long as you don't blindly use `final class` for everything.**

Defaulting to `final class` prevents accidental value-copy bugs, but it trades them for **two different accidental issues** in modern Swift:

### 1. Silent Data Races (or Swift 6 Compiler Errors)

If you make a service a `final class` and another developer later adds a mutable property (like `var cachedUsers` or `var accessToken`), it won't split state—**instead, concurrent `Task`s will race to read and write it at the same time.**

* In Swift 5, this causes subtle crashes and corrupted data in production.
* In Swift 6 strict concurrency, the compiler will reject `Sendable` conformance and force you to convert it to an `actor` anyway.

With a `struct`, the compiler stops you the moment you try to add mutable state to a `let`-injected service, forcing a conscious decision.

### 2. Retain Cycles & Extra `Sendable` Boilerplate

* **Retain cycles:** Any escaping closure or Combine pipeline inside a `class` service can accidentally capture `self` strongly and leak memory. A `struct` cannot form a retain cycle.
* **`Sendable` rules:** A `struct` with `Sendable` properties is automatically `Sendable`. A `class` must be explicitly `final` and have strictly immutable `let` properties just to satisfy the compiler.

---

### What About Making Every Service an `actor`?

Since an `actor` is a **reference type** *and* **thread-safe**, it avoids both split state and data races. The only trade-off is that every method on an `actor` is isolated—meaning synchronous helper methods suddenly require `await` and calls serialize through the actor's executor. For purely `async` network services, though, that overhead is negligible.

---

### The Practical Rule for Production

| If you want... | Best Choice |
| --- | --- |
| **Strictest compile-time safety** *(Modern Swift default)* | `struct` for stateless, `actor` for stateful, `final class` only for `deinit` / `NSObject` delegates. |
| **One uniform reference-type rule across a team** | `final class` (with **only `let` properties**) for stateless services, and `actor` the moment any `var` is added. |

You won't break your app by using `final class` for stateless services—just treat any `var` inside a `final class` service as a red flag to switch it to an `actor`.
</details>

---

<details>
<summary><b>So we can say Actor is best option for API Service instead of Struct and Class?</b></summary>

**Not quite—`actor` is the best choice only when the API Service has mutable state.** For a stateless API Service (like `GitHubAPIService`), a **`struct`** is still better.

### Why `actor` Isn't Automatically Best for Stateless Services

An `actor` exists for one job: **protecting mutable state (`var`) from data races.** If your service has no `var` properties, making it an `actor` gives you no extra safety and introduces two real downsides:

1. **Serialized JSON decoding (performance bottleneck):** An `actor` executes its code one task at a time on a serial executor. While `await session.data(for:)` suspends and lets other network calls start, the **JSON decoding** after the `await` runs *inside* the actor.
* With a **`struct`**, 5 parallel requests in a `TaskGroup` decode all 5 JSON payloads simultaneously across multiple CPU cores.
* With an **`actor`**, those 5 JSON payloads queue up and decode one by one on the actor's single executor.


2. **Unnecessary executor hops:** Every call into an `actor` has to hop onto the actor's executor (and back out), even when there is no shared mutable state to guard.

---

### The Clear Decision Rule

| Service Type | Best Choice | Why |
| --- | --- | --- |
| **Stateless** *(builds request, calls `URLSession`, decodes JSON)* | **`struct`** | Zero overhead, true parallel decoding, automatically `Sendable`, no retain cycles. |
| **Stateful** *(manages `accessToken`, token refresh deduplication, in-memory cache, rate limits)* | **`actor`** | Reference type + compile-time data-race protection for mutable `var`s. |
| **Delegate / Teardown** *(conforms to `URLSessionDelegate` for SSL pinning, or needs `deinit`)* | **`final class`** | Required because neither `struct` nor `actor` can inherit from `NSObject`. |

Think of it this way: **start with `struct`**, upgrade to **`actor`** the moment you add a `var`, and use **`final class`** only when Apple's `NSObject`/delegate APIs or `deinit` force you to.
</details>

---

<details>
<summary><b>Earlier we define ServiceManager as Singleton, should we still follow this?</b></summary>

**No—avoid the classic Singleton pattern (`ServiceManager.shared`) in Clean Architecture.** Instead, create **one single instance** in your Composition Root and pass it down through **Dependency Injection**.

The key distinction is between a **Singleton** (a global `static let shared` with a `private init()`) and a **single shared instance** (one object created at app launch and injected where needed).

---

### Why `ServiceManager.shared` Breaks Clean Architecture

* **Kills Unit Testing:** If `UserRepositoryImpl` calls `ServiceManager.shared` directly, you cannot swap in a `MockAPIService` during tests. Your tests either hit the real network or pollute each other through shared global state.
* **Hides Dependencies:** `UserRepositoryImpl()` looks like it needs nothing to work, when it secretly depends on networking, auth tokens, and `URLSession`.
* **Violates Dependency Inversion:** Calling a concrete `ServiceManager.shared` couples your code to a specific implementation instead of a protocol (`GitHubAPIServiceProtocol`).
* **Swift Concurrency Friction:** Global singletons with mutable state (like tokens or caches) trigger Swift 6 concurrency errors unless converted to an `actor` or made strictly immutable.

---

### Old Way (Singleton) vs. Clean Architecture (DI)

#### Old Way: Global Singleton

```swift
// Hard to test, hidden dependency, tightly coupled
final class ServiceManager {
    static let shared = ServiceManager()
    private init() {}
    func fetchUsers() async throws -> [GitHubUserDTO] { ... }
}

struct UserRepositoryImpl: UserRepositoryProtocol {
    func fetchUsers(since: Int, perPage: Int) async throws -> [GitHubUser] {
        // Secretly coupled to the concrete Singleton
        try await ServiceManager.shared.fetchUsers().map { $0.toDomain() }
    }
}

```

#### Modern Way: Single Instance via Composition Root

```swift
// AppDIContainer (lives for the lifetime of the app)
final class AppDIContainer {
    // Created ONCE, shared everywhere — but NOT a global Singleton
    private let apiService: GitHubAPIServiceProtocol

    init() {
        let pinnedSession = URLSession(configuration: .default)
        self.apiService = GitHubAPIService(session: pinnedSession)
    }

    @MainActor
    func makeUsersListView() -> UsersListView {
        let repository = UserRepositoryImpl(apiService: apiService)
        let useCase = FetchUsersUseCase(repository: repository)
        let viewModel = UsersViewModel(fetchUsersUseCase: useCase)
        return UsersListView(viewModel: viewModel)
    }
}

```

You still get the exact same memory benefit—only **one** `URLSession` and **one** `apiService` exist in the entire app—without losing testability or protocol boundaries.

---

### What About Apple's Singletons (`URLSession.shared`, `UserDefaults.standard`)?

Using Apple's built-in singletons is fine, as long as you **inject them as default parameters** rather than hardcoding them inside method bodies:

```swift
struct GitHubAPIService: GitHubAPIServiceProtocol {
    private let session: URLSession

    // Defaults to .shared in production, but lets tests inject a mock URLSession
    init(session: URLSession = .shared) {
        self.session = session
    }
}

```

In short: **share the instance, not the global access point.**
</details>

---

<details>
<summary><b>Can we say Until unless we have not var we should use Struct?</b></summary>

**Almost—that is a great 90% rule, with 3 specific exceptions.**

If a service, use case, or repository has **no `var` properties**, `struct` should be your default choice. You only break that rule and use a `final class` (even with zero `var`s) in three situations:

1. **You need `deinit` for cleanup:** Closing a WebSocket, cancelling a Combine subscription, or calling `session.invalidateAndCancel()` on a custom `URLSession` when the object is destroyed.
2. **You must inherit from `NSObject`:** Conforming to Objective-C delegate protocols like `URLSessionDelegate` (SSL pinning), `CLLocationManagerDelegate`, or `CBCentralManagerDelegate`.
3. **You need reference identity (`===`) or inheritance:** Subclassing a UIKit class (like `UIViewController`) or checking whether two references point to the exact same object in memory.

---

### The Complete Mental Model

| What you're building | Best Type | Why |
| --- | --- | --- |
| **No `var`** (stateless Service, UseCase, Repository) | **`struct`** | Lightweight, automatically `Sendable`, zero retain cycles. |
| **No `var`**, but needs `deinit` or `NSObject` delegate | **`final class`** | Structs and actors don't support `deinit` (structs) or `NSObject` inheritance. |
| **Has `var`** (shared mutable state in a Service/Cache) | **`actor`** | Reference type + compile-time data-race protection. |
| **Has `var`** (UI state in a SwiftUI ViewModel) | **`@MainActor final class`** | Required by `@Observable` / `ObservableObject` and main-thread UI updates. |
| **Has `var`** (plain data model / Entity) | **`struct`** | Value semantics—mutating a copy shouldn't accidentally mutate another screen's data. |

So for **Services, Repositories, and Use Cases**, your rule holds up cleanly: **start with `struct`, and only leave it when you add a `var` (`actor`) or need `deinit` / `NSObject` (`final class`).**
</details>

---

<details>
<summary><b>let me know the thumb rule where I should use Sendable?</b></summary>

**The One-Line Rule of Thumb:**

Add `: Sendable` to anything that **crosses a concurrency boundary**—meaning it travels between `@MainActor` (UI) and a background task (networking, database, heavy computation).

---

### Clean Architecture Cheat Sheet

In a typical SwiftUI + Clean Architecture app, you only need to remember three buckets:

| Bucket | Types in Your App | Add `: Sendable`? |
| --- | --- | --- |
| **1. Contracts & Data** | `RepositoryProtocol`, `UseCaseProtocol`, `APIServiceProtocol`, `Entities`, `DTOs`, `Error` enums | **Yes** |
| **2. Actor-Isolated Types** | `ViewModel` (`@MainActor`), SwiftUI `View`s, `actor` services/caches | **No** *(already implicitly `Sendable`)* |
| **3. Mutable Classes** | Plain `class` with `var` properties | **Never** *(convert to `actor` instead)* |

---

### The 3-Step Habit for Any New File

1. **Creating a `protocol` with `async` functions?** → Always add `: Sendable` (Swift never auto-synthesizes `Sendable` for protocols).
2. **Creating a `struct` or `enum` (Entity, DTO, Error, Config)?** → Add `: Sendable` (good habit, and required if it's `public` or in a separate Swift Package).
3. **Creating a `ViewModel` (`@MainActor`) or `actor`?** → Skip it; Swift already treats them as `Sendable`.

**Bonus rule for interviews:** If you ever feel tempted to write `@unchecked Sendable` on a `class`, stop—only use it when you are manually protecting its `var` properties with a lock (like `OSAllocatedUnfairLock` or `Mutex`). Otherwise, use an `actor`.
</details>
 

