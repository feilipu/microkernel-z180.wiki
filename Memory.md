# Memory

Flash occupies physical `0x00000`–`0x7FFFF`. SRAM occupies `0x80000`–`0xFFFFF`. `CBAR` is `0xF0`. `CBR` is `0xF0`. Common Area 1 is physical `0xFF000`–`0xFFFFF`. There is no Common Area 0.

The product shell is physical `0xF0000`–`0xFEFFF`. CP/M clients are physical `0x80000`–`0xEEFFF`. The ASCI rings are common RAM at `0xFB00`–`0xFE7F`. Ready lists and TCBs are at logical `0x0200` in the shell bank. The CCP is at `0xE000`. The BDOS base is `0xE900`. The standard entry is `0xE906`. The stub ends at `0xF000`. The TPA runs from `0x0100` to `0xE900`. Link addresses are symbols in `build/images/product/system.map`.

![Physical flash and SRAM, and the logical window](diagrams/physical-map.svg)

Diagram file: [docs/diagrams/physical-map.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/physical-map.svg)

Reset copies flash `0x0F000` into that SRAM page, then sets `CBR` to `0xF0`. A `BBR` write changes the window `0x0000`–`0xEFFF` on the next instruction. Common RAM stays one physical copy.

## Yash file

The table below is a snapshot of `build/images/monitor/monitor.bin`. `make monitor-check` prints the current tails. It is not the product map.

| Section | Head | Tail | Contents |
| --- | --- | --- | --- |
| `code_boot` | `0x0000` | `0x0084` | Reset stub. `mon_done` and `fl_reset` stay in this sector. |
| `code_shell` | `0x1000` | `0x604D` | Shell, FAT, and the disk path. |
| `rodata_lib` | `0xE000` | `0xEF7E` | CCP at `0xE000`. BDOS at `0xE900`. BIOS at `0xEF00`. |
| `code_common` | `0xF000` | `0xFF4C` | Bank gate, console, and the flash program. |
| `code_vectors` | `0xFFE0` | `0xFFF2` | Nine interrupt words. Same sector as common. |

Bytes from `0x604D` to `0xDFFF` are `0x00`. The CCP image ends at `0xEF7E`. Common RAM ends at `0xFF4C`. `bd_gate` at `0xF0B4` calls `bd_rom` at `0x47C0`. These tails are `build/images/monitor/monitor.map`.

The lock table is eight slots. Do not add lock slots without a new measurement of that tail.

The yash banks are on [[Banks]]. In that file, bank 7 is `BBR` `0x80` and banks 1 to 6 are `0x90` through `0xE0`. The product shell is `BBR` `0xF0`. See [[Nucleus]].

## Pages

[[Home]] · [[Banks]] · [[Flash]] · [[Boot]] · [[Boards]]

## Source

- [Board file](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/targets.md)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Section placement](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/sections.md)
