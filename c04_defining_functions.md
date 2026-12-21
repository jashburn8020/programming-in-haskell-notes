# Chapter 4: Defining functions

## 4.1 New from old

- The most straightforward way to define new functions is simply by combining one or more existing functions, such as the following library functions:

```haskell
-- Decide if an integer is even:
even :: (Integral a) => a -> Bool
even n = n `mod` 2 == 0

-- Split a list at the `n`th element:
splitAt :: Int -> [a] -> ([a], [a])
splitAt n xs = (take n xs, drop n xs)

-- Reciprocation:
recip :: (Fractional a) => a -> a
recip n = 1 / n
```

## 4.2 Conditional expressions

- The simplest are **conditional expressions**, which use a logical expression called a *condition* to choose between two results of the same type.

```haskell
abs :: Int -> Int
abs n = if n >= 0 then n else -n
```

- Conditional expressions may be nested.

```haskell
signum :: Int -> Int
signum n =
    if n < 0
        then -1
        else
            if n == 0 then 0 else 1
```

- Conditional expressions in Haskell must always have an `else` branch, which avoids the *dangling else* problem.

## 4.3 Guarded equations

- Functions can also be defined using **guarded equations**.
- A sequence of logical expressions called *guards* is used to choose between a sequence of results of the same type.
  - The first guard that is `True` is chosen as the result.
- `|` is read as *such that*.
- The guard `otherwise` is defined in the standard prelude simply by `otherwise = True`
  - Ending a sequence of guards with `otherwise` is not necessary, but provides a convenient way of handling all other cases.
- The main benefit of guarded equations over conditional expressions is that definitions with multiple guards are easier to read.

```haskell
abs :: Int -> Int
abs n
    | n >= 0 = n
    | otherwise = -n

signum :: Int -> Int
signum n
    | n < 0 = -1
    | n == 0 = 0
    | otherwise = 1
```

## 4.4 Pattern matching

- Many functions have a simple and intuitive definition using **pattern matching**.
- A sequence of syntactic expressions called *patterns* is used to choose between a sequence of results of the same type.
  - The first pattern that is matched is chosen as the result.
- E.g., the library operator `&&` that returns the conjunction of two logical values can be defined as:

```haskell
(&&) :: Bool -> Bool -> Bool
True && True = True
True && False = False
False && True = False
False && False = False
```

- Which can be simplified using the *wildcard pattern* `_` that matches any value.
  - Has the benefit of *lazy evaluation* that if the first argument is `False`, then `False` is returned without the need to evaluate the second argument.

```haskell
(&&) :: Bool -> Bool -> Bool
True && True = True
_ && _ = False
```

- The prelude defines `&&` using equations that also benefit from lazy evaluation, but make the choice about which equation applies using the value of the *first argument only*:

```haskell
(&&) :: Bool -> Bool -> Bool
True && b = b
False && _ = False
```

- Haskell does not permit the same name to be used for more than one argument in a single equation.
  - `b && b = b` is invalid.

- Another example:

```haskell
describePair :: Int -> String -> String
describePair 0 _ = "no items"
describePair 1 label = "one " ++ label
describePair n label = show n ++ " " ++ label ++ "s"
```

```ghci
ghci> describePair 0 "commit"
"no items"
ghci> describePair 1 "commit"
"one commit"
ghci> describePair 4 "commit"
"4 commits"
```

### Tuple patterns

- A tuple of patterns is itself a pattern.
  - Matches any tuple of the same arity whose components all match the corresponding patterns in order.
- E.g., the library function `snd` that second components of a pair:

```haskell
snd :: (a, b) -> b
snd (_, y) = y
```

- Another example, combining pattern matching with guarded equations:

```haskell
parityPair :: (Int, Int) -> String
parityPair (0, 0) = "origin"
parityPair (x, y)
    | even y = "even y"
parityPair (x, y) = "odd y"
```

- Pure pattern matching alone cannot test predicates like `even y`.
  - Pattern guards:
    - Attaching `| even y` to `(x, y)` makes that equation fire only when the tuple matches `(x, y)` *and* `even y` evaluates to `True`.
  - Ordering matters:
    - `(0, 0)` goes first so the origin isn't labeled as an even-`y` pair.
    - If `y` is odd, the `| even y` guard fails and control falls through to the final equation.

### List patterns

- A list of patterns is itself a pattern.
  - Matches any list of the same length whose elements all match the corresponding patterns in order.
- Lists are constructed one element at a time starting from the empty list `[]` using an operator `:` called *cons* that *cons*tructs a new list by prepending a new element to an existing list.
  - The cons operator is assumed to associate to the right.
  - E.g., `[1,2,3]` is an abbreviation of `1:(2:(3:[]))` or `1:2:3:[]`
- The cons operator can also be used to construct patterns.
  - Matches any non-empty list whose first and remaining elements match the corresponding patterns in order.

```haskell
-- Test if a list containing 3 chars begins with 'a'.
testLimited :: [Char] -> Bool
testLimited ['a', _, _] = True
testLimited _ = False

-- Test if a list of any number of chars begins with 'a'.
testGeneral :: [Char] -> Bool
testGeneral ('a' : _) = True
testGeneral _ = False
```

```haskell
summariseList :: (Show a) => [a] -> String
summariseList [] = "Empty list"
summariseList [x] = "Singleton list: " ++ show x
summariseList (x : y : _) = "List starts with " ++ show x ++ " and " ++ show y
```

- Note: `summariseList (x) = "Singleton list: " ++ show x` would be wrong.
  - Wrong semantics: It matches any value of type `[a]` (not only one-element lists).
  - Matches `[]`, `[42]`, and `[1, 2, 3, 4]` alike.
- Use `[x]` or `(x : [])` to match a single-element list.

## 4.5 Lambda expressions

- Functions can also be constructed using lambda expressions, which comprise:
  - a pattern for each of the arguments,
  - a body that specifies how the result can be calculated in terms of the arguments, but
  - do not give a name for the function itself.
- The symbol `\` represents the Greek letter *lambda*, $\lambda$.
- E.g., a lambda function that takes a single number `x` as its argument, and produces the result `x + x` can be constructed like this: `\x -> x + x`.

```ghci
ghci> (\x -> x + x) 2.4
4.8
ghci>
ghci> -- Another example
ghci> (\x -> x ++ x) "a"
"aa"
ghci> (\x -> x ++ x) [1]
[1,1]
```

### Formalising the meaning of curried function definitions

```haskell
add :: Int -> Int -> Int
add x y = x + y
```

- The above can be understood as:

```haskell
add :: Int -> (Int -> Int)
add = \x -> (\y -> x + y)
```

- `add` is a function that
  - takes an integer `x` and returns a function,
  - which in turn takes another integer `y` and returns the result `x + y`.
- The type for the function and the way it is defined now have the same syntactic form: `? -> (? -> ?)`.

### Defining functions that return functions

- Lambda expressions are also useful when defining functions that return functions as results by their very nature, rather than as a consequence of currying.

```haskell
atLeast :: (Ord a) => a -> (a -> Bool)
atLeast cutOff = \x -> x >= cutOff
```

- `atLeast` is a factory or predicate builder whose signature explicitly returns a function—for instance, a threshold predicate.
  - Conceptually takes a single configuration value (`cutoff`) and constructs a reusable predicate (`a -> Bool`).
  - The predicate can be used on its own or handed off to `filter`, `any`, or `takeWhile`.

```ghci
ghci> atLeastFive = atLeast 5
ghci> atLeastFive 4
False
ghci> atLeastFive 5
True
ghci>
ghci> :t atLeastFive
atLeastFive :: (Ord a, Num a) => a -> Bool
ghci>
ghci> filter atLeastFive [3, 4, 5, 6, 7]
[5,6,7]
ghci>
ghci> any atLeastFive [1, 2, 3, 4]
False
ghci> any atLeastFive [4, 5, 6]
True
```

### Avoiding names for single-use functions

- E.g., a function `odds` that returns the first `n` odd integers can be defined as:
  - (The library function `map` applies a function to all elements of a list.)

```haskell
odds :: Int -> [Int]
odds n = map f [0 .. n - 1]
  where
    f x = x * 2 + 1
```

- However, because the locally defined function `f` is only referenced once, `odds` can be simplified as follows:

```haskell
odds :: Int -> [Int]
odds n = map (\x -> x * 2 + 1) [0 .. n - 1]
```

## 4.6 Operator sections

- Functions such as `+` that are written between their 2 arguments are called **operators**.
- Any function with 2 arguments can be converted into an operator by enclosing the name of the function in single back quotes, as in ``7 `div` 2``.
- Conversely, any operator can be converted into a curried function by enclosing the name of the operator in parentheses, as in `(+) 1 2`.
  - This also allows 1 of the arguments to be included in the parentheses if desired, as in `(1+) 2` and `(+2) 1`.
- In general, if `#` is an operator, then expressions of the form `(#)`, `(x #)`, and `(# y)` for arguments `x` and `y` are called *sections*, whose meaning as functions can be formalised as:

```haskell
(#) = \x -> (\y -> x # y)

(x #) = \y -> x # y

(# y) = \x -> x # y
```

- Sections have 3 primary applications. They can be used to construct compact, reusable functions:
  - `(+)`: operator section (addition) — desugars to `\x -> \y -> x + y`
  - `(1 +)`: left section (successor) — desugars to `\y -> 1 + y`
  - `(1 /)`: left section (reciprocation) — desugars to `\y -> 1 / y`
  - `(* 2)`: right section (doubling) — desugars to `\x -> x * 2`
  - `(/ 2)`: right section (halving) — desugars to `\x -> x / 2`

```ghci
ghci> :t (1+)
(1+) :: Num a => a -> a
ghci> (1+) 3
4
ghci> (1/) 5
0.2
ghci> (*2) 4
8
ghci> (/2) 6
3.0
```

- Sections are necessary when stating the type of operators, because an operator itself is not a valid expression, e.g., `(+) :: Int -> Int -> Int`.
- Sections are also necessary when using operators as arguments to other functions, such as the following `positives` and `doubleAll` functions:

```haskell
positives :: (Ord a, Num a) => [a] -> [a]
positives = filter (> 0)

doubleAll :: (Num a) => [a] -> [a]
doubleAll = map (* 2)
```

```ghci
ghci> positives [-2, -1, 0, 1, 2]
[1,2]
ghci> doubleAll [-2, -1, 0, 1, 2]
[-4,-2,0,2,4]
```

### Desugaring

- **Desugaring** means translating syntactic sugar into a smaller, more uniform core representation with identical semantics.
- The compiler does this early in its pipeline so later stages (type checking, optimisation, code generation) only have to handle a minimal set of constructs instead of every surface-level convenience.
- Common Haskell examples:
  - **List literals:** `[1, 2, 3]` desugars to `1 : 2 : 3 : []`.
  - **Sections:** `(> 0)` desugars to `\x -> x > 0`.
  - **Numeric literals:** `5` desugars to `fromInteger 5` (which is why `Num` constraints propagate during type inference).
  - **String literals (with `OverloadedStrings`):** `"foo"` desugars to `fromString "foo"`.
  - **Multi-argument equations:** `f x y = body` desugars to `f = \x -> \y -> body`.
- Why this matters:
  - **Diagnostics & types:** Errors and inferred constraints often make more sense once you see what a construct desugars to.
    - E.g., `fromInteger` explaining a `Num` constraint, or `:` explaining list pattern matching).
  - **Not an optimisation:** Desugaring is a normalisation step, not a guarantee of faster code—though simplifying the AST can make subsequent optimisation passes cleaner.
