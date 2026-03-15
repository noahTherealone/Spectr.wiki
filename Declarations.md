Spectr is expression-based. Expressions represent values, which are used by the runtime. If the value of an expression is known at compile-time, it is called constant. Every value has a type. A type judgment is written as `x : T`, which means "`x` is of type `T`". Types describe which operations can be applied to a value. The type of every expression must be known at compile-time. Types are values of type `type`.

It is possible to bind values to a certain name. If the value may depend on information only available at runtime, or may change in general, that name-binding is called a variable, and can be defined using a variable declaration. If it is fixed and known at compile-time, it can be defined using a constant declaration.

# Constants and basic types

Some basic constant expressions are built-in type names. The exact list is subject to change, but may include:

+ `void` --- A type with only a single guaranteed existing value
+ `bool` --- A type with only two guaranteed existing values
+ `int` --- A type whose values are integers
+ `float` --- A type whose values are floating-point numbers
+ `str` --- A type whose values are sequences of text characters

All of these are constant values of type `sealed type`, and have associated literals, which which their values can be written as constants.

+ `nil` --- The literal of the only value of `void` type
+ `true`, `false` --- The literals for the two values of `bool` type
+ `2`, `42`, `0` --- Examples of literals for values of type `int`
+ `3.14` --- Floating-point numeric literals of type `float`
+ `"Hello, world!"` --- `"`-enclosed `str`-literals

# Declarations

Binding a value to a name is done using a declaration, which is a kind of statement that comes comes in six shapes: runtime variable vs. compile-time constant, and initialized vs. uninitialized vs. type-inferred. Declarations start with the name of the declared value. Type-explicit declarations follow with a `:` for runtime variables and `::` for compile-time constants and any constant expression that evaluates to a type. Then, the variable or constant may or may not be initialized with a `=`-sign followed by an expression that evaluates to a value of the correct type. For constants, this expression must be constant as well, for runtime variables it may be, but doesn't have to be.

```
a : str              # runtime variable,      type-explicit, uninitialized
x : int = 42         # runtime variable,      type-explicit, initialized
C :: bool            # compile-time constant, type-explicit, uninitialized
PI :: float = 3.14   # compile-time constant, type-explicit, initialized
```

With explicit typing, the compiler has something to check the assigned expression against and will throw a type-error if there is a mismatch. More precisely, the type of the assigned value must be a so-called _subtype_ of the declared type. We will get to what exactly makes types subtypes of one another, but for now, it just means that a subtype `A` of a type `B` guarantees that all operations possible on values of type `B` are possible on values of type `A` as well. We notate this relationship as `A :< B`. 

```
my_number : int = "This is not a number..."
                  ^^^^^^^^^^^^^^^^^^^^^^^^^
type-error at (1:19): expected type 'int', found type 'str'
```

For many expressions, the type can be inferred automatically. In that case we can use type-inferred declarations to let the compiler type the name as whatever is the most precise that the assigned value is guaranteed to satisfy. For that we use `:=` for variables and `::=` for constants.

```
x := 42        # runtime variable,      type-inferred (inferred type: int)
PI ::= 3.14    # compile-time constant, type-inferred (inferred type: float)
```

# Basic arithmetic

*missing section*

# Composite types

Just like arithmetic operations for values of basic types, there are also operations to combine types themselves to more complex types.

## Tuples

For two types `T` and `S`, `(T, S)` is a tuple type. More generally, you can list any number of types inside parentheses, separated by commas, to obtain a tuple-type.

```
x : (str, int, bool)
```

Tuple types guarantee field accesses. In this case, the promise is: `x.0` is a runtime value expression of type `str`, `x.1` is one of type `int`, etc. The dot signifies a field access, and tuples have numbered fields. Trying to access a field not guaranteed by the expression's type results in a compiler error.

```
x.3
  ^
type-error at (1:3): type (str, int, bool) does not have a field '3'
```

The same syntax can also be used to write values of tuple type. A tuple expression is constant if and only if all its entries are constant. The type of a tuple expression can be inferred if the types of all of its elements can be inferred.

```
x := ("Hello", 42, false)  # type (str, int, bool) is inferred
```

## Product types and power types (arrays)

The type `(str, int)` can also be written as `str * int`. The product of two non-tuple types is the tuple containing them both in that order, but multiple tuples get concatenated by this operation. So, for example, `int * (str, bool)` evaluates to `(int, str, bool)`, and `(bool, (int, str)) * (float, void)` evaluates to `(bool, (int, str), float, void)`. One exception is `void`: `void * T` and `T * void` evaluate to `T`, always.

For longer tuples containing only a single type in all places, we can use the exponent shorthand `T ** 100`. This is a tuple of length `100` containing only entries of type `T`, also known as an array.

## Structural Types

You can also use structural types, which are similar to tuples, but have named fields. They are written using the type-keyword followed by a bracket-enclosed sequence of field declarations, which are written like uninitialized variable declarations.

```
x : type [
    name : str
    number : int
]
```

Now `x.name` is valid and of type `str`, and `x.number` is valid and of type `int`. This is, however, already ALL this means. A type like this does not define actual implementation structure, memory layout, or anything like that. It's just a promise of field access. Using structural type literals like this is also not recommended, but the possibility of doing so is important conceptual groundwork.

## Intersections and Unions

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

## Functions

A function is a value that can be called on runtime using a runtime value to return another runtime value. The input and output types need to be specified. The type of a function taking an input of type `A` and returning an output of type `B` is notated as `A -> B`. So, declaring

```
f : A -> B
```

guarantees that

```
x : A
y : B = f(x)
```

is valid. Any expression followed by parentheses is considered a function call. The pair of parentheses along with everything inside is called the argument. Functions that are not supposed to return anything should simply return `void`. Conceptually, functions that don't take an argument also have `void` as an input type. For aesthetic reasons, we prefer to write the input type of functions taking no arguments as `()`, which, in contexts where a type is expected, means `void`. When a value of type `void` is expected, `()` means `nil`. Hence we can declare and call functions taking and returning nothing as:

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

To define the value of a function, we can use function expressions, which are written as a named argument and an expression potentially involving the argument defining the result, separated by an `->`.

```
double : int -> int = n -> 2*n
```

For more details on this see the [Functions](https://github.com/noahTherealone/Spectr/wiki/Functions)-page.

## Functors

Functors are similar to functions, but have somewhat different permissions: They must be evaluable at compile-time, so their definitions cannot involve runtime variables, and things like loops and branching are highly restricted to ensure compilation will terminate. This restriction makes them useful, however, to implement generic types.

```
Generic :: type => type
```

`type => type` is perhaps the most common functor type. Note that runtime variables can, in principle, also be of functor type, but we can only use constant functors evaluated using a constant argument to obtain a constant, which is what we need to type variables. Hence you will see functor types mostly on constants. Functor calls are written using `<>` instead of parentheses.

```
variable : Generic<int>
```

Here, `Generic<int>` evaluates to some other constant type. To define a value of functor type, we can also use `=>`, just like with functions.

```
Nullable :: type => type = T => T | void
something : Nullable<int> = 42
nothing   : Nullable<int> = nil
```

Though this is probably the more common use case, you can absolutely use functors for mappings between other things than type as well, for example:

```
Double :: float => float = x => 2*x
```

Functors also allow something, however, that functions don't allow, and that's a concept called dependent typing. This means that you can make the output type of functor dependent on its input. That may look like this:

```
GenericFunction :: (T : type) => T -> T
```

`(T : type)` is called a _functor parameter signature_. In this case, the functor takes an argument of type `type`. Here, we gave it a name to to specify that whatever type `T` we pass to the functor, the output will be of type `T -> T`. Hence, `GenericFunction<bool>` is a function of type `bool -> bool`, so we can call `GenericFunction<bool>(true)` to obtain a boolean value. This works only because `GenericFunction` is a constant, otherwise its definition might dependent on runtime state.