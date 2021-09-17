# Opcodes
Information about the mnemonic of the opcodes and what they do. Each instruction is stored in 32 bits, 8 bits for the opcode and 12 bits for the two inputs.  

## Single Literal ALU operations
| Operands | Description | Literal 1 | Literal 2 | 8-bit Opcode |
| :------ | :------ | :------ | :------ | :------ |
| ADDWF,w | Adds W and F. Store the result in W. | F address | - |00000001|
| ADDWF,f | Adds W and F. Store the result in F. | F address | - |10000001|
| ADDWL | Adds W and L. Store the result in W.|Data| - |00010001|
| SUBWF,w | Adds W and negative F. Store the result in W.|F address| - |00000010|
| SUBWF,f | Adds W and negative F. Store the result in F.|F address| - |10000010|
| SUBWL | Adds W and negative L. Store the result in W.|Data| - |00010010|
| MULWF,w|Multiply W and F. Store the result in W.|F address| - |00000011|
| MULWF,f|Multiply W and F. Store the result in F.|F address| - |10000011|
| MULWL|Multiply W and L. Store the result in W.|Data| - |00010011|
| DIVWF,w|Divide W by F. Store result in W.|F address| - |00000101|
| DIVWF,f|Divide W by F. Store result in F.|F address| - |10000101|
| DIVWL|Divide W by L. Store result in W.|Data| - |00010101|

## Memory operations
| Operands| Description| Literal 1 | Literal 2 | 8-bit Opcode|
| :------ | :------ | :------ | :------ | :------ |
|MOVLW | Move literal to W. | Literal | - |00011110|
|MOVWF | Move W to F. | F address | - |00011111|
|MOVFW | Move F to W. | F address | - |00100000|
|MOVLF | Move literal to F. | Data | F address |00100010|
|GOTO | Goto literal. | Data | - |00100001|

## Input/ouput operations
| Operands| Description | Literal 1 | Literal 2 | 8-bit Opcode |
| :------ | :------ | :------ | :------ | ------ |
| RIN,1 | Read input 1 to F. | F address | - |00001010|
| RIN,2 | Read input 2 to F. | F address | - |10001010|
| WOUTL,1 | Write literal to output 1. | Data | - |00001011|
| WOUTL,2 | Write literal to output 2. | Data | - |10001011|
| WOUTF,1 | Write F to output 1. | F address | - | 00001100|
| WOUTF,2 | Write F to output 2. | F address | - | 10001100|
