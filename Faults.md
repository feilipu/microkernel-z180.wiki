# Disk calls

These calls are the yash file. On the product, the disk thread is the only caller of the mini-FAT. A shell file command submits one job to that thread and does not take `FN_DLOCK`. Open and read refuse when another bank already holds that name. They do not take a claim. The product BIOS table is at `0xFF00` and `WBOOT` is at `0xFF03`. A client with no serial port keeps running. Its console output is kept until a port arrives. Console input yields until a port is bound, then waits for a byte. `banks` names that client warm.

The file lock stores the cluster and the size. The FCB stores the start cluster and the size. Function 13 drops every lock for that bank. A sequential read past the last record drops that file's lock. A later read uses that chain when the lock is gone.

![The file lock drops, and the FCB keeps the chain](diagrams/file-lock.svg)

Diagram file: [docs/diagrams/file-lock.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/file-lock.svg)

Users 0 to 15 share one directory on each drive. A search entry carries that user number. A drive byte of `?` selects the current drive. A `?` in the extent returns every extent of the file. A number in the extent returns that extent only. The compiler drive has no `OPTIM.COM`, so a Hi-Tech run does not pass `-O`.

Function 27 returns the allocation vector in HL. Function 31 returns the disk parameter block in HL. B returns the same high byte as H. Every letter uses the same 8 MB parameter block with 8 KB blocks (BSH 6, BLM 63, DSM 1023). A clear bit is one free 8 KB block; the vector is 128 bytes and lives in the client's `bdos_rec`. Each file is rounded up to whole blocks, so its last block is not shared. STAT, SD, and SURVEY report the same free figure. DMAP shows the same file count in each user column.

In the yash file the BIOS jump table is at `0xEF00` and `WBOOT` is at `0xEF03`. A program can use `LD L,n` from that entry and stay in the page.

The yash lock table is eight slots. Do not add lock slots without a new measurement of that file's common tail. `make monitor-check` prints the tail.

## Pages

[[Home]] · [[Drives]] · [[Shell]] · [[Memory]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [BDOS disk gate](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/bdosdisk.asm)
