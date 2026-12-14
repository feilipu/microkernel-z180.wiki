# Shell

This page is the standalone file `build/images/monitor/monitor.bin`. It is not the product. The product shell is `BBR` `0xF0`. `cpm` prints `Bank N` and gives the shell's port to the client. The shell waits with no port. See [[Banks]].

In this file, reset enters the command line. The image is linked at address 0 and runs with `BBR` at 0. It is the place a hung bank returns to. It is not a CP/M command processor.

![Where the stub, the shell, the CCP, and common code sit](diagrams/shell-copy.svg)

Diagram file: [docs/diagrams/shell-copy.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/shell-copy.svg)

## Three images

| What | Where | Reset does |
| --- | --- | --- |
| Plan image | `build/images/plan/socket.bin`, 524288 bytes. `product.ihx` is the same bytes. | A programmer burns `product.ihx`. `flash` writes the payload. |
| Shell file | `build/images/monitor/monitor.bin`, 65536 bytes. | `SC131 yash`, then `>`. Not the product. |
| Socket pack | `build/images/monitor/sc131-yash.bin`, 524288 bytes. | Do not burn this pack as the product. |

The yash image is the 64 KB file. Its own `flash` writes that file. The product `flash` writes the plan payload. Send `flash` and a return while the window owns the port. When `Retype yes to program the chip.` appears, start the sender with `screen -X exec !!.`. When the log says `ready blocks=`, type `yes` at once. Do not use `lsx`. The send order is [[Flash]]. A socket burn of either pack replaces the whole chip. The named rollback image is `rom-backups/known-good-romwbw.bin`.

## Commands

The prompt is `>`.

- `cd [path]` sets the working directory. A path may start with `/`.
- `pwd` prints the working directory.
- `ls [path]` lists that directory. A name uses `*` and `?` in the working directory. The line shows the attribute marks, the size, and the name. A footer shows the file count, the directory count, and the free bytes.
- `disk` prints the card sector count and the byte count.
- `rm path` deletes a file, or every file a `*` or `?` pattern names. `path` is a path or a file. A directory or a read-only file is refused. A pattern skips directories. The entry is marked deleted and the chain is freed. The pattern stops at the first refused entry. Earlier entries stay done, and the shell prints that name.
- `cp src dst` copies a file, or every file a `*` or `?` pattern names. `src` and `dst` are paths or files. A destination that is `.`, `..`, or an existing directory keeps each raw 11-byte source name. The chain is copied first. An existing file that is not read-only takes the new chain. A read-only destination is refused. The same name in the same directory does nothing. A pattern in `dst` is refused. The pattern stops at the first refused entry. Earlier entries stay done, and the shell prints that name.
- `mv src dst` renames or moves a file, or every file a `*` or `?` pattern names. `src` and `dst` are paths or files. A destination that is `.`, `..`, or an existing directory keeps each raw 11-byte source name. The chain is not copied. An existing file is refused. The pattern stops at the first refused entry. Earlier entries stay done, and the shell prints that name.
- `cpm` mounts `A` through `P` of the working directory on the next free bank and enters CP/M.
- `cpm n` starts bank `n`. A running bank takes this port, and the shell waits with no port.
- `cpm path n` mounts that directory path on bank `n` when the bank has no client. A live client prints `warm bank N`. Exit clears the warm lock, so the same command starts the bank again.
- `rmb n` clears the warm lock. A later `cpm` can mount a new directory on that bank.
- `banks` prints each bank as cold, warm, stopped, or running. A warm, stopped, or running row names its directory.
- `halt` prints `HALT` and stops the machine.
- On the product shell, Ctrl-P and Ctrl-N replay the previous and the next command. The ring holds eight lines, and a line is 70 characters. Ctrl-C abandons the line. Ctrl-U or Ctrl-X erases it. DEL cold-restarts the shell.
- `mkcpm name` makes the drive tree `name/A` through `name/P` in the volume root. The argument is one 8.3 name. A slash is refused.
- `format yes` writes one MBR FAT32 partition. `xget` receives one file by XMODEM-128 CRC. `flash` programs a file into the chip.

`xget` uses CRC-16 only. A carriage return replaces the poll character before the byte count.

`rm`, `cp`, and `mv` follow `ya_rm`, `ya_cp`, and `ya_mv` in CPM-IDE `common/yash.c`.
A `*` or `?` in the source names every matching file.
`*` and `*.*` match every file.
`.` and `..` are directories.
A destination that is an existing directory keeps the raw 11-byte source name.
A pattern skips directories.
A pattern that matches nothing prints `no file`.
The pattern stops at the first refused entry. Earlier entries stay done.
The shell prints that name, then `denied`, `exists`, `no file`, or `no disk`.
A read-only destination is refused and the new chain is freed.
A directory scan stops after 4096 entries.
Success prints nothing.
`free_chain` keeps the next link on the stack across `fat_put`.
`cp` stops when 512 bytes remain, so the copy does not allocate a cluster past the file size.
The cluster length is `vol_csize` sectors from the mounted BPB.
`mv` in the same directory rewrites the 11-byte name and does not free the chain.

A move to another directory plants the old cluster and then marks the source `0xE5`.
A relative destination uses the directory saved before the source walk.
`file_end` calls `fe_trim` when a file ends on a cluster boundary and the size is not zero.
`fe_trim` stores an end mark on the filled cluster and frees the empty cluster.
A file of size zero keeps its first cluster.
`ensure_vol` keeps `HL` across the first card mount, so the first `cd` keeps its path.

The shell prints `Bank N` before CP/M starts and gives its port to the client. The shell waits with no port. A warm bank keeps its drives. `help` prints the machine line and the copyright line first, then System, Disk, and Client. A blank line precedes Hardware.
The LED line is `on - shell, off - bank, slow - disk read, fast - disk write`.

The operating image is the plan file. See [[Boot]].

In the standalone file, Ctrl-[ steps to the lower warm bank and Ctrl-] steps to the higher warm bank. Ctrl-\ detaches the port. The product shell keeps the single-key step. A product client receives those two bytes and steps with Ctrl-\ first. See [[Console]]. `exit` still returns to the shell.

Start Zork from the CPM-IDE `ZORK.CPM` image in one bank. Return to the shell and receive a file with `xget`. A later step resumes Zork at the same place. `XMODEM.COM` from `SYS.CPM` receives with `/X0`: BIOS `CONIN` is raw, so `0x1C`, `0x1B`, and `0x1D` arrive as data. BDOS 3 and the BIOS reader are also blocking prefix-free reads, so a binary transfer needs no sender cooperation. A 29,440-byte file completed at 230 records with a matching MD5.

A program return keeps the logged user and drive.
A shell entry and a bank step with no saved stack start on user 0, drive A.

The establish path treats a lock with no client as cold. A live client prints `warm bank N` and is not remounted. The path is tested before the drive row and again before entry.

The copyright line is `Microkernel Z180, Copyright 2026 feilipu, MIT`.

## Pages

[[Home]] · [[Banks]] · [[Paths]] · [[Drives]] · [[Flash]] · [[Memory]] · [[Faults]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
- [CCP image](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/ccpimage.asm)
- [Repository README](https://github.com/feilipu/microkernel-z180/blob/master/README.md)
