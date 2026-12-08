# Flash

The product `flash` takes no filename. It jumps to ROM `0x0003`. The burner programs the plan payload from chip `0x1000` and does not erase sector 0. The socket file is `build/images/plan/socket.bin`. Do not burn `build/images/monitor/sc131-yash.bin` as that image.

The chip in the SC131 was programmed in place on 8 December 2026 from that file. The image CRC is `0xBF07`. This burner does not print a programmed-byte count. It cold-boots. The byte count further down this page belongs to the yash file. The source after that program pins the BDOS base at `0xE900` and the standard entry at `0xE906`. The rebuilt socket file is CRC `0xF700`. It has not been programmed.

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
