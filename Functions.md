As we already mentioned, a function is a collection of statements describing a specific task, which can be used as reusable pieces of code.
We have already seen one function, called `main`.
As a program grows in complexity, it becomes desirable to create new ones and organize code in a structured, logical way.

Functions are declared with the keyword `fun`, followed by a name, a parameter list and a return type.
Each function contains a body describing its behavior as a sequence of statements, enclosed in braces:

```val
fun min(lhs: Int, rhs: Int) -> Int {
  if lhs < rhs {
    ret lhs
  } else {
    ret rhs
  }
}
```

Like in mathematics, a function has a signature of the form `A -> B`, where `A` is its domain (i.e., input type) and `B` its codomain (i.e., return type).
In the above example, the signature of the function is `(lhs: Int, rhs: Int) -> Int`, meaning that it takes two Int parameters and returns one `Int` value.

## Parameter Labels

Notice that argument labels are part of the function signature, which is in contrast to most mainstream programming languages.
The reason is that, in Val, parameter labels **must** be given when a function is called:

```val
fun min(lhs: Int, rhs: Int) -> Int { /* ... */ }
fun main() {
  print(min(lhs: 1, rhs: 2))
}
// Prints 1
```

It is possible to distinguish between the labels, used externally, and their name within the function body.
The external label is appears first place, and the internal name appears second:

```val
fun min(between lhs: Int, and rhs: Int) -> Int { /* ... */ }
fun main() {
  print(min(between: 1, and: 2))
}
// Prints 1
```

Parameter names can prove very useful to distinguish overloaded functions, for code readability, or when the parameters are not completely obvious.
Nonetheless, it is possible to skip them by using an underscore `_`:

```val
fun min(_ lhs: Int, _ rhs: Int) -> Int { /* ... */ }
fun main() {
  print(min(1, 2))
}
// Prints 1
```

In this case, the signature of the function omits the label.
For instance, the signature of the above function is `(Int, Int) -> Int`.

## Return Values

Functions can return tuples, effectively emulating multiple return values:

```val
fun dup(_ x: Int) -> (Int, Int) {
  ret (a: x, b: x)
}
fun main() {
  val (x, y) = dup(8)
}
```

Functions can also return nothing.
In this case, the return type of the function is `Unit` and is not required to be specified explicitly in the function declaration:

```val
// The signature of the function is '(String) -> Unit'
fun greet(_ name: String) {
  print("Hello, " + name)
}
```

## Mutating parameters

Val has a pass-by-value semantics.
When a function is called, its arguments are eagerly evaluated and assigned (by copy or move) to the callee's parameters.
As a result, the callee always gets values that are completely independent from the caller.

There are, however, situations in which we might want to modify a value from the call site.
This behavior can be achieved by using _mutating parameters_.
A mutating parameter is declared by prefixing its type with the keyword `mut`, prompting its argument to be passed by reference.

```val
fun swap(_ x: mut Int, _ y: mut Int) {
  (x, y) = (y, x)
}
```

The caller should be aware that the arguments it provides can be modified.
Val requires that this information be rendered explicit in the syntax by prefixing arguments to mutating parameters with the operator `&`:

```val
fun main() {
  var (a, b) = (4, 8)
  swap(&a, &b)
  print(a)
  // Prints 8
}
```

In order to preserve value independence, arguments to mutating parameters must be unique.
For instance, the following program will be rejected by the compiler:

```val
fun main() {
  var a = 4
  swap(&a, &a)
  // error: violation of exclusive access to 'a'
}
```

## Overloading

Val supports _overloading_.
The same function name can be used in multiple function declarations, as long as all signatures differ.
When referring to an overloaded function name, the compiler selects the appropriate declaration depending on the given parameters:

```val
fun greet(_ name: String, with message: String) {
  print(message + ", " + name)
}
fun greet(_ name: String) {
  print("Hello, \(name)")
}
fun main() {
  greet("Brock", with: "Welcome")
  // Welcome, Brock
  greet("Brock")
  // Hello, Brock
}
```

## Local and Anonymous Functions

A function declared within the body of another function is said to be _local_.
Unlike global functions, local functions cannot be overloaded, or used before they are declared.
They may, however, refer to the value of other local constants and variables.

```val
fun main() {
  val x = 42
  fun constant() -> Int { ret x }
  print(constant())
  // Prints 42
}
```

In the above example, the function `constant` is local because it is declared within the function `main`.
Further, it refers to the local variable `x`, defined outside of its scope, effectively _capturing_ its value.

Captures have the same semantics as assignments.
When a variable is captured, its value is copied (or moved) inside the local function's closure.
Hence, the function gets its own independent value.
For instance, in the following example, every call to the function `constant` will produce the same value, even after the value of the captured variable is modified:

```val
fun main() {
  var x = 42
  fun constant() -> Int { ret x }
  x = 43
  print(constant())
  // Prints 42
}
```

Functions are first-class citizen in Val, meaning that they can be assigned to constants and variables, like any other value:

```val
fun main() {
  val x = 42
  fun constant() -> Int { ret x }
  val f = constant
  print(f())
  // Prints 42
}
```

It is also possible to declare functions directly within an expression, typically to assign it to a variable or pass it as an argument.
In this case, the declaration should not have name, and the function is said to be _anonymous_:

```val
fun main() {
  val inc = fun(_ x: Int) -> Int { ret x + 1 }
  print(inc(2))
  // Prints 3
}
```

Although parameter labels are part of a function's signature (and therefore of its type), Val can attempt to match explicit labels with ignored ones in assignments.
This feature is particularly useful to define higher-order functions that accepts other functions as argument:

```val
fun apply(f: Int -> Int, to argument: Int) -> Int {
  ret f(argument)
}
fun main() {
  val x = apply(f: fun(x: Int) -> Int { ret x }, to: 42)
  print(x)
  // Prints 42
}
```

In the above example, although the anonymous function has a signature `(x: Int) -> Int`, it can be passed as an argument to a parameter of type `Int -> Int`.
The program is accepted because Val is able to match both function types, despite one having an explicit label.
Note, however, that signatures with different explicit labels will never match.
For instance, `(x: Int) -> Int` and `(y: Int) -> Int` denote incompatible function types.

If the expected type of a function is explicit from its context, the type annotations of its parameters can be omitted.
This situation typically occurs when a local function is passed as a literal argument to a higher-order function:

```val
fun apply(f: Int -> Int, to argument: Int) -> Int {
  ret f(argument)
}
fun main() {
  val x = apply(f: fun(x) -> Int { ret x }, to: 42)
  print(x)
  // Prints 42
}
```

## Volatile Functions

In Val, a function is _volatile_ if its return value does not depend solely on its argument.
Such functions result from the creation of a hidden state that is updated every time they are called.
Their declaration must be prefixed by the keyword `volatile`:

```val
var x = 0
volatile fun counter() -> Int {
  x = x + 1
  ret x
}

print(counter())
// Prints 1
print(counter())
// Prints 2
```

In the above program, the function `counter` returns captures the value of a local variable `x` and uses it to store the internal state of a simple counter.
Put differently, `counter` has a side effect: it increases the value of `x` in its closure every time it is called.
This side effect is hidden, because the value of the variable `x` declared inside the function `main` is independent from the value of the variable `x` captured in `counter`'s closure.

A volatile function has a signature of the form `volatile A -> B`.
Although volatile functions are first-class, copyable values too, they cannot be called unless assigned to a variable.
In function arguments, they must either be passed as a mutating argument, or copied to a variable inside the callee:

```val
fun apply1(f: mut volatile () -> Int) -> Int {
  ret f()
}
fun apply2(f: volatile () -> Int) -> Int {
  var g = f
  ret g()
}
```
