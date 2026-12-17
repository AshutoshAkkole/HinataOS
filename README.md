# HinataOS 🏐

A hobby x86 operating system, written from scratch to learn how a computer gets from power-on to running code. Named after Hinata Shōyō: small, but keeps jumping higher.

**Status:** early. A custom bootloader loads a C kernel from a floppy image; the kernel itself is still a stub.

## What's here

| Path | What |
|---|---|
| `bootloader/` | 16-bit real-mode bootloader in assembly (`bootloader.asm`) and its linker script |
| `kernel/` | C kernel entry, a second-sector assembly stage and the kernel linker script |
| `Makefile` | builds both and writes them into a 1.44 MB floppy image |
| `.bochsrc`, `.gdbinit`, `gdb_init_real_mode.txt` | debugger setup for Bochs and GDB in real mode |

## Build and run

Needs `nasm`, a cross `gcc`/`ld` for i386, and QEMU or Bochs.

```bash
make all        # bootloader + kernel → disk.img
make qemu       # boot in QEMU, paused, GDB stub on :26000
make bochs      # boot in the Bochs debugger
make qemu-real-mode   # QEMU + GDB set up for 16-bit real mode
```

## Roadmap

- [x] Bootloader that loads the kernel from disk
- [ ] Switch to 32-bit protected mode (GDT)
- [ ] VGA text output
- [ ] Interrupts (IDT) and keyboard input
- [ ] Memory management
