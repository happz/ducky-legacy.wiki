# Instruction set

## Design principles

* load and store operations are performed by dedicated instructions
* all memory-register transfers work with 16-bit operands, 8-bit operands are handled by special instructions when necessary
* all memory-register transfers work with addresses that are aligned to the size of their operands - 2 bytes for 16-bit operands, 1 byte (so no alignment at all) for 8-bit operands
* in most cases, destination operand is the first one. Exceptions are instructions that work with IO ports.
* when content of a register is changed by instruction, several flags can be modified subsequently. E.g. when new value of register is zero, `z` flag is set.


## List of available instruction

#### Notes on documentation

* `rN` refers to generaly any register, from `r0` up to `r12` - special registers are refered to by their common names (e.g. `SP`).
* `rA`, `rB` refer to the first and the second instruction operand respectively and stand for any register.
* `<value>` means immediate, absolute value. This covers both integers, specified as base 10 or base 16 integers, both positive and negative, and labels and addresses, specified as `&label`
* when instruction accepts more than one operand type, it is documented using `|` character, e.g. `(rA|<value>)` means either register or immediate value


### Arithmetic

All arithmetic instructions take at least one operand, register. In case of binary operations, the second operand can be a register or an immediate value. The result is always stored in the first operand.

`add rA, (rB|<value>)`

`dec rA`

`inc rA`

`mul rA, (rB|<value>)`

`sub rA, (rB|<value>)`

### Bitwise operations

All bitwise operations - with exception of `not` - take two operands: register and either register or immediate value. The result if always stored in the first operand.

`and rA, (rB|<value>)`

`not rA`

`or rA, (rB|<value>)`

`shiftl rA, (rB|<value>)`

`shiftr rA, (rB|<value>)`

`xor rA, (rB|<values>)`

### Branching instructions

#### Unconditional branching

`j <`, 

#### Conditional branching

All conditional branching instructions comes in form `<inst> rA` or `<inst> <address>`. Depending on relevant flags, jump is performed to specified address.

Instruction | Relevant flags
------------|---------------
`be`        | `e = 1`
`bne`       | `e = 0`
`bs`        | `s = 1`
`bns`       | `s = 0`
`bz`        | `z = 1`
`bnz`       | `z = 0`
`bg`        | `e = 0` and `s = 0`
`bge`       | `e = 1` or `s = 0`
`bl`        | `e = 0` and `s = 1`
`ble`       | `e = 1` or `s = 1`

#### Comparing

Only one instruction is available for comparing of values, `cmp`. Compares its operands and sets corresponding flags.

`cmp rA, (rB|<value>)`

### Port IO

All IO instructions take two operands: port number, specified by register or immediate value, and register.

`in (rA|<port>), rB` - read 16-bit value from port and store it in `rB`

`inb (rA|<port>), rB` - read 8-bit value from port and store it in `rB`

`out (rA|<port>), rB` - write value from `rB` to port

`outb (rA|<port>), rB` - write lower byte of `rB` to port

### Interrupts

#### Delivery

If flag `hwint` is unset, no hardware IRQ can be accepted by CPU and stays queued. All queued IRQs will be delivered as soon as flag is set.

`cli` - clear `hwint` flag

`sti` - set `hwint` flag

In need of waiting for external events it is possible to suspend CPU until the next IRQ is delivered.

`idle` - wait until next IRQ

#### Invocation

Only software interrupt routines can be invoked by means of special instruction. When invoked several events take place:
  * new stack page is allocated for interrupt routine ("interrupt stack")
  * all registers - except of `r0` - are stored on interrupt stack
  * privileged mode is enabled
  * `ip`, `cs` and `ds` are set to values stored in interrupt vector table

When routine ends (via `retint`) all these steps are undone, content of saved registers is restored, and possible return value can be found in `r0`.

`int (rA|<index>)`

`retint` - return from interrupt routine

### Routines

When routine is called, new stack frame is created. This step is undone when routines returns.

`call (rA|<address>)`

`ret`

### Stack

`pop rA`

`push (rA|<value>)`

### Miscellaneous

`nop` - do absolutely nothing

`hlt (rA|<value>)` - Halt CPU and set its exit code to specified value.

`rst` - reset CPU state. All flags cleared, `privileged = 1`, all registers set to `0`

-----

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

### stb

`stb rA, rB`, `stb rA[<offset>], rB`

Store lower 8 bits from `rB` in memory at address, stored in `rA`. If `offset` is specified, address is modified with this offset before accessing memory.

`stb r0, r1`, `stb fp[8], r0`, `stb sp[-0x8], r0`

### stw

`stw rA, rB`, `stw rA[<offset>], rB`

Store 16-bit value from `rB` in memory at address, stored in `rA`. If `offset` is specified, address is modified with this offset before accessing memory.

`stw r0, r1`, `stw fp[8], r0`, `stw sp[-0x8], r0`

### swp

`swp rA, rB`

Swap values of two registers.

`swp r0, r1`