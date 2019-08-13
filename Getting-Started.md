This project, while nested within the Scilla folder, has been sufficiently decoupled so as to exist only in two separate folders, `src/z3lib` and `src/z3runners`. 

Because it requires several dependencies to be built using `dune`, within the root directory, there will be several `.opam` files such as `scilla_cpp_deps.opam`. Furthermore, several libraries are made "publicly" available, so that `src/z3lib` and `src/z3runners` can use them as dependencies. Other than that, this is a vanilla Scilla installation.

Eventually, z3ParsingProject will be completely separate from Scilla.