Expressions are divided into three kinds: Values, types, and kinds. Evaluation is divided into compile-time and runtime. All runtime variables must have a type. Declaring a runtime variable looks like this:

```
x : T
```

`x` is the name of the variable. The `:` specifies it's a runtime variable. `T` must be a compile-time expression evaluating to a type. Types are capability guarantees for values. Every value has a type. So this statement means: `x` has all the capabilities that `T` guarantees. There are some basic elementary types. The exact list is up to change but may include things like:

+ `void` --- only has a single value `nil`
+ `bool` --- either `true` or `false`
+ `int`
+ `float`
+ `str`

From existing types, you can make composite types, like tuples.

```
x : (str, int)
```

Tuple types guarantee field accesses. In this case, the promise is: `x.0` is a runtime value expression of type `str`, `x.1` is one of type `int`.