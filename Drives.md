# Drives

`mkcpm name` makes the directories `name/A` through `name/P` in the volume root. The argument is one 8.3 name. A slash is refused. Files in `A` are drive `A:`. A cold mount with no `A` does not enter CP/M. The shell prints `A: not mounted`. The working directory stays as it was.

`cpm n` on a bank that has never mounted starts the client and does not print `no drives`.

![Letter directories become CP/M drives](diagrams/drive-mount.svg)

Diagram file: [docs/diagrams/drive-mount.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/drive-mount.svg)

The disk thread owns the card and the FAT. A shell file command submits one job to that thread. The shell does not keep a second directory snapshot. `cpm` replaces the client page. `rmb` clears the warm lock and the running client. The saved drive set stays, so a later `cpm n` starts that bank again. A later `cpm path n` mounts when that bank has no client. A live client prints `warm bank N`. Exit clears the warm lock.

Open and read refuse when another bank already holds that name. They do not take a claim. Functions 21, 22, 34, and 40 take a write claim, and a second writer is refused. A write can still start during a read that is already in progress. Functions 28 and 30 are refused while another bank holds the name. The claim stores the four-byte directory cluster and the 11-byte name. `rmb` records the bank so the disk thread drops that bank's claims.

The shell working directory is not the CP/M drive letter.

## Pages

[[Home]] · [[Shell]] · [[Banks]] · [[Paths]] · [[Faults]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
- [FAT directory code](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/fatfile.asm)
- [Disk code](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/disk.asm)
- [BDOS disk gate](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/bdosdisk.asm)
