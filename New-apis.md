#Features provided by Batteries

## Combinators
### Pipeline Operator `(|>)`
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
The `(|>)` operator becomes like a typed unix pipe, feeding the result on the left to the function on the right.  It reduces the need for unnecessary parentheses and puts the computation in the order of actual evaluation.

This function is defined as
    let (|>) x f = f x

### Pipeline Left Operator `(<**)`

This function is defined as 
    let (<**) f x = f x

### Function Composition operators `(|-)`, `(-|)`

These are the pointfree versions of the pipeline operators.  These are useful to define mapping or folding functions as a composition of simpler functions.  For example,
    List.iter (fun p -> to_pkg p |> install_dep) pkg_ids
can be written in a simpler fashion using a pipeline operator as
    List.iter (to_pkg |- install_dep) pkg_ids

## Enum
Everything converts to and from an Enum, an efficient enumeration type.

Instead of a `for` loop with body `f:int -> unit`, one can write `(1--n) |> iter f`.  



## IO
General purpose Input/Output channels

## Misc

###Return
Same as http://ocaml.janestcapital.com/?q=node/91 but with slightly different names.

### Printing Functions

Data structure modules provide a `print` function that can be used with `Printf.printf` like this:

    Printf.printf "Int is: %a" Int.print 5

This is pretty boring, until you realize that polymorphic containers' `print` functions are composable:

    Printf.printf "Pair: %a, List:%a\n" (Pair.print String.print Float.print) ("abc",3.14) (List.print Int.print) [3;4;5]