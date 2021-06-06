## Types

Val offers a relatively rich and expressive type system, which can be used to build useful abstractions over data structures and algorithms.
This chapter gives an overview of its features.

### Product Types

A product type (a.k.a. a [struct](https://en.wikipedia.org/wiki/Record_(computer_science))) represent an aggregate of values, which may or may not have the same type.

A product type is declared with the keyword `type`, and contains typed properties, declared as variable or constants:

```val
type Hero {
  val name: String
  var level: Int
}
```

Above, the type `Hero` is the product of two properties, `name` and `level`.
The former is a constant, meaning that it heroes cannot change their name, whereas the second is a variable, meaning that the level of a hero may change.

An instance of a product type is created by calling its _constructor_.
Accessing the properties of an instance (for reading or writing) is done using the _dot syntax_:

```val
// Creates a hero named "Sparky", whose level is 8
var sparky = Hero(name: "Sparky", level: 8)

// Increases the level of the hero
sparky.level = 9

// Prints "Sparky"
print(sparky.name)
```