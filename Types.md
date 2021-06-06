## Types

Val offers a relatively rich and expressive type system, which can be used to build useful abstractions over data structures and algorithms.
This chapter gives an overview of its features.

### Product Types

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

#### Accessing properties

An instance of a product type is created by calling its _constructor_.
Accessing the properties of an instance (for reading or writing) is done using the _dot syntax_:

```val
// Creates a hero named "Sparky"
var sparky = Hero(name: "Sparky", level: 8)

// Increases the level of the hero
sparky.level = 9

// Prints "Sparky"
print(sparky.name)
```

#### Methods

In addition to properties, a product type can be given _methods_.
A method is a function that is "bound" to a particular instance of a type, which is denoted by a special variable `self` in its body.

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

```
type Hero {
  // ...

  mut fun levelUp() { level += 1 }
}
```

> Behind the scenes, a method can be understood as a function that accepts the instance of a type as an implicit argument `self`.
> A mutating method accepts `self` as a mutable argument, whose type is prefixed by `mut`.