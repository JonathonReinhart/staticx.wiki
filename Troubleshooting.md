Staticx is a young project, and it has to do weird things to work. Thus, you might will run into trouble.

If your program is crashing due to GLIBC symbol issues, or segfaults:

The first step in troubleshooting staticx is to use the `--debug` flag when building:

```
$ staticx --debug myprog myprog.sx
```
That will:
- Set loglevel to DEBUG while building the program
- Use a debug build of the bootloader, which:
  - Adds debug output
  - Includes dwarf debugging

Please include all debug output in your issue.

If your program segfaults, you can run it under GDB:

Before giving the `r` command, can you give [`set follow-fork-mode child`](https://sourceware.org/gdb/onlinedocs/gdb/Forks.html) so GDB follows the child process?

```
$ gdb --args ./staticx
set follow-fork-mode child
r
(segfault)
bt -full
```