Expressions are divided into three kinds: Values, types, kinds. Evaluation is divided into compile-time and runtime. All runtime variables must have a type. Declaring a runtime variable looks like this:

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

We say a type `A` is a sub-type of a type `B`, if `A` provides all the guarantees that `B` provides, which we notate as `A :< B`. In particular, `A :< A` is true for every type `A`. If `A :< B`, we are allowed to assign values of type `A` to variables of type `B`.

```
x : A
y : B = x
```

Now `y` has the same value as `x`, so holds a value that is technically of type `A`. However at compile-time, `y` is still only typed as `B`, so we can only apply operations on `y` that are guaranteed by `B`. If we try to assign a value of mismatching type to a variable we get a compiler-error.

```
x : str
y : int = x
          ^
          type-error
```

Two more important important ways to combine types other than tuples are intersections and unions. The intersection of two types `A` and `B` is notated as `A & B` and holds the property `A & B :< A` and `A & B :< B`. In fact, it is solely characterized by this universal property: Any type `C` that satisfies both `C :< A` and `C :< B` already satisfies `C :< A & B`. Hence the intersection type guarantees that this sequence of declarations is always valid:

```
x : A & B
a : A = x
b : B = x
```

The union type works analogously. The union of two types `A` and `B`, notated `A | B`, satisfies `A :< A | B` and `B :< A | B` and is characterized by the universal property: If either `A :< C` and `B :< C`, then `A | B :< C`. Or, alternatively, if either `C :< A` or `C :< B` is true, then `C :< A | B` also holds. Hence the following is sound:

```
a : A
x : A | B = a
b : B
y : A | B = b
```

We can declare our own types, but to type runtime variables with them, they must be known at compile-time. We can declare compile-time variables with `::` rather than `:`, followed by a kind.

```
T :: type = int
```

Now `T` is a type known at compile-time, so we can use it to type runtime variables:

```
x : T = 42
```

We can, however, also use `::` for compile-time values. We can assign whatever we want to them, as long as the expression we assign to them is known at compile-time as well. These include numeric and string literals, as well as the `nil`, `true`, and `false` keywords.

```
my_constant :: value = 3.14
```

Here we specify the kind as `value`. A rule we will get to is that type inference is always possible, so the type of that value is automatically inferred as well. We can, however, also specify a type here, which will 

We have not yet talked about mutability of variables, which is generally restricted, but it's important to stress already that compile-time variables can NEVER be mutated.