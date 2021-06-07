## Hello, World!

Every program in Val starts begins with a function, called `main`.
A function is a collection of statements describing a specific task, such as that of writing "Hello, World!" on a terminal:

```val
fun main() {
  print("Hello, World!")
}
```

The three lines above represent a full program.
When the program starts, it calls the `main` function, which contains a single statement.
This statement is a call to another function, called `print`, that simply writes its arguments to the standard output.

### Statements

The statements of a function are executed sequentially (unless [control flow](Control-Flow) is used).
Val does not require any explicit statement delimiter; the compiler is typically able to identify the begin and end of a statement on its own.
A common practice is to simply write each statement on a new line:

```val
fun main() {
  print("Hello,")
  print("World!")
}
```

Nonetheless, you may use semicolons to separate statement explicitly, either for legibility or to disambiguate exceptional situations.

### Comments

You can add comments to include non-executed text in your code and document your program.
Single-line comments begin with two forward slashes.
Multi-line comments start with a forward slash followed by an asterisk and end with the same pair of characters in reverse order:

```val
/* This comment is written
   over two lines. */
fun main() {
  // This comment is written on a single-line.
  print("Hello, World!")
}
```

## Constants and Variables

A variable or a constant is an association (a.k.a. a binding) between a name and a value.
A variable can have its value modified, whereas a constant cannot.

Variables are declared with the keyword `var`.
They can be (re)assigned to a value using the assignment operator `=`:

```val
fun main() {
  var count = 1
  count = 2
}
```

Constants are declared with the keyword `val`.
Unlike variables, it is not possible to assign a value to a constant after its initialization (i.e., its first assignment):

```val
fun main() {
  val name = "Erika"
  name = "Rafael"
  // error: cannot assign to value: 'name' is a constant
}
```

Val's compiler places restrictions on the values that can be assigned to a variable (or constant), which depends on its declaration.
For instance, one cannot assign a floating point number to a variable that has been initialized with an integer value.

```val
fun main() {
  var count = 1
  count = 1.3
  // error: cannot assign value of type 'Double' to type 'Int'
}
```

Val is a _strongly, statically typed_ programming language.
All expressions, including variables, are associated with a type, and each operation on the value represented by those expressions must be well defined for that type.
These constraints are guaranteed statically (i.e., when the program is compiled and before it is evaluated) by Val's compiler.

### Type Annotations

The type of a variable may not be explicit, but it always exists.
If the compiler can infer the type of a variable (or constant) using its initialization, it automatically associates this type with the variable.
Otherwise, it might be necessary to specify the type of a variable with a type annotations.
In the example below, the variable `weight` is explicitly typed with `Double` (for double precision floating point number), which tells Val that it should consider it as a floating point value, even if the constant is not initialized to any value.

```val
val weight: Double
```

### Value Semantics

All types in Val have _(mutable) value semantics_, meaning that the value of a variable can only be changed through operations on that variables.
In other words, one cannot share a mutable state implicitly in (safe) Val.

A key consequence of this property is that assignments do not create aliases, regardless of the type of the variable being assigned.
Instead, the assignment operator creates an independent value, which is in contrast to a number of well-known programming languages, such as Java or Python.

```val
fun main() {
  val foo = (fst: 4, snd: 2)
  var bar = foo
  foo.fst = 8

  // Prints 4, not 8, because 'foo' and 'bar' are two independent values.
  print(bar.fst)
}
```

> Most types in Val are _copyable_.
> When the instance of a copyable type is assigned, a fresh copy, independent of the original, is created, as illustrated in the example above.
> Some types, however, are not copyable (e.g., lenses).
> These are called _move-only types_.
> When the instance of a move-only type is assigned, the lifetime of the right operand ends and the value is "moved" to the left operand.
