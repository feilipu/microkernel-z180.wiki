# Boards

The product targets are Small Computer Workshop Z180 boards. Every image runs at 36.864 MHz. The oscillator can is 18.432 MHz. YAZ180 is not a target.

The SC131 is the prototype. It has 512 KB of flash, 512 KB of SRAM, and an SD card on CSI/O. ASCI0 is 115200 8N2. ASCI1 is 115200 8N2. At the shell, Ctrl-[ and Ctrl-] move a port. A client uses Ctrl-\ first. At boot, ASCI0 is the shell and ASCI1 is unbound. There is no `con` command.

SC130 and SC126 use the same flash and RAM map. The IDE driver is not in this image. The planned main disk is PATA or IDE at I/O `0x10`. The onboard SD card is the secondary disk. See [[Next]].

These boards keep the same linear map. A longer bus, or a small device change, is a board file. It is not a new MMU.

- SC140
- SC503
- SC111 with SC119
- SC722 with SC721

The memory window is [[Memory]]. The full board file names the ports, the buses, and the boards that are not a target.

## Not a target

Z80 boards are not a target. The SC111 in Z80-replacement mode is not a target. A second flash socket is not eight more banks. YAZ180 is not a target.

## Pages

[[Home]] · [[Memory]] · [[Shell]] · [[Build]]

## Source

- [Board file](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/targets.md)
- [Repository README](https://github.com/feilipu/microkernel-z180/blob/master/README.md)
