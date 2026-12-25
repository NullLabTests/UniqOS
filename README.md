# UniqOS

**A from-scratch x86_64 operating system: custom kernel, drivers, TCP/IP stack, graphical desktop, and basic web browser.**

UniqOS is a small hobby/research operating system written in C and x86_64
assembly. It boots via GRUB/Multiboot2 into a 1024x768 framebuffer, runs a
cooperative scheduler, initializes VirtIO networking, and provides a windowed
desktop with a terminal, editor, file manager, system monitor, and HTTP
browser. It is not a Linux distribution or a BSD fork.

<p align="center">
  <img src="assets/logo.jpg" alt="UniqOS logo" width="320">
</p>

## Status

Experimental research prototype. The codebase is roughly 8,000 lines and
demonstrates a working vertical slice, not a production or POSIX-compatible
OS. It was developed as an experiment in AI-assisted systems
programming: an LLM supplied substantial code generation under human design,
integration, and manual verification. It is not a benchmark of autonomous
agent frameworks and has no automated test suite. See
[Current Limitations](#current-limitations) for the concrete constraints.

---

## Screenshots

### Booting to Desktop
The OS boots from GRUB into a 1024x768 framebuffer with a fully functional GUI desktop environment including a bottom panel and window manager.
<p align="center">
  <img src="assets/01_boot.jpg" alt="UniqOS Booting to Desktop" width="600">
</p>

### Original Tag-Stripped Browser
An early iteration of the browser — HTTP GET requests fetch web pages and display them with simple tag-stripping (no formatting).
<p align="center">
  <img src="assets/03_browser.jpg" alt="Original tag-stripped browser displaying example.com" width="600">
</p>

### Editor with Line Numbers
A code editor window with line numbers, blue focused area, white cursor, and typed text input — all rendered in the custom GUI.
<p align="center">
  <img src="assets/04_editor.jpg" alt="Editor showing typed 'hello world'" width="600">
</p>

### File Manager
A graphical file manager that lists files in the VFS with colored titlebar and proper window management.
<p align="center">
  <img src="assets/05_fileman.jpg" alt="File Manager showing directory listing" width="600">
</p>

---

## Video Demos

**System monitor** — real-time memory and process info (autoplays inline):

![System monitor](assets/demo.webp)

[▶ Open with controls (mp4)](https://raw.githubusercontent.com/NullLabTests/UniqOS/master/assets/demo.mp4)

**Desktop walkthrough** — multiple windows, browser, and apps (autoplays inline):

![Desktop walkthrough](assets/demo2.webp)

[▶ Open with controls (mp4)](https://raw.githubusercontent.com/NullLabTests/UniqOS/master/assets/demo2.mp4)

---

## Technical Architecture

UniqOS is a from-scratch x86_64 operating system with approximately **8,000 lines of source code** across C, assembly, and headers.

### Boot & Kernel
| Component | Description |
|---|---|
| **Boot** | GRUB/Multiboot2 -> 32-bit entry and long-mode setup in `boot.S` (plus a reference `boot32.S`) |
| **Memory** | Physical Memory Manager (PMM) + Virtual Memory Manager (VMM) with paging |
| **Heap** | Custom `kmalloc`/`kfree` allocator for kernel objects |
| **Interrupts** | IDT, PIC, PIT (100Hz timer), syscall gate |
| **Scheduler** | Cooperative multitasking with `thread_create`/`scheduler_yield` |

### Drivers
| Component | Description |
|---|---|
| **Display** | 1024x768 32-bit framebuffer via VESA/VBE (GRUB provides mode) |
| **Keyboard** | PS/2 scancode handling with keyboard mouse mode (Ctrl+M) |
| **Mouse** | Absolute positioning via VirtualBox extension-less mouse mode |
| **NIC** | `virtio_net` — paravirtualized network adapter, interrupt-driven |
| **PCI** | PCI bus enumeration for device discovery |

### Network Stack (custom TCP/IP subset)
| Component | Description |
|---|---|
| **Ethernet** | Raw frame TX/RX via virtio |
| **ARP** | Address Resolution Protocol — resolves IP->MAC, caches entries |
| **IP** | Internet Protocol — packet routing, checksums |
| **ICMP** | Ping support (echo request/reply) |
| **TCP** | Basic state machine — SYN/SYN-ACK/ACK, `tcp_send`/`tcp_close`, sequence tracking |
| **DNS** | UDP-based DNS resolution with callback |
| **HTTP** | HTTP 1.0 GET requests, chunked header parsing, fetch callback |

### GUI & Windowing
| Component | Description |
|---|---|
| **Window Manager** | z-ordered windows with titlebars, close/minimize buttons |
| **Font Renderer** | PSF font with styled output (`display_put_char_styled`) — bold synthesis, italic slant, underline |
| **Desktop** | Bottom panel with app launch buttons, task switching |

### Applications
| App | Description |
|---|---|
| **Browser** | HTML parser -> CSS style mapping -> Flow layout engine -> Styled renderer -> Clickable link map. Fetches via HTTP/1.0. |
| **Terminal** | Framebuffer terminal emulator with command shell |
| **Editor** | Multi-line text editor with line numbers |
| **File Manager** | Directory listing with VFS backend |
| **SysMon** | Live system monitor (memory, uptime) |

---

## Current Limitations
- **Browser**: No HTTPS/TLS, no JavaScript, no external CSS, limited HTML5 support
- **Network**: NAT only (no bridge), DHCP not implemented (static IP 10.0.2.15)
- **Storage**: No persistent filesystem (VFS is in-memory only)
- **Graphics**: No hardware acceleration, software rendering only
- **Scheduler**: Cooperative only — no preemption, no SMP
- **Testing**: No automated test suite; verification is manual via VirtualBox/QEMU boot runs

---

## Building and Running

### Prerequisites
- `clang-21` (LLVM/Clang cross-compiler targeting x86_64-none-elf)
- `ld.bfd` (GNU ld)
- `xorriso` (for ISO creation)
- `VirtualBox` or `QEMU` (for running)

### Build
```bash
cd x86_64
make iso      # Build optimized release ISO
make debug    # Build with debug symbols (Og -g)
```

### Run (VirtualBox)
```bash
make run-vbox   # Builds ISO and starts "UniqOS" VM
```

Or manually:
1. Create a VM named "UniqOS" with:
   - Type: Other, Version: Other/Unknown (64-bit)
   - Memory: 512MB+
   - Network: NAT
   - Storage: Attach `uniqos.iso`

### Run (QEMU)
```bash
make run-qemu   # Builds and runs with serial output
```

### Controls
| Key | Action |
|---|---|
| `Ctrl+Shift` | Toggle keyboard mouse mode |
| `h`/`j`/`k`/`l` | Move mouse left/down/up/right (in mouse mode) |
| `Space`/`Enter` | Left click (in mouse mode) |
| `Ctrl+T` | New terminal |
| `Ctrl+E` | Open editor |
| `Ctrl+B` | Open browser |
| `Ctrl+F` | Open file manager |
| `Ctrl+M` | Open system monitor |

---

## File Map

```
UniqOS/
├── assets/               # Screenshots and logo for README
├── x86_64/
│   ├── boot.S / boot32.S # Multiboot2 entry and long-mode setup
│   ├── kernel.c          # Main kernel entry point
│   ├── kernel.h          # Kernel API and platform defines
│   ├── Makefile          # Build system (clang-21 cross-compiler)
│   ├── link.ld           # Linker script
│   ├── grub.cfg          # GRUB boot config (1024x768 framebuffer)
│   ├── multiboot2.h      # Multiboot2 structures
│   ├── gdt.c / idt.c     # GDT/IDT setup for protected/long mode
│   ├── pic.c / pit.c     # Interrupt controller and timer
│   ├── pmm.c / vmm.c     # Physical & virtual memory managers
│   ├── heap.c            # Kernel heap allocator
│   ├── scheduler.c       # Cooperative thread scheduler
│   ├── display.c         # Framebuffer drawing primitives
│   ├── font.c            # PSF font renderer (8x16 bitmap)
│   ├── keyboard.c        # PS/2 keyboard driver
│   ├── mouse.c           # PS/2 mouse driver (absolute positioning)
│   ├── pci.c             # PCI bus enumeration
│   ├── virtio_net.c      # VirtIO network adapter driver
│   ├── net.c / arp.c     # Ethernet + ARP layer
│   ├── ip.c / icmp.c     # IP + ICMP (ping) layer
│   ├── tcp.c             # TCP state machine (SYN/SYN-ACK/ACK/DATA/FIN)
│   ├── dns.c             # DNS resolver (UDP, callback-based)
│   ├── http.c            # HTTP 1.0 GET client
│   ├── html_parse.c      # Recursive-descent HTML DOM parser
│   ├── css_minimal.c     # Tag->CSS style mapping (bold, italic, block, etc.)
│   ├── layout.c          # Flow layout engine (word-wrap, margin, block)
│   ├── render.c          # Box renderer (styled text, images, links)
│   ├── link_map.c        # Clickable link rectangle builder
│   ├── browser.c         # Web browser app (history, links, navigation)
│   ├── desktop.c         # GUI desktop (window manager, taskbar)
│   ├── window.c          # Window abstraction (z-order, draw, click)
│   ├── fbterm.c          # Framebuffer terminal emulator
│   ├── shell.c           # Command-line shell
│   ├── editor.c          # Text editor app
│   ├── fileman.c         # File manager app
│   ├── sysmon.c          # System monitor app
│   ├── vfs.c             # Virtual filesystem
│   └── support.c         # String/memory utilities
└── README.md
```

## License
MIT License — see [LICENSE](LICENSE) for details.
