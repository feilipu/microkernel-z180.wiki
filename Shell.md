# Shell

The shell is the command line in `src/monitor/`. Reset enters it. The image is linked at address 0 and runs with `BBR` at 0. It is the place a hung bank returns to. It is not a CP/M command processor.

![Where the stub, the shell, the CCP, and common code sit](diagrams/shell-copy.svg)

Diagram file: [docs/diagrams/shell-copy.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/shell-copy.svg)

## Three images

| What | Where | Reset does |
| --- | --- | --- |
| Shell file | `build/images/monitor/monitor.bin`, 65536 bytes. `flash` writes this file into U1. | `SC131 yash`, then `>`. |
| Socket shell | `build/images/monitor/sc131-yash.bin`, 524288 bytes. | The same banner. Bytes from `0x10000` come from `rom/sc131.bin`. |
| Committed ROM | `rom/sc131.bin` | The smoke image. It halts. It does not enter the shell. |

The shell image is the 64 KB file. `flash` writes that file. A socket burn of `sc131-yash.bin` replaces the whole chip. Do not burn that pack unless a socket burn was asked for.

The digest of each file is in the shell document. The rollback image for the chip in U1 is `rom-backups/known-good-romwbw.bin`.

## Commands

The prompt is `>`.

- `cd` sets the working directory. `.` is the current directory. `..` is the parent. `cd ../..` climbs two levels. A path may start with `/`.
- `pwd` prints the working directory.
- `ls` lists a directory. The line shows the attribute marks, the size, and the name. A footer shows the file count, the directory count, and the free bytes.
- `cpm` mounts `A` through `P` of the working directory on the next free bank and enters CP/M.
- `cpm n` enters bank `n` on its saved drives.
- `cpm path n` mounts that directory on bank `n` when the bank is cold. `.` is the working directory. `..` is the parent.
- `rmb n` clears the warm lock. A later `cpm` can mount a new directory on that bank.
- `mkcpm name` makes the drive tree `name/A` through `name/P`.
- `format yes` writes one MBR FAT32 partition. `xget` receives one file. `flash` programs a file into the chip.

The shell prints `Bank N` before CP/M starts. A warm bank keeps its drives. `help` prints the commands, the machine line, the copyright line, and the LED line.

The establish path tests the warm lock before it writes the drive row.
It tests the lock again before it enters the bank.

The copyright line is `Microkernel Z180, Copyright 2026 feilipu, MIT`.

## Pages

[[Home]] · [[Banks]] · [[Paths]] · [[Drives]] · [[Flash]] · [[Memory]] · [[Faults]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
- [CCP image](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/ccpimage.asm)
- [Repository README](https://github.com/feilipu/microkernel-z180/blob/master/README.md)
