# Flash

`flash` writes one working-directory file into the SST39SF040. The form is `flash name` or `flash name hhhhh`. The offset is a multiple of 4096. No offset starts at address 0. The file must end at or before `0x80000`.

The part id must be `0xBFB7`. A different id prints `flash id` and writes nothing. The operator retypes `yes` before the first erase. Any other answer prints `program aborted`.

The command does not erase the whole chip. The command does not erase the first 4096 bytes. When those bytes differ, it prints `sector 0 kept` and still programs from `0x1000`. When those bytes match, it programs from `0x1000` with no extra line.

![Sectors in the 64 KB shell file](diagrams/flash-sectors.svg)

Diagram file: [docs/diagrams/flash-sectors.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/flash-sectors.svg)

This image holds code in six sectors above sector 0. The shell uses `0x1000` through `0x4802`, which is four sectors. The CCP uses `0xE000`. Common code and the vectors share `0xF000`. Bytes from `0x4802` to `0xDFFF` are `0x00`, so those nine sectors were not erased.

Six full sectors are 24576 bytes. This image programmed 24576 bytes. `24576` is the count of sectors that differed. It is not the size of the shell code. Sector 0 matched, so the command did not print `sector 0 kept`.

The four shell sectors changed with the shell. The CCP sector changed because it stores common-RAM addresses. The common sector changed because it stores shell addresses.

The program loop runs in common RAM. The command copies the file into bank 7 SRAM before the first erase. That copy overwrites bank 7 guest memory. A file longer than 65536 bytes prints `flash range` and erases nothing.

The command bytes are the SST sequence. The shell document lists them. This tree does not copy FLASH4.

## Pages

[[Home]] · [[Shell]] · [[Memory]] · [[Boot]]

## Source

- [Shell document, in-situ program](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
