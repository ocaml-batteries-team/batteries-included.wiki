A trivial project using batteries:

```ocaml
(* euler001.ml *)
open Batteries
open Enum

let main () =
  (1--999) 
  |> filter (fun i -> i mod 3 = 0 or i mod 5 = 0)
  |> reduce (+)
  |> Int.print stdout

let () = main ()
```

To compile this program, run `ocamlfind ocamlc -thread -package batteries -linkpkg euler001.ml -o euler001`.  Done.

To get started using batteries after installation, ocamlbuild does a good job:

# Use a findlib-enabled "myocamlbuild.ml":https://github.com/ocaml-batteries-team/batteries-included/blob/master/examples/benchmark/myocamlbuild.ml
  Copy this file into your project directory
# Tell @ocamlbuild@ to use batteries through a @_tags@ file:
    @<*>: pkg_batteries,pkg_threads@
# Use @open Batteries@ in your source files to allow referring to @BatFoo@ as just @Foo@.  This also integrates BatList and all other stdlib-extensions into the standard module names.
# Compile with @ocamlbuild foo.byte@ where @foo@ is the name of your main module.

If you're already using OMake, add the following to your OMakefile:
@OCAMLPACKS[] += batteries@
@OCAMLFLAGS += -thread@

And if your project is really simple(one file), you can use findlib directly:
@ocamlfind ocamlc -thread -package batteries -linkpkg foo.ml -o foo@
