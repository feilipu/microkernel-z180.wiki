# Build

Build on the Ubuntu container. The tree there is `/data/microkernel-z180`. On the Mac the same tree is `/Users/phillip/Container/ubuntu-data/microkernel-z180`. Enter it with `hc exec --on ubuntu`. Do not stop the container.

The assembler is `z88dk-z80asm`. The CCP source is `/home/phillip/src/CPM-IDE`. Override that path with `CPM_IDE` when the checkout is elsewhere.

From the repository root, `make -C src/kernel plan` writes `build/images/plan/socket.bin`. That file is the operating image. `make check` builds the nucleus proofs. `make -C src/monitor` writes `build/images/monitor/monitor.bin`. `make monitor-check` assembles the yash file and runs its host check. That check is `tests/shell/monitor/check.sh` and `tests/models/shell-monitor.lua`. It is not part of `make check`. The assembler command is `z88dk-z80asm -mz180`. A login shell is required so that name is on `PATH`.

![One load file per ORG, then the stitch](diagrams/section-stitch.svg)

Diagram file: [docs/diagrams/section-stitch.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/section-stitch.svg)

`z80asm -b` cannot emit one load file that contains a hole. Two sections that each have an `ORG` stay two files even when the addresses touch. `tools/section_image.py` copies each file to its head. A byte with no section stays `0x00`.

Programmer and serial stay on the Mac. The agent file names the model limits, the part, and the console rules.

## Pages

[[Home]] · [[Shell]] · [[Boards]] · [[Memory]]

## Source

- [Section placement](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/sections.md)
- [Section stitch](https://github.com/feilipu/microkernel-z180/blob/master/tools/section_image.py)
- [Host check](https://github.com/feilipu/microkernel-z180/blob/master/tests/shell/monitor/check.sh)
- [Host script](https://github.com/feilipu/microkernel-z180/blob/master/tests/models/shell-monitor.lua)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Agent notes](https://github.com/feilipu/microkernel-z180/blob/master/AGENTS.md)
