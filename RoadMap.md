# Phase 1: Minimal Viable Product
+ [x] Write a Lexer
+ [x] Write A Grammer
+ [x] Determine which parser i would like to do
+ [x] Write an analysis pass
  + [x] determine function variables and closures
  + [x] determine function flags
+ [ ] Write a module linking pass
  + [x] determine what needs to be linked
  + [x] determine how linker will inject code
  + [ ] determine how to deal with modules that require other modules
  + [ ] write main linker
  + [ ] ensure no cyclic dependency
+ [ ] change the grammar for imports to support names imports
+ [ ] perform macro running phase
+ [ ] Write a type checking pass
+ [ ] Write a validity check pass
+ [ ] write an optimization pass
  + [x] Remove Comments from parsetree
  + [ ] Remove Compiler Flags From parsetree
  + [ ] perform constant propagation
  + [ ] perform dead code removal
+ [ ] Replace commander in cli with a custom solution
+ [ ] Unit Tests
  + [x] write a basic unit testing library
  + [x] write unit tests for lexer output
  + [ ] write unit tests for parser output
  + [ ] write unit tests for module linking output
  + [ ] write unit tests for type checker output
  + [ ] write unit tests for all intermediate phases
  + [ ] write unit tests for compiler output
+ [ ] perform a phase for gc instruction insertion
+ [ ] write a compiler phase
+ [ ] Add in functions that correspond to wasm instructions
+ [ ] write a parser
# Phase 2: Making the Language Easy to use
***

+ [ ] Write A runtime in Brisk
  + [ ] Write memory management
  + [ ] write garbage collection
+ [ ] Write A standard library
  + [ ] wagi calls
  + [ ] io
  + [ ] Print funcion
  + [ ] Control flow
    + [ ] if macro
    + [ ] for macro
    + [ ] while macro
  + [ ] Math
    + [ ] Addition
    + [ ] Subtraction
    + [ ] Division
    + [ ] Multiplication
# Phase 3: We Have Been Succesful
***

+ [ ] Write A Lexer in Brisk
+ [ ] Write A Parser in Brisk
+ [ ] Port the rest of Brisk from ts to js
  + [ ] write all other passes, basically just changing syntax and optimizing
  + [ ] write a new compiler that does not depend on binaryen: probably the hardest part to do well.