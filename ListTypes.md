Batteries has a number of list types: `List`, `LazyList`, `Seq`, and `Enum`.  This page aims to clarify the differences between them and help programmers make the right choice for their program.

## List

Plain old OCaml lists.  Top-notch syntax for literals and pattern matching.  

```ocaml
let a = [1;2;3] in
match a with
  | [] -> "Empty"
  | 1::_ -> "Starts with 1"
  | _h::_t -> "Not empty"
```

Lists are eagerly evaluated - when you map from one list to another, the result is immediately created as a whole.  
`List.map (fun x -> x * 2) [1;2;3]` is immediately evaluated, the result list created in memory at once.  There is an issue with building lists from head to tail, as immutability generally requires the opposite construction order, but Batteries uses extlib's hacks to build the list in-order despite this restriction.  List has a very large library of functions.

## Lazylist
Like list, but lazy.  The tail of the list is kept within a lazy thunk and evaluated the first time it's needed.  After that, the returned value is kept for later use.  LazyList has a more minimal library of functions.

.

Lazy lists are similar to lists, with the exception that their contents are only computed whenever requested. This makes them particularly useful in contexts where streams of data are to be handled.

Enumerations (as featured in module `Enum`) and lazy lists are quite similar in purpose. Lazy lists are slightly higher level, insofar as no cloning is required to get them to work, which makes them slightly more useful in contexts where backtracking is common. Enumerations, on the other hand, are closer to traditional stream processing, and require more low-level marking whenever backtracking is required, but may be faster and more memory-efficient when used properly. Either choice is recommended over OCaml's built-in `Stream`.

## Enum
Lazy but mutable.  When you get an item out of an enum, it's no longer in the enum.  This means you can't read from an enum twice.  This also means that Enum matches the semantics of (non-file) IO channels well, that can be read from only once.

Enum has a very large library of functions.

## Seq

A sequence represents a collection of elements for which you never construct the complete representation.

Basically you should use a sequence when you would prefer using a list or a lazy-list but constructing the whole list explicitly would explode your memory.

All functions returning a sequence operates in time and space O(1).

Note that if you want a ``consumable sequence'', you should prefer using enumerations (from module `Enum`).