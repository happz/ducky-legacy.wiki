# Instruction set

## Design principles

* load and store operations are performed by dedicated instructions
* all memory-register transfers work with 16-bit (`uint16` - "word") or with 8-bit (`uint8` - "byte") operands
* all memory-register transfers work with addresses that are aligned to the size of their operands - 2 bytes for `uint16`, 1 byte (so no alignment at all) for `uint8`
* in most cases, destination operand is the first one. Exceptions are instructions that work with IO ports.

## List of available instruction

* `rN` refers to generaly any register, from `r0` up to `r12` - special registers are refered to by their common names (e.g. `SP`).
* `rA`, `rB` refer to the first and the second instruction operand respectively and stand for any register.
* `<value>` means immediate, absolute value. This covers both integers, specified as base 10 or base 16 integers, both positive and negative, and labels and addresses, specified as `&label`

**Text below is outdated! I'l fix it as soon as possible, to match current state of instruction set after the massive overhaul by https://github.com/happz/ducky/commit/2c7e906dcffbd67c980a9030dc65d78bf898e10c**

**Working on it right now**

### call

`call rN`, `call <address>`

Call subroutine. Create new stack frame and perform jump to the specified address.

### cli

`cli`

Disable delivery of maskable hardware interrupts to the current CPU.

### hlt

`hlt rN`, `hlt <exit code>`

Halt CPU. Its running state is terminated and no additional instructions are executed. Content of `rN` or specified `exit code` is returned to the machines as a exit code of finished program.

### idle

`idle`

Put CPU into idle state. Don't execute next instruction until hardware interrupt is delivered.

### int

`int rN`, `int <routine>`

Invoke software interrupt routine whose number is stored in register `rN`, or passed as immediate value. Allocate new stack page, save all registers (except `r0`) on stack, enable privileged mode and set `ip`, `cs` and `ds` to point to the address that's stored in the interrupt table on offset corresponding to the interrupt number to allow execution of routine.

### lb

`lb rA, rB`, `lb rA, rB[<offset>]`

Load 8-bit value from memory from address, stored in `rB`, and store it in `rA`. If `offset` is specified, address is modified with this offset before accessing memory.

`lb r0, r1`, `lb r0, fp[8]`, `lb r0, sp[-0x8]`

### li

`li rA, <constant>`

Load constant into `rA`.

### lw

`lw rA, rB`, `lw rA, rB[<offset>]`

Load 16-bit value from memory from address, stored in `rB`, and store it in `rA`. If `offset` is specified, address is modified with this offset before accessing memory.

`lw r0, r1`, `lw r0, fp[8]`, `lw r0, sp[-0x8]`

### mov

`mov rA, rB`

Move content of `rB` into `rA`. `rB` remains untouched.

`mov r0, r1`

### nop

`nop`

Do exactly nothing. Consume one cycle, all flags, registers (with exception if `IP`) and memory are left unmodified.

### ret

`ret`

Return from subroutine. Stack frame is destroyed, no other registers are modified - routines may use any of them to pass return values.

### retint

`retint`

Return from interrupt routine. CPU state is restored from stack, stack page is deallocated, and if routine wishes to return output, it is stored in `r0`.

### rst

`rst`

Reset CPU's state.

### stb

`stb rA, rB`, `stb rA[<offset>], rB`

Store lower 8 bits from `rB` in memory at address, stored in `rA`. If `offset` is specified, address is modified with this offset before accessing memory.

`stb r0, r1`, `stb fp[8], r0`, `stb sp[-0x8], r0`

### sti

`sti`

Enable delivery of maskable hardware interrupts to the current CPU.
### stw

`stw rA, rB`, `stw rA[<offset>], rB`

Store 16-bit value from `rB` in memory at address, stored in `rA`. If `offset` is specified, address is modified with this offset before accessing memory.

`stw r0, r1`, `stw fp[8], r0`, `stw sp[-0x8], r0`

### swp

`swp rA, rB`

Swap values of two registers.

`swp r0, r1`

## Instruction flags

Instruction | Privileged? | Modified flags   | Modified registers
------------|-------------|------------------|-------------------
`call`      |             |                  | `ip`, `sp`, `fp`
`cli`       | yes         | `hwint = 0`      |
`hlt`       | yes         |                  |
`idle`      |             |                  |
`int`       |             | `privileged = 1` | `ip`, `cs`, `ds`, `sp`, `fp`, `r0` if there's return value
`lb`        |             | `z`              | `rA`
`li`        |             | `z`              | `rA`
`lw`        |             | `z`              | `rA`
`mov`       |             |                  | `rA`
`nop`       |             |                  |
`ret`       |             |                  | `ip`, `sp`, `fp`, registers with return values
`retint`    | yes         | `privileged = 0` | all restored to state saved by the last `int`
`rst`       | yes         | `privileged = 0`, `hwint` = 1, `[e|z|o|s] = 0` | all set to zero
`stb`       |             |                  |
`sti`       | yes         | `hwint = 1`      |
`stw`       |             |                  |
`swp`       |             |                  | `rA`, `rB`

-----



### ADD

`add rA, rB`

Add `rB` to `rA`.

### AND

`and rA, rB`

Perform bitwise AND operation of pair of bits from `rA` and `rB` and store result in `rA`.

### CMP

`cmp rA, rB`

Compare content of `rA` and `rB` and modify arithmetic flags accordingly.

### CPUID

`cpuid rA`

Request CPU and Core identification, it will be stored in `rA`.

### DEC

`dec rA`

Decrement content of `rA` by one.

### DIV

`div rA, rB`

Divide `rA` by `rB`.

### IN

`in rA, rB`, `in rA, rB b` for `uint8` access

Read from IO port `rA` and store data in `rB`.

### INC

`inc rA`

Incement content of `rA` by one.

### JE

`je rN`

Perform jump to address, stored in `rN`, if `e` flag is set.

### JMP

`jmp rN`

Perform jump to address, stored in `rN`.

### JNE

`jne rN`

Perform jump to address, stored in `rN`, if `n` flag is not set.

### JNS

`js rN`

Perform jump to address, stored in `rN`, if `s` flag is not set.

### JNZ

`jnz rN`

Perform jump to address, stored in `rN`, if `z` flag is not set.

### JS

`js rN`

Perform jump to address, stored in `rN`, if `s` flag is set.

### JZ

`jz rN`

Perform jump to address, stored in `rN`, if `z` flag is set.

### MUL

`mul rA, rB`

Multiply `rA` by `rB`.

### NOT

`not rA`

Invert value of each bit in `rA`.

### OR

`or rA, rB`

Perform bitwise OR operation of pair of bits from `rA` and `rB` and store result in `rA`.

### OUT

`out rA, rB`, `out rA, rB b` for `uint8` access

Write `rB` to IO port `rA`.

### POP

`pop rN`

Load value from top of the stack into `rN` and increment `SP`.

### PUSH

`push rN`

Decrement `SP` and store content of `rN` on top of the stack.

### SUB

`sub rA, rB`

Subtract `rB` from `rA`.

### XOR

`xor rA, rB`

Perform bitwise XOR operation of pair of bits from `rA` and `rB` and store result in `rA`.

`ADD`       |             | `z`              | `rA`
`AND`       |             | `z`              | `rA`
`CPUID`     | yes         |                  | `rA`
`CMP`       |             | `e`, `z`, `s`    |
`DEC`       |             | `z`              |
`DIV`       |             | `z`              | `rA`
`IN`        | yes         |                  | `rB`
`INC`       |             | `z`              | `rA`
`JE`        |             | `e = 0`          | `IP`
`JMP`       |             |                  | `IP`
`JS`        |             | `s = 0`          | `IP`
`JZ`        |             | `z = 0`          | `IP`
`JNE`       |             | `e = 0`          | `IP`
`JNS`       |             | `s = 0`          | `IP`
`JNZ`       |             | `z = 0`          | `IP`
`MUL`       |             | `z`              | `rA`
`NOT`       |             | `z`              | `rA`
`OR`        |             | `z`              | `rA`
`OUT`       | yes         |                  | `rB`
`POP`       |             |                  | `rA`
`PUSH`      |             |                  | `rA`
`RET`       |             |                  | `IP`
`STI`       | yes         | `hwint = 1`      |
`SUB`       |             | `z`              | `rA`
`XOR`       |             | `z`              | `rA`