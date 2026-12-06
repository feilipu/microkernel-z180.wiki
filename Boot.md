# Boot

## Shell reset

Sector 0 holds the reset stub and jumps to `shell_main` at `0x1000`. The shell from `0x1000` stays in flash and runs there. Reset copies the 4 KB common block from flash `0x0F000` to SRAM `0xFF000`. `cpm` then copies the CCP into the selected bank.

![Where the stub, the shell, the CCP, and common code sit](diagrams/shell-copy.svg)

Diagram file: [docs/diagrams/shell-copy.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/shell-copy.svg)

`mon_done` stays in sector 0. In-situ `flash` does not move that stub when sector 0 already matches. See [[Flash]].

## Nucleus boot

The machine in `src/` boots as three images. They are not the operating image. They are not linked into one binary. Do not burn the smoke file over the shell.

![Flash, the loader, and the first nu_decision](diagrams/boot-path.svg)

Diagram file: [docs/diagrams/boot-path.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/boot-path.svg)

`src/boot/smoke.asm` runs from flash and leaves `BBR` at 0. `src/boot/loader.asm` copies the image through common RAM, then writes `BBR` `0x80`. The system image then jumps to `nu_decision`.

The procedure is the method document. This page does not replace that procedure.

## Pages

[[Home]] · [[Shell]] · [[Banks]] · [[Memory]] · [[Flash]] · [[Nucleus]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
- [Smoke image](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/smoke.asm)
- [Loader](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/loader.asm)
