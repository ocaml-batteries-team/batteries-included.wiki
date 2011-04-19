A trivial project using batteries:

```ocaml
(* euler001.ml *)
open Batteries_uni
open Enum

let main () =
  (1--999) 
  |> filter (fun i -> i mod 3 = 0 or i mod 5 = 0)
  |> reduce (+)
  |> Int.print stdout

let () = main ()
```

To compile this program, run `ocamlfind ocamlc -package batteries -linkpkg euler001.ml -o euler001`.  
To use the syntax extensions included in batteries, run `ocamlfind ocamlc -package batteries -package batteries.syntax -syntax camlp4o -linkpkg foo.ml -o foo`.

If you have a larger project, ocamlbuild and OMake both work well with batteries.

##Ocamlbuild

1. Use a findlib-enabled "myocamlbuild.ml":https://github.com/ocaml-batteries-team/batteries-included/blob/master/examples/benchmark/myocamlbuild.ml
  Copy this file into your project directory
2. Tell `ocamlbuild` to use batteries through a `_tags` file:
    `<*>: pkg_batteries,pkg_threads`
3. Use `open Batteries` in your source files to allow referring to `BatFoo` as just `Foo`.  This also integrates BatList and all other stdlib-extensions into the standard module names.
4. Compile with `ocamlbuild foo.byte` where `foo` is the name of your main module.
5. to use syntax extensions, add `pkg_batteries.syntax, syntax_camlp4o` to your `_tags` file.

##OMake

If you're already using OMake, add the following to your OMakefile:
```
OCAMLPACKS[] += batteries
OCAMLFLAGS += -thread
```


## Toplevel

To load batteries included in your toplevel, copy the `ocamlinit` file from the batteries source tree to `~/.ocamlinit` and it will auto-load ocamlfind and the syntax extensions.  You should see a graphical banner indicating that batteries is loaded.