# Build

From the repository root, `make monitor-check` assembles the shell and runs it under `z88dk-ticks`. The last line is `PASS`. This proof is not part of `make check`.

![One load file per ORG, then the stitch](diagrams/section-stitch.svg)

Diagram file: [docs/diagrams/section-stitch.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/section-stitch.svg)

`z80asm -b` cannot emit one load file that contains a hole. Two sections that each have an `ORG` stay two files even when the addresses touch. `tools/section_image.py` copies each file to its head. A byte with no section stays `0x00`.

The host proof is `tests/shell/monitor/check.sh`. The console script is `tests/models/shell-monitor.lua`. On the Ubuntu container the tree is `/data/microkernel-z180`. On the Mac the same tree is `/Users/phillip/Container/ubuntu-data/microkernel-z180`.

Build and prove on the Ubuntu container. Programmer and serial stay on the Mac. The agent notes in the shell document name the part, the screen, and the proof command.

## Pages

[[Home]] · [[Shell]] · [[Boards]] · [[Memory]]

## Source

- [Section placement](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/sections.md)
- [Section stitch](https://github.com/feilipu/microkernel-z180/blob/master/tools/section_image.py)
- [Host check](https://github.com/feilipu/microkernel-z180/blob/master/tests/shell/monitor/check.sh)
- [Host script](https://github.com/feilipu/microkernel-z180/blob/master/tests/models/shell-monitor.lua)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
