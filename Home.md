# Microkernel Z180

Burn `product.ihx` in the repository root. It is the full 512 KB product, sector 0 included. For minipro 0.7.4 the part is `SST39SF040`. Read the identifier before the write. `0xBFB7` is this flash. Do not program the chip while it is in the board. `make -C src/kernel plan` rewrites `product.ihx` and `build/images/plan/socket.bin`. The same build writes `build/images/plan/above-sector0.bin`, the 508 KB image above sector 0. `flash` programs the payload from chip `0x1000` and does not erase sector 0. Send `flash` and a return while the window owns the port. When `Retype yes to program the chip.` appears, start the sender with `screen -X exec !!.`. When the log says `ready blocks=`, type `yes` at once. Do not use `lsx`. The send order is [[Flash]].

The shell is `BBR` `0xF0`, physical `0xF0000` to `0xFEFFF`. CP/M banks 1 to 7 are `BBR` `0x80` through `0xE0`. `cpm` mounts a client and enters it when the shell holds the port. `cpm n` on a running bank gives this port to that bank, and the shell waits with no port. A bank that has never mounted still starts. The product does not print `no drives`. `flash` takes no filename. `rmb n` clears that bank. At the shell, Ctrl-[ and Ctrl-] move the port that received the key. A client receives those bytes and steps with Ctrl-\ first. The shell may be left with no port. There is no `con` command.

The CCP is linked at `0xE000`. The BDOS base is `0xE900`. The six serial bytes sit on that page. The standard entry is `JP fbase` at `0xE906`. `CALL 5` jumps to `0xE906`. The TPA runs from `0x0100` up to that entry, 59398 bytes. The kernel keeps no stack and no storage there. The CCP is copied back when the program returns. The stub ends at `0xF000`.

Each page links to the document and the source file for that fact.

## Pages

- [[Nucleus]] — the working-image addresses and the tick.
- [[Banks]] — shell `0xF0`, clients `0x80`–`0xE0`.
- [[Console]] — the shell steps with Ctrl-[ and Ctrl-]. A client uses Ctrl-\ first.
- [[Shell]] — the command line.
- [[Memory]] — common RAM and the shell bank.
- [[Boot]] — planload into bank `0xF0`.
- [[Flash]] — the plan payload.
- [[Paths]] — `.` and `..` for `cd`, `ls`, `cpm`, `cp`, and `mv`.
- [[Drives]] — letter directories and the write claim.
- [[Faults]] — the disk calls.
- [[Boards]] — the Workshop boards that share this map.
- [[Build]] — `make plan` and `make check`.

## Nucleus

[[Nucleus]] records the working-image addresses. Ready lists and TCBs are in the shell bank at `0x0200`. The rings are common RAM at `0xFB80`–`0xFE7F`. ASCI0 receive is 128 bytes. `BBR` `0x80` is CP/M bank 1.

## Source

- [Repository](https://github.com/feilipu/microkernel-z180)
- [Agent notes](https://github.com/feilipu/microkernel-z180/blob/master/AGENTS.md)
- [Document index](https://github.com/feilipu/microkernel-z180/blob/master/docs/README.md)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
