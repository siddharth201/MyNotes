
`@ViewBuilder` is a SwiftUI attribute that lets a closure, function, or property accept **multiple views** (and `if/else` statements) and automatically combine them into one view—the exact same way `VStack` and `HStack` work.

Without `@ViewBuilder`, a custom container could only accept a **single** view.

### Simple Example: A Reusable Card Container

```swift
struct CardView<Content: View>: View {
    @ViewBuilder let content: () -> Content

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            content()
        }
        .padding()
        .background(Color(.systemBackground))
        .clipShape(RoundedRectangle(cornerRadius: 12))
        .shadow(radius: 4)
    }
}

```

### How to use it:

Because of `@ViewBuilder`, you can drop multiple views and conditions directly inside `CardView { ... }`:

```swift
CardView {
    Text("Order Confirmed")
        .font(.headline)
    
    Text("Your package will arrive tomorrow.")
        .foregroundStyle(.secondary)
    
    if isExpressShipping {
        Label("Express", systemImage: "bolt.fill")
            .foregroundStyle(.orange)
    }
}

```

### Where else you'll see it:

You can also put `@ViewBuilder` on helper functions inside a view when returning different view types with `if/else`:

```swift
@ViewBuilder
func statusBadge(isLoggedIn: Bool) -> some View {
    if isLoggedIn {
        Image(systemName: "checkmark.circle.fill") // Returns Image
    } else {
        Text("Guest") // Returns Text (would fail to compile without @ViewBuilder)
    }
}

```
