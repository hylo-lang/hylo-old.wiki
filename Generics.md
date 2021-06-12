Generic types allow us to write functions and data structures that accept types as parameters, for the sake of reusability.
Consider for instance a function `swap`, whose purpose is to swap the value of two variables.
Such a function can be defined as follows:

```val
fun swap<T>(_ a: mut T, _ b: mut T) {
  (a, b) = (b, a)
}
```

Above, `T` acts as a placeholder for the type that will be used to _specialize_ (i.e., provide type arguments) the function.
When the function `swap` is called, the compiler infers that `T` should be replaced with `Int` and virtually synthesize a function with the type `(mut Int, mut Int) -> Unit`.

A type parameter (i.e., a placedholder, such as `T` in the revious example) can be substituted for any type.
As a result, a function with multuple type parameters can be specialized with the same type for each of them:

```val
fun fn<T, U>(_ a: T, _ b: U) -> U {
  ret b
}

fun main() {
  // 'fn' is specialized as '(Int, Double) -> Double'
  val x = fn(1, 1.0)

  // 'fn' is specialized as '(Int, Int) -> Int'
  val y = fn(1, 1)
}
```

The compiler does not know anything about the concrete type that will be used to specialize a function.
As a result, we cannot access any property or call any method on a function parameter typed with a generic type parameter.
For instance, the following program is ill-typed:

```val
fun add<T>(_ a: T, _ b: T) -> T {
  ret a + b
  // error: type 'T' has no member '+'
}

type A {}

fun main() {
  print(add(A(), A()))
}
```

Note that the error occurs within the declaration of the function `add`, rather than when it is applied.
Obviously, the type `A` does not have an operator method `+`, but the error would be the same, should write `add(1, 1)`.
The reason is that type checking is always performed at the declaration site, not the use site.

Further, the compiler must always assume that different parameters can be specilized with different types.
Hence, within the context of a generic function, a type parameter `T` is never assumed compatible with a parameter `U`, unless the function also declares constraints on these type.

All parameter types must appear in a least one formal parameter of the function, so that the type checker can infer the specilization arguments:

```val
fun wrong<T>(x: Int) -> T
// error: parameter 'T' does not appear in the parameter list
```

Nonetheless, it is possible to define _ghost parameters_ that only serve for the type checker but have no significance at runtime.

```val
fun cast<T>(value: Any, to type: T::Kind) -> Maybe<T> {
  ret value as? T
}

fun main() {
  let a: Any = 1
  cast(value: a, as: Int).map(print)
}
```

## Bounded Polymorphism

The set of types that are allowed to specialize a function can be bounded by a view, in order to provide the type checker with information about their interface.
For instance, we can fix the previous example by placing a constraint on the type parameter `T`:

```val
view Addable {
  fun + (_: Self) -> Self
}

fun add<T where T: Addable>(_ a: T, _ b: T) -> T {
  ret a + b
}
```

The function `add` is now well-typed.
The compiler still does not know which type will be used to specialize `T`, but it knows that this type must have an operator method `+`, since `T` must conform to the view `Addable`.

We can use view compositions to create more complex constraints:

```val
view Addable { /* ... */ }
view Serializable {
  fun serialize() -> String
}

fun addAndPrint<T where T: Addable & Serializable>(_ a: T, _ b: T) {
  print(a + b)
}
```

We can also create equivalence constraints between type parameters:

```val
fun add<T, U where T == U, U: Addable>(_ a: T, _ b: U) -> T {
  ret a + b
}
```

## Generic Type Declarations

Generic type parameters can be added to type declarations as well:

```val
type Pair<T, U> {
  var fst: T
  var snd: U
}

type List<T> = (T, List<T>) | ()
```

## Abstract Types

A view may declare method or property requirements that involve an abstract type.

```val
view Iterator {
  type Element
  mut fun next() -> Maybe<Element>
}
```

Above, the view `Iterator` describes the requirements of a type that can act as an iterator over a sequence of elements.
The view declares an abstract type `Element` that denotes the type of the elements being produced by the iterator.

To conform to the view `Iterator`, a type must explicitly provide a concrete or generic type to witness the abstract type:

```val
type Counter: Iterator {
  type Element = Int
  var current: Int
  val end: Int

  mut fun next() -> Maybe<Int> {
    if current >= end {
      ret Nil()
    } else {
      val i = current
      &current += 1
      ret i
    }
  }
}
```

Just like generic type parameters, abstract types can be bounded by a view to provide refine their assumed interface:

```val
view Sequence {
  type IteratorType: Iterator
  fun makeIterator() -> Iterator
}
```

Above, the view `Sequence` declares an abstract type `IteratorType`, whose witness must conform to the view `Iterator`:

```val
type SequenceOfNaturals {
  type IteratorType = Counter
  val start: Int
  val end: Int

  fun makeIterator() -> Counter {
    ret Counter(current: start, end: end)
  }
}
```

Additional constraints can be added on abstract types in generic clauses:

```val
fun max<I where I: Iterator, I::Element == Int>(_ it: mut I) -> Maybe<Int> {
  var result: Maybe<Int> = it.next()
  while val e: Int = it.next() {
    if e > result {
      result = e
    }
  }
  ret result
}
```