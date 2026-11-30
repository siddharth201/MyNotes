

[Chat-GPT Link](https://chatgpt.com/s/t_6b0d6cc659048191992de6450338fbc2)

Good question, friend! This is where understanding Generics becomes interesting.

Suppose we have a generic addition function:

```
func add<T: Numeric>(_ a: T, _ b: T) -> T {
    return a + b
}
```

Now let's call it with different combinations.

```
print(add(10, 20))       // Works: Int + Int
print(add(10.5, 20.5))   // Works: Double + Double

print(add(10, 20.5))     // Compilation Error
```

**Why does the last example fail?**

Because both parameters use the same generic type `T`.

When you pass:

- First parameter: `Int`
- Second parameter: `Double`

Swift cannot infer one single type `T` that satisfies both arguments.

## **1. Solution: Use two generic parameters**

We can write:

```
func add<T: Numeric, U: Numeric>(_ a: T, _ b: U) {
    // How do we add them?
}
```

But wait! There is another problem.

Swift doesn't automatically allow arithmetic between different numeric types.

For example:

```
let a: Int = 10
let b: Double = 20.5

print(a + b) // Compilation Error
```

We need to convert one value into a common numeric type.

## **2. Practical solution: Convert both values to Double**

```

func add<T: Numeric, U: Numeric>(
    _ a: T,
    _ b: U
) -> Double {

    return Double(a) + Double(b)
}

print(add(10, 20))       // 30.0
print(add(10, 20.5))     // 30.5
print(add(10.5, 20.5))   // 41.0

```

Here:

- `T` represents the first parameter's type.
- `U` represents the second parameter's type.
- Both must conform to `Numeric`.
- We convert both into `Double` before addition.

## **3. Important interview takeaway**

| Declaration                | Can accept Int + Double?                         |
| -------------------------- | ------------------------------------------------ |
| `<T: Numeric>`             | No                                               |
| `<T: Numeric, U: Numeric>` | Yes, with appropriate conversion                 |
| `<T, U>`                   | Yes, but arithmetic needs additional constraints |

**Remember this difference:**

```
<T: Numeric>
```

Both parameters must have the same type.

```
<T: Numeric, U: Numeric>
```

Both parameters can have different numeric types.

### **One question for you**

Suppose I ask you to implement this:

```
func add<T: Numeric, U: Numeric>(_ a: T, _ b: U) -> ?
```

Instead of returning `Double`, can we return the actual result type while preserving the original numeric precision?

This is a good next-level Generics interview question.
