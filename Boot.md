# Boot

## Product

Reset fetches the boot ROM at physical 0. A valid header at `0x1000` enters planload. Planload copies the kernel from flash `0x0F000` to physical `0xFF000` for `0x1000` bytes, then the shell page from flash `0x10000` to physical `0xF0000` for `0xF000` bytes. The copy stops at `0xFEFFF`. It selects interrupt mode 2 and jumps to `proof_main`. The address is the symbol in `build/images/product/system.map`.

`proof_main` copies the bank window into `BBR` `0xF0`, plants the shell page-zero jump, and frames the disk task, idle, and the shell. All three use that bank. ASCI0 is bound to the shell. ASCI1 is unbound. Cold boot does not enter the burner. `flash` enters ROM `0x0003`.

## Yash reset

Sector 0 holds the reset stub and jumps to `shell_main` at `0x1000`. The shell from `0x1000` stays in flash and runs there. Reset copies the 4 KB common block from flash `0x0F000` to SRAM `0xFF000`. `cpm` then copies the CCP into the selected bank.

![Where the stub, the shell, the CCP, and common code sit](diagrams/shell-copy.svg)

Diagram file: [docs/diagrams/shell-copy.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/shell-copy.svg)

`mon_done` stays in sector 0. In-situ `flash` does not move that stub when sector 0 already matches. See [[Flash]].

## Loader proof

The loader proof is not the operating image. Do not burn it as the product.

![Flash, the loader, and the first nu_decision](diagrams/boot-path.svg)

Diagram file: [docs/diagrams/boot-path.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/boot-path.svg)

`src/boot/loader.asm` copies the image through common RAM, then writes `BBR` `0x80`. That proof then jumps to `nu_decision`. The product path is planload, above.

The procedure is the method document. This page does not replace that procedure.

## Pages

[[Home]] · [[Shell]] · [[Banks]] · [[Memory]] · [[Flash]] · [[Nucleus]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
- [Plan payload](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/planload.asm)
- [Loader](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/loader.asm)
