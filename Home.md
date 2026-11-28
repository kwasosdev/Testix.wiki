# Testix OS Wiki

Welcome to the official documentation for **Testix OS** — a modular 64-bit (`x86_64`) operating system written in C++20 and Assembly, booted via the Limine protocol.

## Documentation Pages

1. **[Architecture & Memory Map](Architecture.md)** — Higher-half kernel layout, GDT/IDT/TSS, 4-level paging, and preemptive multitasking.
2. **[Syscall ABI (`int 0x80`)](Syscalls-ABI.md)** — Complete reference of kernel system calls, register conventions, and Ring 3 argument passing.
3. **[Userspace, VFS & `man` System](Userspace-and-VFS.md)** — How `init`, `shell`, `libsys`, `binutils`, and the in-memory `ustar` VFS work together.
4. **[Kernlang Scripting Guide](Kernlang.md)** — Syntax and commands for writing `.kl` automation scripts.
5. **[Building & Running in QEMU](Building-and-QEMU.md)** — Dependencies and build instructions for Linux and macOS (UEFI & Legacy BIOS).