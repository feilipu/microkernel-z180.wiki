# Memory

Flash occupies physical `0x00000`–`0x7FFFF`. SRAM occupies `0x80000`–`0xFFFFF`. `CBAR` is `0xF0`. `CBR` is `0xF0`. Common Area 1 is physical `0xFF000`–`0xFFFFF`. There is no Common Area 0.

The product shell is physical `0xF0000`–`0xFEFFF`. CP/M clients are physical `0x80000`–`0xEEFFF`. The ASCI rings are common RAM at `0xFB80`–`0xFE7F`. ASCI0 receive is 128 bytes. Ready lists and TCBs are at logical `0x0200` in the shell bank. The CCP is at `0xE000`. The BDOS base is `0xE900`. The standard entry is `0xE906`. The stub ends at `0xF000`. The TPA runs from `0x0100` up to that entry, 59398 bytes. Every byte below the BDOS entry belongs to the program, including space below the CCP. The kernel keeps no stack and no storage there. In the seated map `shell_end` is `0xB81C` and `secbuf` is `0xADCB`. Later links move both. Link addresses are symbols in `build/images/product/system.map`.

![Physical flash and SRAM, and the logical window](diagrams/physical-map.svg)

Diagram file: [docs/diagrams/physical-map.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/physical-map.svg)

Reset copies flash `0x0F000` into that SRAM page, then sets `CBR` to `0xF0`. A `BBR` write changes the window `0x0000`–`0xEFFF` on the next instruction. Common RAM stays one physical copy.

## Shell bank

Address 0 is `JP shell_trap` after `proof_main`. Kernel data is `bss_bank0` at `0x0200`. `proof_main` clears that block through `0x03FF`.

`code_bank0` is linked at `0x1000`. The running bank does not keep those linked bytes below `0x2000`. From `0x0400` through `0x1FFF` the bank holds the boot ROM and `planload`. Bank code starts at `0x2000`. That code is the shell, the disk thread, `install_bank`, `dma_span`, `idle_task`, the console waiter chains, and `nu_decision`.

`code_lib` is the mini-FAT code. `bss_compiler` is the FAT workspace. The ends move. Read `__code_lib_head` and `__bss_compiler_tail` in `build/images/product/system.map`. The pack must end at or before `0xE100`.

The CCP is `rodata_lib` at `0xE000` and ends at `0xE900`. A return from the program, BDOS function 0, and a warm boot copy `0xE000`–`0xE8FF` back from the flash window at `BBR` 0 before the CCP runs, so a program may overwrite the CCP freely. That window is not a CP/M bank. The BDOS stub is `code_bdos` at `0xE900`. It is `0x700` bytes and ends at `0xF000`. The standard entry is `_cpm_bdos_fbase` at `0xE906`. The 128-byte record buffer lives inside the stub; the 512-byte host sector buffer stays with the disk server. Function 31 always ships the fixed 8 MB parameter block (8 KB blocks, so the map is 128 bytes); function 27 fills those 128 bytes with free bits and sets only the drive's used blocks. Each file is rounded up to whole 8 KB blocks, so its last block is not shared. STAT, SD, and SURVEY therefore agree: 8 MB capacity, free = 8 MB minus used. No bitmap is ever written into the TPA, and the program area is unchanged.

## Common RAM

`code_common` starts at `0xF000`. It holds the ASCI driver, interrupt entry, `serve`, `task_resume`, `proof_main`, `flash_enter`, `ccp_reload`, `dma_rec`, and `tick_count`. `common_code_end` must stay at or before `0xFB80`. In the seated map the label is `0xFB76`, so 10 bytes remain before the rings.

| Section | Origin | Bytes |
| --- | --- | --- |
| `data_asci0_rx` | `0xFB80` | 128 |
| `data_asci0_tx` | `0xFC00` | 128 |
| hole | `0xFC80` | `alv_gen`, `port_cache`, and the in-bank bodies, through `0xFCFF` |
| `data_asci1_rx` | `0xFD00` | 256 |
| `data_asci1_tx` | `0xFE00` | 128 |

`code_bios` starts at `0xFF00`. `cpm_bios_wboot` is `0xFF03`. The canary is `0x5A` at `0xFF5F`. The kernel stack runs from `0xFF60` to `0xFFDF`. Initial SP is `0xFFE0`. `code_vectors` starts at `0xFFE0`. `I` is `0xFF`. `IL` is `0xE0`.

The shell is `BBR` `0xF0`. CP/M banks 1 to 7 are `BBR` `0x80` through `0xE0`. See [[Nucleus]].

## Pages

[[Home]] · [[Banks]] · [[Flash]] · [[Boot]] · [[Boards]]

## Source

- [Board file](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/targets.md)
- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Section placement](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/sections.md)
