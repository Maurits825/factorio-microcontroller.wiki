## Opcodes
The list for the mnemonic of the opcodes can be found [here](opcodes).

## Literal values
Literal value can be written as:
- binary: `0b0001`
- hex: `0xABCD`
- decimal: `5`

For example:
```
MOVLW 0b000000000000000000001111
MOVLW 0xF
MOVLW 0d15
```

## Variables
Variables can be declared with `VAR (name)`.  
Variables can then be used for most operations, for example:
```
MOVWF var
```
This will store the contents of the W register in the `var` variable.  
Variables are scoped within functions or the main program.

## Goto Labels
Goto labels are declared with `LABEL (label)`.  
For example:
```
LABEL loop
ADDWF,w 0b000000000000000000000001
GOTO loop
```
Goto labels are scoped within functions or the main program.

## Comments
Any text after `//` is treated as comments.

## Conditionals
The syntax for conditionals is `(opcode),s (literal)` where `s + 1` is the number of lines to skip (0-15)  
For example:
```
EQWF,0 0b000000000000000000000001
```

## Functions
Functions can be declared with `FN (name)`. A function can be called with `CALL (name)`. A function must end with the `END` keyword.
For example:
```
CALL foo
 
FN foo
NOP
RET
END
```