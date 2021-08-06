Any expression can be turned into a _future_ by prefixing it with the keyword `async`:

```val
val future = async someTask()
```

A future is an expression whose result is guaranteed to be _eventually_ computed, but not necessarily synchronously.

> Currently, Val does not define any particular model to execute futures.
> The only guarantee is that the result of a future will be computed, eventually.

The result of a future cannot be used directly.
Instead, it must be be _awaited_:

```val
val future = async someTask()
val result = await future
print(result)
```

The `await` keyword extracts the results of a future.
If the future is still running, asynchronously, then the control flow stops until it resolves.
If the future has already been computed, then its result is returned immediately, without interrupting the control flow.
That means that the same future can be awaited multiple times.
Nonetheless, its result will be computed only once.

```val
val future = async someTask()
val r1 = await future
val r2 = await future
```

Futures are first-class citizen: they can be passed as arguments or returned from functions.

```val
fun extract<A>(resultOf future: async A) -> A {
  ret await future
}

val future = async someTask()
val result = extract(resultOf: future)
```

Futures have the same capture semantics as functions.
When a variable is captured, its value is copied (or moved) inside the future's closure.
Hence, a future has its own independent value.

```val
var counter = 3
val f1 = async counter * 2
counter = 5
val f2 = f1

print(f1 == f2)
// Prints true

print(await f2)
// Prints 6, never 5 nor 10
```

## Connected Futures

Futures can be _connected_ to local variables, enabling them to mutate the contents of a variable asynchronously.
The "connections" are declared by suffixing the `async` keyword with a list of the variables being connected:

```val
var counter = 3
val future = async[&counter] counter += 1
await future
print(counter)
// Prints 4
```

The semantics of mutable captures is similar to that of mutating parameters.
During its execution, the future enjoys exclusive access to the connected variables, until its result is awaited.
As a result, any other access is illegal:

```
val counter = 3
val future = async[&counter] counter += 1
print(counter)
// error: violation of exclusive access to 'counter'
```

Connected futures cannot be passed as arguments, unlike other futures, except if the function parameter is marked with `@awaited`.
This modifier guarantees that the function __must__ await the future at least once (or delegate that responsibility to another function).
As a result, the caller can safely assume that it will recover exclusive access to all connected variables once the callee returns.

```val
fun consume<A>(_ f: @awaited async A) -> A {
  ret await f
}

val counter = 3
val future = async[&counter] counter += 1

consume(future)
// Exclusive access to `counter` now guaranteed.

print(counter)
// Prints 4
```
