
<details>
<summary>$\color{red}{\huge{\textbf{1. iOS Basics}}}$</summary>

<details>
<summary><b>Q. Can you explain the iOS Application Lifecycle?</b></summary>

(NIABS)

**1. Not Running:** App is not launched or has been terminated.

**2. Inactive:** App is running but not receiving events (e.g., incoming call).

**3. Active:** App is running in the foreground and receiving user input.

**4. Background:** App is running code in the background but not visible to the user.

**5. Suspended:** App is in memory but not executing code, ready to be resumed quickly.
</details>

---

<details>
<summary><b>What is Enums in Swift ?</b></summary>

Use **FARMS** — it follows the **exact speaking order** of your answer from start to finish:

* **F — Fixed value type:** Groups a fixed set of related options so the compiler guarantees type safety (no invalid values).
* **A — Associated values:** Can attach custom data directly to each case.
* **R — Raw values:** Can back cases with fixed default values (like `String` or `Int`).
* **M — Methods & computed properties:** Not just simple labels—they can hold behavior and calculated properties.
* **S — State modeling:** Go-to tool for modeling state cleanly and avoiding bug-prone strings or booleans.

---

### How It Flows in the Interview (Left to Right)

Just walk through **F → A → R → M → S** in three natural beats:

1. **What it is (F):** *"In Swift, an enum is a **F**ixed value type that groups related options, so the compiler blocks invalid values."*
2. **What makes it special (A-R-M):** *"They aren't just labels—they support **A**ssociated values, **R**aw values, and **M**ethods or computed properties."*
3. **Why you use it (S):** *"They're my go-to tool for clean **S**tate modeling instead of bug-prone strings or booleans."*
</details>

---

<details>
<summary><b>Explain Extension in Swift?</b></summary>

> "In Swift, an extension lets me **plug in** new functionality to any existing type—even built-in types like `String`—without touching its original source code. I can **add** computed properties, methods, and initializers, and use extensions to **conform** to protocols for cleaner code organization. The main rule to remember is that extensions **exclude** stored properties and cannot override existing methods, because they can't alter a type's underlying memory layout."


### Mnemonic to Remember It: **PACE**

Follow **P → A → C → E** in exact speaking order:

* **P — Plug in functionality:** Extend existing types without modifying source code or subclassing.
* **A — Add behavior:** Add computed properties, methods, initializers, subscripts, and nested types.
* **C — Conform to protocols:** Group protocol conformances in separate extensions to keep code modular.
* **E — Excludes stored properties & overrides:** No instance stored properties, no property observers on existing properties, and no overriding existing methods.
</details>

---

<details>
<summary><b>Explain Protocols in Swift</b></summary>

Interview-Friendly Definition (The 30-Second Pitch)

> In Swift, a protocol is a contract that defines what properties and methods a type must have, without dictating how they are implemented. Unlike class inheritance, any type—struct, class, or enum—can adopt multiple protocols. Using protocol extensions, I can also share reusable default implementations across types. They are the backbone of Protocol-Oriented Programming and my go-to tool for decoupling code in delegation, dependency injection, and unit testing.

### Mnemonic to Remember It: CARD

**Follow C → A → R → D in exact speaking order:**

- C — Contract (Blueprint): Defines required properties and methods (what, not how).
- A — Any type: Works with struct, class, and enum, and supports multiple conformance.
- R — Reusable defaults: Protocol extensions provide default implementations (Protocol-Oriented Programming).
- D — Decoupling: Powers delegation, dependency injection, and easy mocking in unit tests.
</details>

---

<details>
<summary><b>Explain Class vs Struct</b></summary>


**V R** ki **I D**  **ARC T** **Per MII** legi

**V**   - Value Type  
**R**   - Reference Type  
**I**   - Initializer Difference  
**D**   - Deinitializer  
**ARC** - ARC (Automatic Reference Counting)  
**T**   - Thread Safety  
**Per** - Performance   
**M**   - Mutability Difference
**I**   - Identity  
**I**   - Inheritance  

### When to use Struct

Use struct when: MINI

✅ model data  
✅ independent values  
✅ no shared ownership  
✅ immutable data preferred  

#### Examples:
```Text
User
Product
Address
APIRequest
APIResponse
Point
Size
Rectangle
Configuration
```
### When to use Class

Use class when: SOLID

✅ shared mutable state needed  
✅ object identity matters  
✅ lifecycle matters  
✅ inheritance needed  
✅ deinit needed  

Examples:
```Text
ViewModel
NetworkManager
Coordinator
CacheManager
SessionManager
DatabaseService
```
</details>

---

<details>
<summary><b>Initializers in Swift</b></summary>


| Letter | Initializer | Remember              |
| ------ | ----------- | --------------------- |
| D      | Default     | `init()`              |
| M      | Memberwise  | Generated for structs |
| C      | Custom      | `init(...)`           |
| F      | Failable    | `init?()`             |
| T      | Throwing    | `init throws`         |
| C      | Convenience | `convenience init`    |
| R      | Required    | `required init`       |
| O      | Overriding  | `override init`       |

## **2. Remember them in 3 groups**

Instead of memorizing eight individually, divide them into three categories.

**Group 1 – How do we create an instance?**

- Default
- Memberwise
- Custom

D M C

**Group 2 – What happens during initialization?**

- Failable
- Throwing

F T

**Group 3 – Class initialization and inheritance**

- Convenience
- Required
- Overriding

C R O

## **3. One-line revision trick**

| Initializer | One-line memory trick                          |
| ----------- | ---------------------------------------------- |
| Default     | Create without arguments                       |
| Memberwise  | Initialize using properties                    |
| Custom      | We define initialization logic                 |
| Failable    | May return `nil`                               |
| Throwing    | May throw an error                             |
| Convenience | Simplifies initialization                      |
| Required    | Subclasses must provide or inherit it          |
| Overriding  | Replaces superclass initializer implementation |

**Important:** These eight are useful initializer categories and forms, not eight mutually exclusive Swift language types. For example, an initializer can be both `required` and `override`.

</details>

</details>

---

<details>
<summary>$\color{red}{\huge{\textbf{15. Application Security in iOS Apps}}}$</summary>

## Q1: What are the fundamental secure coding principles for iOS development?

<details>
<summary>Acronym</summary>

Secure coding in iOS is all about protecting user data, preventing common security vulnerabilities, and building applications that are difficult to exploit.

```text
Acronym - PPE
P – Protecting user data
P – Preventing common security vulnerabilities
E – Exploit-proofed (building applications that are difficult to exploit)
```

The key principles: Remember the word **"SECURE iOS APP"**

| Letter | Meaning                                 |
| ------ | --------------------------------------- |
| **S**  | Secure Storage                          |
| **E**  | Encryption                              |
| **C**  | Secure Communication                    |
| **U**  | User Authentication & Authorization     |
| **R**  | Runtime / Memory Safety                 |
| **E**  | Error Handling                          |
| **I**  | Input Validation                        |
| **O**  | Omit Hardcoded Secrets                  |
| **S**  | Security APIs                           |
| **A**  | Attack Surface Minimization             |
| **P**  | Permission Minimization                 | 
| **P**  | Platform Security Protections           |  


**I (Input Validation) :** $LI_fVAR$
```text
Input format
Length
Allowed characters
Value ranges
Required fields
```

</details>  

---

## Q2: How do you securely clear sensitive data from memory in Swift?**

<details>
<summary>Acronym</summary>

### Remember **"CLEAR"**

Whenever you handle sensitive data, think **CLEAR**.

| Letter | Meaning                                |
| ------ | -------------------------------------- |
| **C**  | Clear memory after use                 |
| **L**  | Limit lifetime of sensitive data       |
| **E**  | Erase mutable bytes (`Data`)           |
| **A**  | Avoid globals and singletons           |
| **R**  | Rely on Keychain for long-term storage |

> 💡 **Quick Tip:** If sensitive data is no longer needed, **CLEAR it**.
</details>  

---

## Q3. What is SSL/TLS? Why is it important for mobile app security?

<details>
<summary>Acronym</summary>  

### Remember **CIA + H**

Whenever you hear **SSL/TLS**, think about the four things it provides.

| Letter | Meaning                              |
| ------ | ------------------------------------ |
| **C**  | Confidentiality (Encrypts data)      |
| **I**  | Integrity (Prevents tampering)       |
| **A**  | Authentication (Verifies the server) |
| **H**  | HTTPS (TLS works behind HTTPS)       |

> 💡 **Quick Tip:** HTTPS is simply **HTTP running over TLS**.

</details>  

---

## Q5: What's the difference between certificate pinning and public key pinning?

<details>
<summary>Acronym</summary>   

### Remember **PIN**

When you hear **Certificate Pinning**, think **PIN**.

| Letter | Meaning                        |
| ------ | ------------------------------ |
| **P**  | Pin one trusted certificate    |
| **I**  | Ignore every other certificate |
| **N**  | No Match → No Connection       |

> 💡 **Quick Tip:** TLS asks, **"Is this certificate trusted?"**
> Certificate Pinning asks, **"Is this *my* certificate?"**

That's the easiest way to remember the difference.  
</details>  

---  

## Q6. When should you implement SSL/TLS Pinning in your iOS application?

<details>
<summary>Acronym</summary>  

### Remember **"SHIELD"**

When should you use SSL Pinning?

| Letter | Meaning                          |
| ------ | -------------------------------- |
| **S**  | Sensitive Data                   |
| **H**  | High Security Apps               |
| **I**  | Internet over Untrusted Networks |
| **E**  | Enterprise & Compliance          |
| **L**  | Login & Authentication Apps      |
| **D**  | Defence against MITM             |

> 💡 **Quick Rule:**
> **If your app protects money, identity, or health, consider SSL Pinning.**
</details>  


</details>



