# Architecture & Memory Map

Testix OS uses a **Higher-Half Monolithic Kernel** with strict hardware isolation (`Ring 0` kernel vs. `Ring 3` user processes) via `x86_64` 4-level paging.

## Virtual Address Space Layout

| Virtual Address Range | Privilege | Description |
| :--- | :--- | :--- |
| `0x0000000000400000` | `Ring 3` | User process flat binary code & `.bss` (`USER_CODE_BASE`) |
| `0x000000007FFF0000` | `Ring 3` | User process stack (8 KiB) + CLI arguments buffer at top |
| `0xFFFF800000000000+` | `Ring 0` | Higher-Half Direct Map (HHDM) for physical memory & framebuffer |
| `0xFFFFFFFF80000000+` | `Ring 0` | Kernel `.text`, `.rodata`, `.data`, and `.bss` |

## Boot Sequence

1. **Limine Bootloader** switches the CPU into 64-bit Long Mode, sets up a linear graphical framebuffer (GOP on UEFI / VBE on BIOS), and loads `initrd.tar` as a module.
2. **`kernel/arch/x86_64/entry.asm`** initializes the kernel stack and jumps to `kmain()`.
3. **Hardware & Memory Init**:
   - `console::init()` & `serial::init()` — sets up the 200-line scrolling terminal and COM1 (`0x3F8`) debug output.
   - `idt_init()`, `gdt_init()`, `tss_init()` — configures Ring 0/Ring 3 segments, `RSP0` privilege stack switching, and interrupt gates.
   - `pmm::init()` & `paging::init()` — initializes the physical page bitmap allocator and HHDM offset.
   - `syscall::init()` — registers `int 0x80` with `DPL=3`.
   - `pic::init()`, `keyboard::init()`, `pit::init(100)` — enables hardware IRQs (100 Hz timer + PS/2 keyboard).
4. **VFS & PID 2 (`init`)**:
   - `vfs::load_tar()` mounts `initrd.tar` into the in-memory VFS.
   - `loader::spawn_file("bin/init")` creates the first Ring 3 address space and launches `/bin/init`.
