# Nucleus

This is the machine in `src/`. It is not the yash shell. The shell banks are [[Banks]]. The bank numbers below are the nucleus set.

![System image: common memory, the system bank, and a user bank](diagrams/components.svg)

Diagram file: [docs/diagrams/components.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/components.svg)

`CBAR` is `0xF0`. Common Area 1 is one physical copy. `BANK_0` is `BBR` `0x80`. The user banks in this machine are `0x90`, `0xA0`, and `0xB0`. `0xC0` is a spare bank.

Two writes of `BBR` switch banks. Each write is followed by a load of `SP`. Kernel-mode entry writes neither.

![The two BBR writes, each followed by a load of SP](diagrams/bank-switch.svg)

Diagram file: [docs/diagrams/bank-switch.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/bank-switch.svg)

The boot images are separate. The smoke image leaves `BBR` at 0. The loader copies through common RAM, then writes `BBR` `0x80`. See [[Boot]].

![Flash, the loader, and the first nu_decision](diagrams/boot-path.svg)

Diagram file: [docs/diagrams/boot-path.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/boot-path.svg)

PRT0 enters at the common vector. A task strike clears the timer, maps the system bank, and sets `in_kernel` before any enable.

![PRT0 through the decision and back](diagrams/tick-path.svg)

Diagram file: [docs/diagrams/tick-path.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/tick-path.svg)

The procedures stay in the method document. This page only places the diagrams.

## Pages

[[Home]] · [[Boot]] · [[Console]] · [[Banks]] · [[Memory]]

## Source

- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
- [Nucleus](https://github.com/feilipu/microkernel-z180/blob/master/src/kernel/nucleus.asm)
- [Smoke image](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/smoke.asm)
- [Loader](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/loader.asm)
