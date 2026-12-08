# Drives

`mkcpm name` makes the directories `name/A` through `name/P`. Files in `A` are drive `A:`. A missing `A` does not enter CP/M. The shell prints `A: not mounted`. The working directory stays as it was.

![Letter directories become CP/M drives](diagrams/drive-mount.svg)

Diagram file: [docs/diagrams/drive-mount.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/drive-mount.svg)

Each bank keeps its own `A` through `P` cluster table. That table survives a warm boot. `cpm n` uses the saved table. `rmb` does not clear it. A new cold mount replaces it.

In the yash file an open is a write lock for that bank, drive, and name. A second bank that opens the same file gets `0xFF`. Close, disk reset, and a return to the shell release the locks. On the product, open and read refuse when another bank already holds that name. They do not take a claim. A write can still start during a read that is already in progress.

A sequential read at the end of the file releases that lock. The slot stores the cluster and the size. The FCB stores the same chain. See [[Faults]].

The shell working directory is not the CP/M drive letter.

## Pages

[[Home]] · [[Shell]] · [[Banks]] · [[Paths]] · [[Faults]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
- [FAT directory code](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/fatfile.asm)
- [Disk code](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/disk.asm)
- [BDOS disk gate](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/bdosdisk.asm)
