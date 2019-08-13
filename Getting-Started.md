# Introduction to Current Build
This project, while nested within the Scilla folder, has been sufficiently decoupled so as to exist only in two separate folders, `src/z3lib` and `src/z3runners`. 

Because it requires several dependencies to be built using `dune`, within the root directory, there will be several `.opam` files such as `scilla_cpp_deps.opam`. Furthermore, several libraries are made "publicly" available, so that `src/z3lib` and `src/z3runners` can use them as dependencies. Other than that, this is a vanilla Scilla installation.

Eventually, z3ParsingProject will be completely separate from Scilla.

## Building the Project

To build the project, make sure that Scilla has been installed before on the system. Next, install `z3` as a  dependency using `opam`. Then, run `make clean; make` from the root folder. 

Once the project has built, try the following to test installation:
### Evaluating a standalone closed expression:
```
./bin/eval-runner -libdir src/stdlib tests/eval/exp/good/let.scilexp
```
### Type-checking a contract

From the project root, execute

```
./bin/scilla-checker -libdir src/stdlib tests/contracts/auction.scilla
```

### Verifying with Z3 SMT solver

From the project root, execute

```
./bin/z3_scilexp_parser -libdir src/stdlib tests/eval/exp/good/let.scilexp
```