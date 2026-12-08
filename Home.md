# Microkernel Z180

The operating image is `build/images/plan/socket.bin`. `make -C src/kernel plan` builds it. `flash` programs the payload from chip `0x1000` and does not erase sector 0. Start the sender before the command. Do not use `lsx`. The send order is [[Flash]].

The shell is `BBR` `0xF0`, physical `0xF0000` to `0xFEFFF`. CP/M banks 1 to 7 are `BBR` `0x80` through `0xE0`. `cpm n` starts bank `n` and returns to the prompt. A bank that has never mounted still starts. The product does not print `no drives`. `flash` takes no filename. `rmb n` clears that bank. Ctrl-[ and Ctrl-] move the port that received the key across the shell and the started clients. The shell may be left with no port. There is no `con` command.

The CCP is linked at `0xE000`. The BDOS base is `0xE900`. The six serial bytes sit on that page. The standard entry is `JP fbase` at `0xE906`. `CALL 5` jumps to `0xE906`. The TPA runs from `0x0100` to `0xE900`. The stub ends at `0xF000`.

The yash file is `build/images/monitor/monitor.bin`. Do not burn `build/images/monitor/sc131-yash.bin` as this kernel.

Each page links to the document and the source file for that fact.

## Product

- [[Nucleus]] — the product map, the proof address table, and the tick.
- [[Banks]] — shell `0xF0`, clients `0x80`–`0xE0`, then the yash file.
- [[Console]] — Ctrl-[ and Ctrl-] move the active port.
- [[Memory]] — common RAM, the shell bank, and the yash section table.
- [[Boot]] — planload into bank `0xF0`, then the yash reset.
- [[Flash]] — the plan payload, then the 64 KB yash program.

## Yash file

- [[Shell]] — the command line, the three images, and the prompt.
- [[Banks]] — banks 1 to 7, a cold mount, a warm entry, and `rmb`.
- [[Paths]] — `.` and `..` for `cd`, `ls`, and `cpm`.
- [[Drives]] — letter directories, the cluster table, and the write lock.
- [[Flash]] — the in-situ program and the seven sectors in this image.
- [[Memory]] — flash, SRAM, and the 4 KB common window.
- [[Boot]] — the yash reset. The product boot is planload.
- [[Boards]] — the Workshop boards that share this map.
- [[Faults]] — the file chain, the shared directory, and the disk report.
- [[Build]] — `make monitor-check` and the section stitch.
- [[Next]] — CP/M 3, MP/M II, and the other Workshop boards.

## Nucleus

[[Nucleus]] and [[Console]] are listed above with the product. The address table inside [[Nucleus]] is the proof image. Do not apply those proof addresses to a burn.

## Source

- [Repository](https://github.com/feilipu/microkernel-z180)
- [Agent notes](https://github.com/feilipu/microkernel-z180/blob/master/AGENTS.md)
- [Document index](https://github.com/feilipu/microkernel-z180/blob/master/docs/README.md)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
