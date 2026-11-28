# Building & Running in QEMU

## Prerequisites

- **Arch Linux**: `sudo pacman -S base-devel nasm xorriso limine edk2-ovmf qemu-system-x86`
- **Ubuntu / Debian**: `sudo apt install build-essential nasm xorriso ovmf qemu-system-x86 git`
- **Fedora**: `sudo dnf install gcc-c++ nasm xorriso edk2-ovmf qemu-system-x86 git`
- **macOS (Homebrew)**: `brew install x86_64-elf-gcc nasm xorriso limine qemu`

## Build Commands

```bash
# Build bootable UEFI + BIOS ISO image (testix.iso)
make

# Run in QEMU with UEFI (OVMF)
make run-efi

# Run in QEMU with Legacy BIOS
make run-bios

# Clean build artifacts and compiled binaries
make clean
```
