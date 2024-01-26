# Opcodes
Information about the mnemonic of the opcodes and what they do. Each instruction is stored in 32 bits, 8 bits for the opcode and 24 bits for the literal.

## Instruction format
|  | 24-bit Literal| 8-bit Opcode |
| :------: | :------: | :------: |
| Bits: | 32-8| 8-0 |

_Note: the 24-bit literal is 2's complement_

## ALU operations
| Mnemonic, Operands| Description| Literal| 8-bit Opcode|
| :------ | :------ | :------ | :------ |
|ADDWF,w|Adds W and F. Store result in W.|F address|00000001|
|ADDWF,f|Adds W and F. Store result in F.|F address|10000001|
|ADDWL|Adds W and L. Store result in W.|Data|00010001|
|SUBWF,w|Adds W and negative F. Store result in W.|F address|00000010|
|SUBWF,f|Adds W and negative F. Store result in F.|F address|10000010|
|SUBWL|Adds W and negative L. Store result in W.|Data|00010010|
|MULWF,w|Multiply W and F. Store result  in W.|F address|00000011|
|MULWF,f|Multiply W and F. Store result  in F.|F address|10000011|
|MULWL|Multiply W and L. Store result in W.|Data|00010011|
|DIVWF,w|Divide W by F. Store result in W.|F address|00000101|
|DIVWF,f|Divide W by F. Store result in F.|F address|10000101|
|DIVWL|Divide W by L. Store result in W.|Data|00010101|
|MODWF,w|Mod W by F. Store result in W.|F address|00000110|
|MODWF,f|Mod W by F. Store result in F.|F address|10000110|
|MODWL|Mod W by L. Store result in W.|Data|00010110|
|ROLF,f|Rotate F bitwise left by one.|F address|00011010|
|RORF,f|Rotate F bitwise right by one.|F address|00011011|
|ROLW|Rotate W bitwise left by L.|Rotate amount|00101000|
|RORW|Rotate W bitwise right by L.|Rotate amount|00101001|
|INCRF|Increment by one.|F address|00011100|
|DECRF|Decrement by one.|F address|00011101|
|ANDWF,w|AND W and F. Store result in W.|F address|00000111|
|ANDWF,f|AND W and F. Store result in F.|F address|10000111|
|ANDWL|AND W and L. Store result in W.|Data|00010111|
|ORWF,w|OR W and F. Store result in W.|F address|00001000|
|ORWF,f|OR W and F. Store result in F.|F address|10001000|
|ORWL|OR W and L. Store result in W.|Data|00011000|

## Memory operations
| Mnemonic, Operands| Description| Literal| 8-bit Opcode|
| :------ | :------ | :------ | :------ |
|VAR|Writes literal to the variable offset.|Literal|00001110|
|MOVLW|Move literal to W.|Literal|00011110|
|MOVWF|Move W to F.|F address|00011111|
|MOVFW|Move F to W.|F address|00100000|
|MOVLF|Move literal to F. W is F address.|Data|00100010|

## Branching operations
| Mnemonic, Operands| Description| Literal| 8-bit Opcode|
| :------ | :------ | :------ | :------ |
|GOTO|Goto literal.|Data|00100001|
|GRTWF | Skip _bbbb+1_ lines if not (W > F) | F address | 1111bbbb|
|GRTWL | Skip _bbbb+1_ lines if not (W > L) | Data | 1110bbbb|
|LESSWF | Skip _bbbb+1_ lines if not (W < F) | F address | 1101bbbb|
|LESSWL | skip _bbbb+1_ lines if not (W < L) | Data | 1100bbbb|
|EQWF | Skip _bbbb+1_ lines if not (W == F) | F address | 0011bbbb|
|EQWL | Skip _bbbb+1_ lines if not (W == L) | Data | 0100bbbb|
|CALL| Function call. | PC | 00100011 |
|RET| Return from function. | - | 00100100 |
|RETLW| Return from function and move L to W. | Data | 00100101 |
|RETFW| Return from function and move F to W. | F address | 00100111 |

## Input/ouput operations
| Mnemonic, Operands| Description| Literal| 8-bit Opcode|
| :------ | :------ | :------ | :------ |
|RINF,1|Read input 1 to F.|F address|00001010|
|RINF,2|Read input 2 to F.|F address|10001010|
|RINW,1|Read input 1 to W.|-|00001111|
|RINW,2|Read input 2 to W.|-|10001111|
|WOUTL,1|Write literal to output 1.|Data|00001011|
|WOUTL,2|Write literal to output 2.|Data|10001011|
|WOUTF,1|Write F to output 1.|F address|00001100|
|WOUTF,2|Write F to output 2.|F address|10001100|
|WOUTW,1|Write W to output 1.|-|00010000|
|WOUTW,2|Write W to output 2.|-|10010000|

## Other
| Mnemonic| Description| Literal| 8-bit Opcode|
| :------ | :------ | :------ | :------ |
|NOP| No operation.|-|00000100|
|HALT|Stops the clock.|-|00000000|
|PULSE|Pulses the clock output.|-|00001101|

## Integrated graphics
All draw instructions write to buffer1 and the pixels shown on the screen are stored in buffer2. All draw instructions data are encoded as 6 bit numbers.
| Mnemonic| Description| Literal| 8-bit Opcode|
| :------ | :------ | :------ | :------ |
|IGRENDER| Write buffer1 data to buffer2. |-|01010000|
|IGCLEAR| Clears buffer1. |-|01010011|
|IGDRAWPL| Draw pixel from literal. | Data |01010001|
|IGDRAWPF| Draw pixel from memory.| F Address |01010010|
|IGDRAWVL| Draw vertical line from literal.| Data |01010100|
|IGDRAWVF| Draw vertical line from memory.| F Address |01010101|
|IGDRAWHL| Draw horizontal line from literal.| Data |01010110|
|IGDRAWHF| Draw horizontal line from memory.| F Address |01010111|
|IGDRAWRL| Draw rectangle from literal.| Data |01011000|
|IGDRAWRF| Draw rectangle from memory.| F Address |01011001|