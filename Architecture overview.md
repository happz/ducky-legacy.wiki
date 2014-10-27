# Ducky architecture overview

## Memory model

* the full addressable memory is 16MB
* each program has its own code and data segment, they are isolated from each other
* each segment can be addressed by unsigned 16-bit address
* there is 256 segments available
* memory is organized into pages of 256 bytes
* each page can be restricted for read, write and execute operations

### Memory layout

### Stack

* standard LIFO data structure
* placed in data segment
* grows from higher addresses to lower
* usually 1 page is allocated for stack but this will be tweakable

## Registers

* 16 unsigned 16-bit purpouse registers, named `r0` to `r15`
* registers `r0` - `r10` are general purpouse
* registers `r11` - `r15` are reserved for special purposes
  * `r11` aka `CS` - segment 8-bit register, contains index of current code segment
  * `r12` aka `DS` - segment 8-bit register, contains index of current data segment
  * `r13` aka `Flags` - 16-bit flag register
  * `r14` aka `SP` - 16-bit stack pointer, contains address of the last push'ed value on stack
  * `r15` aka `IP` - 16-bit instruction pointer, contains address of **next** instruction to be executed
* special registers are protected and cannot be modified by standard means (`push flags; <modify flags>; pop flags`)

### Segment registers

* program is loaded into its own code segment, and owns its own data segment. Their numbers are stored in registers `CS`, `DS` respectively
* before every memory accesses the final address is produced by multiplying proper segment number and adding requested address

### Flags register

Mask   | Flags | Usage
-------|-------|------
0x00   | `privileged` | If set, CPU runs in privileged mode, and usage of protected instructions is allowed
0x01   | `hwint`      | If set, HW interrupts are allowed to interrupt
0x04   | `eq`         | Set if the last two compared registers were equal
0x08   | `z`          | Set if the last arithmetic operation produced zero
0x10   | `o`          | Set if the last arithmetic operation overflown
0x11   | `s`          | Set if the last arithmetic operation produced negative result