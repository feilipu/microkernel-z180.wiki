# Paths

A leading `/` starts at the root. Any other path starts at the working directory. The shell splits the path on `/`. An empty component is skipped. `.` keeps the current cluster. `..` moves to the parent.

`..` at the root stays at the root. Any other component must be a directory. A failed step restores the old directory.

![Path walk for cd, ls, and cpm](diagrams/path-walk.svg)

Diagram file: [docs/diagrams/path-walk.svg](https://github.com/feilipu/microkernel-z180/blob/master/docs/diagrams/path-walk.svg)

`cd` keeps the new directory. `ls` and `cpm` restore the old directory after they use the result.

`ls` of `.`, `..`, a leading `/`, or a token that contains `/` lists every name in that directory. Any other token is a pattern. No match prints `no file`.

`cp` and `mv` treat `.`, `..`, and any other existing directory as a destination. Each source keeps its raw 11-byte name. A `*` or `?` pattern on `rm`, `cp`, and `mv` stops at the first refused entry. Earlier entries stay done, and the shell prints that name. See [[Shell]].

A bank digit on `cpm` is read before the walk. A bad bank prints `Bank 1-7` or `Bank 0 refused` and does not walk.

## Pages

[[Home]] · [[Shell]] · [[Banks]] · [[Drives]]

## Source

- [Shell document](https://github.com/feilipu/microkernel-z180/blob/master/docs/architecture/monitor.md)
- [Shell source](https://github.com/feilipu/microkernel-z180/blob/master/src/monitor/monitor.asm)
