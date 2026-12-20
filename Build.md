# Build

The assembler is `z88dk-z80asm`. It must be on `PATH`. The CCP is `common/cpm22ccp.asm` in a checkout of https://github.com/feilipu/CPM-IDE. That file is the z88dk conversion. It contains `Converted to z88dk z80asm`. A Digital Research listing that starts with `title` does not assemble. The assembler reads a file named `cpm22ccp.asm` in the working directory before the include path, so do not put that listing in this tree. Set `CPM_IDE` and `Z88DK` to those checkouts. When either is unset, the build uses `/home/phillip/src/CPM-IDE` and `/home/phillip/src/z88dk`.

From the repository root, `make -C src/kernel plan` writes `build/images/plan/socket.bin` and `product.ihx`. `socket.bin` is the operating image. `product.ihx` is the same 524288 bytes as Intel hex. The same build writes `build/images/plan/above-sector0.bin`, the 508 KB above sector 0. `make check` builds the nucleus proofs. `make -C src/monitor` writes `build/images/monitor/monitor.bin`. `make monitor-check` assembles the standalone shell and runs its host check. That check is `tests/shell/monitor/check.sh` and `tests/models/shell-monitor.lua`. It is not part of `make check`. The assembler command is `z88dk-z80asm -mz180`.

## Pages

[[Home]] · [[Shell]] · [[Boards]] · [[Memory]]

## Source

- [Section placement](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/sections.md)
- [Host check](https://github.com/feilipu/microkernel-z180/blob/master/tests/shell/monitor/check.sh)
- [Host script](https://github.com/feilipu/microkernel-z180/blob/master/tests/models/shell-monitor.lua)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Agent notes](https://github.com/feilipu/microkernel-z180/blob/master/AGENTS.md)
