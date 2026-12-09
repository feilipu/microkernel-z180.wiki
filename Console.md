# Console

Ctrl-[ (`0x1B`) moves the port that received the key to the next lower started client. Ctrl-] (`0x1D`) moves it to the next higher started client. The shell is in that ring. A client that has not been started is skipped. With no other started client, the key stays where it is and is not delivered.

`cpm` starts a client and returns to the shell prompt. That client stays scheduled with no serial port attached. Console output is kept until a port arrives. Console input yields until a port is bound, then waits for a byte. The `banks` list names that client warm and prints the directory `cpm` mounted. The shell row is `0 shell` while the shell holds ASCI0. The keys enter that client. The shell may be left with no port. When a client exits, or `rmb` clears it, a port it held returns to the shell if the shell holds neither port. The shell then prints `Returned` and a new prompt.

ASCI0 starts on the shell. ASCI1 starts unbound. Each task holds one port. The lamp is on for the shell and off for a client.

There is no `con` command. The shell does not write `BBR` from the command loop. See [[Banks]].

## Pages

[[Home]] · [[Nucleus]] · [[Banks]] · [[Drives]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Method of operation](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/method-of-operation.md)
- [Port walk](https://github.com/feilipu/microkernel-z180/blob/master/src/cpm/tasks.asm)
