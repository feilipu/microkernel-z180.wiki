# Microkernel Z180

The SC131 shell runs CP/M 2.2 in seven RAM banks. `flash` programs the 64 KB shell in place. The shell file is `build/images/monitor/monitor.bin`.

These pages describe that shell. Each page links to the document and the source file for that fact.

## Shell

- [[Shell]] — the command line, the three images, and the prompt.
- [[Banks]] — banks 1 to 7, a cold mount, a warm entry, and `rmb`.
- [[Paths]] — `.` and `..` for `cd`, `ls`, and `cpm`.
- [[Drives]] — letter directories, the cluster table, and the write lock.
- [[Flash]] — the in-situ program and the six sectors in this image.
- [[Memory]] — flash, SRAM, and the 4 KB common window.
- [[Boot]] — reset into the shell, and the separate nucleus boot.
- [[Boards]] — the Workshop boards that share this map.
- [[Faults]] — the file chain, the user number, and the disk report.
- [[Build]] — `make monitor-check` and the section stitch.

## Nucleus and proofs

These pages describe the machine in `src/`. They are not the yash shell.

- [[Nucleus]] — common memory, the system bank, the bank switch, and the tick.
- [[Console]] — the bank-switch proof. In that proof, digit 7 is `BBR` `0xF0`.

## Source

- [Repository](https://github.com/feilipu/microkernel-z180)
- [Document index](https://github.com/feilipu/microkernel-z180/blob/master/docs/README.md)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
