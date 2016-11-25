# Instructions

All instructions are 64bit with optional 1,2,3 64bit operands

## General Format

| OpCode Family | Indexing Mode | OpCode Number | Instruction Format | Payload |
|---------------|---------------|---------------|--------------------|---------|
| 0-4           | 5-7           | 8-15          | 16-18              | 19-63   |


## Operand Format (8 or more bits)

| Type | Indirect | Sign Extend | 2^n Data Size | Data |
|------|----------|-------------|---------------|------|
| 0-1  | 2        | 3           | 4-6           | 7-   |


Operand Types

 * `00` embedded data - data payload is the data
 * `01` register - data payload is a reference to a register
 * `10` immediate - data payload is in extended operand, and is the data
 * `11` address - data payload is in extended operand, and is a pointer to the data


## Instruction Format Codes

| Instruction Format | Payload                                                                              |
|--------------------|--------------------------------------------------------------------------------------|
| `000`              | 0-44 Operand 1 (37bit data)                                                          |
| `001`              | 0-22 Operand 1 (16bit data), 23-44 Operand 2 (15 bit data)                           |
| `010`              | 0-14 Operand 1 (8bit data), 15-29 Operand 2 (8bit data), 30-44 Operand 3 (8bit data) |

# Extended Operands

Any operand type that begins with a `1` (that is, "immediate" and "address" types) extends the instruction length by one 64bit word.


# Registers



# OpCodes

## 0 Operators

Opcodes with 0 operators

| OpCode Mnemonic | OpCode Family | Indexing Mode | OpCode   | Use                                    |
|-----------------|---------------|---------------|----------|----------------------------------------|
| NOP             | `00000`       | XXX           | 00000000 | NOP                                    |
| PUSHS           | `00000`       | XXX           | 00000001 | PUSHS                                  |
| POPS            | `00000`       | XXX           | 00000010 | POPS                                   |
| PUSHA           | `00000`       | XXX           | 00000011 | PUSHA                                  |
| POPA            | `00000`       | XXX           | 00000100 | POPA                                   |
| SETCF           | `00000`       | XXX           | 00000101 | SETCF                                  |      
| CLRCF           | `00000`       | XXX           | 00000110 | CLRCF                                  |      
| SETZF           | `00000`       | XXX           | 00000111 | SETZF                                  |      
| CLRZF           | `00000`       | XXX           | 00001000 | CLRZF                                  |      
| SETOF           | `00000`       | XXX           | 00001001 | SETOF                                  |      
| CLROF           | `00000`       | XXX           | 00001010 | CLROF                                  |      



## Binary, Ternary Opcodes

Opcodes in the form of = `A = A OP B < OP C >`

Indexing Modes

 * `000` N-way operation A = O1, B = O2, <C = O3>
 * `001` A = O1 + O2, B = O3
 * `010` A = O1, B = O2 + O3

| OpCode Mnemonic | OpCode Family | Indexing Mode | OpCode   | Use              |  Description           |
|-----------------|---------------|---------------|----------|------------------|------------------------|
| XOR             | `00001`       | XXX           | 00000000 | `XOR A, B <, C>` | A = A XOR B < XOR C >  |
| AND             | `00001`       | XXX           | 00000001 | `AND A, B <, C>` | A = A AND B < AND C >  |
| OR              | `00001`       | XXX           | 00000010 | `OR  A, B <, C>` | A = A OR  B < OR  C >  |

## Binary Opcodes

Opcodes in the form of = `A = A OP B`

3 Opcodes are invalid

Indexing Modes

 * `000` N-way operation A = O1, B = O2
 * `001` A = O1 + O2, B = O3
 * `010` A = O1, B = O2 + O3

| OpCode Mnemonic | OpCode Family | Indexing Mode | OpCode   | Use          | Description     |
|-----------------|---------------|---------------|----------|--------------|-----------------|
| ADD             | `00010`       | XXX           | 00000000 | `ADD A, B`   | A = A + B       |
| ADC             | `00010`       | XXX           | 00000001 | `ADC A, B`   | A = A + B + CF  |
| SUB             | `00010`       | XXX           | 00000010 | `SUB A, B`   | A = A - B       |
| SBB             | `00010`       | XXX           | 00000010 | `SBB A, B`   | A = A - B - CF  |


  
INC
DEC
CMP
TEST
MUL
JMP
BRA
BEQ
BNE
SHL
SHR
ROR
ROL
CALL
