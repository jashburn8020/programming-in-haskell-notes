# Chapter 2: First steps

## 2.2 Installing and starting

- Once installed, the interactive GHCi system can be started from the terminal command prompt by simply typing `ghci`.

## 2.3 Standard prelude

- Haskell comes with a large number of built-in functions, which are defined in a library file called the **standard prelude**.
- Elements of a **list** are enclosed in square parentheses: `[1,2,3,4,5]`.
- Some of the most commonly used library functions on lists:
  - See also: <https://hackage-content.haskell.org/package/base-4.22.1.0/docs/Prelude.html#g:13>

```ghci
ghci> -- Select the first element of a non-empty list:
ghci> head [1,2,3,4,5]
1
ghci>
ghci> -- Remove the first element from a non-empty list:
ghci> tail [1,2,3,4,5]
[2,3,4,5]
ghci>
ghci> -- Select the nth element of list (counting from zero):
ghci> [1,2,3,4,5] !! 2
3
ghci>
ghci> -- Select the first n elements of a list:
ghci> take 3 [1,2,3,4,5]
[1,2,3]
ghci>
ghci> -- Remove the first n elements from a list:
ghci> drop 3 [1,2,3,4,5]
[4,5]
ghci>
ghci> -- Calculate the length of a list:
ghci> length [1,2,3,4,5]
5
ghci>
ghci> -- Calculate the sum of a list of numbers:
ghci> sum [1,2,3,4,5]
15
ghci>
ghci> -- Calculate the product of a list of numbers:
ghci> product [1,2,3,4,5]
120
ghci>
ghci> -- Append two lists:
ghci> [1,2,3] ++ [4,5]
[1,2,3,4,5]
ghci>
ghci> -- Reverse a list:
ghci> reverse [1,2,3,4,5]
[5,4,3,2,1]
ghci>
```

- Note: `head` and `tail` are **partial functions**.
- A partial function is a function that is not defined for every possible input of its declared type—meaning it crashes, throws an exception, or loops infinitely on certain valid inputs (for example, `head :: [a] -> a` crashes on `[]`).
- `Prelude` contains these functions and emits warnings for two main reasons:
  - Backward compatibility: Functions like `head` and `tail` have been part of `Prelude` since Haskell's 1990s origins. Removing them or changing their types to return `Maybe` would break decades of existing code, libraries, and tutorials.
  - Gradual safety nudge: Because `Prelude` cannot be changed overnight without massive ecosystem breakage, GHC emits `-Wx-partial` warnings to flag hidden runtime crash risks and encourage modern, **total** alternatives like pattern matching, `listToMaybe`, or `Data.List.NonEmpty`.

### 2.4 Function application

- In mathematics,
  - application of a function to its arguments: $f(a,b)$
  - multiplication of two values: $cd$
- In Haskell:
  - application of a function to its arguments: `f a b`
  - multiplication of two values: `c*d`
- Function application has higher priority than all other operators.
  - `f a + b` means `(f a) + b`
- Further examples to illustrate the differences between function application in mathematics and in Haskell:

| Mathematics | Haskell     |
| ----------- | ----------- |
| $f(x)$      | `f x`       |
| $f(x,y)$    | `f x y`     |
| $f(g(x))$   | `f (g x)`   |
| $f(x,g(y))$ | `f x (g y)` |
| $f(x)g(y)$  | `f x * g y` |

### 2.5 Haskell scripts

- New functions are defined in a script.
- By convention (not mandatory), Haskell script filenames usually have a `.hs` suffix.

#### My first script

- `test.hs`:

```haskell
double x = x + x

quadruple x = double (double x)
```

```ghci
$ ghci test.hs
GHCi, version 9.12.4: https://www.haskell.org/ghc/  :? for help
[1 of 2] Compiling Main             ( test.hs, interpreted )
Ok, one module loaded.
ghci> quadruple 10
40
ghci> take (double 2) [1,2,3,4,5]
[1,2,3,4]
ghci>
```

- Add the following to `test.hs`:

```haskell
factorial n = product [1..n]

average ns = sum ns `div` length ns
```

- We could have defined `average ns = div (sum ns) (length ns)`.
  - Writing `div` between its two arguments is more natural.
- In general, any function with two arguments can be written between its arguments by enclosing the name of the function in single back quotes.
- GHCi does not automatically reload scripts when they are modified, so a reload command must be executed before the new definitions can be used:

```ghci
ghci> :reload
[1 of 2] Compiling Main             ( test.hs, interpreted )
Ok, one module reloaded.
ghci> factorial 10
3628800
ghci> average [1,2,3,4,5]
3
ghci>
```

#### Naming requirements

- Names of a function and its arguments must begin with a **lower-case** letter, but can then be followed by zero or more:
  - letters (lower- or upper-case): `myFun`
  - digits: `fun1`
  - underscores: `arg_2`
  - forward single quotes: `x'`
- By convention, **list arguments** usually have the suffx `s` on their name to indicate that they may contain multiple values, e.g.:
  - a list of numbers: `ns`
  - a list of arbitrary values: `xs`
  - a list of lists of characters: `css`

#### The layout rule

- Within a script, each definition at the same level must begin in precisely the same column.
- This layout rule makes it possible to determine the grouping of definitions from their indentation.

```haskell
a = b + c
  where
    b = 1
    c = 2
d = a * 2
```

- Such grouping can be made explicit by enclosing a sequence of definitions in curly parentheses and separating each definition by a semi-colon.

```haskell
a = b + c
  where
    {b = 1;
    c = 2};
d = a * 2
```

- Or combined into a single line:

```haskell
a = b + c where {b = 1; c = 2}; d = a * 2
```

- It is usually preferable to rely on the layout rule to determine the grouping of definitions, rather than using explicit syntax.

#### Tabs

- Tab characters can cause problems in scripts, because layout is significant but different text editors interpret tabs in different ways.

#### Comments

- Haskell supports two kinds of comments:
  - *Ordinary*: Begins with the symbol `--` and extend to the end of the current line.
  - *Nested*: Begins and ends with the symbols `{-` and `-}`, may span multiple lines.

```haskell
{-
double x = x + x

quadruple x = double (double x)
-}
```
