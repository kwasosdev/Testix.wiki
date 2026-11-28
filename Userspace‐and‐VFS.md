# Userspace, VFS & `man` System

Testix OS separates system responsibilities across modular user-space components built against **`libsys`**.

## Core Components

- **`/bin/init` (`init/main.cpp`)**: First user process (`PID 2`). Spawns `/bin/shell` and automatically respawns it if the root shell exits.
- **`/bin/shell` (`shell/main.cpp`)**: Interactive command line with built-in commands (`help`, `cd`, `clear`, `ring3`, `exit`) and external program execution from `/bin/<cmd>`.
- **`binutils/`**: Standalone utilities compiled into `/bin/`:
  - `ls` — color-coded directory listing (`blue` = directory, `green` = executable).
  - `cat <file>` — prints file contents.
  - `echo <text> [> file]` — prints text or redirects output to a VFS file.
  - `edit <file>` — interactive line editor (`.save` / `.cancel`).
  - `rm <file>` — deletes a file from VFS.
  - `man [cmd]` — displays system reference manuals from `/etc/man/man-<cmd>`.
  - `uname` — prints OS version and architecture.
  - `kernlang <script.kl>` — executes a Kernlang script.

## Path Resolution

Both the kernel VFS and `libsys` support full relative and parent path resolution (`.`, `..`, leading `/`). For example, running `cd ../../bin` from `/etc/man` resolves directly to `/bin`.
