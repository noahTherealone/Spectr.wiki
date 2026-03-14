Spectr is expression-based. Expressions represent values, which are used by the runtime. If the value of an expression is known at compile-time, it is called constant. Every value has a type. A type judgment is written as `x : T`, which means "`x` is of type `T`". Types describe which operations can be applied to a value. The type of every expression must be known at compile-time. Types are values of type `type`.

It is possible to bind values to a certain name. If the value may depend on information only available at runtime, or may change in general, that name-binding is called a variable, and can be defined using a variable declaration. If it is fixed and known at compile-time, it can be defined using a constant declaration.

# Constants

Some basic constant expressions are build-in type names. The exact list is subject to change, but may include:

+ `void` --- A type with only a single guaranteed existing value
+ `bool` --- A type with only two guaranteed existing values
+ `int` --- A type whose values are integers
+ `float` --- A type whose values are floating-point numbers
+ `str` --- A type whose values are sequences of text characters

All of these are constant values of type `sealed type`, and have associated literals, which which their values can be written as constants.

+ `nil` --- The literal of the only value of `void` type
+ `true`, `false` --- The literals for the two values of `bool` type
+ `2`, `42`, `0` --- Examples of literals for values ``

# Runtime variables

## Basic types

All runtime variables must have a type. Declaring a runtime variable looks like this:

```
x : T
```

`x` is the name of the variable. The `:` specifies it's a runtime variable. `T` must be a compile-time expression evaluating to a type. Types are capability guarantees for values. Every value has a type. So this statement means: `x` has all the capabilities that `T` guarantees. There are some basic elementary types. The exact list is up to change but may include things like:

+ `void` --- only has a single value `nil`
+ `bool` --- either `true` or `false`
+ `int`
+ `float`
+ `str`

## Subtyping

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
type-error at (2:11): tried assigning value of type str to variable of type int
```

## Composite types

### Tuples

From existing types, you can make composite types, like tuples.

```
x : (str, int)
```

Tuple types guarantee field accesses. In this case, the promise is: `x.0` is a runtime value expression of type `str`, `x.1` is one of type `int`. The dot signifies a field access, and tuples have numbered fields. Trying to access a field not guaranteed by the expression's type results in a compiler error.

```
x.2
  ^
type-error at (1:3): type (str, int) does not have a field '2'
```

### Product types and power types (arrays)

The type `(str, int)` can also be written as `str * int`. The product of two non-tuple types is the tuple containing them both in that order, but multiple tuples get concatenated by this operation. So, for example, `int * (str, bool)` evaluates to `(int, str, bool)`, and `(bool, (int, str)) * (float, void)` evaluates to `(bool, (int, str), float, void)`. One exception is `void`: `void * T` and `T * void` evaluate to `T`, always.

For longer tuples containing only a single type in all places, we can use the exponent shorthand `T ** 100`. This is a tuple of length `100` containing only entries of type `T`.

### Structural Types

You can also use structural types, which are similar to tuples, but have named fields. They are written as a bracket-enclosed sequence of field declarations, which are written like variable declarations but cannot assign an initialization value.

```
x : [
    name : str
    number : int
]
```

Now `x.name` is valid and of type `str`, and `x.number` is valid and of type `int`. This is, however, already ALL this means. A type like this doesn't not define actual implementation structure, memory layout, or anything like that. It's just a promise of field access. Using structural type literals like this is also not recommended, but the possibility of doing so is important conceptual groundwork.

### Intersections and Unions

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

### Functions

A function is a variable that can be called on runtime using a runtime value to return another runtime value. The input and output types need to be specified. The type of a function taking an input of type `A` and returning an output of type `B` is notated as `A -> B`. So, declaring

```
f : A -> B
```

guarantees that

```
x : A
y : B = f(x)
```

is valid. Any expression followed by parentheses is considered a function call. The pair of parentheses along with everything inside is called the argument. Functions that are not supposed to return anything should simply return `void`. Conceptually, functions that don't take an argument also have `void` as an input type. For aesthetic reasons, we prefer to write the input type of functions taking no arguments as `()`, which, in contexts where a type is expected, means `void`. When a value is expected, `()` means `nil`. Hence we can declare and call functions taking and returning nothing as:

```
f : () -> void
f()
```

Here the argument evaluates to `nil`, and the function call returns a value of type `void`.

Functions with multiple arguments are modeled using tuples as arguments.

```
add : (float, float) -> float
add(4.3, 2.6)
```

To define the value of a function, you can use function expressions, which are written as a named argument and an expression potentially involving the argument defining the result, separated by an `->`.

```
double : int -> int = n -> 2*n
```

For more details this see the [Functions](https://github.com/noahTherealone/Spectr/wiki/Functions)-page. We mention this here already to better understand functors later.

## Type inference

For most runtime value expressions, types can be inferred. All value literals can be type-inferred. All runtime-variables have a type known at compile-time. So do fields and function call results. Therefore, we can use type-inferred declarations.

```
x := ("Hello world", 5)
y := (x.1, x.0)
```

Here, compiler is able to infer:

```
x : (str, int)
x.1 : int
x.0 : str
y : (int, str)
```

# Compile-time constants

Compile-time constants are declared using `::`, rather than `:`, also followed by a compile-time constant, which may evaluate to either a type or kind. The latter is the more elementary case, the former is just a special case of the `value` kind.

```
CONSTANT :: K
```

If `K` is a kind, this means `CONSTANT` has kind `K`, if `K` is a type, `CONSTANT` has kind `value`, but the compiler will have more information when typing the assigned value.

We have not yet talked about mutability of variables, which is generally restricted, but it's important to stress already that compile-time variables can NEVER be mutated.

## The `Value`-kind

We can use the `value`-kind to make values like those used at runtime known at compile-time.

```
PI :: Value = 3.14
```

Types of values can usually be inferred. If they can not, this will throw a compiler error. For those cases, we can also specify a type rather than just the `value` kind. In general, specifying a type is encouraged for clarity.

```
PI :: float = 3.14
```

If the assigned value doesn't match the specified type, this will also throw a compiler error.

## The `Type`-kind

We can declare our own types, but to type runtime variables with them, they must be known at compile-time. We can declare compile-time variables with `::` rather than `:`, followed by a kind.

```
T :: Type = int
```

Now `T` is a type known at compile-time, so we can use it to type runtime variables:

```
x : T = 42
```

## Functors

### Functor kinds

Functors are like functions, but can be evaluated at compile time. A functor kind is specified using two kinds separated by a `=>` symbol.

```
Functor :: Type => Type
```

Functors can be called like functions, but with `<>` rather than `()` enclosing the argument.

```
Functor<int>
```

This now evaluates to a type, and since it is known at compile-time, it can be used to type runtime variables. So functors can encapsulate generic types.

### Functor types

## The `kind`-kind

## Kind inference