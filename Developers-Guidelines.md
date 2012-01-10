# Developers Guidelines

# Include tests in your patches

**Writing tests is mandatory**. If you add or modify a Batteries feature, your patch *must* come with tests on the affected functions. We will *not* accept patches that don't come with the relevant tests. If you are doing performance optimizations, the patch must come with benchmarks measuring the performance changes.

Adding new tests to existing, untested or not-completely-tested functions is encouraged. Writing failing test for other people's code is extra encouraged.

Your tests should especially cover edge cases (empty list, argument 0...) and error cases, checking that the error returned is as specified.

See below for a quick description of our in-code testing methods. Looking at existing tested code will give you reasonable examples -- that you are welcome to improve.

# Code style

Use comments liberally.

Faster is usually preferred over simpler, although faster and wrong loses.

Use labeled parameters liberally.  `~f` for functions, `~x0` for folding initialization values (what other common labels?)

When reasonable, give the main data structure in a consistent argument location (always first argument, always last argument)

# Git Branches
`master` is where day-to-day development goes.  Backwards incompatible changes should not be done here.  Backwards incompatible commits need to be applied to the next major release.  As such, they should be applied in the `v2` (or `v3`, etc.) branch.  This branch pulls from `master` from time to time.

`release` is where public releases go.  Tag all releases with their version, like `v1.2.2`.

Feature branches come off `master` and return to `master`.  Name these whatever you like.

Release branches come off `master` and return to *both* `master` and `release` when they're done.  Name them `release-`xxx.  Only bugfixes go into release branches.

If needed. hotfixes can be created, coming off the `release` branch and merging back into it.

If/when the time comes that we need to cut releases to an old series while a new series is in development (e.g. making old 1.x releases while `master` builds towards 2.0), then we'll have an additional `series-1.x` branch which will act as `master` for that series.

# Tests

Batteries supports inline tests in code, which are automatically extracted and run by `make test`.  Automatically opened inside the tests are: `Batteries`, the module the test is in (i.e. `BatEnum`), and `OUnit`.

Three kinds of inline tests are supported: Simple tests, Random tests, Block inline tests.

For more delicate tests, for example if you want to provide functors testing different implementations of a same interface, you can write full tests, using the `OUnit` unit testing library, in the [testsuite/](https://github.com/ocaml-batteries-team/batteries-included/tree/master/testsuite) source directory. See [testsuite/test_map.ml](https://github.com/ocaml-batteries-team/batteries-included/blob/master/testsuite/test_map.ml) for example.  
For performance tests, you can write benchmarks in the [benchsuite/](https://github.com/ocaml-batteries-team/batteries-included/tree/master/benchsuite) source directory. See [benchsuite/deque.ml](https://github.com/ocaml-batteries-team/batteries-included/blob/master/benchsuite/deque.ml) for example.

## Simple Tests

Simple tests are just boolean expressions, one per line.  Each expression should return `true` for a successful test and `false` for a failed test.  Simple tests are enclosed in an ocaml comment starting `(**T test_name` and ending `**)`, both on their own lines.

Example:

    (**T enum_group
       List.enum [1;2;3;4] |> Enum.group (const true) |> List.of_enum |> List.map List.of_enum = '[[1;2;3;4]]
       List.enum [1;2;3;5;6;7;9;10;4;5] |> Enum.group (fun x -> x mod 2) |> List.of_enum |> List.map List.of_enum = '[[1];[2];[3;5];[6];[7;9];[10;4];[5]]
     **)

## Random Tests

Batteries has a simple quickcheck-like library included for testing. This module is available as `Q` inside quickcheck tests.  Also, `Q.(==>)` (implication: `a ==> b == if a then b else true`) is available as `==>` directly.
Quickcheck generators available include: `unit`, `bool`, `float`, `pos_float`, `neg_float`, `int`, `pos_int`, `small_int`, `neg_int`, `char`, `printable_char`, `numeral_char`, `string`, `printable_string`, `numeral_string`, `list`, `array`, `pair` and `triple`.  `[*_]string`, `list` and `array` have `foo_of_size` variants that take a size argument for the size of the structure.

Example:

    (**Q numeric_compare_qt
       (Q.triple Q.printable_string Q.pos_int Q.pos_int) (fun (s,m,n) -> numeric_compare (s^(string_of_int m)) (s^(string_of_int n)) = BatInt.compare m n)
    **)

    (**Q safe_int_qtests
       (Q.pair Q.pos_int Q.pos_int) (fun (a,b) -> let (a,b) = max a b, min a b in let b = max_int - a + b in try Safe_int.add a b|>ignore; false with BatNumber.Overflow -> true)
       (Q.pair Q.pos_int Q.pos_int) (fun (a,b) -> let (a,b) = max a b, min a b in let b = max_int - a + b in try Safe_int.sub (-a) b|>ignore; false with BatNumber.Overflow -> true)
       (Q.pair Q.int Q.int) (fun (a,b) -> let slow_mul a b = if b = 0 then 0 else if (abs a) > max_int / (abs b) then raise BatNumber.Overflow else a*b in Pervasives.(=) (Result.catch (Safe_int.mul a) b) (Result.catch (slow_mul a) b))
     **)

## Block inline Tests

These are simply named blocks of code that are inlined into the test module as a test function.  These start with `(*** test_name` and end `**)`, both on their own lines.

    (*** enum_combine_uncombine
      let pair_list = [1,2;3,4;5,6;7,8;9,0] in
      let a,b = BatEnum.uncombine (BatList.enum pair_list) in
      let a = BatArray.of_enum a in
      let b = BatArray.of_enum b in
      let c,d = BatEnum.uncombine (BatList.enum pair_list) in
      let d = BatArray.of_enum d in
      let c = BatArray.of_enum c in
      let aeq = assert_equal ~printer:(BatIO.to_string (BatArray.print BatInt.print)) in
      aeq a [|1;3;5;7;9|];
      aeq b [|2;4;6;8;0|];
      aeq a c;
      aeq b d
      **)