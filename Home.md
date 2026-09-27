<html><body>
<!--StartFragment--><html><head></head><body><h1>pasinux Wiki</h1>
<p>A from-scratch x86 kernel in C and assembly, built two ways: a hosted userspace <strong>simulator</strong> for fast iteration on kernel logic, and a real <strong>freestanding kernel</strong> that boots on bare metal (well, QEMU/VirtualBox metal), runs preemptively, talks to the network, and persists files to a real disk via FAT12.</p>
<p>Repo: <a href="https://github.com/lekovicpavle13-lgtm/pasinux">lekovicpavle13-lgtm/pasinux</a></p>
<hr>
<h2>The two builds</h2>

  | Hosted simulator | Freestanding kernel
-- | -- | --
Binary | kernel_sim (+ kernel_gui.exe) | kernel.pe → pasinux.img
Runs on | Any host with gcc | QEMU, real x86 hardware, or Oracle VirtualBox (via a converted disk image)
Purpose | Fast iteration on memory manager, scheduler, driver registry, IPC | The real kernel: boot sector, protected mode, interrupts, paging, drivers, filesystem
Toolchain | gcc, make | nasm, python3, a 32-bit MinGW cross-compiler (i686-w64-mingw32-gcc) + ld -m i386pe, qemu-system-i386


<hr>
<h2>Boot process (freestanding)</h2>
<ol>
<li><strong><code>boot/boot.asm</code></strong> — 16-bit BIOS boot sector at <code>0x7C00</code>: sets up segments, loads the kernel via <code>INT 0x13</code>, enables A20, installs a minimal GDT, switches to 32-bit protected mode.</li>
<li><strong><code>boot/entry.asm</code></strong> — zeroes <code>.bss</code>, builds identity + higher-half page tables, enables paging, jumps to <code>kmain</code> at its higher-half address.</li>
<li><strong><code>kmain()</code></strong> brings up serial → VGA (with self-test) → heap → GDT → TSS → IDT → IRQ table → scheduler → driver registry → PCI scan.</li>
<li><strong>ATA + FAT12</strong> — mounts the volume, reads back <code>KERNEL.BIN</code> end-to-end across 83 clusters, runs a create → write → read → verify → <code>mkdir</code> → delete self-test round-trip.</li>
<li><strong>Ring-3 demo</strong> — allocates kernel + user stacks, calls <code>launch_ring3()</code>, exercises the GDT/TSS/syscall path.</li>
<li><strong>PIT heartbeat check</strong> — confirms <code>timer_ticks()</code> is actually advancing.</li>
<li>If an <strong>RTL8139</strong> is present, brings up Ethernet/ARP/TCP on top of it.</li>
<li>Spawns three demo processes (<code>init</code>, <code>worker</code>, <code>idle-demo</code>).</li>
<li>Drops into the <strong>interactive VGA shell</strong>.</li>
</ol>
<hr>
<h2>Running on Oracle VirtualBox</h2>
<p><code>pasinux.img</code> (the flat boot-sector + kernel image <code>mkimage.py</code> produces) can be converted to a VirtualBox-native disk and attached as a real virtual hard disk instead of running under QEMU:</p>
<pre><code class="language-sh">VBoxManage convertfromraw pasinux.img pasinux.vdi --format VDI
VBoxManage createvm --name pasinux --ostype Other --register
VBoxManage storagectl pasinux --name "IDE" --add ide
VBoxManage storageattach pasinux --storagectl "IDE" --port 0 --device 0 \
    --type hdd --medium pasinux.vdi
VBoxManage modifyvm pasinux --boot1 disk --memory 64
VBoxManage startvm pasinux
</code></pre>
<p>This exercises the ATA driver and FAT12 filesystem outside of QEMU's IDE emulation, and was the first time pasinux booted through a different BIOS/virtualization stack.</p>
<hr>
<h2>Building</h2>
<pre><code class="language-sh">cd Kernel

# Hosted simulator
make            # kernel_sim
make run        # smoke-test demo

# Win32 GUI (needs MinGW/Windows)
make gui
make run-gui

# Sanitizers
make sanitize
./kernel_sim_san

# Freestanding kernel — needs a MinGW cross-compiler, see note below
make image CC=i686-w64-mingw32-gcc
make qemu
</code></pre>
<blockquote>
<p><strong>Toolchain note:</strong> <code>boot/entry.asm</code>, <code>arch/isr.asm</code>, and <code>user/user_start.asm</code> are assembled with <code>nasm -f win32</code> (COFF, underscore-prefixed symbols like <code>_kmain</code>). The freestanding C sources must be compiled with a matching 32-bit MinGW cross-compiler — a plain Linux <code>gcc</code> compiles cleanly but fails at the <strong>link</strong> step with misleading "undefined reference" errors, because it silently produces ELF objects with unprefixed symbols instead.</p>
</blockquote>
<p>Other QEMU targets: <code>qemu-vga</code>, <code>qemu-sdl</code>, <code>qemu-debug</code> (logs to file), <code>qemu-headless</code> (CI-friendly), <code>qemu-serial</code>.</p>
<hr>
<h2>CI status</h2>
<p>Two jobs in <code>.github/workflows/c-cpp.yml</code>:</p>
<ul>
<li><strong><code>hosted</code></strong> — builds and smoke-tests <code>kernel_sim</code>. Passing.</li>
<li><strong><code>freestanding-image</code></strong> — builds <code>pasinux.img</code> and boots it headless in QEMU, asserting FAT12 mount + write self-test + PIT heartbeat markers in the serial log. <strong>Currently failing</strong> — the job installs <code>gcc-multilib</code> but not a MinGW cross-compiler, so it hits the same ELF/COFF link failure described above.</li>
</ul>
<hr>
<h2>Known gaps / roadmap</h2>
<ul>
<li>MinGW cross-compiler not yet wired into CI (see above)</li>
<li>A stray duplicate <code>drivers/ata.c</code>/<code>ata.h</code> at the repo root duplicates <code>Kernel/drivers/ata.*</code></li>
<li>No per-process address-space isolation — <code>paging_create_pd()</code> exists but isn't wired into process creation, so ring-3 code shares the kernel's page tables</li>
<li>Freestanding scheduler ignores process priority (round-robin only)</li>
<li>FAT12 persistence-marker self-test not yet confirmed to survive a real reboot/power-cycle, only a fresh image build</li>
<li>No nested directories in FAT12 (subdirectories exist, but no files-under-folders yet)</li>
<li>Not yet tested on real hardware, only QEMU and VirtualBox</li>
<li>Text-mode UI planned: overlapping window manager, PS/2 mouse driver, CMOS RTC clock, reusable TUI toolkit (design approved, tracked as an open feature issue)</li>
</ul>
<hr>
<h2>Contributing / security</h2>
<ul>
<li><code>SECURITY.md</code> — vulnerability reporting via GitHub private advisories; scoped to what pasinux actually is (a hobby kernel with no real threat model), but calling out the genuinely untrusted-input parsing paths worth reporting bugs in: the network stack and FAT12.</li>
<li><code>CODE_OF_CONDUCT.md</code> — standard Contributor Covenant.</li>
<li>Currently a one-person project.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># pasinux Wiki

A from-scratch x86 kernel in C and assembly, built two ways: a hosted userspace **simulator** for fast iteration on kernel logic, and a real **freestanding kernel** that boots on bare metal (well, QEMU/VirtualBox metal), runs preemptively, talks to the network, and persists files to a real disk via FAT12.

Repo: [[lekovicpavle13-lgtm/pasinux](https://github.com/lekovicpavle13-lgtm/pasinux)](https://github.com/lekovicpavle13-lgtm/pasinux)

---

## The two builds

| | Hosted simulator | Freestanding kernel |
|---|---|---|
| Binary | `kernel_sim` (+ `kernel_gui.exe`) | `kernel.pe` → `pasinux.img` |
| Runs on | Any host with `gcc` | QEMU, real x86 hardware, or Oracle VirtualBox (via a converted disk image) |
| Purpose | Fast iteration on memory manager, scheduler, driver registry, IPC | The real kernel: boot sector, protected mode, interrupts, paging, drivers, filesystem |
| Toolchain | `gcc`, `make` | `nasm`, `python3`, a **32-bit MinGW cross-compiler** (`i686-w64-mingw32-gcc`) + `ld -m i386pe`, `qemu-system-i386` |

They share the same design for memory management, scheduling, and IPC — the hosted build proves the logic out in an ordinary userspace program; the freestanding build runs the same ideas under real interrupts, real paging, and real hardware I/O.

---

## What's implemented

- **Memory** — freelist heap allocator, static 1 MiB arena, first-fit with splitting/coalescing (`mm/mm.c`, `mm/mm_fs.c`)
- **Scheduling** — priority-tier round-robin (hosted); genuinely preemptive PIT-driven round-robin (freestanding) — priority is currently accepted but ignored on the freestanding side
- **CPU/architecture** — GDT (6 entries), IDT (256 entries / 48 ISRs), TSS, PIC remap + IRQ dispatch, identity + higher-half paging, a minimal `INT 0x80` syscall ABI, and a working ring-3 usermode transition
- **Drivers** — serial (COM1), VGA text mode + shell rendering, PS/2 keyboard, PIT timer, PCI enumeration, RTL8139 NIC, ATA (PIO)
- **Filesystem** — a real FAT12 driver (`fs/fat12.c`) on top of the ATA driver: mount, multi-cluster read/write, `mkdir`, delete, all exercised by boot-time self-tests
- **Networking** — Ethernet/ARP/IPv4/TCP client + HTTP/1.1 client + a JSON writer, brought up automatically if an RTL8139 is found on the PCI bus
- **IPC** — a priority message queue, exercised end-to-end with a small chess protocol (moves, resigns, draw offers)
- **Interactive VGA shell** — the freestanding kernel's front end (see [[Shell commands](https://github.com/lekovicpavle13-lgtm/pasinux/wiki/_new#shell-commands)](#shell-commands) below)
- **Win32 GUI** — an optional native control panel (`kernel_gui.exe`) wrapping the hosted simulator

---

## Shell commands

Once the freestanding kernel boots, it drops into a shell on the VGA console:

| Command | What it does |
|---|---|
| `help` | List available commands |
| `ps` | Current process + context-switch/tick counts |
| `mm` | Heap stats |
| `uptime` | Uptime + scheduler tick/switch counts |
| `dump` | `uptime` + `ps` combined |
| `info` | Kernel version, PIT rate, scheduler type, registered drivers |
| `clear` | Clear the VGA screen |
| `echo <text>` | Echo text back |
| `sudo <cmd>` | Runs a command with a "root" banner (no real privilege separation yet) |
| `neofetch` | ASCII banner + system summary |
| `pci` | Re-run the PCI bus scan |
| `netstat` | RTL8139 status |
| `arp` | Print the ARP cache (serial console) |
| `ls` | List the FAT12 root directory |
| `cat <file>` | Print a file from the FAT12 volume |
| `touch <file>` | Create an empty file |
| `write <file> <text>` | Create/overwrite a file |
| `mkdir <dir>` | Create a real FAT12 subdirectory |
| `rm <file>` | Delete a file or directory |

---

## Boot process (freestanding)

1. **`boot/boot.asm`** — 16-bit BIOS boot sector at `0x7C00`: sets up segments, loads the kernel via `INT 0x13`, enables A20, installs a minimal GDT, switches to 32-bit protected mode.
2. **`boot/entry.asm`** — zeroes `.bss`, builds identity + higher-half page tables, enables paging, jumps to `kmain` at its higher-half address.
3. **`kmain()`** brings up serial → VGA (with self-test) → heap → GDT → TSS → IDT → IRQ table → scheduler → driver registry → PCI scan.
4. **ATA + FAT12** — mounts the volume, reads back `KERNEL.BIN` end-to-end across 83 clusters, runs a create → write → read → verify → `mkdir` → delete self-test round-trip.
5. **Ring-3 demo** — allocates kernel + user stacks, calls `launch_ring3()`, exercises the GDT/TSS/syscall path.
6. **PIT heartbeat check** — confirms `timer_ticks()` is actually advancing.
7. If an **RTL8139** is present, brings up Ethernet/ARP/TCP on top of it.
8. Spawns three demo processes (`init`, `worker`, `idle-demo`).
9. Drops into the **interactive VGA shell**.

---

## Running on Oracle VirtualBox

`pasinux.img` (the flat boot-sector + kernel image `mkimage.py` produces) can be converted to a VirtualBox-native disk and attached as a real virtual hard disk instead of running under QEMU:

```sh
VBoxManage convertfromraw pasinux.img pasinux.vdi --format VDI
VBoxManage createvm --name pasinux --ostype Other --register
VBoxManage storagectl pasinux --name "IDE" --add ide
VBoxManage storageattach pasinux --storagectl "IDE" --port 0 --device 0 \
    --type hdd --medium pasinux.vdi
VBoxManage modifyvm pasinux --boot1 disk --memory 64
VBoxManage startvm pasinux
```

This exercises the ATA driver and FAT12 filesystem outside of QEMU's IDE emulation, and was the first time pasinux booted through a different BIOS/virtualization stack.

---

## Building

```sh
cd Kernel

# Hosted simulator
make            # kernel_sim
make run        # smoke-test demo

# Win32 GUI (needs MinGW/Windows)
make gui
make run-gui

# Sanitizers
make sanitize
./kernel_sim_san

# Freestanding kernel — needs a MinGW cross-compiler, see note below
make image CC=i686-w64-mingw32-gcc
make qemu
```

> **Toolchain note:** `boot/entry.asm`, `arch/isr.asm`, and `user/user_start.asm` are assembled with `nasm -f win32` (COFF, underscore-prefixed symbols like `_kmain`). The freestanding C sources must be compiled with a matching 32-bit MinGW cross-compiler — a plain Linux `gcc` compiles cleanly but fails at the **link** step with misleading "undefined reference" errors, because it silently produces ELF objects with unprefixed symbols instead.

Other QEMU targets: `qemu-vga`, `qemu-sdl`, `qemu-debug` (logs to file), `qemu-headless` (CI-friendly), `qemu-serial`.

---

## CI status

Two jobs in `.github/workflows/c-cpp.yml`:

- **`hosted`** — builds and smoke-tests `kernel_sim`. Passing.
- **`freestanding-image`** — builds `pasinux.img` and boots it headless in QEMU, asserting FAT12 mount + write self-test + PIT heartbeat markers in the serial log. **Currently failing** — the job installs `gcc-multilib` but not a MinGW cross-compiler, so it hits the same ELF/COFF link failure described above.

---

## Known gaps / roadmap

- MinGW cross-compiler not yet wired into CI (see above)
- A stray duplicate `drivers/ata.c`/`ata.h` at the repo root duplicates `Kernel/drivers/ata.*`
- No per-process address-space isolation — `paging_create_pd()` exists but isn't wired into process creation, so ring-3 code shares the kernel's page tables
- Freestanding scheduler ignores process priority (round-robin only)
- FAT12 persistence-marker self-test not yet confirmed to survive a real reboot/power-cycle, only a fresh image build
- No nested directories in FAT12 (subdirectories exist, but no files-under-folders yet)
- Not yet tested on real hardware, only QEMU and VirtualBox
- Text-mode UI planned: overlapping window manager, PS/2 mouse driver, CMOS RTC clock, reusable TUI toolkit (design approved, tracked as an open feature issue)

---

## Contributing / security

- `SECURITY.md` — vulnerability reporting via GitHub private advisories; scoped to what pasinux actually is (a hobby kernel with no real threat model), but calling out the genuinely untrusted-input parsing paths worth reporting bugs in: the network stack and FAT12.
- `CODE_OF_CONDUCT.md` — standard Contributor Covenant.
- Currently a one-person project.
