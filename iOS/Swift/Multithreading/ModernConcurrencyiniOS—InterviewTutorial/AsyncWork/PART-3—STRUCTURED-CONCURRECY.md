
### PART 3 — STRUCTURED CONCURRENCY

Now we move from:

> "How do I run async work?"

to:

>"How do I organize multiple pieces of async work?"

---

<details>
<summary><b>Q14. What is Structured Concurrency?</b></summary>

**Interview-friendly definition**

> Structured concurrency organizes asynchronous tasks into a hierarchy so that child tasks are tied to the lifetime of their parent and are completed before the structured scope finishes.

Apple describes `async let` and `task groups` as structured concurrency mechanisms; child tasks don't outlive their parent scope

**Acronym**

### L-C-C

**L**ifetime  
**C**hild relationship  
**C**ancellation

Think:

```text
Parent Task
    │
    ├── Child
    ├── Child
    └── Child
```

The children belong to the parent.


</details>

---  

<details>
<summary><b>Q15. What is async let?</b></summary>

[Chat-GPT Link](https://chatgpt.com/s/t_6aec0d2efe748191b6f548f0ed6b99c9)

**Interview definition**

> async let creates a child task for a known piece of asynchronous work so multiple independent operations can execute concurrently.

Example:

```swift
func fetchUser() async -> String {
    try? await Task.sleep(for: .seconds(2))
    return "User"
}

func fetchOrders() async -> String {
    try? await Task.sleep(for: .seconds(2))
    return "Orders"
}
```

Now:

```swift
Task {
    let start = Date()

    async let user = fetchUser()
    async let orders = fetchOrders()

    let result = await (user, orders)

    print(result)
    print("Time:", Date().timeIntervalSince(start))
}
```

Approximately:

```text
fetchUser   ────────── 2 sec
fetchOrders ────────── 2 sec

Total ≈ 2 sec
```

rather than:

```text
User    ────────── 2 sec
Orders             ────────── 2 sec

Total ≈ 4 sec
```

**Remember**

### async let = KNOWN number of concurrent operations

</details>

--- 

<details>
<summary><b>Q.16 Explain with Example</b></summary>

`async let` **allows you to start multiple known asynchronous tasks at the exact same time instead of waiting for one to finish before starting the next.**


It is part of Swift's **Structured Concurrency**, meaning any task started with `async let` is automatically tied to the current function's lifecycle (if the parent function fails or cancels, these child tasks automatically cancel too).

### Example: Loading a User Profile

Imagine you are building a profile screen and need to fetch a user's **profile info** and their recent **posts** from a server. Neither depends on the other.


```swift 
// 1. Two independent async functions (each takes 2 seconds)
func fetchUserProfile() async -> String {
    try? await Task.sleep(for: .seconds(2))
    return "Alex"
}

func fetchUserPosts() async -> [String] {
    try? await Task.sleep(for: .seconds(2))
    return ["Post 1", "Post 2"]
}

// 2. Using `async let` to run them concurrently
func loadProfileScreen() async {
    async let profile = fetchUserProfile() // Line A
    async let posts = fetchUserPosts()     // Line B

    // Do other work here while both fetch in the background...
    print("Fetching data...")              // Line C

    // Wait for both results to finish
    let userProfile = await profile        // Line D
    let userPosts = await posts            // Line E

    print("Loaded \(userProfile) with \(userPosts.count) posts.") // Line F
}
```

### Line-by-Line Breakdown

• **Line A (`async let profile = fetchUserProfile()`):**  

Instead of pausing here with await, Swift immediately creates a child task in the background to start fetching the profile and moves straight to the next line.  

• **Line B (`async let posts = fetchUserPosts()`):**  

Swift immediately creates a second child task to fetch the posts. Both fetchUserProfile() and fetchUserPosts() are now running concurrently (at the same time).  

• **Line C (`print("Fetching data...")`):**  

Because Lines A and B didn't pause execution, this line runs instantly while the two network requests are still working in the background.  

• **Line D (`let userProfile = await profile`):**  

Here, you actually need the data, so you use await. The function pauses here until the first child task finishes and delivers the profile string (takes ~2 seconds).  

• **Line E (`let userPosts = await posts`):**   
 
Because fetchUserPosts() started back on Line B at the exact same time as the profile fetch, it is likely already done (or almost done) by the time Line D finishes.  

• **Line F (`print(...)`):**  

Prints the combined result. **Total time taken: ~2 seconds** (instead of 4 seconds if you had used regular await one after the other).

### Key Takeaway: "Known piece of work"

You use async let when you know at **compile time** the exact number of tasks you want to run (e.g., 1 profile + 1 list of posts = 2 tasks). If you have a dynamic number of tasks (like downloading an array of 50 images), you would use a TaskGroup instead.


</details>

--- 

<details>
<summary><b>Q.17 How error handling (try await) works when one of the async let tasks fails?</b></summary>

When one of the `async let` tasks throws an error, **Swift automatically cancels all remaining sibling `async let` tasks, waits for them to finish cleaning up, and then rethrows the error out of the function**.

You do **not** put `try` on the `async let` line itself. Instead, you put `try await` at the point where you read the result.

---

### Example: One Task Fails While Another is Running

Imagine fetching a user's profile fails immediately after 1 second, while fetching their posts takes 3 seconds.

```swift
enum NetworkError: Error {
    case profileFailed
}

// 1. Fails after 1 second
func fetchUserProfile() async throws -> String {
    try await Task.sleep(for: .seconds(1))
    throw NetworkError.profileFailed
}

// 2. Takes 3 seconds to succeed
func fetchUserPosts() async throws -> [String] {
    try await Task.sleep(for: .seconds(3))
    return ["Post 1", "Post 2"]
}

// 3. Handling errors with `async let`
func loadProfileScreen() async throws {
    async let profile = fetchUserProfile() // Line A (No `try` here!)
    async let posts = fetchUserPosts()     // Line B (No `try` here!)

    // Both tasks are now running in the background.

    // We wait for both results using `try await`:
    let (userProfile, userPosts) = try await (profile, posts) // Line C

    print("Loaded \(userProfile) with \(userPosts.count) posts.") // Line D
}
```

### Step-by-Step: What Happens Behind the Scenes

1. **Lines A & B (`async let ...`):**
   Both child tasks start running concurrently. Notice that even though both functions are marked `throws`, you do not write `try` here—any thrown error is held inside the child task until you read it.
2. **At 1.0 Second (`profile` fails):**
   `fetchUserProfile()` throws `NetworkError.profileFailed`.
3. **Line C (`try await (profile, posts)`):**
   * Swift sees `profile` threw an error.
   * **Automatic Cancellation:** Because `posts` is an unawaited sibling task in the same scope, Swift immediately sends a **cancellation signal** to `fetchUserPosts()`.
   * **Cooperative Cleanup:** Inside `fetchUserPosts()`, `Task.sleep` detects the cancellation and immediately throws `CancellationError` instead of waiting the full 3 seconds.
   * **Rethrow:** Once `posts` finishes cancelling and cleaning up, `loadProfileScreen()` exits early and throws `NetworkError.profileFailed`.
4. **Line D:**
   Never executes. **Total time taken: ~1 second** (it does not waste 2 extra seconds waiting for `posts` to finish).

---

### Two Important Rules to Watch Out For

* **Never forget to `await` a throwing `async let`:**
  If you start `async let posts = fetchUserPosts()` and never `await` it before the function returns, Swift will silently cancel `posts` when exiting the scope and **swallow any error** it might have thrown.
* **Handling partial failures (e.g., showing the profile even if posts fail):**
  If you don't want one failure to cancel everything, handle the error *inside* a helper function or closure so the `async let` itself never throws:

```swift
func loadProfileSafely() async throws {
    async let profile = fetchUserProfile()

    // Catch the error locally so `posts` returns an empty array on failure
    async let posts: [String] = {
        (try? await fetchUserPosts()) ?? []
    }()

    // Now `posts` won't fail or cancel `profile`
    let userProfile = try await profile
    let userPosts = await posts
}
```
</details>

---

<details>
<summary><b>Q.18 Suppose `fetchUserPosts` have error instead of `fetchUserProfile`</b></summary>

If **`fetchUserPosts()` fails instead**, the exact behavior depends on **how you write your `try await` statements**. Even though `profile` succeeds first, Swift will still cancel any unfinished sibling tasks and throw the `posts` error—though the timing changes slightly depending on your code structure.

---

### Scenario A: Awaiting in a Tuple (Recommended)

```swift
func loadProfileScreen() async throws {
    async let profile = fetchUserProfile() // Succeeds in 1 second
    async let posts = fetchUserPosts()     // Fails at 3 seconds

    let (userProfile, userPosts) = try await (profile, posts) // Line C
}
```

1. **At 1.0 Second:** `fetchUserProfile()` finishes and holds `"Alex"` ready in memory. `fetchUserPosts()` is still running.
2. **At 3.0 Seconds:** `fetchUserPosts()` throws `NetworkError.postsFailed`.
3. **Line C:** Because you combined them into a single tuple `try await (profile, posts)`, Swift evaluates `profile` (gets `"Alex"`), moves to `posts`, immediately catches the thrown error, and **throws `postsFailed`** out of `loadProfileScreen()`.

### Scenario B: Awaiting on Separate Lines

What if you `await` them one by one instead of in a tuple, and `posts` **fails earlier** (e.g., at 1 second) while `profile` **takes longer** (3 seconds)?

```swift
func loadProfileScreen() async throws {
    async let profile = fetchUserProfile() // Takes 3 seconds to succeed
    async let posts = fetchUserPosts()     // Fails at 1 second

    let userProfile = try await profile    // Line C (Waits 3 seconds!)
    let userPosts = try await posts        // Line D (Never reached)
}
```

Here is a crucial Swift concurrency subtlety:

1. **At 1.0 Second:** `fetchUserPosts()` throws an error in the background. However, execution is currently paused at **Line C** waiting for `profile`.
2. **No Automatic Cancellation Yet:** Swift does **not** cancel `profile` at 1.0 second because you haven't reached `try await posts` yet.
3. **At 3.0 Seconds:** `fetchUserProfile()` finally finishes and Line C completes.
4. **Line D:** Swift now checks `posts`, sees the error that happened 2 seconds ago, and **throws `postsFailed`**. (Total time: **3 seconds** instead of 1 second).

### Key Takeaway

* **Order matters when awaiting:** If you `try await` tasks sequentially on separate lines, an error in the second task won't cancel the first task while the first task is still being awaited.
* **Best Practice:** Put the task **most likely to fail** (or the fastest one) first, or `try await` them together in a tuple `try await (profile, posts)` to keep your code clean.
</details>

---

<details>
<summary><b>Q.19 Explain with small example  

`async let is automatically tied to the current function's lifecycle (if the parent function fails or cancels, these child tasks automatically cancel too)`.</b></summary>


**When a parent function is cancelled or exits early, Swift automatically cancels every `async let` child task inside it and waits for them to clean up before returning.** This prevents "leaked" background work from wasting battery or network resources after you no longer need the result.

### Example: User Leaves a Screen Early

Imagine a user opens a profile screen (starting `loadProfileScreen()`), which launches two `async let` child tasks. Half a second later, the user taps the "Back" button, cancelling the parent task.

```swift
func fetchSlowData(name: String) async throws -> String {
    // Task.sleep automatically throws CancellationError if cancelled
    try await Task.sleep(for: .seconds(5))
    return "\(name) finished"
}

func loadProfileScreen() async throws {
    // 1. Two child tasks start and are tied to `loadProfileScreen`
    async let profile = fetchSlowData(name: "Profile")
    async let posts = fetchSlowData(name: "Posts")

    // 2. Wait for both (will be interrupted if parent cancels)
    let results = try await (profile, posts)
    print(results)
}

// --- Simulating the user opening and leaving the screen ---
let parentTask = Task {
    do {
        try await loadProfileScreen()
    } catch is CancellationError {
        print("Parent cancelled -> Child tasks were automatically cancelled too!")
    }
}

// User taps "Back" after 0.5 seconds
try await Task.sleep(for: .milliseconds(500))
parentTask.cancel()
```

### What Happens Step by Step

1. **0.0s — Child Tasks Spawn:** `parentTask` calls `loadProfileScreen()`, which launches `profile` and `posts` as child tasks. Both start their 5-second sleep.
2. **0.5s — Parent Cancels:** Calling `parentTask.cancel()` marks `loadProfileScreen()` as cancelled.
3. **Automatic Propagation:** Because `profile` and `posts` were created with `async let` inside that function, Swift immediately passes the cancellation down to both child tasks.
4. **Immediate Cleanup:** Inside `fetchSlowData`, `Task.sleep` detects the cancellation and immediately stops sleeping (throwing `CancellationError`) instead of running for the remaining 4.5 seconds.
5. **Safe Exit:** `loadProfileScreen()` only finishes exiting **after** both child tasks have completely stopped.

### Why This Matters

If you had used unstructured `Task { ... }` instead of `async let`, calling `parentTask.cancel()` would **not** stop the background work—both 5-second tasks would keep running in the background even though the user already left the screen.
</details>

---

<details>
<summary><b>`Immediate Cleanup: Inside fetchSlowData, Task.sleep detects the cancellation and immediately stops sleeping (throwing CancellationError) instead of running for the remaining 4.5 seconds.`

Here `Task.sleep` is inbuilt function hence able to detect and cancel but what about UderDefined funtions?</b></summary>

In Swift, cancellation is **cooperative**, meaning your user-defined functions do **not** stop automatically when cancelled—you must explicitly check for cancellation inside your own code using **`try Task.checkCancellation()`** or **`Task.isCancelled`**.

When a parent task cancels, Swift simply flips a hidden `isCancelled` boolean flag on the child task. Built-in APIs like `Task.sleep` and `URLSession` check this flag internally; in your own functions, you check it yourself at safe stopping points.

---

### Two Ways to Handle Cancellation in User-Defined Functions

#### 1. `try Task.checkCancellation()` (Stop & Throw Immediately)

Use this inside a `throws` function when you want to abort immediately and throw a `CancellationError`.

```swift
func processLargeList(_ items: [String]) async throws -> [String] {
    var results: [String] = []

    for item in items {
        // 1. Explicitly check if parent cancelled this task
        // If cancelled, this immediately throws `CancellationError` and exits!
        try Task.checkCancellation()

        // Simulate heavy work
        results.append(item.uppercased())
    }

    return results
}
```

#### 2. `Task.isCancelled` (Clean Up & Return Partial Data)

Use this inside a **non-throwing** function (or when you need to clean up resources/save partial progress before exiting gracefully).

```swift
func downloadImages(_ urls: [String]) async -> [String] {
    var downloaded: [String] = []

    for url in urls {
        // 2. Check the boolean flag manually
        if Task.isCancelled {
            print("Cancelled early! Returning \(downloaded.count) images saved so far.")
            break // Exit the loop gracefully without throwing an error
        }

        downloaded.append("Image(\(url))")
    }

    return downloaded
}
```

---

### Putting It Together with `async let`

If you call your user-defined function using `async let` and the parent cancels, your manual check triggers immediately:

```swift
func loadScreen() async throws {
    // Runs your custom function as a child task
    async let processed = processLargeList(["a", "b", "c"])

    // If `loadScreen()` is cancelled, `try Task.checkCancellation()`
    // inside `processLargeList` will fire on the very next loop iteration.
    let output = try await processed
    print(output)
}
```

### Summary Comparison

| Method | Function Signature | Behavior on Cancellation | Best Used For |
| :--- | :--- | :--- | :--- |
| **`try Task.checkCancellation()`** | `async throws` | Immediately throws `CancellationError` | Aborting work completely when partial results are useless |
| **`Task.isCancelled`** | `async` (or `async throws`) | Returns `true` / `false` | Cleaning up resources or returning partial results |

*(Note: If your user-defined function calls built-in async functions like `URLSession.shared.data(from:)` or `Task.sleep`, those built-in calls will still check and throw `CancellationError` automatically on your behalf.)*

</details>

---

<details>
<summary><b>Q20. Normal await vs async let</b></summary>

**Sequential**

```swift
let user = await fetchUser()
let orders = await fetchOrders()
```

```text
User
──────────>

          Orders
          ──────────>

```

**Concurrent**

```swift
async let user = fetchUser()
async let orders = fetchOrders()

let result = await (user, orders)
```

```text
User
──────────>

Orders
──────────>
```

**Interview question**
> "I have exactly three independent API calls. What would you use?"

Answer:

> async let.
</details>

---

<details>
<summary><b>Q21. What is a TaskGroup?</b></summary>

[Task Group](https://github.com/siddharth201/MyNotes/blob/main/iOS/Swift/Multithreading/ModernConcurrency/TaskGroup.md)

**Interview definition**

> A TaskGroup lets us dynamically create multiple child tasks and collect their results within a structured concurrency scope.

Apple specifically defines `TaskGroup` as a group containing dynamically created child tasks. 

Example:

```swift
func fetch(id: Int) async -> String {
    try? await Task.sleep(for: .seconds(1))
    return "User \(id)"
}

func fetchUsers() async -> [String] {

    await withTaskGroup(of: String.self) { group in

        for id in 1...5 {
            group.addTask {
                await fetch(id: id)
            }
        }

        var results: [String] = []

        for await result in group {
            results.append(result)
        }

        return results
    }
}

```
Run:

```swift
Task {
    let users = await fetchUsers()
    print(users)
}

```

**Mental model**

```text
              TaskGroup
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
     Task 1     Task 2     Task 3
       ↓          ↓          ↓
       └──────────┼──────────┘
                  ↓
               Results
```
</details>

---  

<details>
<summary><b>Explain `TaskGroup` in modern concurrency in swift and its components in very simple way with examples</b></summary>

A `TaskGroup` in Swift lets you run a dynamic number of async tasks at the same time (like downloading 5 or 50 profile photos at once), wait for them safely, and collect their results in one place.

Think of it like a restaurant manager handing out tickets to several cooks at once. All the cooks prepare their dishes in parallel, and the manager waits until every dish tied to that order is plated before sending the tray out. Because it uses **structured concurrency**, if the parent task gets cancelled (for example, the user closes the screen), Swift automatically cancels every child task still running inside the group.

### The Core Components

* **`withTaskGroup(of:returning:body:)`**: Creates a group whose child tasks cannot throw errors. Use `withThrowingTaskGroup(of:returning:body:)` when child tasks can throw (such as network requests).
* **`of:` (Child Task Result Type)**: The value type each individual child task returns, such as `UIImage.self` or `String.self`.
* **`returning:` (Group Result Type)**: The final combined value the whole group returns, such as `[String].self`. Swift can often infer this from your `return` line.
* **`group` (`TaskGroup` / `ThrowingTaskGroup`)**: The handle passed into your closure that lets you add work, read finished results, or cancel remaining tasks.
* **`group.addTask { ... }`**: Starts a new child task immediately so it can run alongside the others. Use `group.addTaskUnlessCancelled { ... }` when you want to skip adding new work if the group was already cancelled.
* **`for await result in group`**: Loops over child task results **in the order they finish**, not the order you added them. Use `for try await` with a throwing group.
* **`group.next()`**: Pulls just the next finished result instead of looping through all of them (handy when limiting how many tasks run at once).
* **`group.cancelAll()`**: Cancels every child task currently running inside the group.

### Simple Example: Fetching Prices in Parallel

Suppose you have an array of product IDs whose length you only know at runtime (which is where `TaskGroup` shines over `async let`, since `async let` is for a fixed count known when you write the code):

```swift
func fetchPrice(for itemID: String) async throws -> (String, Int) {
    // Pretend this calls a backend API
    try await Task.sleep(for: .milliseconds(200))
    return (itemID, itemID.count * 100)
}

func fetchAllPrices(for itemIDs: [String]) async throws -> [String: Int] {
    try await withThrowingTaskGroup(of: (String, Int).self) { group in
        // 1. Kick off one child task per item
        for id in itemIDs {
            group.addTask {
                try await fetchPrice(for: id)
            }
        }

        // 2. Collect each result as soon as it finishes
        var prices: [String: Int] = [:]
        for try await (id, price) in group {
            prices[id] = price
        }
        return prices
    }
}
```

Returning `(id, price)` together solves a classic gotcha: because fast tasks finish before slow ones, pairing each result with its key keeps everything matched up. If you need an array in the exact original order, sort at the end by index or key.

### Limiting Concurrency (Avoiding Overload)

If `itemIDs` has 500 items, firing 500 requests at once can overwhelm a server. You can cap active tasks (say, 4 at a time) using `group.next()`:

```swift
func fetchPricesInBatches(for itemIDs: [String], maxConcurrent: Int) async throws -> [String: Int] {
    try await withThrowingTaskGroup(of: (String, Int).self) { group in
        var iterator = itemIDs.makeIterator()
        var prices: [String: Int] = [:]

        // Start the initial batch
        for _ in 0..<maxConcurrent {
            if let id = iterator.next() {
                group.addTask { try await fetchPrice(for: id) }
            }
        }

        // Whenever one finishes, start the next one
        while let (id, price) = try await group.next() {
            prices[id] = price
            if let nextID = iterator.next() {
                group.addTask { try await fetchPrice(for: nextID) }
            }
        }
        return prices
    }
}
```

### When to Pick `TaskGroup` vs `async let`

| Need | Best tool | Reason |
| :--- | :--- | :--- |
| Fixed items (e.g., profile + settings) | `async let` | Shorter syntax and different return types |
| Dynamic list (e.g., loop over IDs) | `TaskGroup` | Handles any count decided at runtime |
| One bad item shouldn't fail the batch | `withTaskGroup` | Catch errors inside each `addTask` and return `nil` |

If you want partial results when one request fails inside a loop, use the non-throwing `withTaskGroup(of: String?.self)` and catch errors inside `group.addTask` so one failure doesn't cancel the sibling tasks.
````[cite: 13, 14, 15]

</details>

---

<details>
<summary><b>`TaskGroup` `lets us run` or `create` dynamic number of async tasks</b></summary>

**Yes, both—it lets you create and run a dynamic number of child async tasks at the same time**, because the count isn't hardcoded when you write the code.

In plain terms, the two steps happen together inside the closure:

1. **Create (schedule):** Each call to `group.addTask { ... }` creates a new child task at runtime—whether your loop runs 0 times, 3 times, or 200 times.
2. **Run concurrently:** Swift doesn't wait for the loop to finish before starting them; each child task can begin running right away across available threads in the cooperative pool.
3. **Collect and finish:** Your `for await` or `group.next()` loop receives results as tasks finish, and the `withTaskGroup` block won't return until every child task in that group is done.

You can even create more child tasks **while** earlier ones are already finishing (just like the batching pattern, or a crawler discovering new URLs as pages finish downloading):

```swift
let results = await withTaskGroup(of: String.self) { group in
    group.addTask { "first" }

    var collected: [String] = []
    for await value in group {
        collected.append(value)
        if value == "first" {
            group.addTask { "second" }
        }
    }
    return collected
}
```

That's the big difference from `async let`: with `async let`, the exact number of variables is fixed in your source code before the app ever runs, whereas `TaskGroup` lets your runtime data decide how many tasks get created and run.

</details>

---

<details>
<summary><b>Explain below example line by line with there role and importance 

```swift
func fetchPricesInBatches(for itemIDs: [String], maxConcurrent: Int = 4) async throws -> [String: Int] {
    try await withThrowingTaskGroup(of: (String, Int).self) { group in
        var iterator = itemIDs.makeIterator()
        var prices: [String: Int] = [:]

        // Start the initial batch
        for _ in 0..<maxConcurrent {
            if let id = iterator.next() {
            group.addTask { try await fetchPrice(for: id) }
            }
        }

        // Whenever one finishes, start the next one
        while let (id, price) = try await group.next() {
            prices[id] = price
            if let nextID = iterator.next() {
                group.addTask { try await fetchPrice(for: nextID) }
            }
        }
        return prices
    }
}
```
</b></summary>


This function uses a **sliding window of active tasks**: it starts up to `maxConcurrent` tasks right away, and each time one finishes, it immediately starts the next item from the list until none remain.

### Function Setup & State

1. `func fetchPricesInBatches(for itemIDs: [String], maxConcurrent: Int = 4) async throws -> [String: Int]` — **Function signature.** Declares an async, throwing function taking any number of IDs and capping active work at `4` by default, returning a dictionary mapping each ID to its price.
2. `try await withThrowingTaskGroup(of: (String, Int).self) { group in` — **Structured concurrency scope.** Creates a throwing task group where every child task returns a `(String, Int)` tuple. It guarantees all child tasks finish (or get cancelled if one throws) before this call returns.
3. `var iterator = itemIDs.makeIterator()` — **Cursor into the input array.** Tracks which ID comes next without manually managing array indices or slicing sub-arrays. It must be `var` because calling `next()` advances its internal position.
4. `var prices: [String: Int] = [:]` — **Result accumulator.** Stores finished `(id, price)` pairs inside the group closure itself, so only this single loop mutates `prices` and there are no data races across child tasks.

### Starting the Initial Window

5. `for _ in 0..<maxConcurrent {` — **Initial slot loop.** Runs `maxConcurrent` times (`0, 1, 2, 3`) to fill the initial worker slots. The `_` ignores the loop counter because `iterator` supplies the items.
6. `if let id = iterator.next() {` — **Bounds-safe pull.** Returns the next ID, or `nil` if `itemIDs` has fewer items than `maxConcurrent` (for example, `2` items when `maxConcurrent` is `4`, or `0` items for an empty array).
7. `group.addTask { try await fetchPrice(for: id) }` — **Child task creation.** Schedules `fetchPrice(for:)` to run concurrently right away without blocking this loop.
8. `}` — Closes the `if let` check.
9. `}` — Closes the initial `for` loop. At this point, at most `4` child tasks are in flight.

### Refilling Slots as Tasks Finish

10. `while let (id, price) = try await group.next() {` — **Completion driver.** Suspends until whichever running child task finishes first, unpacks its `(id, price)` tuple, and rethrows if a child task threw an error. Once every child task in `group` has finished and none were added, `group.next()` returns `nil` and exits the loop.
11. `prices[id] = price` — **Safe result storage.** Records the price under its matching `id`, which keeps results paired accurately even when slower earlier items finish after faster later ones.
12. `if let nextID = iterator.next() {` — **Queue check.** Asks the iterator for the next unstarted item now that one active slot just freed up. Once the array is exhausted, this evaluates to `nil` and stops feeding new work while already-running tasks drain out.
13. `group.addTask { try await fetchPrice(for: nextID) }` — **Window refill.** Launches exactly one replacement child task, keeping active concurrency at or below `maxConcurrent` at all times.
14. `}` — Closes the `if let nextID` check.
15. `}` — Closes the `while let` loop after the final running task finishes.

### Returning & Closing Scopes

16. `return prices` — **Group return value.** Hands the completed `[String: Int]` dictionary out of the `withThrowingTaskGroup` closure (and directly out of `fetchPricesInBatches` via implicit return).
17. `}` — Closes the `withThrowingTaskGroup` closure.
18. `}` — Closes `fetchPricesInBatches`.

### Why This Pattern Matters & One Edge Case

* **No slow-batch bottleneck.** Unlike splitting `itemIDs` into fixed chunks of `4` and waiting for all `4` before starting the next `4`, one slow request never leaves the other `3` slots sitting idle.
* **Guard against `maxConcurrent <= 0`.** If a caller passes `0` or a negative number, `0..<maxConcurrent` either runs `0` times (returning `[:]` silently) or traps on a negative upper bound; adding `guard maxConcurrent > 0 else { return [:] }` (or `max(1, maxConcurrent)`) prevents that bug.
</details>

---

<details>
<summary><b>What is `makeIterator()`</b></summary>

`makeIterator()` creates a separate bookmark object (an `Iterator`) that hands you elements from a collection one at a time whenever you call `next()`.

In Swift, every `Sequence` (like `Array`, `Set`, `Dictionary`, or `Range`) has `makeIterator()`. Under the hood, a normal `for item in items` loop calls `items.makeIterator()` and repeatedly calls `next()` until it gets `nil`.

### How It Works Step by Step

```swift
let itemIDs = ["A", "B", "C"]
var iterator = itemIDs.makeIterator()

iterator.next() // Optional("A")
iterator.next() // Optional("B")
iterator.next() // Optional("C")
iterator.next() // nil
```

* **Original array stays untouched.** Calling `next()` only moves the iterator's internal position forward; `itemIDs` itself is never modified or shrunk.
* **Must be stored in a `var`.** `next()` is a `mutating` method because it updates where the bookmark points, so `let iterator` won't compile.
* **Returns an optional.** It hands back `Element?`—the next item if one exists, or `nil` once it reaches the end (and keeps returning `nil` on any calls after that).

### Why `fetchPricesInBatches` Uses It

A regular `for id in itemIDs` loop pulls every item back-to-back inside a single loop. In `fetchPricesInBatches`, pulling items is split across **two separate loops**—the initial `for` loop takes the first 4 items, and the later `while let` loop grabs 1 more item each time a task finishes.

Sharing one `iterator` lets both loops pick up right where the other left off, without tracking an `var index = 0` counter or checking `index < itemIDs.count` every time.

</details>

---

<details>
<summary><b>Walk through partial failure handling where failed items are skipped instead of throwing</b></summary>

**Switch from `withThrowingTaskGroup` to the non-throwing `withTaskGroup`, make the child task return an optional `(String, Int)?.self`, and catch errors inside each `group.addTask` closure returning `nil` on failure.**

With `withThrowingTaskGroup`, a single thrown error cancels sibling tasks and exits the whole batch. Moving `do` / `catch` inside each child task turns a failed item into a normal `nil` value so the rest of the batch keeps running and refilling slots.

### Updated `fetchPricesInBatches` (Skipping Failed Items)

```swift
func fetchPricesInBatches(for itemIDs: [String], maxConcurrent: Int = 4) async -> [String: Int] {
    guard maxConcurrent > 0 else { return [:] }

    return await withTaskGroup(of: (String, Int)?.self) { group in
        var iterator = itemIDs.makeIterator()
        var prices: [String: Int] = [:]

        func enqueueNext() {
            guard let id = iterator.next() else { return }
            group.addTask {
                do {
                    return try await fetchPrice(for: id)
                } catch {
                    return nil
                }
            }
        }

        for _ in 0..<maxConcurrent {
            enqueueNext()
        }

        while let result = await group.next() {
            if let (id, price) = result {
                prices[id] = price
            }
            enqueueNext()
        }

        return prices
    }
}
```

### What Changed and Why

1. **Non-throwing outer function and group.** `fetchPricesInBatches` drops `throws` and uses `withTaskGroup`, because errors are handled per item instead of aborting the batch.
2. **Optional child result type `(String, Int)?.self`.** Every child task still succeeds from the group's point of view—returning `(id, price)` when `fetchPrice(for:)` works, or `nil` when it throws.
3. **Local `do` / `catch` inside `group.addTask`.** Catching right where `fetchPrice(for:)` is called isolates the error to that single child task, leaving sibling tasks untouched.
4. **Watch the double-optional from `group.next()`.** Because the child type is `(String, Int)?`, `group.next()` returns `(String, Int)??`. The `while let result = await group.next()` unwraps the outer optional (stopping only when no tasks remain in `group`), and `if let (id, price) = result` unwraps the inner optional so a `nil` failure skips saving to `prices` while still calling `enqueueNext()` to start the next item.

### One Cancellation Caveat

* **Don't swallow `CancellationError` if the parent task is cancelled.** Using `addTaskUnlessCancelled` inside `enqueueNext()` stops queueing new items after parent cancellation, and checking `if error is CancellationError` (or `Task.isCancelled`) prevents treating a deliberate screen dismissal like an ordinary item failure.
````[cite: 20, 21]
</details>

---

<details>
<summary><b>Q22. `async let` vs `TaskGroup`?</b></summary>

This is a very likely interview question.  

| Situation | Use |
|---|---|
| Known number of operations | `async let` |
| Dynamic number | `TaskGroup` |
| 3 APIs | `async let` |
| 100 URLs from an array | `TaskGroup` |
| Fixed independent work | `async let` |
| Loop creates children | `TaskGroup` |


**Memory trick**
  
### LET = KNOWN  
### GROUP = DYNAMIC  
</details>

---

<details>
<summary><b>Q23. Does TaskGroup wait for all child tasks?</b></summary>

**Yes.**

Example:

```swift
await withTaskGroup(of: Int.self) { group in

    group.addTask {
        try? await Task.sleep(for: .seconds(1))
        return 1
    }

    group.addTask {
        try? await Task.sleep(for: .seconds(3))
        return 2
    }

    print("Inside group")
}
    
print("Group finished")
```

`Group finished` won't be printed until the child tasks are complete.

Apple explicitly documents that a task group waits for all child tasks before the group scope is destroyed.

</details>


