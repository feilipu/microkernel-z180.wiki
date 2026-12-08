# Flash

The product `flash` takes no filename. It jumps to ROM `0x0003`. The burner programs the plan payload from chip `0x1000` and does not erase sector 0. The socket file is `build/images/plan/socket.bin`. Do not burn `build/images/monitor/sc131-yash.bin` as that image.

The chip in the SC131 was programmed in place on 8 December 2026 from that file. The image CRC is `0xF700`. This burner does not print a programmed-byte count. It cold-boots. `SURVEY` printed `BDOS at E906`. The byte count further down this page belongs to the yash file. The previous seated CRC was `0xBF07`.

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

The shell document records the same order: [Product flash](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md).

The rest of this page is the yash file. Its `flash` writes one working-directory file into the SST39SF040. The form is `flash name` or `flash name hhhhh`. The offset is a multiple of 4096. No offset starts at address 0. The file must end at or before `0x80000`.

The part id must be `0xBFB7`. A different id prints `flash id` and writes nothing. The operator retypes `yes` before the first erase. Any other answer prints `program aborted`.

The command does not erase the whole chip. The command does not erase the first 4096 bytes. When those bytes differ, it prints `sector 0 kept` and still programs from `0x1000`. When those bytes match, it programs from `0x1000` with no extra line.

![Sectors in the 64 KB shell file](diagrams/flash-sectors.svg)

Diagram file: [docs/diagrams/flash-sectors.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/flash-sectors.svg)

This image holds code in eight sectors above sector 0. The shell uses `0x1000` through `0x604D`. That span occupies six sectors. The CCP uses `0xE000`. Common code and the vectors share `0xF000`. Bytes from `0x604D` to `0xDFFF` are `0x00`.

A differing sector adds 4096 to the programmed count. Sector 0 of this file matches the previous shell. The command leaves that sector in place when the bytes match. The CCP sector stores common-RAM addresses. The common sector stores shell addresses. The seated update printed `Programmed 28672 bytes`.

That count is seven sectors of 4096 bytes.

The image seated on 7 December 2026 printed `Programmed 28672 bytes`.
Sector 0 matched, so there was no `sector 0 kept` line.
`xget` received the 65536 byte shell file before that program.

The program loop runs in common RAM. The command copies the file into bank 7 SRAM before the first erase. That copy overwrites bank 7 guest memory. A file longer than 65536 bytes prints `flash range` and erases nothing.

The command bytes are the SST sequence. The shell document lists them. This tree does not copy FLASH4.

## Pages

[[Home]] · [[Shell]] · [[Memory]] · [[Boot]]

## Source

- [Shell document, in-situ program](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
