# Banks

`CBAR` is `0xF0`. Logical `0x0000`–`0xEFFF` is the `BBR` bank. Logical `0xF000`–`0xFFFF` is common (`CBR` `0xF0`).

## Product

The product map is `src/kernel/z180.inc`. The shell is not a CP/M bank.

| Number | `BBR` | Use |
| --- | --- | --- |
| shell | `0xF0` | Shell. Physical `0xF0000`–`0xFEFFF`. |
| 1 | `0x80` | CP/M client 0. |
| 2 | `0x90` | CP/M client 1. |
| 3 | `0xA0` | CP/M client 2. |
| 4 | `0xB0` | CP/M client 3. |
| 5 | `0xC0` | CP/M client 4. |
| 6 | `0xD0` | CP/M client 5. |
| 7 | `0xE0` | CP/M client 6. |

`cpm 0` is refused. `cpm n` starts bank `n` and returns to the prompt. `cpm n` on a running bank gives this port to that bank, and the shell waits with no port. A bank that has never mounted still starts. The product does not print `no drives`. A live client with no serial port stays ready. `banks` names it warm and prints the directory `cpm` mounted, in the same form as the yash row (`1 warm /SYS`). A stopped or running row names that directory too. A cold row does not. The shell row is the port digit, a space, and `shell`. While the shell holds ASCI0 that row is `0 shell`. `rmb n` clears that bank from the same prompt. ASCI0 starts on the shell. ASCI1 starts unbound. At the shell, Ctrl-[ and Ctrl-] move a port. A client receives those bytes and steps with Ctrl-\ first. The shell may be left with no port. There is no `con` command. `flash` takes no filename. `disk` prints the card sector count and the byte count. `halt` prints `HALT` and stops the machine.

The ready lists and the TCBs sit at `0x0200` in the shell bank. The ASCI rings sit in common RAM at `0xFB80`–`0xFE7F`. ASCI0 receive is 128 bytes.

![Shell bank and CP/M banks 1 to 7](diagrams/shell-banks.svg)

Diagram file: [docs/diagrams/shell-banks.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/shell-banks.svg)

![Sector 0, the shell page, and a CP/M bank](diagrams/shell-copy.svg)

Diagram file: [docs/diagrams/shell-copy.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/shell-copy.svg)

![cpm, the warm lock, and rmb](diagrams/cpm-banks.svg)

Diagram file: [docs/diagrams/cpm-banks.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/cpm-banks.svg)

The CCP is at `0xE000`. The BDOS base is `0xE900`. The standard entry is `0xE906`. `CALL 5` jumps there. The TPA of a client runs from `0x0100` up to the BDOS entry at `0xE906`, which is 59398 bytes. Six serial bytes at `0xE900` sit in that area. The kernel keeps no stack and no storage there. The CCP is copied back from bank 0 on a return, on BDOS function 0, and on a warm boot. The copy is `0xE000` through `0xE8FF`. The stub is padded so it ends at `0xF000`. The seated chip is CRC `0xD7A7`, programmed in place on 13 December 2026. The previous seated CRCs were `0xC57B` and `0xA1DC`. On CRC `0xF700`, `SURVEY` printed `BDOS at E906`.

## Pages

[[Home]] · [[Shell]] · [[Paths]] · [[Drives]] · [[Memory]] · [[Boot]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
- [CCP image](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/ccpimage.asm)
