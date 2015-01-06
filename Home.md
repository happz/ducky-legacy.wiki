ducky
=====

Simple virtual CPU/machine

- - -

* [Architecture](Architecture-overview)
* [Instruction set](instruction_set)


# Features

* wanna-be RISC instruction set, based on LOAD/STORE architecture, with fixed instruction width
* modular software and hardware interrupt sources and routines
* SMP - using python threads though but it works :)
* user/privileged mode
* flat, paged memory model with RWX access control
* ELF-inspired bytecode files
* as, objdump and vm tools included
* terminal emulation for IO of virtual machine
* multiple persistent storages with block-based IO operations
* save/restore points
* debugging support - break points, watch points, stack traces, stepping, ...

# Planned features

* virtual memory
  * mmap'ed external sources not finished yet
* Forth kernel - work in progress but it's going fine!
* relocation support
* dynamic load/unload of bytecode
