## Opcodes
The list for the mnemonic of the opcodes can be found [here](opcodes).

## Literal values
The syntax for literal values is `(opcode) 0b(literal)`  
For example:
```
ADDWF,w 0b000000000000000000000001
```

## Variables
Variables can be declared with `VAR (name)`.  
Variables can then be used for most operations, for example:
```
MOVWF var
```
Will store the contents of the W register in the `var` variable.  
Variables are scoped within functions or the main program.

## Goto Labels
Goto labels are declared with a new line `(label)`  
For example:
```
loop
ADDWF,w 0b000000000000000000000001
GOTO loop
```

## Comments
Lines starting with `#` are treated as comments

## Conditionals
The syntax for conditionals is `(opcode),s 0b(literal)` where _s_ is the number of lines to skip (0-15)  
For example:
```
EQWF,0 0b000000000000000000000001
```

## Functions
Functions can be declared with `FN (name)`. A function can be called with `CALL (name)`.