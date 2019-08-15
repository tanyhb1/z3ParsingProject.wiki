* Parsing of contracts broke during decoupling. Will fix bug ASAP.
* Scope deliberately left out `BNum` `ByStr20` `ByStr32` since irrelevant to `.scilexp`
* Hacked `ScillaLexer` to allow `assert` statements to be entered in contract/.scilexp code itself should instead be a standalone lexer for better separation of concerns and ease of decoupling.