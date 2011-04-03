#Features provided by Batteries

## Combinators
### `(|>)`
This operator is commonly used to give code a dataflow structure.
Instead of 
    let b = f1 a in
    let c = f2 b in
    let d = f3 c in
    f4 d
which has lots of extra syntax to name values that won't ever be used again or
    let d = f4 (f3 (f2 (f1 a))) in
which has lots of parentheses and has the functions written in reverse order, one can use the `(|>)` operator and write
    f1 a |> f2 |> f3 |> f4
The `(|>)` operator becomes like a typed unix pipe, feeding the result on the left to the function on the right.

### `(<**)`

### `(|-)`, `(-|)`


## Enum
Everything converts to and from an Enum, an efficient enumeration type.

Instead of a `for` loop with body `f:int -> unit`, one can write `(1--n) |> iter f`.  



## IO
General purpose Input/Output channels

## Misc

