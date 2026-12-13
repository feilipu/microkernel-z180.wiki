# Boot

## Product

Reset fetches the boot ROM at physical 0. A valid header at `0x1000` enters planload. Planload copies the kernel from flash `0x0F000` to physical `0xFF000` for `0x1000` bytes, then the shell page from flash `0x10000` to physical `0xF0000` for `0xF000` bytes. The copy stops at `0xFEFFF`. It selects interrupt mode 2 and jumps to `proof_main`. The address is the symbol in `build/images/product/system.map`.

`proof_main` copies the bank window into `BBR` `0xF0`, plants the shell page-zero jump, and frames the disk task, idle, and the shell. All three use that bank. ASCI0 is bound to the shell. ASCI1 is unbound. Cold boot does not enter the burner and does not write `BBR` `0x80`. `flash` enters `burn_enter` at ROM `0x0003`. That path copies sector 0 to SRAM at physical `0x80000` and writes `BBR` `0x80` so the burner runs from the copy. The value matches CP/M bank 1. The burner does not start CP/M. Banks `0x80` through `0xE0` stay empty until `cpm`.

![Sector 0, the plan payload, and the first nu_decision](diagrams/boot-path.svg)

Diagram file: [docs/diagrams/boot-path.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/boot-path.svg)

`src/boot/loader.asm` is not sector 0 and it is not the plan payload.

The procedure is the method document. This page does not replace that procedure.

## Pages

[[Home]] · [[Shell]] · [[Banks]] · [[Memory]] · [[Flash]] · [[Nucleus]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
- [Sector 0](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/bootrom.asm)
- [Plan payload](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/planload.asm)
