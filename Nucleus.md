# Nucleus

This is the machine in `src/`. The product shell is `BBR` `0xF0`. CP/M clients are `BBR` `0x80` through `0xE0`. See [[Banks]]. Serve does not switch `BBR`. The product rings are in common RAM at `0xFB80`–`0xFE7F`. ASCI0 receive is 128 bytes. The BDOS base is `0xE900`. The standard entry is `0xE906`. `CALL 5` jumps there. A TRAP in a client reads ITC bit 7 and kills that client. A TRAP in the shell kills the shell. `JP 0` in the shell restarts the command loop. NMI at `0x0066` is not handled.

## Address space

`CBAR` is `0xF0`. Logical `0x0000`–`0xEFFF` follows `BBR`. Logical `0xF000`–`0xFFFF` is one common copy at physical `0xFF000`–`0xFFFFF`.

The shell is `BBR` `0xF0`, physical `0xF0000`–`0xFEFFF`. CP/M banks 1 to 7 are `BBR` `0x80`, `0x90`, `0xA0`, `0xB0`, `0xC0`, `0xD0`, and `0xE0`. `BBR` `0x80` is bank 1. There is no system bank.

Ready lists, TCBs, and the disk and console queues sit at `0x0200` in the shell bank. Those labels are `bss_bank0` in `src/kernel/system.asm`. A client store at `0x0200` is that program's TPA. The rings are common RAM. There is no ring at `0xC000`.

| Logical range | Resident |
| --- | --- |
| `0xF000`–`0xFB7F` | ASCI driver, interrupt entry, serve, `task_resume`, `proof_main`, `flash_enter`, and `ccp_reload`. `nu_decision` is in the shell bank. Common code ends at or before `0xFB80`. In the seated map `common_code_end` is `0xFB76`, so 10 bytes remain. |
| `0xFB80`–`0xFBFF` | ASCI0 receive. 128 bytes. |
| `0xFC00`–`0xFC7F` | ASCI0 transmit. 128 bytes. |
| `0xFC80`–`0xFCFF` | `alv_gen`, `port_cache`, and the in-bank bodies. |
| `0xFD00`–`0xFDFF` | ASCI1 receive. 256 bytes. |
| `0xFE00`–`0xFE7F` | ASCI1 transmit. 128 bytes. |
| `0xFF00`–`0xFF32` | BIOS jump table. WBOOT is `0xFF03`. |
| `0xFF5F` | Kernel canary, `0x5A`. |
| `0xFF60`–`0xFFDF` | Kernel stack. 128 bytes. Initial SP is `0xFFE0`. |
| `0xFFE0`–`0xFFFF` | Interrupt table. `I` is `0xFF`. `IL` is `0xE0`. PRT0 is `+0xE4`. ASCI0 is `+0xEE`. ASCI1 is `+0xF0`. |

![Common memory, the shell bank, and a CP/M bank](diagrams/components.svg)

Diagram file: [docs/diagrams/components.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/components.svg)

`task_bbr_system` writes `BBR` `0xF0`. The next instruction is `ld sp, STACK_TOP`. `task_bbr_task` writes the task `BBR`. The next instruction is `ld sp, hl`. Kernel-mode entry writes neither. `shell_svc`, `sys_kill`, and `client_exit` also write `0xF0`. Serve does not write `BBR`.

![The two BBR writes, each followed by a load of SP](diagrams/bank-switch.svg)

Diagram file: [docs/diagrams/bank-switch.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/bank-switch.svg)

The product boot is sector 0, then planload at physical `0x1000`. Planload copies the kernel from physical `0x0F000` to `0xFF000` and the shell page from physical `0x10000` to `0xF0000`. The shell copy stops at `0xFEFFF`. It does not write `BBR` `0x80`. `proof_main` installs `BBR` `0xF0` only, then jumps to `nu_decision`. See [[Boot]].

![Sector 0, the plan payload, and the first nu_decision](diagrams/boot-path.svg)

Diagram file: [docs/diagrams/boot-path.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/boot-path.svg)

PRT0 increments `tick_count` in common memory. A task strike then maps the shell bank and loads the kernel stack before serve reads TCR and TMDR0L. Interrupts stay off until that read. A strike that finds `in_kernel` already set does not write a TCB and does not write `BBR`. `NEST_LIMIT` is 5.

![PRT0 through the decision and back](diagrams/tick-path.svg)

Diagram file: [docs/diagrams/tick-path.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/tick-path.svg)

The procedures stay in the method document. This page also records the sizes.

## Sizes and times

The clock is 36.864 MHz.
The PRT counts that clock divided by 20.
Reload 7199 makes one tick 7200 counts.
That period is 144000 T-states and 256 Hz.
One tick is 3.90625 ms.
One 8N2 character at 115200 baud is 3520 T-states, which is 95.5 µs.

| Priority | Band | Who runs |
| --- | --- | --- |
| 3 | Highest task | The monitor. Hardware service stays above every task. |
| 2 | Disk | The one disk thread. |
| 1 | Client | CP/M tasks. Round-robin stays inside this list. |
| 0 | Idle | Idle executes `HALT`. |

`nu_decision` walks `READY3` at `0x021E` down to `READY0` at `0x0200`.
Each list is 10 bytes.
The count is +0, the round-robin index is +2, and the end marker is +4.
The marker value is `0xFFFF`.
A list item is 10 bytes: value, next, previous, owner, and list.
A blocked task leaves its list, and a wake inserts it at the tail.
`select_next` stores that list's next owner in `pxCurrentTCB` before the state byte is read. Resume and `fail_spin` take the TCB from that word. A chain search leaves `HL` on the link word.

A TCB is 18 bytes in the shell bank. The bank column is the bank that task runs in. Boot binds ASCI0 to the shell and leaves ASCI1 unbound.

| TCB | Address | Runs in |
| --- | --- | --- |
| Disk | `0x0228` | Shell, `BBR` `0xF0`. Priority 2. |
| A | `0x023A` | Bank 1, `BBR` `0x80`. |
| B | `0x024C` | Bank 2, `BBR` `0x90`. |
| C | `0x025E` | Bank 3, `BBR` `0xA0`. |
| D | `0x0270` | Bank 4, `BBR` `0xB0`. |
| E | `0x0282` | Bank 5, `BBR` `0xC0`. |
| F | `0x0294` | Bank 6, `BBR` `0xD0`. |
| G | `0x02A6` | Bank 7, `BBR` `0xE0`. |
| Idle | `0x02B8` | Shell, `BBR` `0xF0`. Priority 0. |
| Shell | `0x02CA` | Shell, `BBR` `0xF0`. Priority 3. |

`PORT_TASK0` is `0x02DC`. `PORT_TASK1` is `0x02DE`.

| Word | Address | Bytes |
| --- | --- | --- |
| `SHELL_FROM` | `0x02E0` | 2 |
| `SHELL_RAN` | `0x02E2` | 1 |
| `q_count` | `0x02E3` | 1 |
| `q_head` | `0x02E4` | 1 |
| `q_tail` | `0x02E5` | 1 |
| `q_waiters` | `0x02E6` | 4 |
| `disk_waiter` | `0x02EA` | 2 |
| `cq0_head` | `0x02EC` | 2 |
| `cq1_head` | `0x02EE` | 2 |
| `conin_port` | `0x02F0` | 1 |
| `wait_tx0` | `0x02F1` | 2 |
| `wait_tx1` | `0x02F3` | 2 |
| `SHELL_WAIT` | `0x02F5` | 1 |
| `CLIENT_HAVE` | `0x02F6` | 7 |
| `disk_hold` | `0x02FD` | 1 |
| `disk_want` | `0x02FE` | 1 |

`Q_SLOTS` is 2.
`disk_waiter` is the request in service.
`CODE_ORIGIN` is `0x0400`.
The bytes from `0x02FF` through `0x03FF` are the pad up to that origin.

ASCI0 receive is 128 bytes. ASCI1 receive is 256 bytes. Each transmit ring is 128 bytes.
The four buffers are the common ranges in the address table above.
`common_code_end` is the symbol in `build/images/product/system.map`. In the seated map it is `0xFB76`.

`z88dk-ticks` moves the DMA bytes.
The host model counts the programmed length.
It does not copy those bytes.

The kernel stack is 128 bytes, `0xFF60` through `0xFFDF`. Initial SP is `0xFFE0`.
A push writes the two bytes below SP, so that address is the first byte the stack leaves untouched.
The canary is `0x5A` at `0xFF5F`, and `NEST_LIMIT` is 5.

## Pages

[[Home]] · [[Boot]] · [[Console]] · [[Banks]] · [[Memory]]

## Source

- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
- [Nucleus](https://github.com/feilipu/microkernel-z180/blob/master/src/kernel/nucleus.asm)
- [Sector 0](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/bootrom.asm)
- [Plan payload](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/planload.asm)
- [Bank constants](https://github.com/feilipu/microkernel-z180/blob/master/src/kernel/z180.inc)
