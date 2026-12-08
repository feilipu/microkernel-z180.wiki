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

`cpm 0` is refused. `cpm n` starts bank `n` and returns to the prompt. A bank that has never mounted still starts. The product does not print `no drives`. `rmb n` clears that bank from the same prompt. ASCI0 starts on the shell. ASCI1 starts unbound. Ctrl-[ and Ctrl-] move a port across the shell and the started clients. The shell may be left with no port. There is no `con` command. `flash` takes no filename.

The ready lists and the TCBs sit at `0x0200` in the shell bank. The ASCI rings sit in common RAM at `0xFB00`–`0xFE7F`.

The CCP is at `0xE000`. The BDOS base is `0xE900`. The standard entry is `0xE906`. `CALL 5` jumps there. The TPA of a client runs from `0x0100` to `0xE900`. The stub is padded so it ends at `0xF000`. The seated chip, CRC `0xBF07`, still has the earlier base at `0xE91E`.

## Yash file

The table below is `build/images/monitor/monitor.bin`. It is not the product map. In this file, `BBR` `0xF0` is not a client bank.

| Number | `BBR` | Use |
| --- | --- | --- |
| 0 | `0x00` | This shell, in flash. Refused. |
| 1–6 | `0x90`, `0xA0`, `0xB0`, `0xC0`, `0xD0`, `0xE0` | CP/M banks. |
| 7 | `0x80` | CP/M bank in system RAM. |

![Yash banks and the in-situ program path](diagrams/shell-banks.svg)

Diagram file: [docs/diagrams/shell-banks.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/shell-banks.svg)

Reset copies the 4 KB common block from flash `0x0F000` to SRAM `0xFF000`. Sector 0 jumps to `shell_main` at `0x1000`. The shell stays in flash and runs there. `cpm` copies `0xE000`–`0xEFFF` into the chosen bank and writes page zero. `cpm` does not fill the transient program area at `0x0100`.

![Where the stub, the shell, the CCP, and common code sit](diagrams/shell-copy.svg)

Diagram file: [docs/diagrams/shell-copy.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/shell-copy.svg)

`parse_bank` accepts one digit from 1 to 7. The token `0` prints `Bank 0 refused`. Any other bad token prints `Bank 1-7`.

A command with no bank takes the lowest bank from 1 to 7 with an empty drive set. When all seven banks have drives, the shell prints `no bank`. The shell prints `Bank N` before it enters. `ccp_warm` does not print the bank.

`cpm name n` replaces the drives only when the warm lock is clear. A warm bank prints `warm bank N` and keeps its drives. `rmb` clears the warm lock only. The drive clusters for that bank stay.

`banks` prints the directory of each saved tree. After exit the line is `1 stopped /SYS`. After `rmb 1` the line is `1 cold /SYS`. The record is 89 bytes at `0xEF7E` in that bank. The CCP copy stops at `0xEF7E`.

The TPA of that bank runs from `0x0100` to `0xE900`. A console byte stays in that bank. The program area is 59392 bytes. MP/M II keeps about 13 KB to 16 KB in common memory. A 16 KB common region starts at `0xC000` and leaves 48896 bytes.

Ctrl-[ steps to the next lower warm bank. Ctrl-] steps to the next higher warm bank. The shell is the first place in that ring. The highest warm bank wraps to the shell. The shell wraps to the highest warm bank. With no warm bank, both keys stay at the shell.

A step into a bank with a saved stack returns to that program. A step with no saved stack reloads the CCP and prints `Bank N`.

The establish path tests that lock before it writes the drive row.
It tests the lock again before it enters the bank.

![Cold mount, warm entry, and rmb](diagrams/cpm-banks.svg)

Diagram file: [docs/diagrams/cpm-banks.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/cpm-banks.svg)

The proof image names three client banks and a spare shell at `BBR` `0xC0`. That list is not the product. See [[Nucleus]].

## Pages

[[Home]] · [[Shell]] · [[Paths]] · [[Drives]] · [[Memory]] · [[Boot]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
- [CCP image](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/ccpimage.asm)
