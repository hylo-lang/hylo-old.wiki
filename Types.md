Val offers a relatively rich and expressive type system, which can be used to build useful abstractions over data structures and algorithms. This chapter gives an overview of its features.

## Product Types

A product type (a.k.a. a [struct](https://en.wikipedia.org/wiki/Record_(computer_science))) represent an aggregate of values, which may or may not have the same type.
It is declared with the keyword `type`, and contains typed properties, declared as variable or constants:

```val
type Hero {
  val name: String
  var level: Int
}
```

Above, the type `Hero` is the product of two properties, `name` and `level`.
The former is a constant, meaning that heroes cannot change their name, whereas the second is a variable, meaning that heroes can gain experience.

### Accessing properties

An instance of a product type is created by calling its _constructor_ (see below).
Accessing the properties of an instance (for reading or writing) is done using the _dot syntax_:

```val
// Creates a hero named "Sparky"
var sparky = Hero(name: "Sparky", level: 8)

// Increases the level of the hero
sparky.level = 9

// Prints "Sparky"
print(sparky.name)
```

### Methods

In addition to properties, a product type can be given _methods_.
A method is a function that is "bound" to a particular instance of a type, which is denoted by a special variable `self` in its body:

```val
type Hero {
  // ...

  fun isStronger(than other: Hero) -> Bool {
    ret self.level > other.level
  }
}
```

> Note that it is not mandatory to prepend a type's member with `self` inside a method.
> We could have written simply `level > other.level` in the body of the method `isStronger(than:)`, since `level` is member of the type `Hero`.

By default, `self` is considered to be a constant, and therefore a method cannot mutate its value.
This restriction can be lifted by prepending the function declaration with the keyword `mut`.

```val
type Hero {
  // ...

  mut fun levelUp() { level += 1 }
}
```

> Behind the scenes, a method can be understood as a function that accepts the instance of a type as an implicit argument `self`.
> A mutating method accepts `self` as a mutable argument, whose type is prefixed by `mut`.

Just like other functions, methods can be overloaded as well:

```val
type Hero {
  // ...

  mut fun levelUp() { level += 1 }
  mut fun levelUp(by levels: Int) { level += levels }
}
```

#### Operators

It is possible to define custom operators on any product type.
All operators are defined as methods, named after the operator itself.
An infix operator is a method `A -> B` where `A` is the type of the right operand and `B` is the type of the operator's result.
A prefix operator is defined similarly, but cannot accept any argument.

```val
type Vector2 {
  val x: Double
  val y: Double

  // An infix operator.
  fun - (_ other: Vector2) -> Vector2 {
    ret Vector2(x: x - other.x, y: y - other.y)
  }

  // A prefix operator.
  fun - () -> Vector2 {
    ret Vector2(x: -x, y: -y)
  }
}
```

When Val encounters an infix expression of the form `a ♦ b`, where `♦` represents any infix operator, it searches for a method declaration in `a`'s type that accepts `b`'s type as an argument.
Similarly, when the compiler encounters a prefix expression `♦a`, it searches for a method declaration that takes no argument.

Val does not define assignment operators explicitly.
Instead, operators such as `+=` or `-=` are standard infix operators that can be defined as mutating methods:

```val
type Vector2 {
  // ...

  fun += (_ other: Vector2) {
    &x += other.x
    &y += other.y
  }
}
```

### Constructors

A constructor is a particular method whose role is to initialize the instance of a product type, right after its memory has been allocated.
A call to a constructor typically resembles a normal function call, whose callee is the name of the type to initialize:

```val
type Rectangle {
  val origin: Vector2
  val dimensions: Vector2
}

fun main() {
  // Calls the constructor of 'Rectangle'
  val p0 = Rectangle(origin: Vector2(0, 0), dimensions: Vector2(2, 1))
}
```

All product types have a default constructor, synthesized as a function that accepts all stored properties as argument.
In the above example, we apply the default constructor of `Vector2` in the function `main`, which expects a value for both the properties `x` and `y`.

It is possible to override the default constructor with an explicit one.
A user-defined constructor is declared similarly as a function, but using the keyword `new` rather than `fun`, without any return type:

```val
type Rectangle {
  val origin: Vector2
  val dimensions: Vector2

  // A user-defined constructor.
  new (centeredAt center: Vector2, dimensions: Vector2) {
    self.origin = Vector2(
      x: center.x - dimensions.x * 0.5,
      y: center.y - dimensions.y * 0.5)
    self.dimensions = dimensions
  }
}
```

In the above example, the default constructor of `Rectangle` has been overridden for a new, user-defined constructor that accepts the rectangle's center rather than its origin.

Just like other methods, constructors can be overloaded to provide different ways to initialize an instance:

```val
type Circle { /* ... */ }
type Rectangle {
  val origin: Vector2
  val dimensions: Vector2

  // A user-defined constructor.
  new (centeredAt center: Vector2, dimensions: Vector2) { /* ... */ }

  // Another user-defined constructor.
  new (enclosing circle: Circle) { /* ... */ }
}
```

Note that the default constructor is no longer available as soon as a user-defined constructor has been provided.
Nonetheless, we may add it to the set of overloaded constructors explicitly with a special declaration `new default`:

```val
type Rectangle {
  // ...

  // Adds the default constructor to the set of overloads.
  new default
}
```

### Destructors

A destructor is a particular method whose role is to deinitialize the instance of a product type, right before its memory is deallocated.
Destructors cannot be called explicitly.
Instead, they are applied implicitly by the language implementation when a value is about to be destroyed (e.g., when the variable to which it is assigned goes out of scope).

All product types have a default destructor, synthesized as a no-op function.
Nonetheless, it is possible to override this default destructor with an explicit one to execute arbitrary code _before_ the stored properties are destroyed.
A user-defined destructor is declared similarly as a function, but using the keyword `del` rather than `fun`, without any argument or return type:

```val
type Empty {
  new() { print("Bonjour") }
  del() { print("Au revoir") }
}

fun main() {
  val e = Empty()
}
// This program prints "Bonjour" and then "Au revoir".
```

## Union Types

A union type represents a value that can have one of a collection of types.
It is declared as a sequence of types separated by the a pipe `|`:

```val
type Circle { /* ... */ }
type Rectangle { /* ... */ }

var shape: Rectangle | Circle = Circle(origin: Vector2(x: 0, y: 0), radius: 2.3)
shape = Rectangle(origin: Vector2(0, 0), dimensions: Vector2(2, 1))
```

In the above example, the type of the variable `shape` is the union of both `Circle` and `Rectangle`.
The variable is first assigned to a circle, before being reassigned to a rectangle.
Bot assignments are ill-typed, because they match one of the types the variable `shape` can have.

A value of type `A` can be assigned to a variable of type `A | B`, but not vice versa, because the compiler must assume that the value might be of a different type.
We have to use type casting or pattern matching to determine the actual type of a variable with a union type.
We present type-safe approaches with both techniques in later chapters.
For now, let us rely on an unsafe yet simple type cast:

```val
type Circle { /* ... */ }
type Rectangle { /* ... */ }

fun main() {
  var shape: Rectangle | Circle = Circle(origin: Vector2(x: 0, y: 0), radius: 2.3)
  val circle: Circle = shape as! Circle
}
```

The infix operator `as!` is called the _forced cast operator_.
It instructs the program to view the left operand as a value of the type represented by the right operand.
The operation is _forced_ because it is not statically guaranteed by the compiler, and will fail at runtime if the value is not of the expected type.

## Tuples

A tuple can be understood as an anonymous product type that only contains stored properties.
A tuple is written as a comma-separated sequence of optionally labeled values, enclosed in parenthesis.
The signature of a tuple is written similarly, but with types instead of values.

```val
val pair: (fst: Int, snd: Int) = (fst: 4, snd: 2)
```

Just as in the case of function signatures, Val can attempt to match explicit labels with ignored ones in assignments:

```val
val pair: (fst: Int, snd: Int) = (4, 2)
```

Accessing the properties of a tuple (for reading or writing) is done using the _dot syntax_.
Labeled elements can be referred by their label and all elements can be referred by their position in the tuple, starting from 0:

```val
val pair: (fst: Int, snd: Int) = (4, 2)
print(pair.fst)
// Prints 4
print(pair.1)
// Prints 2
```

## Type Aliases

A type alias is simply a name for another type, which can be particularly handy to refer to wordy type signatures (e.g., unions of tuple types).
Any type signature can be aliased:

```val
type Pair = (fst: Int, snd: Int)

fun main() {
  val pair: Pair = (4, 2)  
}
```

When combined with union types, type aliases can be used to define algebraic data types:

```val
type List = (Int, List) | ()

fun main() {
  val list: List = (1, (2, ()))
}
```
