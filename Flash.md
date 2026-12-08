# Flash

The product `flash` takes no filename. It jumps to ROM `0x0003`. The burner programs the plan payload from chip `0x1000` and does not erase sector 0. The socket file is `build/images/plan/socket.bin`. Do not burn `build/images/monitor/sc131-yash.bin` as that image.

The chip in the SC131 was programmed in place on 9 December 2026 from that file. The image CRC is `0xBBA6`. This burner does not print a programmed-byte count. It cold-boots. The byte count further down this page belongs to the yash file. The previous seated CRC was `0x0177`. On CRC `0xF700`, `SURVEY` printed `BDOS at E906`.

## How to send

The payload is `socket.bin` from offset `0x1000`. The length is the 24-bit value at offset `0x1007`. Pad it with `0x1A` to a multiple of 128. Length `0x1FF7E` is 1023 blocks with two pad bytes. The burner stops at the header length.

The packet CRC is CRC-16/XMODEM. The initial value is 0. The polynomial is `0x1021`. Send the high byte first. The header CRC in the file uses initial value `0xFFFF`. Leave those two bytes as stored.

The burner sends at most eight `C` bytes. After a good packet it sends ACK (`0x06`) and then another `C`. Wait for ACK, NAK (`0x15`), or CAN (`0x18`). Ignore the extra `C`. Then send EOT (`0x04`) and wait for ACK.

Use the existing `rc-screen` session. Do not open the USB node. Do not start a second screen.

1. Confirm the shell prompt is `>`.
2. Start the sender so it is already reading.
3. Attach it with `screen -X exec !!.`.
4. Wait until the sender log says it is reading.
5. Send `flash` and a return.
6. Do not type until the banner returns.

`lsx` is the wrong sender. `rc-screen --send` waits one second. The eight `C` bytes end before it reads. `--delay-startup 0` writes an error onto the board. A `flash` line sent while `lsx` owns the window does not reach the board.

Write the sender log to a file. Protocol bytes go to the board only. Success is an ACK of EOT, a silent program, then the banner and `>`. A failure halts. Press the reset button. Do not pulse DTR.

The shell document records the same order: [Product flash](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md). The chip map is [targets.md](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/targets.md).

## Pages

[[Home]] · [[Shell]] · [[Memory]] · [[Boot]]

## Source

- [Shell document, in-situ program](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
