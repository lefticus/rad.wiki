# Instructions

All instructions are 64bit with optional 1,2,3 64bit operands

## General Format

| OpCode Family | Indexing Mode | OpCode Number | Instruction Format | Payload |
|---------------|---------------|---------------|--------------------|---------|
| 0-4           | 5-7           | 8-15          | 16-18              | 19-63   |

Indexing Modes

 * `000` No change in interpretation
 * `001` (Address + Next Operand)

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
| `002`              | 0-14 Operand 1 (8bit data), 15-29 Operand 2 (8bit data), 30-44 Operand 3 (8bit data) |

# Extended Operands

Any operand type that begins with a `1` (that is, "immediate" and "address" types) extends the instruction length by one 64bit word.

