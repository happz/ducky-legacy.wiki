# Ducky architecture overview

## Memory model

* the full addressable memory is 16MB
* each program has its own code and data segment
  * they are isolated from each other - CS/DS registers are protected in user mode
  * each segment can be addressed by unsigned 16-bit address, therefore 256 different segments available
* memory is organized into pages of 256 bytes
* each page can be restricted for read, write and execute operations

### Memory layout

### Stack

* standard LIFO data structure
* placed in data segment
* grows from higher addresses to lower
* 1 page is allocated for stack right now but this will be tweakable
* when push'ing value to stack, `sp` is decreased by 2 and then value is stored on this address

## Registers

* 13 16-bit general purpose registers, named `r0` to `r12`
* 6 other registers with special purpose
  * `CS` - segment 16-bit register, contains index of current code segment
  * `DS` - segment 16-bit register, contains index of current data segment
  * `Flags` - 16-bit flag register
  * `SP` - 16-bit stack pointer, contains address of the last push'ed value on stack
  * `FP` - 16-bit frame pointer, contains content of `SP` in time of the last `call` or `int` instruction
  * `IP` - 16-bit instruction pointer, contains address of **next** instruction to be executed
  * special registers are protected and cannot be modified by standard means (`push flags; <modify flags>; pop flags`) when CPU is in user mode

### Segment registers

* program is loaded into its own code segment, and owns its own data segment. Their numbers are stored in registers `CS`, `DS` respectively
* before every memory accesses the final address is produced by multiplying proper segment number and adding requested address
* `CS` and `DS` registers are 16 bits wide but only lower byte is relevant

### Flags register

Mask   | Flags | Usage
-------|-------|------
0x00   | `privileged` | If set, CPU runs in privileged mode, and usage of protected instructions is allowed
0x01   | `hwint`      | If set, HW interrupts are allowed to interrupt
0x04   | `e`          | Set if the last two compared registers were equal
0x08   | `z`          | Set if the last arithmetic operation produced zero
0x10   | `o`          | Set if the last arithmetic operation overflown
0x11   | `s`          | Set if the last arithmetic operation produced negative result
