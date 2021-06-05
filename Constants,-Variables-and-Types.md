# Constants and Variables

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

