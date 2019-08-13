# Implementation of Z3-Scilla parser

### Syntactic Encoding

Scilla code is encoded to Z3 statements via use of an intermediary encoding. Firstly, we encode
```
type z3Literal =
  | String of string
  | Int of int_lit 
  | Uint of uint_lit
  | Bool of bool

type z3Map =
  | KV of (z3Literal * z3Literal) list
  | TypesKV of typ * typ
 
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