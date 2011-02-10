## Installing from packages

Batteries is packaged in several distributions and package systems (some may have older packages):

* "GODI":http://godi.camlcity.org/godi/toc/toc-3.11.html
* "Debian":http://packages.debian.org/source/sid/ocaml-batteries
* "Ubuntu":http://packages.ubuntu.com/source/lucid/ocaml-batteries
** More recent package (currently 1.3.0) in the "elehack/ocaml":https://launchpad.net/~elehack/+archive/ocaml PPA
* Gentoo via "this overlay":http://github.com/Zert/zert-portage/raw/master/layman-list.xml ("announcement":http://tech.groups.yahoo.com/group/ocaml_beginners/message/12064)
* "Arch":http://aur.archlinux.org/packages.php?ID=21560

## Installing from source

Batteries can be installed from source by downloading and unpacking the tarball (or cloning the Git repository) and running the following commands with GNU Make:

```bash
$ make
$ make test
$ make install
```

Optionally:

```bash
$ make install-doc
```

The following variables can be used to control Make's behavior:

* `BATTERIES_NATIVE_SHLIB`

  Set this to `no` to disable building dynamically-loadable native code modules for Batteries.

* `BATTERIES_NATIVE`

Set this to `no` to disable all native code compilation.  This disables dynamically loaded native code modules as well.

* `DOCROOT`

Specifies the location for installing documentation.  Defaults to `/usr/share/doc/ocaml-batteries`.

* `BROWSER_COMMAND`

Specifies the default command for invoking a web browser for help in the Batteries toplevel enhancements.  Defaults to `x-www-browser %s`.

The modules are installed to `ocamlfind`'s default installation directory.  Consult the OCamlFind documentation for how to control this via environment variables.