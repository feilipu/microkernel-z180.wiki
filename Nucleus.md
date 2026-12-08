# Nucleus

This is the machine in `src/`. The product shell is `BBR` `0xF0`. CP/M clients are `BBR` `0x80` through `0xE0`. See [[Banks]]. Serve does not switch `BBR`. The product rings are in common RAM at `0xFB00`–`0xFE7F`. The BDOS base is `0xE900`. The standard entry is `0xE906`. `CALL 5` jumps there. A TRAP in a client reads ITC bit 7 and kills that client. A TRAP in the shell kills the shell. `JP 0` in the shell restarts the command loop. NMI at `0x0066` is not handled.

The address table below is the proof image. That image has three client banks. Its shell uses spare `BBR` `0xC0`. Its rings sit in the system bank at `0xC000`. Do not burn from those addresses.

![System image: common memory, the system bank, and a user bank](diagrams/components.svg)

Diagram file: [docs/diagrams/components.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/components.svg)

`CBAR` is `0xF0`. Common Area 1 is one physical copy. In the proof image, `BANK_0` is `BBR` `0x80`. The proof user banks are `0x90`, `0xA0`, and `0xB0`. `0xC0` is the proof shell.

Two writes of `BBR` switch banks. Each write is followed by a load of `SP`. Kernel-mode entry writes neither.

![The two BBR writes, each followed by a load of SP](diagrams/bank-switch.svg)

Diagram file: [docs/diagrams/bank-switch.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/bank-switch.svg)

The product boot is planload. It copies the shell page to physical `0xF0000`. The loader proof copies through common RAM, then writes `BBR` `0x80`. See [[Boot]].

![Flash, the loader, and the first nu_decision](diagrams/boot-path.svg)

Diagram file: [docs/diagrams/boot-path.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/boot-path.svg)

PRT0 enters at the common vector. A task strike clears the timer, maps the bank that holds the ready lists, and sets `in_kernel` before any enable. On the product that bank is the shell.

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

A TCB is 18 bytes at a fixed address in the system bank.

| TCB | Address | Bank |
| --- | --- | --- |
| Disk | `0x0300` | System, `BBR` `0x80`. |
| A | `0x0312` | `0x90`. ASCI0 is bound here. |
| B | `0x0324` | `0xA0`. ASCI1 is bound here. |
| C | `0x0336` | `0xB0`. |
| Idle | `0x0348` | System bank. |
| Shell | `0x035A` | Spare bank `0xC0`. |

The disk queue starts at `q_count` `0x0373`.
`Q_SLOTS` is 2.
`q_waiters` is 4 bytes at `0x0376`.
`disk_waiter` is the request in service, at `0x037A`.
A further caller stops in `fail_queue`.
Disk arguments stay with the caller.

Each port has one receive waiter and one transmit waiter.
`wait0` is `0x037C` and `wait_tx0` is `0x0383`.
The block ends at `tx_pend1` `0x038A`.
Each receive ring is 256 bytes and each transmit ring is 128 bytes.
In this proof link the rings sit in the system bank at `0xC000`, `0xC100`, `0xC200`, and `0xC300`.
The four count bytes stay in common memory.
Common code starts at `0xF000`. The proof tail is the symbol in that image's map.
The product rings are common RAM at `0xFB00` through `0xFE7F`.

`z88dk-ticks` moves the DMA bytes.
The host model counts the programmed length.
It does not copy those bytes.

The kernel stack is 128 bytes from `0xFFDE`.
The canary is `0x5A` at `0xFF5D`, and `NEST_LIMIT` is 5.

## Pages

[[Home]] · [[Boot]] · [[Console]] · [[Banks]] · [[Memory]]

## Source

- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
- [Nucleus](https://github.com/feilipu/microkernel-z180/blob/master/src/kernel/nucleus.asm)
- [Plan payload](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/planload.asm)
- [Loader](https://github.com/feilipu/microkernel-z180/blob/master/src/boot/loader.asm)
- [Bank constants](https://github.com/feilipu/microkernel-z180/blob/master/src/kernel/z180.inc)
