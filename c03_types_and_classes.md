# Chapter 3: Types and classes

## 3.1 Basic concepts

- A **type** is a collection of related values.
- For example,
  - the type `Bool` contains the two logical values `False` and `True`
  - the type `Bool -> Bool` contains all functions that map arguments from `Bool` to results from `Bool`, such as the logical negation function `not`.
- `v :: T` means `v` is a value in the type `T`, and say that `v` *has type* `T`.
- For example:
  - `False :: Bool`
  - `not :: Bool -> Bool`
- The symbol `::` can also be used with expressions that have not yet been evaluated.
  - `e :: T` means that evaluation of the expression `e` will produce a value of type `T`.
  - For example:
    - `not False :: Bool`
    - `not (not False) :: Bool`
- Every expression must have a type determined *before* evaluation via **type inference**.
  - If `f :: A -> B` and `e :: A`, then applying `f` to `e` has type `B`.
    - Function application is written simply by placing the *argument* expression after the *function* expression: `f e`.
    - The rule—often written as a natural deduction inference rule—says:
      - If `f` has type `A -> B` (a function expecting an input of type `A` and returning a result of type `B`), *and*
      - `e` has type `A` (an argument matching the expected input type), then
      - `f e` has type `B`.
- In Haskell, you do not have to write type annotations everywhere—the compiler/interpreter works out types automatically through type inference before running the code:
  - Valid application (`not False`):
    - `not` has type `Bool -> Bool` (so `A = Bool` and `B = Bool`).
    - `False` has type `Bool` (matches `A = Bool`).
    - By the rule, `not False` is valid and has type `Bool`.
  - Invalid application (`not 3`):
    - `not` requires an argument of type `Bool` (`A = Bool`).
    - `3` is a number, not a `Bool` (`e` does not have type `A`).
    - The rule cannot be satisfied, so `not 3` has *no type*—it is a *type error* and is rejected before evaluation.
- Prefixing an expression with `:type` (or `:t`) in GHCi displays its inferred type.

```ghci
ghci> :t not
not :: Bool -> Bool
ghci> :t False
False :: Bool
ghci> :t not False
not False :: Bool
```

## 3.2 Basic types

- `Bool` – logical values: `False`, `True`
- `Char` – single characters: `'a'`, `'3'`, `'\n'`
- `String` – strings of characters: `"abc"`, `""`
- `Int` – ﬁxed-precision integers: $-2^{63}$ to $2^{63} - 1$
- `Integer` – arbitrary-precision integers
  - All integers, with as much memory as necessary being used for their storage.
  - Most computers have built-in hardware for fixed-precision integers.
  - Arbitrary-precision integers are usually processed using software, as sequences of digits.
- `Float` – single-precision floating-point numbers: `-12.34`, `1.0`
  - The number of digits permitted after the decimal point depends upon the size of the number.
  - `sqrt 2 :: Float` gives `1.4142135`
  - `sqrt 99999 :: Float` gives `316.2262`
- `Double` – double-precision floating-point numbers
  - Similar to Float, except that twice as much memory is used for storage
- A single number may have more than one numeric type.

## 3.3 List types

- A list is a sequence of elements of the *same type*.
- We write `[T]` for the type of all lists whose elements have type `T`.
  - `[False,True,False] :: [Bool]`
  - `['a','b','c','d'] :: [Char]`
  - `["One","Two","Three"] :: [String]`
- Due to the use of lazy evaluation in Haskell, lists with an infinite length are both natural and practical.

## 3.4 Tuple types

- A tuple is a *finite* sequence of components of possibly *different types*.
- We write `(T1,T2,...,Tn)` for the type of all tuples whose `i`th components have type `Ti` for any `i` in the range `1` to `n`.
  - `(False,True) :: (Bool,Bool)`
  - `(False,'a',True) :: (Bool,Char,Bool)`
  - `("Yes",True,'a') :: (String,Bool,Char)`
- The number of components in a tuple is called its *arity*.
  - Arity zero: empty tuple
  - Arity two: pairs
  - Arity three: triples
  - Tuples of arity one, such as `(False)`, are not permitted.
    - They would conflict with the use of parentheses to make the evaluation order explicit.

## 3.5 Function types

- A function is a mapping from arguments of one type to results of another type.
- We write `T1 -> T2` for the type of all functions that map arguments of type `T1` to results of type `T2`.
  - `not :: Bool -> Bool`
  - `even :: Int -> Bool`
- The notion of a function with a single argument and a single result is sufficient to handle the case of multiple arguments and results, by packaging multiple values using lists or tuples.

```haskell
add :: (Int, Int) -> Int
add (x, y) = x + y

zeroto :: Int -> [Int]
zeroto n = [0 .. n]
```

- There is no restriction that functions must be *total* on their argument type.
  - There may be some arguments for which the result is not defined.
  - E.g., the result of the library function `head` is undefined if the list is empty.

```ghci
ghci> head []
<interactive>:1:1: warning: [GHC-63394] [-Wx-partial]
    In the use of ‘head'
    (imported from Prelude, but defined in GHC.Internal.List):
    "This is a partial function, it throws an error on empty lists. Use pattern matching, 'Data.List.uncons' or 'Data.Maybe.listToMaybe' instead. Consider refactoring to use "Data.List.NonEmpty"."

*** Exception: Prelude.head: empty list

HasCallStack backtrace:
  error, called at libraries/ghc-internal/src/GHC/Internal/List.hs:2036:3 in ghc-internal:GHC.Internal.List
  errorEmptyList, called at libraries/ghc-internal/src/GHC/Internal/List.hs:96:11 in ghc-internal:GHC.Internal.List
  badHead, called at libraries/ghc-internal/src/GHC/Internal/List.hs:90:28 in ghc-internal:GHC.Internal.List
  head, called at <interactive>:1:1 in interactive:Ghci1
```

### Testing functions

- To define and test directly in GHCi, use the `:{\n ..lines.. \n:}\n` multiline command.
  - GHCi normally treats a single newline as the end of an input statement.
  - `:{` tells GHCi to keep reading lines until it sees `:}` on its own line, and then evaluate/execute the combined block as one unit.

```ghci
ghci> :{
ghci| add :: (Int, Int) -> Int
ghci| add (x, y) = x + y
ghci| :}
ghci> add (3, 9)
12
ghci>
ghci> :{
ghci| zeroto :: Int -> [Int]
ghci| zeroto n = [0 .. n]
ghci| :}
ghci> zeroto 5
[0,1,2,3,4,5]
```

- To test by loading from a `.hs` file, place the functions in a file such as `Test.hs`:

```haskell
module Test where

add :: (Int, Int) -> Int
add (x, y) = x + y

zeroto :: Int -> [Int]
zeroto n = [0 .. n]
```

```ghci
ghci> :load Test.hs
[1 of 1] Compiling Test             ( Test.hs, interpreted )
Ok, one module loaded.
ghci> add (3, 7)
10
ghci>
ghci> zeroto 3
[0,1,2,3]
```

## 3.6 Curried functions

- Functions that take their arguments one at a time are called **curried functions**.

```ghci
ghci> :{
ghci| add' :: Int -> (Int -> Int)
ghci| add' x y = x + y
ghci| :}
ghci> add' 3 5
8
```

- The type states that `add'` is a function that takes an argument of type `Int`, and returns a result that is a *function* of type `Int -> Int`.
- The definition itself states that `add'` takes an integer `x` and returns a function, which in turn takes an integer `y` and returns the result `x + y`.
- Functions with more than 2 arguments can also be handled using the same
technique, by returning functions that return functions, and so on.

```haskell
mult :: Int -> (Int -> (Int -> Int))
mult x y z = x * y * z
```

- Curried functions are more flexible than functions on tuples.
  - Useful functions can often be made by *partially* applying a curried function with less than its full complement of arguments.
  - E.g., a function that increments an integer can be given by the partial application `add' 1 :: Int -> Int` of the curried function `add'` with only one of its two arguments.
  - I.e., passing one `Int` to `add'` returns a new function of type `Int -> Int`.

```ghci
ghci> :{
ghci| addOne :: Int -> Int
ghci| addOne = add' 1
ghci| :}
ghci>
ghci> addOne 4
5
```

- By convention:
  - The function arrow `->` in types is assumed to associate to the right.
    - E.g., the type `Int -> Int -> Int -> Int` means `Int -> (Int -> (Int -> Int))`.
  - Consequently, function application, which is denoted silently using spacing, is assumed to associate to the left.
    - E.g., the application `mult x y z` means `((mult x) y) z`.
- Unless tupling is explicitly required, all functions in Haskell with multiple arguments are normally defined as curried functions.

## 3.7 Polymorphic types

- The library function `length` calculates the length of any list, irrespective of the type of the elements of the list.
  - This is made precise in its type by the inclusion of a **type variable**.
- Type variables:
  - must begin with a lower-case letter, and
  - are usually simply named `a`, `b`, `c`, and so on.

```haskell
length :: [a] -> Int
```

- That is, for any type `a`, the function `length` has type `[a] -> Int`.
- A type that contains one or more type variables is called **polymorphic** ("of  any forms"), as is an expression with such a type.
  - `[a] -> Int` is a polymorphic type.
  - `length` is a polymorphic function.
- Many of the functions provided in the standard prelude are polymorphic.

## 3.8 Overloaded types

- The arithmetic operator `+` calculates the sum of any two numbers of the same numeric type -- integers, floating-point numbers, etc.
  - This is made precise in its type by the inclusion of a **class constraint**.
- Class constraints are written in the form `C a`:
  - `C` is the name of a class.
  - `a` is a type variable.

```haskell
(+) :: Num a => a -> a -> a
```

- That is, for any type `a` that is an instance of the class `Num` of numeric types, the function `(+)` has type `a -> a -> a`.
  - Parenthesising an operator converts it into a curried function.
- A type that contains one or more class constraints is called **overloaded**, as is an expression with such a type.
  - `Num a => a -> a -> a` is an overloaded type.
  - `(+)` is an overloaded function.
- Numbers themselves are also overloaded.
  - E.g., `3 :: Num a => a`
    - For any numeric type `a`, the value `3` has type `a`.
    - The value `3` could be a value of any numeric type, depending on the context in which it is used.

## 3.9 Basic classes

- A *type* is a collection of related values.
- A **class** is a collection of types that support certain overloaded operations called **methods**.
- Some basic classes that are built-in to the language:

### `Eq` – equality types

- Contains types whose values can be compared for equality and inequality using the following 2 methods:
  - `(==) :: Eq a => a -> a -> Bool`
  - `(/=) :: Eq a => a -> a -> Bool`
- All the basic types `Bool`, `Char`, `String`, `Int`, `Integer`, `Float`, and `Double` are instances of the `Eq` class.
  - As are list and tuple types, provided that their element and component types are instances.

```ghci
ghci> True == True
True
ghci> True /= False
True
ghci> 'a' == 'b'
False
ghci> "abc" == "abc"
True
ghci> ['a', 'b'] == ['a', 'b']
True
ghci> (1, '1') /= (1, '1')
False
ghci> (1, '1') /= (1, 1)
<interactive>:6:17: error: [GHC-39999]
    • No instance for ‘Num Char’ arising from the literal ‘1’
    • In the expression: 1
      In the second argument of ‘(/=)’, namely ‘(1, 1)’
      In the expression: (1, '1') /= (1, 1)
```

### `Ord` – ordered types

- Contains types that are instances of the equality class `Eq`, but in addition whose values are totally (linearly) ordered.
- Can be compared and processed using the following 6 methods:
  - `(<) :: Ord a => a -> a -> Bool`
  - `(<=) :: Ord a => a -> a -> Bool`
  - `(>) :: Ord a => a -> a -> Bool`
  - `(>=) :: Ord a => a -> a -> Bool`
  - `min :: Ord a => a -> a -> a`
  - `max :: Ord a => a -> a -> a`

- All the basic types `Bool`, `Char`, `String`, `Int`, `Integer`, `Float`, and `Double` are instances of the `Ord` class.
  - As are list types and tuple types, provided that their element and component types are instances.

```ghci
ghci> False < True
True
ghci> min 'a' 'b'
'a'
ghci> max "a" "b"
"b"
ghci> "elegant" < "elephant"
True
ghci> [1,2,3] > [1,2]
True
ghci> ('b',1) > ('a',2)
True
ghci> ("ba",1) > ("ba",2)
False
```

### `Show` – showable types

- This class contains types whose values can be converted into strings of characters using `show :: a -> String`.
- All the basic types `Bool`, `Char`, `String`, `Int`, `Integer`, `Float`, and `Double` are instances of the `Show` class.
  - As are list types and tuple types, provided that their element and component types are instances.

```ghci
ghci> show False
"False"
ghci> show 'a'
"'a'"
ghci> show 33
"33"
ghci> show [2,3,4]
"[2,3,4]"
ghci> show ('1',False,"2")
"('1',False,\"2\")"
ghci> show (1.1, [1,2])
"(1.1,[1,2])"
```

### `Read` – readable types

- This class is dual to `Show`, and contains types whose values can be converted from strings of characters using `read :: String -> a`.
- All the basic types `Bool`, `Char`, `String`, `Int`, `Integer`, `Float`, and `Double` are instances of the `Read` class.
  - As are list types and tuple types, provided that their element and component types are instances.

```ghci
ghci> read "True" :: Bool
True
ghci> read "\"22\"" :: String
"22"
ghci> read "[1,2,3]" :: [Int]
[1,2,3]
ghci> read "('a', 1.1, 2.2)" :: (Char, Float, Double)
('a',1.1,2.2)
ghci> read "True"
*** Exception: Prelude.read: no parse
ghci> not (read "True")
False
```

- The use of `::` with type information is not necessary if the type can be inferred from the context, such as `not (read "True")`.
  - The logical negation function `not` implies that `read "True"` must have type `Bool`.

### `Num` – numeric types

- Contains types whose values are numeric.
  - `Int`, `Integer`, `Float`, and `Double` are instances of the `Num` class
- Can be processed using the following 6 methods:
  - `(+) :: Num a => a -> a -> a`
  - `(-) :: Num a => a -> a -> a`
  - `(*) :: Num a => a -> a -> a`
  - `negate :: Num a => a -> a`
  - `abs :: Num a => a -> a`
  - `signum :: Num a => a -> a`

```ghci
ghci> 1 + 2.0
3.0
ghci> negate 3
-3
ghci> signum 99
1
ghci> signum (-99)
-1
ghci> signum 0
0
ghci> abs (-3.1)
3.1
ghci> abs -3.1
<interactive>:70:1: error: [GHC-39999]
    • No instance for ‘Show (Integer -> Integer)’
        arising from a use of ‘print’
        (maybe you haven't applied a function to enough arguments?)
    • In a stmt of an interactive GHCi command: print it
```

### `Integral` – integral types

- Contains types that are instances of the numeric class `Num`, but in addition whose values are integers.
  - `Int` and `Integer` are instances of the `Integral` class.
- Supports the methods of integer division and integer remainder:
  - `div :: Integral a => a -> a -> a`
  - `mod :: Integral a => a -> a -> a`
- In practice, these two methods are often written between their two arguments by enclosing their names in single back quotes (`` ` ``).

```ghci
ghci> div 7 2
3
ghci> 7 `div` 2
3
ghci> mod 7 2
1
ghci> 7 `mod` 2
1
```

### `Fractional` – fractional types

- Contains types that are instances of the numeric class `Num`, but in addition whose values are non-integral.
  - `Float` and `Double` are instances.
- Support the methods of fractional division and fractional reciprocation.
  - `(/) :: Fractional a => a -> a -> a`
  - `recip :: Fractional a => a -> a`

```ghci
ghci> 7.0 / 2.0
3.5
ghci> recip 2
0.5
```
