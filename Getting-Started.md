# Introduction to Current Build
This project, while nested within the Scilla folder, has been sufficiently decoupled so as to exist only in two separate folders, `src/z3lib` and `src/z3runners`. 

Because it requires several dependencies to be built using `dune`, within the root directory, there will be several `.opam` files such as `scilla_cpp_deps.opam`. Furthermore, several libraries are made "publicly" available, so that `src/z3lib` and `src/z3runners` can use them as dependencies. Other than that, this is a vanilla Scilla installation.

Eventually, z3ParsingProject will be completely separate from Scilla. For now, because of issues with decoupling, the contract parser is faulty, and so presented here is a `.scilexp` parser that deals with a subset of the contract code.

## Building the Project

To build the project, make sure that Scilla has been installed before on the system. Next, install `z3` as a  dependency using `opam`. Then, run `make clean; make` from the root folder. 

Once the project has built, try the following to test installation, making sure to execute from the project root:
### Evaluating a standalone closed expression:
```
./bin/eval-runner -libdir src/stdlib tests/eval/exp/good/let.scilexp
```
### Type-checking a contract

```
./bin/scilla-checker -libdir src/stdlib tests/contracts/auction.scilla
```

### Verifying with Z3 SMT solver

```
./bin/z3_scilexp_parser -libdir src/stdlib tests/eval/exp/good/let.scilexp
```

The results should be 

```
(define-fun a () Int
  42)
(define-fun y () Int
  42)
(define-fun x () Int
  42)
```
In the Z3 SMT solver, there are three possible outcomes, namely `SAT`, `UNSAT`, and `UNKNOWN`. Should an input return an output, as above (which is actually a `model`), with clearly defined variables and their values, then the input is `SAT`, or `SATISFIABLE`, and Z3 has returned a `model` detailing what the input should be to be satisfiable.

Again, with another example, `tests/eval/exp/good/option.scilexp` which is 

```
let a = Int32 12 in
let x = a in
let t = True in
let y = Some {Int32} x in
y
```
is `SATISFIABLE`, and returns

```
(define-fun y () Int
  12)
(define-fun a () Int
  12)
(define-fun x () Int
  12)
(define-fun t () Bool
  true)
```

when `./bin/z3_scilexp_parser -libdir src/stdlib tests/eval/exp/good/option.scilexp` is run.