
[Task](https://www.google.com/search?q=Can+you+explain+Task+in+swift+in+easy+way+A+Task+is+a+unit+of+asynchronous+work.+It+provides+a+context+in+which+asynchronous+code+can+execute+and+can+also+be+cancelled+or+awaited+for+its+result.+Apple+defines+Task+as+a+unit+of+asynchronous+work%3B+tasks+begin+running+after+creation+and+can+be+cancelled+or+awaited.+it+gives+synchronous+code+a+way+to+start+asynchronous+work.+Task+is+commonly+used+as+a+bridge+when+synchronous+code+needs+to+start+asynchronous+work.&sourceid=chrome&ie=UTF-8&amc=1&gs_lcrp=EgZjaHJvbWUyBggAEEUYOdIBCjE3MDIwajBqMzGoAgawAgHqBwoIARAAGAAgACgA&oq=Can+you+explain+Task+in+swift+in+easy+way%250A%250AA+Task+is+a+unit+of+asynchronous+work.+It+provides+a+context+in+which+asynchronous+code+can+execute+and+can+also+be+cancelled+or+awaited+for+its+result.%250A%250AApple+defines+Task+as+a+unit+of+asynchronous+work%3B+tasks+begin+running+after+creation+and+can+be+cancelled+or+awaited.%250A%250Ait+gives+synchronous+code+a+way+to+start+asynchronous+work.%250A%250ATask+is+commonly+used+as+a+bridge+when+synchronous+code+needs+to+start+asynchronous+work.&aep=42&cud=0&source=chrome.crn.rb&mstk=AUtExfDjSiHfMhZon1D-ksBsir2d4C10MwBam2kP_5aAYeyudQ-ECE4tuKKwJGV5gTMlBRpIbMKxfxlYa0-T6EyCs3oEPe3lStOJItsXjcifq-G0Icx-tCD84rrDOCAmVIRU25XGNCWOYhY2YVIXtr5_fiHB8nz1f9s3o8VbNYHeIkHD8ZoD-NCohAxsoOEPT9di9tDDWFqtpkRq67OCipdxKwe4rNDxyeepYnt5ALcnhuXaAUfBoNLo9BUEdG04McUI2ZLb8_rpjdbjLQ&csuir=1&mtid=SwYua9KuGri2hvcPkIXY8Ac&udm=50)


<details>
<summary><b>Can you explain Task in swift in easy way ?</b></summary>

**A Task in Swift is a wrapper that lets you run async (background/waiting) code inside regular, synchronous code.**  

Think of your normal Swift code as a single-lane road. Cars move one after another, and if one stops (like waiting for an internet download), everything behind it freezes.  

When you create a Task, you are building a side lane for a specific job. The main road keeps moving without freezing while the side lane handles the slow work.  


### The 4 Core Things to Know About `Task`

• 1. It is the "Bridge" (sync \(\rightarrow \) async)
You cannot call an async function directly inside a normal function (like a button tap IBAction or viewDidLoad). Wrapping it in Task { ... } creates the bridge that makes it allowed.
• 2. It starts immediately
The moment you write Task { ... }, Swift starts running the code inside it right away. You do not need to call .start() or .resume().
• 3. You can await its result
If you save the task in a variable (let myTask = Task { ... }), other async code can wait for it to finish and grab whatever value it returns using await myTask.value.
• 4. You can cancel() it
If the user leaves the screen and you no longer need the data, you can call myTask.cancel() to stop wasting battery and network data.

Simple Code Example

Imagine you have a normal button tap (synchronous), and you want to fetch a user's profile from the internet (asynchronous).
swift
// 1. An asynchronous function (takes time to finish)
func fetchUserName() async -> String {
    try? await Task.sleep(for: .seconds(2)) // Simulates network delay
    return "Alex"
}

// 2. A normal synchronous function (e.g., a button tap)
func onLoginButtonTapped() {
    print("1. Button tapped")

    // Use Task to bridge into async code
    let loginTask = Task {
        let name = await fetchUserName()
        print("3. Welcome, \(name)!")
    }

    print("2. UI stays responsive while loading...")
    
    // Optional: If you needed to stop it early:
    // loginTask.cancel()
}
Use code with caution.
Output order:
1. 1. Button tapped
2. 2. UI stays responsive while loading... (Runs immediately without waiting!)
3. 3. Welcome, Alex! (Prints 2 seconds later when the Task finishes)

Quick Mental Checklist


Concept    Easy Analogy
Task { ... }    Hiring a helper to do a slow chore while you keep working.
await    Pausing only that specific helper until their step is done.
task.value    Asking the helper for the final result they brought back.
task.cancel()    Telling the helper to stop because you don't need it anymore.

Quick Mental ChecklistExport to Sheets
Would you like to explore:
Task.detached vs regular Task (when to break away from the current context)Handling errors inside a Task (try await and .result)SwiftUI's .task modifier (how SwiftUI manages task lifecycles automatically)
Let me know which one would help most!


</details>

---

<details>
<summary><b>Why you are saying Task is a wrapper?

Explain context - Task provides a context in which asynchronous code can execute and can also be cancelled or awaited for its result.</b></summary>

Task is called a "wrapper" because you literally wrap your async code inside its { ... } closure, and in technical terms, that curly-brace environment is its "context."

1. Why Task is called a "Wrapper"

In Swift, normal (synchronous) functions do not have the ability to pause (await) or resume later. If you try to call an async function directly inside a normal function, Swift gives you a compiler error.
To make it work, you enclose (wrap) your asynchronous code inside Task { ... }:
swift
func normalFunction() {
    // ❌ Error: 'async' call in a function that does not support concurrency
    // let data = await fetchData() 

    // ✅ Wrapped inside a Task:
    Task {
        let data = await fetchData()
    }
}
Use code with caution.
Just like wrapping a fragile item in a shipping box so a courier can handle it, you wrap async code in a Task so Swift's concurrency system can schedule, pause, and resume it.

2. What "Context" Means

In programming, context simply means "the surrounding environment and rules where code runs."
When you put code inside Task { ... }, Swift builds a special environment around it with three superpowers that normal code doesn't have:
• 1. The ability to pause (await): Inside a Task context, Swift knows how to save your variables, pause execution while waiting for the internet, free up the thread for other work, and pick back up right where it left off.
• 2. Inherited rules (Actor & Priority): A Task automatically remembers where it was created. If you create a Task on the @MainActor (the UI thread), the context carries that rule inside so you can safely update UI labels after an await.
• 3. Built-in tracking (Cancellation & Results): The context attaches metadata to your running code. Any function running inside that Task can check Task.isCancelled to see if it should stop, and external code can attach to that context via await task.value to wait for the final output.

Quick Summary

• Wrapper: The Task { ... } box you put around async code so synchronous code can launch it.
• Context: The smart environment inside that box that allows pausing (await), tracks cancellation (isCancelled), and remembers thread rules (@MainActor).
Would you like to see a quick code example of:
How context inheritance works with @MainActorHow code inside a Task checks for cancellation (Task.checkCancellation())
Let me know which one you'd like to dive into!


</details>

---

<details>
<summary><b>How context inheritance works with @MainActor</b></summary>

When you create a Task { ... } inside a @MainActor function or view, the task automatically inherits that @MainActor rule—meaning its code runs on the main thread so you can safely update the UI.
Think of @MainActor as a VIP badge for the main UI thread. When a @MainActor function creates a Task, it passes that VIP badge along to the task.

How It Works Step-by-Step

Here is what happens behind the scenes in a typical SwiftUI View or UIViewController (which are @MainActor by default):
swift
@MainActor
class ProfileViewModel: ObservableObject {
    @Published var username = "Loading..."

    func loadProfile() {
        // 1. This function is on @MainActor.
        // 2. Creating a Task here INHERITS @MainActor!
        Task {
            // ✅ Starts on Main Thread
            
            // 3. 'await' pauses the Task. The slow network call 
            // runs on a background thread so the UI doesn't freeze.
            let fetchedName = await fetchFromServer() 
            
            // 4. Automatically jumps BACK to @MainActor (Main Thread)!
            // Safe to update UI without DispatchQueue.main.async!
            self.username = fetchedName 
        }
    }
}
Use code with caution.

Why This Is So Helpful

Before Task and @MainActor, you had to manually write DispatchQueue.main.async { ... } after every network call to avoid crashing the app when updating UI.
Because Task inherits the actor context, Swift handles the thread hopping for you:
1. Starts on @MainActor.
2. Hops to a background thread during await fetchFromServer().
3. Hops right back to @MainActor once the data arrives.

Breaking the Inheritance: Task.detached

Sometimes you don't want a heavy task to stay attached to @MainActor (for example, processing a massive image or parsing a huge JSON file).
If you use Task.detached { ... }, it ignores where it was created and runs completely on a background thread without the @MainActor badge:
swift
@MainActor
func processHeavyFile() {
    Task.detached {
        // ❌ Does NOT inherit @MainActor (runs on background thread)
        let result = heavyCalculation()
        
        // To update UI from here, you must explicitly hop back:
        await MainActor.run {
            self.statusLabel = result
        }
    }
}
Use code with caution.

Summary Table


Creation Type    Inherits @MainActor?    Safe to Update UI Directly?
Task { ... }    Yes (if created on @MainActor)    Yes
Task.detached { ... }    No (always starts on background)    No (must use MainActor.run)

Summary TableExport to Sheets
Would you like to explore:
How cooperative cancellation works inside a Task (Task.isCancelled vs Task.checkCancellation())What happens when you call a non-isolated async function from a @MainActor task
Let me know what you'd like to check out next!

</details>

---

<details>
<summary><b>Task.detached vs regular Task (when to break away from the current context)</b></summary>

SwiftUI's .task modifier automatically creates a Task when a view appears on screen and automatically cancels it the moment the view disappears.
If you use .onAppear { Task { ... } }, you have to manually store the Task in a @State variable and call .cancel() in .onDisappear. The .task modifier handles that entire lifecycle for you out of the box.

Basic Usage: .task { ... }

Attach .task directly to any SwiftUI view. You don't even need to type Task { ... } inside it because the closure is already an asynchronous context.
swift
struct ProfileView: View {
    @State private var username = "Loading..."

    var body: some View {
        Text(username)
            // 1. Starts automatically when Text appears on screen
            // 2. Cancels automatically if the user navigates away early
            .task {
                username = await fetchUserName()
            }
    }

    func fetchUserName() async -> String {
        try? await Task.sleep(for: .seconds(2))
        return "Alex"
    }
}
Use code with caution.

What Happens When the User Leaves Early?

1. User opens ProfileView → .task starts downloading the profile.
2. User taps Back after 0.5 seconds → SwiftUI destroys ProfileView and automatically calls .cancel() on that task.
3. Because URLSession and Task.sleep respect cancellation, the network download immediately stops instead of wasting battery or updating a dead screen.

Restarting Automatically: .task(id: ...)

Sometimes you want the task to re-run whenever a specific value changes (like a search query or a selected user ID). Use .task(id:) for this:
swift
struct SearchView: View {
    @State private var searchText = ""
    @State private var results: [String] = []

    var body: some View {
        List(results, id: \.self) { item in
            Text(item)
        }
        .searchable(text: $searchText)
        // Whenever `searchText` changes:
        // 1. SwiftUI CANCELS the previous search task.
        // 2. SwiftUI STARTS a brand-new task for the new text.
        .task(id: searchText) {
            guard !searchText.isEmpty else {
                results = []
                return
            }
            
            // Built-in debounce! If user keeps typing, Task.sleep cancels automatically
            try? await Task.sleep(for: .milliseconds(300))
            results = await searchAPI(query: searchText)
        }
    }
}
Use code with caution.

.onAppear + Task vs. .task Modifier


Feature    .onAppear { Task { ... } }    .task { ... }
Starts when view appears    Yes    Yes
Auto-cancels on disappear    No (keeps running in background)    Yes
Re-runs when a value changes    Requires extra .onChange logic    Built-in with .task(id:)
Inherits @MainActor    Yes    Yes

.onAppear + Task vs. .task ModifierExport to Sheets

Two Quick Rules to Keep in Mind

• Respect cancellation in custom loops: SwiftUI marks the task as cancelled, which automatically stops Apple APIs (URLSession, Task.sleep). If you write your own heavy while or for loop inside .task, check Task.isCancelled so it stops promptly when the view closes.
• Errors don't throw out of .task: The .task closure does not accept throwing errors directly—wrap throwing calls in a do-catch block inside .task.
Would you like to explore:
How cooperative cancellation works (Task.isCancelled vs Task.checkCancellation()) inside custom loopsHow to combine .task with a @MainActor ViewModel cleanly in SwiftUI
Let me know which one you'd like to check out next!

</details>

---

<details>
<summary><b>Can we store `Task.detached` also?</b></summary>

Yes, you can store Task.detached in a variable or property in the exact same way you store a regular Task.
Both Task { ... } and Task.detached { ... } return the exact same Task<Success, Failure> type, which means you can save it, await its .value, read its .result, or call .cancel() on it later.

How Storing Task.detached Works

swift
class ImageProcessor {
    // 1. Declare a property to hold the detached task
    private var processingTask: Task<UIImage, Error>?

    func startProcessing(image: UIImage) {
        // Optional: Cancel any previous task before starting a new one
        processingTask?.cancel()

        // 2. Store the detached task in the property
        processingTask = Task.detached(priority: .userInitiated) {
            // Check cancellation during heavy work
            try Task.checkCancellation()
            return try self.applyHeavyFilter(to: image)
        }
    }

    func getProcessedImage() async throws -> UIImage? {
        // 3. Await its value later just like a regular Task
        return try await processingTask?.value
    }

    func cancelProcessing() {
        // 4. Cancel it manually when no longer needed
        processingTask?.cancel()
        processingTask = nil
    }
}
Use code with caution.

Two Important Things to Watch Out For

• You must cancel it manually: Because Task.detached has no parent, it will never cancel automatically—even if the class that created it is destroyed (deinit), unless you explicitly call .cancel() inside deinit.
• Watch out for retain cycles ([weak self]): If you store Task.detached as a property on self and reference self strongly inside the closure, self holds the task while the task holds self until the work finishes. Use [weak self] if the work might run for a long time and you want deinit to fire immediately when the object is dismissed:swift
processingTask = Task.detached { [weak self] in
    guard let self else { return }
    // ...
}
Use code with caution.
Would you like to see:
How to handle retain cycles and deinit cleanup when storing Task or Task.detached in a ViewModelHow cooperative cancellation (Task.isCancelled vs Task.checkCancellation()) stops heavy loops inside a detached task
Let me know which one you'd like to explore!

</details>

---

<details>
<summary><b>How to handle retain cycles and deinit cleanup when storing Task or Task.detached in a ViewModel</b></summary>

To prevent retain cycles and ensure proper cleanup when storing a Task in a ViewModel, capture [weak self] inside the task closure and cancel the stored task inside deinit.

The Retain Cycle Trap

A Task closure holds a strong reference to self until the task finishes running. If your ViewModel stores that Task in a property, a temporary retain cycle forms:
• ViewModel → holds a strong reference to loadTask
• loadTask → holds a strong reference to ViewModel (self)
If the user closes the screen while a 30-second download or loop is running, deinit will not run until the task finishes—meaning you can't cancel it in deinit.

The Clean Pattern ([weak self] + deinit)

Using [weak self] breaks the strong reference from the task back to the ViewModel. When the user leaves the screen, deinit fires immediately and cancels the task:
swift
@MainActor
final class UserViewModel: ObservableObject {
    @Published var userName: String = ""
    
    // 1. Store the Task in a property
    private var fetchTask: Task<Void, Never>?

    func loadUser() {
        // Cancel any previous task before starting a new one
        fetchTask?.cancel()

        // 2. Capture [weak self] so the Task doesn't keep the ViewModel alive
        fetchTask = Task { [weak self] in
            // Optional: Check if self still exists before starting heavy work
            guard let self else { return }

            do {
                let name = try await self.fetchFromAPI()
                
                // 3. Re-check cancellation or weak self after the suspension point
                guard !Task.isCancelled else { return }
                self.userName = name
            } catch {
                // Handle errors (ignore CancellationError if desired)
                if !(error is CancellationError) {
                    print("Error: \(error)")
                }
            }
        }
    }

    // 4. deinit runs immediately when the ViewModel is dismissed
    deinit {
        fetchTask?.cancel()
    }
}
Use code with caution.

Two Subtle Rules to Watch Out For

• Avoid guard let self at the very top of a long task:
If you write guard let self else { return } on line 1, self becomes a strong local variable for the entire duration of the closure. Until the closure hits its closing brace }, self stays alive and deinit is delayed. Instead, access self?. optionally or only unwrap self right when updating properties:swift
fetchTask = Task { [weak self] in
    // Doesn't hold a strong reference to `self` while waiting!
    let data = try? await self?.networkService.fetch()

    // Only grabs `self` briefly to update UI state
    self?.userName = data?.name ?? ""
}
Use code with caution.
• @MainActor and deinit in Swift:
If your ViewModel is marked @MainActor, accessing a non-Sendable property inside deinit can trigger a Swift 6 concurrency warning because deinit is non-isolated by default. Calling fetchTask?.cancel() is completely safe in deinit because Task conforms to Sendable and .cancel() is thread-safe.

Summary Checklist


Step    Action    Why It Matters
1. Capture [weak self]    Task { [weak self] in ... }    Prevents the Task from keeping the ViewModel alive after the view closes.
2. Keep self weak across await    Use self?. instead of early guard let self    Allows deinit to fire during a slow await instead of waiting for it to finish.
3. Cancel in deinit    deinit { task?.cancel() }    Immediately stops network calls or background work when the ViewModel is destroyed.

Summary ChecklistExport to Sheets
Would you like to see:
How cooperative cancellation (Task.isCancelled vs Task.checkCancellation()) stops custom loops inside that cancelled taskHow to avoid storing tasks manually in a ViewModel by letting SwiftUI's .task modifier manage the lifecycle instead
Let me know which one you'd like to explore next!

</details>

---

<details>
<summary><b>How to avoid storing tasks manually in a ViewModel by letting SwiftUI's .task modifier manage the lifecycle instead</b></summary>

Make your ViewModel methods plain async functions instead of creating Task { ... } inside them, and call those methods directly from SwiftUI's .task modifier.
By moving the Task creation out of the ViewModel and into the View's .task modifier, SwiftUI owns the task's lifecycle. You eliminate stored Task properties, [weak self] boilerplate, and deinit cancellation code completely.

Before vs. After


❌ Before: ViewModel Manages the Task Manually

swift
@MainActor
final class ProfileViewModel: ObservableObject {
    @Published var username = ""
    private var loadTask: Task<Void, Never>? // Extra state to manage

    func loadProfile() {
        loadTask?.cancel()
        loadTask = Task { [weak self] in // Boilerplate [weak self]
            let name = try? await self?.fetchUser()
            self?.username = name ?? "Error"
        }
    }

    deinit {
        loadTask?.cancel() // Manual cleanup
    }
}
Use code with caution.

✅ After: ViewModel Exposes Plain async Functions

swift
@MainActor
final class ProfileViewModel: ObservableObject {
    @Published var username = "Loading..."

    // 1. Just a normal async method—no Task, no [weak self], no deinit!
    func loadProfile() async {
        do {
            username = try await fetchUser()
        } catch is CancellationError {
            // View disappeared—do nothing
        } catch {
            username = "Failed to load"
        }
    }
}

struct ProfileView: View {
    @StateObject private var viewModel = ProfileViewModel()

    var body: some View {
        Text(viewModel.username)
            // 2. SwiftUI creates the Task on appear and cancels it on disappear!
            .task {
                await viewModel.loadProfile()
            }
    }
}
Use code with caution.

Handling User Actions (Button Taps & Search) Without Stored Tasks

You can also avoid storing tasks for user-triggered actions using .task(id:):
swift
@MainActor
final class SearchViewModel: ObservableObject {
    @Published var query = ""
    @Published var results: [String] = []
    @Published var refreshTrigger = UUID() // Optional trigger for manual button taps

    func search() async {
        guard !query.isEmpty else {
            results = []
            return
        }
        // Debounce: if user keeps typing, SwiftUI cancels this sleep automatically
        try? await Task.sleep(for: .milliseconds(300))
        results = (try? await apiSearch(query)) ?? []
    }
}

struct SearchView: View {
    @StateObject private var viewModel = SearchViewModel()

    var body: some View {
        VStack {
            TextField("Search...", text: $viewModel.query)
            Button("Refresh") {
                // Changing the ID automatically cancels any in-flight search and starts a new one
                viewModel.refreshTrigger = UUID()
            }
            List(viewModel.results, id: \.self) { Text($0) }
        }
        // Automatically cancels and restarts whenever `query` changes
        .task(id: viewModel.query) {
            await viewModel.search()
        }
        // Automatically cancels and restarts when Refresh is tapped
        .task(id: viewModel.refreshTrigger) {
            await viewModel.search()
        }
    }
}
Use code with caution.

Why This Pattern Is Cleaner


Aspect    Manual Task in ViewModel    .task + async ViewModel Methods
Cancellation    Must store Task and cancel in deinit    Automatic when the View disappears
Memory Management    Requires [weak self] to avoid retain cycles    No retain cycles (View owns the task, not ViewModel)
Unit Testing    Hard to test (fire-and-forget Task finishes unpredictably)    Easy to test (await viewModel.loadProfile() in tests)
Duplicate Calls    Must manually call task?.cancel() before starting a new one    Automatic via .task(id:)

Why This Pattern Is CleanerExport to Sheets
Would you like to explore:
How cooperative cancellation (Task.isCancelled vs Task.checkCancellation()) works inside those async ViewModel methodsWhen you still need to store a manual Task inside a ViewModel (e.g., work that must survive after a view disappears, like saving data or uploading)
Let me know which one you'd like to check out next!

</details>

---








<details>
<summary><b>Q8. What is a Task?</b></summary>

**Interview-friendly definition**

> A Task is a unit of asynchronous work. It provides a context in which asynchronous code can execute and can also be cancelled or awaited for its result.

Apple defines Task as a unit of asynchronous work; tasks begin running after creation and can be cancelled or awaited. 


**Simple example**

```swift
import Foundation

Task {
    print("Task started")

    try? await Task.sleep(for: .seconds(2))

    print("Task finished")
}
```

**Mental model**

```text
async function
      ↓
needs execution
      ↓
     Task
      ↓
asynchronous work
```
</details>

---

<details>
<summary><b>Q9. Why do we need Task {}?</b></summary>

Because it gives synchronous code a way to start asynchronous work.

For example, SwiftUI:
  
```swift
Button("Load User") {
    Task {
        let user = await fetchUser()
        print(user)
    }
}
```

**Interview answer**

> `Task` is commonly used as a bridge when synchronous code needs to start asynchronous work.
</details>

---

<details>
<summary><b>Q10. Does creating a Task start it automatically?</b></summary>

Yes.

```swift
let task = Task {
    print("Running")
}
```

You don't call:

```swift
task.start() // ❌
```

Tasks begin executing after creation.

</details>

---

<details>
<summary><b>Q11. Can I get a result from a Task?</b></summary>

Yes.

```swift
let task = Task {
    return 42
}

let result = await task.value

print(result)
```

Full example:

```swift
import Foundation

let task = Task {
    try? await Task.sleep(for: .seconds(1))
    return 42
}

Task {
    let result = await task.value
    print("Result:", result)
}
```

**Mental model**

```
Task
 │
 └── produces Result
          ↓
      task.value
      
```
</details>

---

<details>
<summary><b>Q12. What is Task {} vs Task.detached?</b></summary>

In Swift concurrency, both `Task { ... }` and `Task.detached { ... }` create new concurrent asynchronous work, but they handle **actor isolation** and **context inheritance** differently.

[Actor Isolation](https://github.com/siddharth201/MyNotes/blob/main/iOS/Swift/Multithreading/ModernConcurrencyiniOS%E2%80%94InterviewTutorial/Misc/ActorIsolation.md)

---

### Key Difference in Plain English

* **`Task { ... }` (Inheriting Task):** Inherits the current context. If you launch it from the `@MainActor` (like a SwiftUI View or UIViewController), the code inside the block automatically runs on the `@MainActor`. It also inherits priority and task-local values.
* **`Task.detached { ... }` (Detached Task):** Completely cuts ties with the surrounding context. Even if you start it from the `@MainActor`, it runs on the background global cooperative thread pool without blocking the UI or inheriting priority.

---

### Executable Example

[Executable Example](https://github.com/siddharth201/MyNotes/blob/main/Demos/ActorIsolation/Task-vs-DetachedTask.swift)

### When to Use Which?

* **Use `Task { }` by default:** 95% of the time in app development. It lets you call async functions from button taps, triggers UI updates safely without context-switching headaches, and preserves cancellation hierarchies.
* **Use `Task.detached { }` sparingly:** Only when doing CPU-intensive work (e.g., resizing an image, decrypting a payload, file compression) that was triggered from the main actor and shouldn't block the UI thread or inherit its high priority.



</details>

---

<details>
<summary><b>Q13. Run Task vs Task.detached</b></summary>

```swift

import Foundation
import Dispatch

// Global helper: dynamically inspects if current execution is on the Main queue/actor
func isCurrentlyOnMainActor() -> Bool {
    // In GCD terms, MainActor work executes on DispatchQueue.main
    Thread.isMainThread // Valid in top-level non-async helper
}

@MainActor
class ViewModel {
    
    func runExample() async {
        print("1. Called from @MainActor? ->", isCurrentlyOnMainActor())
        
        // MARK: - Regular Task
        // Inherits @MainActor context
        Task {
            let onMain = isCurrentlyOnMainActor()
            print("2. Task (Regular): @MainActor? ->", onMain)
        }
        
        // MARK: - Task.detached
        // Completely non-isolated; runs on global cooperative pool
        Task.detached {
            // Computed dynamically at runtime inside the detached task
            let onMain = isCurrentlyOnMainActor()
            print("3. Task.detached: @MainActor? ->", onMain)
        }
    }
}

// Top-level script execution
let vm = await ViewModel()
await vm.runExample()

// Allow background tasks to finish before process exits
try? await Task.sleep(nanoseconds: 500_000_000)
```

### Why Does This Work Without Compiler Warnings?

Moving `isCurrentlyOnMainActor()` into a synchronous function avoids the `"Thread.isMainThread is unavailable from asynchronous contexts"` warning that Swift emits when you call it directly inside an `async` function body.

Inside `Task.detached { ... }`, calling `isCurrentlyOnMainActor()` evaluates the actual thread the task is scheduled on at that exact millisecond. It dynamically prints false because it was dispatched to the cooperative thread pool, not because of a hardcoded value.
</details>

---

