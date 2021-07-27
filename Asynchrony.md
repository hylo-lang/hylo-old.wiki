Any expression can be turned into a _future_ by prefixing it with the keyword `async`:

```val
val future = async someTask()
```

A future is an expression whose result is guaranteed to be _eventually_ computed, but not necessarily synchronously.

> Currently, the language does not define any particular model to execute futures.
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
fun extract<T>(resultOf future: async T) -> T {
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
foo = 5
val f2 = f1

print(f1 == f2)
// Prints true

print(await f2)
// Prints 6, not 10
```
