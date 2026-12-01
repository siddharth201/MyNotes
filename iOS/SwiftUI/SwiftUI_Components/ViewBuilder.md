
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

## Example

Paste this directly into your `ContentView.swift` and run it in Xcode Preview or the Simulator:

```swift
import SwiftUI

// 1. Reusable container using @ViewBuilder
struct CardView<Content: View>: View {
    @ViewBuilder let content: () -> Content

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            content()
        }
        .frame(maxWidth: .infinity, alignment: .leading)
        .padding()
        .background(Color(.secondarySystemBackground))
        .clipShape(RoundedRectangle(cornerRadius: 12))
    }
}

// 2. Main runnable view
struct ContentView: View {
    @State private var isExpress = true

    var body: some View {
        VStack(spacing: 20) {
            Toggle("Express Shipping", isOn: $isExpress)

            CardView {
                Text("Order #1024")
                    .font(.headline)

                Text("MacBook Air M3")
                    .foregroundStyle(.secondary)

                statusBadge(isExpress: isExpress)
            }
        }
        .padding()
    }

    // 3. Helper function using @ViewBuilder to return different view types
    @ViewBuilder
    func statusBadge(isExpress: Bool) -> some View {
        if isExpress {
            Label("Arrives Tomorrow", systemImage: "bolt.fill")
                .foregroundStyle(.orange)
        } else {
            Text("Standard Delivery (3–5 days)")
                .font(.caption)
                .foregroundStyle(.gray)
        }
    }
}

#Preview {
    ContentView()
}

```

Toggle the **Express Shipping** switch to see `statusBadge` swap between a `Label` and a `Text` view inside the `CardView`.
