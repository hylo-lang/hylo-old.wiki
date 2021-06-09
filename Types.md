Val offers a relatively rich and expressive type system, which can be used to build useful abstractions over data structures and algorithms.
This chapter gives an overview of its features.

## Product Types

A product type (a.k.a. a [struct](https://en.wikipedia.org/wiki/Record_(computer_science))) represent an aggregate of values, which may or may not have the same type.
It is declared with the keyword `type`, and contains typed properties, declared as constants or variables:

```val
type Vector2 {
  var x: Double
  var y: Double
}
```

Above, the type `Vector2` is the product of two properties, `x` and `y`, both of which declared as variables of type `Double`.

### Properties

An instance of a product type is created by calling its _constructor_ (see below).
Accessing the properties of an instance (for reading or writing) is done using the _dot syntax_:

```val
// Creates a vector.
var vec = Vector2(x: 4.2, y: 2.3)

// Modify the x-component of the vector.
vec.x = 2.6

// Prints the y-component of the vector.
print(vec.y)
```

#### Computed Properties

Properties that are declared as constant or variable declarations are said to be _stored_, because they are part of an instance's memory representation.
It is also possible to declared _computed_ properties, which are not stored in memory but rather result from a computation every time they are accessed.
A computed property is declared just like a stored one, but suffixed with accessor declarations:

```val
type Angle {
  // This property is stored.
  var rad: Double

  // This property is computed.
  var deg: Double {
    get { ret rad * 180 / Double.pi }
    set { rad = deg * Double.pi / 180 }
  }
}
```

Above, the type `Angle` has one stored property `rad` and one computed property `deg`.
Both can be accessed the same way, using the dot syntax.

```val
var angle = Angle(rad: Double.pi)
print(angle.deg)
// Prints 180.0
angle.deg = 45.0
print(angle.rad)
// Prints 0.7853981633974483
```

The implicit parameter `self` is immutable in getters and mutable in setters.
Hence, reading a computed property cannot have a side effect on the value of the instance while setting a property always requires an exclusive, mutable access.

If a computed property is declared with the keyword `var`, it **must** define a getter and a setter.
If it is declared with the keyword `val`, then it is read-only and **cannot** define a setter:

```val
type Vector2 {
  var x: Double
  var y: Double

  // This property is read-only.
  val squaredMagnitude: Double {
    get { ret x * x + y * y }
  }
}
```

### Methods

In addition to properties, a product type can be given _methods_.
A method is a function that is "bound" to a particular instance of a type, which is denoted by a special variable `self` in its body:

```val
type Vector2 {
  // ...

  fun scaled(by factor: Double) -> Vector2 {
    ret Vector2(x: self.x * factor, y: self.y * factor)
  }
}
```

> Note that it is not mandatory to prepend a type's member with `self` inside a method.
> We could have written simply `Vector2(x: x * factor, y: y * factor)` in the body of the method `scaled(by:)`, since `x` and `y` are member of the type `Vector2`.

By default, `self` is considered to be a constant, and therefore a method cannot mutate its value.
This restriction can be lifted by prepending the function declaration with the keyword `mut`.

```val
type Vector2 {
  // ...

  mut fun scale(by factor: Double) {
    x = x * factor
    y = y * factor
  }
}
```

> Behind the scenes, a method can be understood as a function that accepts the instance of a type as an implicit argument `self`.
> A mutating method accepts `self` as a mutable argument, whose type is prefixed by `mut`.

Just like other functions, methods can be overloaded as well:

```val
type Vector2 {
  // ...

  fun scaled(by factor: Double) -> Vector2 { /* ... */ }
  fun scaled(by factor: Vector2) -> Vector2 { /* ... */ }
}
```

#### Operators

It is possible to define custom operators on any product type.
All operators are defined as methods, named after the operator itself.
An infix operator is a method `A -> B` where `A` is the type of the right operand and `B` is the type of the operator's result.
A prefix operator is defined similarly, but cannot accept any argument.

```val
type Vector2 {
  var x: Double
  var y: Double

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
We have to use type casting, pattern matching or occurence typing to determine the actual type of a variable with a union type.
For now, let us focus on the latter:

```val
type Circle { /* ... */ }
type Rectangle { /* ... */ }

fun main() {
  var shape: Rectangle | Circle = Circle(origin: Vector2(x: 0, y: 0), radius: 2.3)
  if shape is Circle {
    print(shape.radius)
  }
}
```

The conditional statement is guarded by a runtime check on `shape`'s type.
If the check succeeds, then Val considers that `shape` has the type `Circle` within the scope of the conditional statement, and its property `radius` can be accessed.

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

## Views

A view represents a collection of requirements that a type should satisfy.
These requirements are specified in the form of methods to implement and/or properties to expose.
For instance, one could define a ciew that expresses the requirements of serializable types:

```val
view Serializable {
  fun serialize() -> String
}
```

The view above describes a type with a single method `serialize`.
The method takes no argument and is expected to return a serialized representation of its receiver (i.e., the instance on which the method is called).

A view may also define properties.
A property requirement declared with the keyword `var` must be satisfied with a mutable property, whereas a requirement declared with the keyword `val` can be satisfied with either a constant or mutable property.
For instance, the following is a declaration of the view `Stringifiable`, from Val's standard library:

```val
view Stringifiable {
  val stringified: String
}
```

### View Conformance

There are two ways to indicate that a type conforms to a particular view.
The first is to specify the conformance directly within the type's declaration.
The compiler will then check that the type provides an implementation for each requirement to verify if the conformance is valid:

```val
type Vector2: Serializable {
  var x: Double
  var y: Double

  fun serialize() -> String {
    ret "Vector2(x: " + x.stringified + ", y: " + y.stringified + ")"
  }
}
```

Here, the product type `Vector2` is declared conforming to the view `Serializable`.
The conformance is valid because the type has a method `serialize` that satisfies the view's requirement.

The second approach to declare a view conformance is to _extend_ a type.
We come back to that technique later in this chapter.

### Views as Types

A view can appear in type annotations to express the constraints of some concrete existential type.
For instance, one may annotate a variable with the view `Serializable`, so that it can hold a value of any conforming type:

```val
type Vector2: Serializable { /* ... */ }
type Vector3: Serializable { /* ... */ }

fun main() {
  var x: Serializable = Vector3(x: 0.4, y: 0.7, z: -1.9)
  x = Vector2(x: 0.5, y: 1.7)
  print(x.serialize)
  // Prints Vector2(x: 0.5, y: 1.7)
}
```

### View Inheritance and Composition

A view can refine, or inherit, from one or several other views to aggregate requirements and/or add new ones.
For instance, we may compose the view `Serializable` with a dual view `Deserializable` to represent types that can convert into and out a file:

```val
view Deserializable {
  new deserialize(from: String) {}
}
view Persistent: Serializable, Deserializable {
  fun save(to: String)
  fun load(from: String)
}
```

Anonymous compositions can be created locally when composition through inheritance does not need to result in a reusable abstraction:

```val
val doc: Serializable & Deserializable
```

The empty composition has a special meaning in Val, as it represents a type without any requirement.
In other words, it denotes any (synchronous) type.
The compiler exposes the empty composition with a built-in type alias, named `Any`:

```val
var something: Any = (fst: 1, snd: "two")
something = 4.2
print(something as! Double)
```

### Referring to the Conforming Type

A view may refer to the concrete type that conforms to it.
This type is denoted by `Self` in the context of the view's declaration:

```val
view Orderable {
  func < (_: Self) -> Bool
}
```

Above, the view `Orderable` requires a single operator method `<`, that should return whether another instance is smaller than the receiver.
The use of `Self` guarantees that two values of non-related types (e.g., a number and a string) cannot be compared, even if both types conform to the view `Orderable`.
Put differently, if `T` conforms to `Orderable`, then it must have an operator method `<` of type `T -> Bool`, which will not accept a value of type `U` even if `U` also conforms to `Orderable`.

## Extensions

A type can be extended with additional declarations and conformances.
This feature, sometimes called _retroactive odeling_, is particularly useful in situations where the original declaration of the type cannot be modified.
For instance, it may be defined in a different module:

```val
extn Int: Serializable {
  fun serialize() -> String { ret self.stringified }
}
```

In the above example, the type `Int`, from Val's standard library, is extended to conform to the view `Serializable`.
The latter's requirements is satisfied by adding an implementation for a method `serialize`, also declared in the extension.

Extensions may also be defined on type aliases:

```val
type Shape = Rectangle | Circle

extn Shape {
  val area: Double {
    get {
      if self is Rectangle {
        ret dimensions.x * dimensions.y
      } else if self is Circle {
        ret Double.pi * radius * radius
      }
    }
  }
}
```

## Type Casts

There are three casting operators in Val:
1. The upcast operator `as`
2. The unsafe cast operator `as!`
3. The downcast operator `as?`

A casting operator accepts a value expression of type `T` with a type expression denoting a type `U`.
The operator serves to modify the value on the left so that it is assumed to have type `U` (or `Maybe<U>` for the downcast operator).

### Upcast operator

The upcast operator applies when the type of the left operand is statically known to be a subtype of the type expressed by the right operand.
As a result, it is always a safe operation that can never fail.

```val
type Shape = Rectangle | Circle

fun main() {
  val a = Circle(origin: Vector2(x: 0, y: 0), radius: 2.3)

  // This operation always succeeds because Circle is a subtype of Shape.
  // The constant 'b' has the type 'Shape'.
  val b = a as Shape
}
```

### Unsafe cast operator

The unsafe cast operator forces the type of the left operand to be cast as the type expressed by the right operand.
The operation is said _unsafe_ because it fails with an unrecoverable runtime error if the conversion is actually illegal.

```val
type Shape = Rectangle | Circle

fun main() {
  val a: Shape = Circle(origin: Vector2(x: 0, y: 0), radius: 2.3)

  // This operation succeeds because 'a' has indeed the type 'Circle'.
  // The constant 'b' has the type 'Circle'.
  val b = a as! Circle

  // This operation succeeds because 'a' does not have the type 'Rectangle'.
  val c = a as! Rectangle
}
```

### Downcast operator

The downcast operator applies when the type of the left operand is potentionally a subtye of the type expressed by the right operand.
This situation typically occurs when attempting to "downcast" an expression to a type more specific.

Because the operation might be incorrect (e.g., if the value being cast is not actually a subtype expressed by the right operand), the type of a downcast to type `U` is always `Maybe<U>`.
The type `Maybe` represents a _maybe monad_.
It is essentially a union of the form `U | Nil`, where `Nil` is a singleton type denoting the absence of a value.

```val
type Shape = Rectangle | Circle

fun main() {
  val a: Shape = Circle(origin: Vector2(x: 0, y: 0), radius: 2.3)

  // This operation produces a value of type 'Circle', wrapped in a maybe monad.
  val b = a as? Circle

  // This operation produces a value of type 'Nil', wrapped in a maybe monad.
  val c = a as? Rectangle
}
```

The downcast operator is safe in the sense that it will never produce a runtime error.
However, since the resulting value is wrapped in a union type, it cannot be accessed directly.

We will discuss the type `Maybe` in more details in the next chapter.
For now, let us simply illustrate a technique to work with the potentionally wrapped value:

```val
val b = a as? Circle
b.map(fun(b) { print(b.radius) })
```

Instances of `Maybe` have a method `map(_:)` that accepts a function as a single argument.
This function is applied if and only if a value is actually present (i.e., the value does not have the type `Nil`).
