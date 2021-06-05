## Constants and Variables

A variable or a constant is an association (a.k.a. a binding) between a name and a value.
A variable can have its value modified, whereas a constant cannot.

Variables are declared with the keyword `var`.
They can be (re)assigned to a value using the assignment operator `=`:

```val
var level = 1
level = 2
```

Constants are declared with the keyword `val`.
Unlike variables, it is not possible to assign a value to a constant after its initialization (i.e., its first assignment):

```val
val name = "Erika"
name = "Rafael"
// error: cannot assign to value: 'name' is a constant
```

## Types

Val's compiler places restrictions on the values that can be assigned to a variable (or constant), which depends on its declaration.
For instance, one cannot assign a floating point number to a variable that has been initialized with an integer value.

```
var level = 1
level = 1.3
// error: cannot assign value of type ^Double' to type 'Int'
```

Val is a _strongly, statically typed_ programming language.
Every variable is given a unique _type_ and can only be assigned to values that correspond to this type.