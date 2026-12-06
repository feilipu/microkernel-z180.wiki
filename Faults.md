# Faults

The file lock stores the cluster and the size. The FCB does not store a FAT chain. Function 13 drops every lock for that bank. A sequential read past the last record drops that file's lock. A later read of the same FCB then fails. CP/M 2.2 keeps the chain in the FCB, so that read still works there.

![The file lock drops, and the FCB has no chain](diagrams/file-lock.svg)

Diagram file: [docs/diagrams/file-lock.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/file-lock.svg)

Hi-Tech `C -V -IH: I:HELLO.C` stops after the line `0:P1`. The command file `$$EXEC.$$$` is 768 bytes and its six records read back. `P1.COM` reads back as 312 records. The next command-file read, after that load, returns to the CCP with no error text. This image does not repair that stop.

A user number other than 0 is not found. `OPTIM.COM` is not on the compiler drive, so the run does not pass `-O`.

DIR on bank 1 lists the files. SD reports each size as 0k and free space as 0k. SURVEY reports 0K bytes in 0 files, and 0K bytes remaining, on drives A through H. DMAP with no drive prints its usage text. The shell banner then returns. This image does not repair that report.

Common RAM ends at `0xFEF0`. Do not add lock slots without a new measurement of that tail.

## Pages

[[Home]] · [[Drives]] · [[Shell]] · [[Memory]]

## Source

- [Shell document, open faults](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [BDOS disk gate](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/bdosdisk.asm)
