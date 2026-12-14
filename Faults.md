# Disk calls

The product disk thread is the only caller of the mini-FAT. A shell file command submits one job to that thread. There is no card hold. Open and read refuse when another bank already holds that name. They do not take a claim. Functions 21, 22, 34, and 40 take one write claim. A second writer is refused. A read does not take a claim, so a write can still start during a read. Function 23 moves the claim. Functions 28 and 30 are refused while another bank holds the name. Close releases this bank's claim on that name. Function 13 clears the login vector and the open-file cache. It does not drop write claims. A sequential read does not drop a claim. `rmb` records the bank so the disk thread drops its claims. The product BIOS table is at `0xFF00` and `WBOOT` is at `0xFF03`. A client with no serial port keeps running. Its console output is kept until a port arrives. Console input yields until a port is bound, then waits for a byte. `banks` names that client warm.

The claim stores the directory cluster and the 11-byte name. It does not store the file size. A later read looks the name up in the directory.

![A write claim is the directory cluster and the name](diagrams/file-lock.svg)

Diagram file: [docs/diagrams/file-lock.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/file-lock.svg)

One directory on each letter holds that drive's files. File calls succeed only for user 0. Another user misses. A numbered-drive search is user 0 only. A search whose drive byte is `?` scans the current drive and does not test the user. A file call whose drive byte is `?` prints Select. A synthesized directory entry is user 0. `?` in the extent and in S2 returns every existing extent. A number in the extent returns that extent in module 0.

Function 27 returns the allocation vector in HL. Function 31 returns the disk parameter block in HL. B returns the same high byte as H. Every letter uses the same 8 MB parameter block with 8 KB blocks (BSH 6, BLM 63, DSM 1023, EXM 0, DRM 511). All 1024 bits start free. A set bit is one allocated 8 KB block. The vector is 128 bytes and lives in the client's `bdos_rec`. It is not written into the TPA. Each file is rounded up to whole blocks, so its last block is not shared. A zero byte follows `bdos_rec` because SURVEY 1.0 reads one byte past the vector. STAT, SD, and SURVEY report the same free figure.

In the standalone file the BIOS jump table is at `0xEF00` and `WBOOT` is at `0xEF03`. A program can use `LD L,n` from that entry and stay in the page.

The standalone lock table is eight slots. Do not add lock slots without a new measurement of that file's common tail. `make monitor-check` prints the tail.

## Pages

[[Home]] · [[Drives]] · [[Shell]] · [[Memory]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Product disk thread](https://github.com/feilipu/microkernel-z180/blob/master/src/disk/disk.asm)
- [Standalone BDOS disk gate](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/bdosdisk.asm)
