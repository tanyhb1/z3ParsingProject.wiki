# Implementation of Z3-Scilla parser

### Intermediate Encoding & Types

Scilla code is parsed to Z3 statements by encoding it to statements of an intermediary `type`.  Firstly, we consider an imperative subset of Scilla. Consider the literals used by Scilla's syntax, accessed in `src/lang/base/Syntax.ml`:

```
type literal =
  | StringLit of string
  | IntLit of int_lit
  | UintLit of uint_lit
  | BNum of string
  | ByStrX of Bystrx.t
  | ByStr of Bystr.t
  | Msg of (string * literal) list
  | Map of mtype * (literal, literal) Hashtbl.t
  | ADTValue of string * typ list * literal list
  | Clo of (literal -> 
            (literal, scilla_error list, 
             uint64 -> ((literal * (string * literal) list) * uint64, scilla_error list * uint64) result) 
              CPSMonad.t)
  | TAbs of (typ -> 
             (literal, scilla_error list, 
              uint64 -> ((literal * (string * literal) list) * uint64, scilla_error list * uint64) result) 
               CPSMonad.t)
```

For now, we are only concerned with inputs that Z3 can understand, namely _strings_, _integers_, and _boolean_ values. So, in our library `src/z3lib/Z3ParserIntRep.ml`, we define a new type, `z3Literal` to include only those inputs, as seen below.
```
type z3Literal =
  | String of string
  | Int of int_lit 
  | Uint of uint_lit
  | Bool of bool
```
Maps are particularly tricky, so we encode them as another type `z3Map`. In Scilla, a `map` consists of `mtype * (literal, literal) Hashtbl.t`. The first element, `mtype`, refers to the types of the key-value pair encoded by `map`, while the second element `(literal, literal) Hashtbl.t` is a hashtable containing the key-value pairs. Thus, `z3Map` does the same, but with `z3Literal`. 
```
type z3Map =
  | KV of (z3Literal * z3Literal) list
  | TypesKV of typ * typ
```
Now, we can construct a Z3 statement. Then, these statements can be sent, using the Z3-OCaml bindings (documentation available here: https://z3prover.github.io/api/html/ml/Z3.html), to the Z3 SMT solver itself.

Below is the (enclosed) definition of `z3Statements`.
```
type z3Statements =
  | StringStmt of string * z3Literal
  | IntStmt of string * z3Literal
  | UintStmt of string * z3Literal
  | BoolStmt of string * z3Literal
  | ListStmt of string * z3Literal list
  | NatStmt of string * int
  | OpStmt of string * z3Literal option
  | MapStmt of string * z3Map * z3Map

```
So far, basic functionality is available. For instance, primitive datatypes like strings, ints, maps, along with builtin functions can be parsed. Algebraic datatypes (ADT) such as Lists, Nats, Bools, Options are also available. However, user-defined ADTs and primitive datatypes like BNum, block addresses, have not yet been implemented.

### How the encoding works
Given a `.scilexp`, we parse the expressions by unraveling variables and what they are bound to. For instance, consider the following example from `tests/eval/exp/good/option.scilexp`:

```
let a = Int32 12 in
let x = a in
let t = True in
let y = Some {Int32} x in
y
```

The variables `a`, `x`, `t`, and `y`, are names given to the expression on the RHS. Our type `z3Statements` is defined such that the first element (a _string_) in `z3Statements` refers to the identifier given to the expression. The reason why we require such an identifier is because of how we are going to send Z3 statements to the Z3 SMT solver. Running the recursive helper function `translate`, on `let a = Int32 12 in ...`, we encode it as an `IntStmt "a" (... exp)`. Eventually, by recursively resolving the subsequent expressions, we know that this is `IntStmt "a" 12`. 

These `z3Statements` are then appended on as a list, so when we finish going through the entire `.scilexp`, we have a list of `z3Statements` that can then be converted into a Z3 Solver-friendly format.

### Translating from `z3Statements` to actual Z3 expressions

Finally, with this list of `z3Statements`, we can parse and represent them in a way that the Z3-OCaml bindings can understand. This is done via `z3unwrap`, a function that takes in `(stmt_list : z3Statements list) (ctx : context)` and returns a list of actual Z3 expressions. The `context ctx` is used to initialize the environment of the Z3 solver, and will be explored later on. 

#### Example: Int/IntStmt
For now, consider the interpretation of an `IntStmt ((lhs : string), (rhs: exp))`. What we want to achieve is translating this `IntStmt` to a Z3 expression. To do so, we must use the Z3-OCaml bindings. Thus, we first declare a new variable `x = Z3.Arithmetic.Integer.mk_const_s ctx lhs`. Essentially, we are creating a new integer constant, whose name is the string `lhs`, and whose value is yet unknown. Then, we want to **assert** that this `x` is in fact the value inputted, namely `rhs`. This is done in the following lines of code 

```
let y = Z3.Arithmetic.Integer.mk_numeral_i ctx (translate_int_lit_to_int i) in
let z = Z3.Arithmetic.mk_ge ctx x y in
let z' = Z3.Arithmetic.mk_le ctx x y in
let expr = Z3.Boolean.mk_and ctx [z; z'] in
...
```

Where again, the bindings can be found at https://z3prover.github.io/api/html/ml/Z3.html. Finally, we again append it on to the list, so the output of the function `z3unwrap` is simply a list of Z3 expressions.


#### ADTs, etc.

Similar unfolding as described above under Int/IntStmt. Encoding of `Options` still TBA.

### Adding to SMT Solver

To begin, we first initialize the Z3 context and solver:

```
let context = Z3.mk_context []
let solver = Z3.Solver.mk_solver context None
```

Then, we parse the input file, and apply the above encoding and translations, receiving as output a list of Z3 expressions, which is convenient since the Z3 Solver accepts lists of Z3 expressions. 

Now, to run the Z3 solver, we call
```
let () =
    match Z3.Solver.check solver [] with
    | UNSATISFIABLE -> Printf.printf "unsat\n"
    | UNKNOWN -> Printf.printf "unknown"
    | SATISFIABLE ->
        match Z3.Solver.get_model solver with
        | None -> ()
        | Some model ->
            Printf.printf "%s\n"
                (Z3.Model.to_string model)
```

The solver, with all the Z3 expressions inputted, then checks for whether the corresponding logical formula is `UNSATISFIABLE`, `UNKNOWN`, or `SATISFIABLE`. If it is `SATISFIABLE`, it returns the model of the logical formula we previously input. Otherwise, we print an outcome message. 
