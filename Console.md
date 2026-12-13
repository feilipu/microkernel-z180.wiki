# Console

At the shell, Ctrl-[ (`0x1B`) moves the port that received the key to the next lower started client. Ctrl-] (`0x1D`) moves it to the next higher started client. The shell is in that ring. The key is not delivered to the shell. A client that has not been started is skipped. With no other started client, the key stays where it is.

A client owner receives `0x1B` and `0x1D` as data. `ESC` and `GS` reach the program, including a program that reads BIOS `CONIN`. From a client, Ctrl-\ (`0x1C`) is the step prefix. Ctrl-\ Ctrl-[ steps down. Ctrl-\ Ctrl-] steps up. A lone prefix is consumed and the next byte is delivered.

The BIOS `CONIN` entry is a raw read. It delivers every byte, including `0x1C`, `0x1B`, and `0x1D`, without the prefix. `XMODEM /X0` uses it, so a binary receive completes without moving the port.

`cpm` mounts a client and takes the shell's port, so a mount enters that client. A client without a serial port stays scheduled. Console output for a task with no port is held in a shared 256-byte pool, 128 bytes for each of two detached tasks. A third detached task's output is dropped. The task keeps running. Console input yields until a port is bound, then waits for a byte. The `banks` list names that client warm and prints the directory `cpm` mounted. The shell row is `0 shell` while the shell holds ASCI0. The keys enter that client. The shell may be left with no port. When a client exits, or `rmb` clears it, a port it held returns to the shell if the shell holds neither port. The shell then prints `Returned` and a new prompt.

ASCI0 starts on the shell. ASCI1 starts unbound. Each task holds one port. The lamp is on for the shell and off for a client.

![The port moves with Ctrl-[ and Ctrl-]](diagrams/console-switch.svg)

Diagram file: [docs/diagrams/console-switch.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/console-switch.svg)

There is no `con` command. The shell does not write `BBR` from the command loop. See [[Banks]].

## Pages

[[Home]] · [[Nucleus]] · [[Banks]] · [[Drives]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
- [Port walk](https://github.com/feilipu/microkernel-z180/blob/master/src/cpm/tasks.asm)
