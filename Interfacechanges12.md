# Non-backwards-compatible changes:
* All syntax extensions removed (pa_comprehension, estring, pa_lazylist).  These can be put in an external project for continued usage.
* BatPrint and related printing functionality that depended on estring is removed.  Use `print` functions in each module to build printers and `%a` to include in printf.
* The inconsistently available `sprint` functions are removed in favor of `BatIO.to_string`, which turns any printing function to have string output.
* `List.make_compare` and `Array.make_compare` are renamed to `compare`.
`Buffer.output_buffer` now makes a `string IO.output` backed by a buffer object; use `Buffer.print` to print buffers.
* Comparison operators for numeric types moved to `Compare` submodule so that opening Int64 doesn't override `(=)`.  Arithmetic operators for numeric types copied into `Infix` submodule so that it can be locally opened to provide easy access.
* `List.unique_eq` replaced by `unique_hash` that uses a hash table to make finding identical members faster.
* `Map.filter` repaced by `Map.filterv`, `filteri` is now `filter`, for compatibility with base stdlib.
* The default `('a, 'b) Map.t` and `'a Set.t` no longer have a customizable comparison function; to get the old `Extlib.PMap` behavior, use `Map.PMap.*` (`Set.PSet.*`).
* Default instantiations of Map and Set are no longer available. (i.e. `StringSet`, `IStringMap`, etc.)  These may be added to `String`, `Int`, etc. in 2.1.
* `Map.exists` now uses a two-argument predicate that takes both key and value, as previous `Map.exists_f`.
* `Random.full_range` renamed to `Random.full_range_int`
* `String.split,rsplit,nsplit` now use a labeled argument for their splitting string to avoid reversing the splitting string and the string to be split.
* `File.finally` properly moved to `BatPervasives`.
* `Global.get` and `opt` renamed to `get_exn` and `get` respectively.
* To reduce inter-module dependencies, removed printing functions `IO.output_buffer`, `read_uall`, `read_uchar`, `read_rope`, `read_uline`, `ulines_of`, `uchars_of`, `IO.printf` moved to `BatPrintf` module, `write_*s` functions for printing an enum of some value removed, as `Enum.iter (Foo.print oc)` works well.
* `LazyList.iteri` argument function must return unit, not `'b`


# New functions:
* Pervasive use of `compare` and `equal` for constructing comparison and equality tests combinatorially, like `print`.
* `Array` gains new functions `sum,fsum,left,right,head,tail,fold_righti`
* `Hashtbl.print` gets new optional argument `~kvsep` to set the text used to separate keys and values.
* `List` gains new functions `rev_map2`, `transpose` to transpose a rectangular list of lists.
* `Random.multi_choice` allows the choosing of `n` random values from an enumeration.
* `Set.sym_diff` function to compute the symmetric difference between two sets.  
* `Set.disjoint` can quickly identify if two sets have no common elements without computing their intersection.
* `String.nreplace` added to search/replace globally
* `Enum.fsum`, with Kahan summing to reduce error when adding a list of floats
* `Enum.get_exn` to get the head of the enum and raise an exception if it is empty.
* `Enum.find_map` to get the first non-`None` result of a function on the input enum.
* `File.open_temporary*` have additional paremeter ?temp_dir to set the directory of the file