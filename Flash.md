# Flash

The product `flash` takes no filename. It checks the line, checks the shell owns ASCI0, asks for a retyped `yes`, then jumps to ROM `0x0003`. The burner reads the SST id, receives one XMODEM-128 CRC image into SRAM, and programs the plan payload from chip `0x1000`. It does not erase sector 0. A socket programmer burns `product.ihx`, the same 524288 bytes as Intel hex. The in-situ file is `build/images/plan/socket.bin`. Do not burn `build/images/monitor/sc131-yash.bin` as that image.

The chip in the SC131 was programmed in place on 20 December 2026 from HEAD `f712d9b`. The image CRC is `0xE367`. The payload length is `0x1FF7E`. The sha256 is `283b3010d6681439568f271bb5e56941c6fa54273c94437283802e4aaae3fb2d`. `pack_plan` reported `proof_main` `0xF84E`, `shell_task` `0x59B6`, `shell_end` `0xB81C`, client `0x4AA9`, common `0xFB76`, and `fat` `0xD198`. This burner does not print a programmed-byte count. It cold-boots. The previous seated CRC was `0x3C91`. On CRC `0xF700`, `SURVEY` printed `BDOS at E906`.

## Guards (product)

- `flash NAME` is refused: `flash takes no argument`.
- The shell must own ASCI0; otherwise `flash needs ASCI0` and the command returns.
- The bare command prints `Retype yes to program the chip.` Anything but `yes` aborts with `program aborted` and leaves the chip alone.
- The burner reads the part id first. Anything but `0xBFB7` prints `flash: id XXXX, expected BFB7` and cold-boots the intact image with no erase.
- The image must be below `0x7EB00` bytes; longer headers print `flash: image check failed` and cold-boot with no erase.

## Failure and recovery (product)

A failure before the first erase prints a named line (`flash: no image`, `flash: transfer cancelled`, `flash: image crc`, `flash: image length`, `flash: image check failed`) and cold-boots the intact image. A failure after the first erase prints `flash: erase at 0xNNNNN` or `flash: program at 0xNNNNN`, then `resend or reset`, and waits at the burner for a resend — it never boots a partly erased image. A cold boot of an invalid image still writes `0xE5` to I/O port 1 and halts; press reset only for that case. Do not pulse DTR.

## Standalone shell

The operating image does not accept a filename. The separate standalone shell still implements `flash name [hhhhh]`. `hhhhh` is an optional offset of at most five hex digits, a multiple of 4096, and below `0x80000`. That command stages at most 65536 bytes in bank 7 (`BBR` `0x80` on that file) and refuses a running or locked bank 7, an empty file, a bad offset, and a file that would end past `0x80000`. A short last sector prints `flash: last sector is partial; tail becomes 0xFF`, and the same `yes` continues. A failure prints `flash: timeout ` or `flash: verify ` and the address, then halts.

## How to send

The payload is `socket.bin` from offset `0x1000`. The length is the 24-bit value at offset `0x1007`. Pad it with `0x1A` to a multiple of 128. Length `0x1FF7E` is 1023 blocks with two pad bytes. The burner stops at the header length.

The packet CRC is CRC-16/XMODEM. The initial value is 0. The polynomial is `0x1021`. Send the high byte first. The header CRC in the file uses initial value `0xFFFF`. Leave those two bytes as stored.

The burner sends at most eight `C` bytes. A receive timeout consumes one of the eight. After a good packet it sends ACK (`0x06`) and then another `C`. Wait for ACK, NAK (`0x15`), or CAN (`0x18`). Ignore the extra `C`. Then send EOT (`0x04`) and wait for ACK.

Use the existing `rc-screen` session. Do not open the USB node. Do not start a second screen.

Send `flash` while the window owns the port. Start the sender only after `Retype yes to program the chip.` A sender started earlier consumes that line. Its first `C` must arrive within 25 seconds of the process start, so type `yes` as soon as the log says `ready blocks=`.

1. Confirm the shell prompt is `>`.
2. Send `flash` and a return. Do not add a filename; `flash NAME` is refused. The window must still own the port.
3. Wait until the hardcopy shows `Retype yes to program the chip.`
4. Start the sender and attach it with `screen -X exec !!.`.
5. When the sender log says `ready blocks=`, type `yes` and a return at once. Any other line aborts and leaves the chip alone. The shell must own ASCI0.
6. Do not type until the banner returns.

`lsx` is the wrong sender. `rc-screen --send` waits one second. The eight `C` bytes end before it reads. `--delay-startup 0` writes an error onto the board. A `flash` line sent while `lsx` owns the window does not reach the board.

Write the sender log to a file. Protocol bytes go to the board only. Success is an ACK of EOT, a silent program, then the banner and `>`. A named failure before the first erase ends in a cold boot of the intact image. A failure after the first erase prints `resend or reset` and waits at the burner for a resend.

The shell document records the same order: [Product flash](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md). The chip map is [targets.md](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/targets.md).

## Pages

[[Home]] · [[Shell]] · [[Memory]] · [[Boot]]

## Source

- [Shell document, in-situ program](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
