# Build

Build on the Ubuntu container. The tree there is `/data/microkernel-z180`. On the Mac the same tree is `/Users/phillip/Container/ubuntu-data/microkernel-z180`. Enter it with `hc exec --on ubuntu`. Do not stop the container.

The assembler is `z88dk-z80asm`. The CCP source is `/home/phillip/src/CPM-IDE`. Override that path with `CPM_IDE` when the checkout is elsewhere.

From the repository root, `make -C src/kernel plan` writes `build/images/plan/socket.bin`. That file is the operating image. `make check` builds the nucleus proofs. `make -C src/monitor` writes `build/images/monitor/monitor.bin`. `make monitor-check` assembles the yash file and runs its host check. That check is `tests/shell/monitor/check.sh` and `tests/models/shell-monitor.lua`. It is not part of `make check`. The assembler command is `z88dk-z80asm -mz180`. A login shell is required so that name is on `PATH`.

Programmer and serial stay on the Mac. The agent file names the model limits, the part, and the console rules.

## Pages

[[Home]] · [[Shell]] · [[Boards]] · [[Memory]]

## Source

- [Section placement](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/sections.md)
- [Host check](https://github.com/feilipu/microkernel-z180/blob/master/tests/shell/monitor/check.sh)
- [Host script](https://github.com/feilipu/microkernel-z180/blob/master/tests/models/shell-monitor.lua)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Agent notes](https://github.com/feilipu/microkernel-z180/blob/master/AGENTS.md)
