# Instruction set

## Design principles

* instructions work with registers **only** - no memory addresses, no constants
* load and store operations are performed by dedicated instructions
* all memory-register transfers work with unsigned 16-bit integers (`uint16`) unless instruction supports unsigned 8-bit (`uint8`) operand too - modificator `b` is used.
* all memory-register transfers work with addresses that are aligned to the size of their operands - 2 bytes for `uint16`, 1 byte (so no alignment at all) for `uint8`
* in most cases, destination operand is the first one. Exceptions are instructions that work with IO ports.

## List of available instruction

* `rN` refers to generaly any register, from `r0` up to `r10` - `r11` and above are refered to by their common names (e.g. `SP`) even if instruction supports manipulation with such register using its `rN` name.
* `rA`, `rB` refer to the first and the second instruction operand respectively and stand for any register.

### NOP

`nop`

Do exactly nothing. Consume one cycle, all flags, registers (with exception if `IP`) and memory are left unmodified.

### INT

`int rN`

Invoke software interrupt routine whose number is stored in register `rN`. Save all registers (except `r0`) on stack, enable privileged mode and set `IP`, `CS` and `DS` to point to the address that's stored in the interrupt table on offset corresponding to the interrupt number to allow execution of routine.

### RETINT

`retint`

Return from interrupt routine. CPU state is restored from stack, and if routine wishes to return output, it is stored in `r0`.

### CLI

`cli`

Disable delivery of maskable hardware interrupts to the current CPU.

### STI

`sti`

Enable delivery of maskable hardware interrupts to the current CPU.

### HLT

`hlt rN`

Halt CPU. Its running state is terminated and no additional instructions are executed. Content of `rN` is returned to the host system as a status message of finished program.

### PUSH

`push rN`

Decrement `SP` and store content of `rN` on top of the stack.

### POP

`pop rN`

Load value from top of the stack into `rN` and increment `SP`.

### LOAD

`load rA, rB`, `load rA, rB b` for `uint8` access

Load value from memory from address, stored in register `rB`, and store it in `rA`.

### LOADA

`loada rA, N`, `loada rA, N b` for `uint8` operand

Load constant into `rA`.

### STORE

`store rA, rB`, `store rA, rB b` for `uint8` access

Store value from `rB` into memory on address, stored in `rA`.

### INC

`inc rA`

Incement content of `rA` by one.

### DEC

`dec rA`

Decrement content of `rA` by one.

### ADD

`add rA, rB`

Add `rB` to `rA`.

### SUB

`sub rA, rB`

Subtract `rB` from `rA`.

### MUL

`mul rA, rB`

Multiply `rA` by `rB`.

### DIV

`div rA, rB`

Divide `rA` by `rB`.

### JMP

`jmp rN`

Perform jump to address, stored in `rN`.

### JE

`je rN`

Perform jump to address, stored in `rN`, if `e` flag is set.

### JNE

`jne rN`

Perform jump to address, stored in `rN`, if `n` flag is not set.

### CALL

`call rN`

Call subroutine. Save `IP` on stack and perform jump to the address that's stored in `rN`.

### RET

`ret`

Return from subroutine. Restore `IP` from stack, and if routine wishes to return output, it is stored in `r0`.

### IN

`in rA, rB`, `in rA, rB b` for `uint8` access

Read from IO port `rA` and store data in `rB`.

### OUT

`out rA, rB`, `out rA, rB b` for `uint8` access

Write `rB` to IO port `rA`.

### RST

`rst`

Reset CPU's state.

### IDLE

`idle`

Put CPU into idle state. Don't execute next instruction until hardware interrupt is delivered.

### CPUID

`cpuid rA`

Request CPU and Core identification, it will be stored in `rA`.

### JZ

`jz rN`

Perform jump to address, stored in `rN`, if `z` flag is set.

### JNS

`js rN`

Perform jump to address, stored in `rN`, if `s` flag is not set.

### JNZ

`jnz rN`

Perform jump to address, stored in `rN`, if `z` flag is not set.

### JS

`js rN`

Perform jump to address, stored in `rN`, if `s` flag is set.

### AND

`and rA, rB`

Perform bitwise AND operation of pair of bits from `rA` and `rB` and store result in `rA`.

### OR

`or rA, rB`

Perform bitwise OR operation of pair of bits from `rA` and `rB` and store result in `rA`.

### XOR

`xor rA, rB`

Perform bitwise XOR operation of pair of bits from `rA` and `rB` and store result in `rA`.

### NOT

`not rA`

Invert value of each bit in `rA`.

# CMP

`cmp rA, rB`

Compare content of `rA` and `rB` and modify arithmetic flags accordingly.

## Instruction flags

Instruction | Privileged? | Modified flags   | Modified registers
------------|-------------|------------------|-------------------
`ADD`       |             | `z`              | `rA`
`AND`       |             | `z`              | `rA`
`CALL`      |             |                  | `IP`, `r0` if there's return value
`CLI`       | yes         | `hwint = 0`      |
`CPUID`     | yes         |                  | `rA`
`CMP`       |             | `e`, `z`, `s`    |
`DEC`       |             | `z`              |
`DIV`       |             | `z`              | `rA`
`HLT`       | yes         |                  |
`IDLE`      |             |                  |
`IN`        | yes         |                  | `rB`
`INC`       |             | `z`              | `rA`
`INT`       |             | `privileged = 1` | `IP`, `CS`, `DS`, `SP`, `r0` if there's return value
`JE`        |             | `e = 0`          | `IP`
`JMP`       |             |                  | `IP`
`JS`        |             | `s = 0`          | `IP`
`JZ`        |             | `z = 0`          | `IP`
`JNE`       |             | `e = 0`          | `IP`
`JNS`       |             | `s = 0`          | `IP`
`JNZ`       |             | `z = 0`          | `IP`
`LOAD`      |             | `z`              | `rA`
`LOADA`     |             | `z`              | `rA`
`MUL`       |             | `z`              | `rA`
`NOP`       |             |                  |
`NOT`       |             | `z`              | `rA`
`OR`        |             | `z`              | `rA`
`OUT`       | yes         |                  | `rB`
`POP`       |             |                  | `rA`
`PUSH`      |             |                  | `rA`
`RET`       |             |                  | `IP`
`RETINT`    | yes         | `privileged = 0` | all restored from stack
`RST`       | yes         | `privileged = 0`, `hwint` = 1, `[eq|z|o|s] = 0` | all set to zero
`STI`       | yes         | `hwint = 1`      |
`STORE`     |             |                  |
`SUB`       |             | `z`              | `rA`
`XOR`       |             | `z`              | `rA`