# Next

Do not build these clients into the current shell. The slots stay `0xFF` so a later file can occupy them. `CBAR` stays `0xF0`. Each slot is 65536 bytes. Common RAM hides the top 4096 bytes of the slot.

## CP/M 3

The resident BDOS is 1536 bytes. This shell has 4096 bytes of common RAM. That fits the resident BDOS and leaves 2560 bytes for a common BIOS.

Slot `0x10000` holds the CP/M 3 BDOS images. Slot `0x20000` holds the CP/M 3 CCP and the loader.

## MP/M II

MP/M II wants about 13 KB to 16 KB of common memory. This shell has 4096 bytes. Do not start MP/M II until a later common size is chosen.

Slot `0x30000` holds the MP/M II BDOS images. Slot `0x40000` holds the MP/M II CLI.

## Other boards

SC130 and SC126 keep this flash and RAM map. The IDE driver is not in this image. The planned main disk is PATA or IDE at I/O `0x10`. The onboard SD card is the secondary disk.

SC140, SC503, SC111 with SC119, and SC722 with SC721 keep the same linear map. YAZ180 is not a target. A 20 MHz part is not a target.

## Pages

[[Home]] · [[Boards]] · [[Shell]] · [[Build]] · [[Memory]]

## Source

- [Shell document, reserved clients](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Board file](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/targets.md)
- [Agent notes](https://github.com/feilipu/microkernel-z180/blob/master/AGENTS.md)
