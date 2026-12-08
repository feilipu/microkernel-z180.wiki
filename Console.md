# Console

The product assigns a port with `con`. `con p s` attaches ASCI `p` to the shell. `con p n` attaches ASCI `p` to bank `n`. The shell keeps one port. The product has no Ctrl-^ lead-in. See [[Banks]].

The rest of this page is the bank-switch proof. It is not the product and it is not the yash file. In that proof, digit 7 is `BBR` `0xF0`. The yash file uses bank 7 as `BBR` `0x80`.

Ctrl-^ (`0x1E`) then one byte selects the action. Digits 1 to 3 attach a bank. Digits 4 to 7 are consumed when the entry word is zero. `R` relogs the bank that owns this port. A second Ctrl-^ delivers one lead-in.

![Console switch and the per-bank drive row in the bank-switch proof](diagrams/console-switch.svg)

Diagram file: [docs/diagrams/console-switch.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/console-switch.svg)

One port belongs to one bank. ASCI0 starts on bank 1. ASCI1 starts free. The drive row for the calling bank is copied before the disk call. A zero entry is not mounted.

The full rules are the console document. `rom/sc131.bin` does not pack this stage.

The host types Ctrl-^ `2` after four `A` bytes. The banner line `F=` is the count of saved `A` bytes that the flush sent. Under ticks DMA that count is 3. The fourth `A` is already on the wire when the away event is posted. The wire still carries all 32 `A` bytes.

## Pages

[[Home]] · [[Nucleus]] · [[Banks]] · [[Drives]]

## Source

- [Console and disks](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/console-and-disks.md)
- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
