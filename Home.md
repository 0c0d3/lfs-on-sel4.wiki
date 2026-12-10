# lfs-on-sel4 — Project Wiki (Single Page)

> Single-page project wiki (English).  
> Project: **lfs-on-sel4** (0c0d3) — LFS-class Linux userspace on the seL4 microkernel (no Linux kernel, no Linux guest VM).  
> Local workspace (source of this wiki): `/home/e/Documentos/Proyecto predeterminado/lfs-on-sel4`  
> Repository: `https://github.com/0c0d3/lfs-on-sel4` (branch `master`)  
> ISO (local): `/home/e/Documentos/Proyecto predeterminado/lfs-on-sel4/dist/lfs-on-sel4.iso` (30 MB)

---

## 1. Project Goal

Build and demonstrate a **real LFS-class Linux userspace** running on the **seL4 microkernel**:

- **Target chain:** `QEMU hardware -> seL4 microkernel -> root task / Linux ABI personality (userspace) -> /sbin/init (busybox, static Linux ELF) -> shell/userspace/graphical session`
- **Core idea:** implement a Linux ABI personality in seL4 userspace (syscalls, process model, VFS/dev/proc, signals/futex, IPC/sockets, device drivers) over seL4 capabilities.
- **Constraints (thesis):** no Linux kernel, no Linux guest VM on seL4, free/modifiable software only, virtio devices (`virtio-blk/net/gpu/input`), no proprietary NVIDIA driver.
- **Evidence standard:** a milestone is considered done only with reproducible command/script, QEMU serial log, and screenshot/GIF for visual milestones, with clear pass/fail output.

**What this is not:** not "compile a distro on seL4" as the main route, and not a Linux VM hosted by seL4.

---

## 2. Current Status (Factual)

### Real / evidenced
- **Verified seL4 baseline boot in QEMU** (sel4test image path): baseline logs/screenshots/GIF exist in `evidence/`.
  - `evidence/sel4-baseline-qemu.log` (170K), `evidence/sel4-baseline-screenshot.png`, `evidence/sel4-baseline.gif`
  - `evidence/sel4-second-build-green.log` (165K)
  - `evidence/vm-proof-final.log` records `143/144 tests passed`, `*** FAILURES DETECTED ***` (same size as baseline qemu log in this workspace snapshot).
- **Real QEMU/seL4 boot serial capture (packaged sel4test image):** `evidence/sel4-boot-real.log` (7.8K) shows seL4 booted to sel4test and ended with `Test suite passed. 2 tests passed. 0 tests disabled.` / `All is well in the universe` (terminated by timeout). `evidence/sel4-boot-real-virtio.log` is the virtio-attached QEMU run.
  - Important: this proves seL4+sel4test booted; **it is not proof** of the LFS personality/userspace/rootfs/GUI/net runtime.
- **Bootable ISO artifact exists:** `dist/lfs-on-sel4.iso` (30 MB), built by `scripts/make-sel4-usb-iso.sh` (GRUB multiboot2, BIOS/UEFI-capable hybrid when `isohybrid` is available).
- **Rootfs CPIO payload exists:** `dist/rootfs.cpio` (2.1M), `build/rootfs/rootfs.cpio`, `build/rootfs-test/rootfs.cpio`.

### Implemented in code (partial, not boot-validated as target runtime)
- M0 POSIX shim + patched personality tests (`src/personality/posix_shim.h`, `src/tests/*_personality.c`).
- M1 Linux personality/loader skeleton (`src/personality/linux_syscall.*`, `linux_errno.h`, `linux_elf.*`, `linux_proc.*`, `src/runtime/sel4_entry.c`).
- Rootfs/CPIO/ELF host path (`scripts/build-rootfs.sh`, `rootfs/init`, `src/runtime/rootfs_cpio.*`, host smoke `src/runtime/elf_load_smoke.c` reported as `ALL OK` in host smoke context).
- Virtio skeletons (`src/virtio/` mmio/pci/blk/gpu/input/net + helpers).
- Graphics/UI/input/net runtime composition and host-rendered demos (`src/runtime/gui_session.*`, `src/graphics/*`, `src/browser/*`, `src/net/*`).

### Not done / not boot-validated (core gaps)
- No proven execution of real Linux userspace `/sbin/init` on seL4.
- No usable graphical desktop session in a running seL4 VM.
- No real seL4 VSpace/CSpace/Untyped DMA allocation + MMIO mapping, virtio transport binding, IRQ/notification wiring for the new runtime.
- No end-to-end real virtio-gpu/input/net runtime session in booted image.
- No real DNS/TCP/TLS runtime integration validated; TLS is a stub; HTTPS browser not real.
- No JS/full HTML/CSS/layout engine.

---

## 3. Repository Layout

```text
lfs-on-sel4/
  configs/                  # build/config notes
  docs/                     # thesis/plans/status/evidence notes
  evidence/                 # logs, screenshots, GIFs, snapshots
  rootfs/                   # rootfs staging skeleton (init, etc/inittab, etc.)
  scripts/                  # fetch/integrate/build/run/capture/render/ISO scripts
  src/
    personality/            # POSIX shim + Linux syscall ABI + ELF loader + proc helpers
    runtime/                # seL4 entry skeleton + runtime composition/smokes
    tests/                  # M0 patched personality tests + hello-linux-elf skeleton
    virtio/                 # virtio-mmio/pci/blk/gpu/input/net skeletons
    net/                    # lwip_shim, http_get, tcpip_min, dns_min, tls_stub
    browser/                # mini_browser, html_text, demo renderer
    graphics/               # text_ui, fb_console, UI demo renderer
  build/                    # local build outputs (rootfs/rootfs.cpio, rootfs-test/rootfs.cpio)
  dist/                     # distributable artifacts (ISO, rootfs.cpio, README-ISO.txt)
  README.md
  LICENSE
  THESIS-LICENSE.md
  ISO-FIRST-BUILD-README.txt
```

No top-level Makefile/CMake was observed; workflow is script-driven.

---

## 4. Architecture (Design)

### Intended runtime architecture
- **seL4 kernel** provides isolation/capabilities/scheduling/IPC primitives.
- **Root task / Linux ABI personality** (seL4 userspace) provides Linux-like ABI/services expected by static Linux ELF binaries.
- **Real Linux userland** (LFS-class): musl/busybox/static GNU-Linux ELF binaries, starting with `/sbin/init`.

### Personality/runtime components (code)
- `src/personality/linux_syscall.{h,c}`: syscall dispatch/ABI layer (minimal implemented set documented in M1 notes; unsupported -> `-ENOSYS`).
- `src/personality/linux_elf.{h,c}`: ELF64 LE x86_64 loader/validation and segment mapping callbacks.
- `src/personality/linux_proc.*`: process prep/helpers.
- `src/runtime/sel4_entry.c`: seL4 runtime entry skeleton (guarded by `LFS_ON_SEL4_RUNTIME`).
- `src/runtime/rootfs_cpio.*`: CPIO/rootfs loading helpers.
- `src/virtio/*`: virtio-mmio/pci/blk/gpu/input/net abstractions.
- `src/net/*` + `src/browser/*` + `src/graphics/*`: minimal net/browser/UI composition and host demos.

### Important design boundary
The runtime entry is a guarded skeleton: `src/runtime/sel4_entry.c` is active only under `#ifdef LFS_ON_SEL4_RUNTIME`; without it, it emits a guard marker to prevent accidental "built/validated" claims.

---

## 5. Build / Run / Reproduce

> These are the documented/manual workflows. Some steps depend on external sel4test workspace/toolchain and local binaries.

### 5.1 Prerequisites (typical)
- `qemu-system-x86_64`
- `grub-mkrescue`, `xorriso` (for ISO)
- `cpio`, `gcc`/host toolchain for local smokes
- For sel4test integration/build: sel4test workspace + cmake + ninja + repo toolchain (external/manual)

### 5.2 Run verified sel4test baseline (QEMU)
```bash
scripts/capture-baseline.sh
```
Defaults (script): uses `../sel4-linux-integration/first-build/kernel-x86_64-pc99` and `../sel4-linux-integration/first-build/sel4test-driver-image-x86_64-pc99`, writes log to `evidence/sel4-baseline-qemu.log`.

Manual QEMU shape (from docs):
```bash
qemu-system-x86_64 -machine q35,accel=tcg -cpu Nehalem,-vme,+pdpe1gb,-xsave,-xsaveopt,-xsavec,-fsgsbase,-invpcid,+syscall,+lm,enforce \
  -m 512M -nographic -serial mon:stdio -smp 1 \
  -kernel <kernel-x86_64-pc99> -initrd <sel4test-driver-image-x86_64-pc99>
```

### 5.3 Build bootable ISO
```bash
scripts/make-sel4-usb-iso.sh
```
- Output: `dist/lfs-on-sel4.iso`
- Requires `grub-mkrescue` and `xorriso`.
- Includes GRUB multiboot2 boot of seL4 kernel + sel4test image; also bundles docs/evidence/demo/rootfs payload.
- Notes: current sel4test image does not consume `rootfs.cpio` as a userspace rootfs (an experimental GRUB entry loads it as an extra module only if present).

### 5.4 Build rootfs cpio
```bash
./scripts/build-rootfs.sh --busybox /path/to/busybox --hello /path/to/hello
```
- Stages rootfs in `build/rootfs/` and packs `build/rootfs/rootfs.cpio` (copies to `dist/rootfs.cpio` when created).
- Uses `rootfs/` skeleton and local busybox; no busybox/musl/seL4 download/build performed by script.
- If busybox is missing, staged rootfs is not bootable.

### 5.5 Run VM (generic script)
```bash
scripts/run-lfs-vm.sh --kernel <kernel> --initrd <image> [--disk rootfs.ext2] [--graphic]
```
- Adds virtio-net user networking; optional virtio-blk disk; optional virtio-gpu + GTK.
- If passed the sel4test baseline image, it will boot sel4test (not an LFS desktop).

### 5.6 sel4test M0 integration (manual/external)
- `scripts/fetch-sel4test.sh` (print-only by default; `--doit` requires pinned manifest revision)
- `scripts/integrate-m0-sel4test.sh` (copies shim/tests into sel4test app; may require CMake registration)
- `scripts/build-m0-image.sh` (cmake+ninja, optional simulate)
See: `docs/INTEGRATION.md`, `scripts/m0-manifest.txt`.

---

## 6. ISO Contents / What It Proves

The dist ISO/readme (`dist/README-ISO.txt`) states:
- Contents include: `/boot/kernel-x86_64-pc99`, `/boot/sel4test-driver-image-x86_64-pc99`, `/boot/rootfs.cpio`, `/boot/demo/*`, `/docs/*`, `/evidence/*`, README/LICENSE files.
- Real evidence included: `evidence/sel4-boot-real.log`, `evidence/sel4-boot-real-virtio.log` (seL4 boot + sel4test `2 tests passed, 0 disabled`, `All is well in the universe`).
- Virtio-attached QEMU run attached virtio-net/blk/gpu devices but **does not prove** sel4test exercised virtio drivers.

**The ISO is not:**
- a complete distro
- Linux kernel / Linux guest VM
- proof of live interactive graphical desktop in seL4 VM
- proof of real in-VM browser loading linuxfoundation.org over real networking
- proof of real TLS/JS/full web engine in seL4

---

## 7. Hardened / Security-Relevant Notes (Implementation Boundaries)

This project has explicit boundaries/validation in code/docs, but it is **not** a validated secure desktop system.

- **Isolation model (design):** Linux ABI personality runs in seL4 userspace over capabilities; no Linux kernel.
- **Guarded runtime skeleton:** `src/runtime/sel4_entry.c` only active with `LFS_ON_SEL4_RUNTIME`.
- **Syscall ABI boundaries:** minimal syscall set; pointer args minimally validated (`!= NULL`) with explicit note that real runtime must validate against process VSpace; unknown/unimplemented syscalls return `-ENOSYS`.
- **ELF loader checks:** ELF64 LE x86_64 validation; PT_LOAD mapping/copy/zero via callbacks (real VSpace mapping still missing).
- **Virtio code:** explicit MMIO/PCI structures, DMA abstraction, bounds checks in rootfs loader, read-only feature detection, synchronous small request pool; missing real seL4 DMA cache/MMIO/PCI integration, IRQ/event handling, recovery, multi-queue, etc.
- **Network/browser honesty:** `src/net/tls_stub.*` explicitly reports TLS not implemented (no fake TLS). `http_get` rejects HTTPS honestly. Browser/GUI demos are labeled host-rendered/offline/synthetic.
- **No proprietary NVIDIA driver**; virtio-only direction.

---

## 8. Known Limitations / Honest Gaps

- No Linux userspace `/sbin/init` execution on seL4 proven.
- No usable graphical desktop session in VM proven.
- No real in-VM virtio-input/net/GPU integrated session evidence for the new runtime.
- No real networking stack end-to-end in seL4 runtime; no DNS/TCP/TLS runtime integration validated.
- TLS is a stub; no real HTTPS client/cert validation/store.
- No JS engine and no full HTML/CSS/layout/forms/images/fonts browser.
- `evidence/sel4-boot-real.log` is sel4test boot evidence, not LFS personality/rootfs/GUI/net evidence.
- sel4test integration/build scripts are manual/print-only by default and depend on external pinned sel4test workspace/toolchain.

---

## 9. Evidence / Artifacts (Local)

### Boot / VM
- `evidence/sel4-baseline-qemu.log`
- `evidence/sel4-baseline-screenshot.png`
- `evidence/sel4-baseline.gif`
- `evidence/sel4-second-build-green.log`
- `evidence/sel4-boot-real.log`
- `evidence/sel4-boot-real-virtio.log`
- `evidence/sel4-boot-real-console.png` / `.gif`
- `evidence/vm-proof-final.log`
- `evidence/vm-proof.gif` / `evidence/vm-proof-screenshot.png`
- `evidence/vm-proof-m0-integrated.log`
- `evidence/vm-console.png` / `.gif`

### GUI / browser demos (host-rendered/offline)
- `evidence/sel4-ui-framebuffer.png` / `.gif`
- `evidence/sel4-browser-demo.png` / `.gif`
- `evidence/sel4-gui-session.png` / `.gif`
- `evidence/sel4-gui-session-browser.png` / `.gif`
- `evidence/linuxfoundation.org.snapshot.html` (offline snapshot used by demos)

### Dist
- `dist/lfs-on-sel4.iso`
- `dist/rootfs.cpio`
- `dist/README-ISO.txt`

### Status note
- `docs/evidence-notes/STATUS.txt` (`SEL4TEST_PINNED=UNKNOWN`, `UPDATED_UTC=2026-12-09T12:42:12Z`)

---

## 10. License / Provenance

- **Original repo code:** MIT (`LICENSE`, Copyright 2026 0c0d3).
- **Thesis/docs:** CC BY 4.0 (`THESIS-LICENSE.md`).
- **ISO distribution statement (artifact-level):** GPL-2.0 for the first-build ISO distribution by 0c0d3 (per `ISO-FIRST-BUILD-README.txt` / `dist/README-ISO.txt`), while upstream components keep their own licenses and repo source/docs remain MIT/CC BY 4.0 as stated.
- **Upstream components keep upstream licenses** (examples noted in dist/readme): seL4 kernel GPL-2.0; sel4test/userland BSD-2-Clause (upstream); GRUB GPL-3.0+; musl MIT; BusyBox GPL-2.0; LFS material per LFS licensing/attribution.
- **Authorship/attribution:** by 0c0d3 (OpenCode-assisted workflow noted in project docs). Not made by/affiliated with Linux Foundation, seL4 Foundation, Arch Linux, or Linux From Scratch.

---

## 11. Quick Reference (Local)

- Project dir: `/home/e/Documentos/Proyecto predeterminado/lfs-on-sel4`
- ISO: `/home/e/Documentos/Proyecto predeterminado/lfs-on-sel4/dist/lfs-on-sel4.iso`
- Build ISO: `scripts/make-sel4-usb-iso.sh`
- Build rootfs: `./scripts/build-rootfs.sh --busybox /path/to/busybox --hello /path/to/hello`
- Run VM: `scripts/run-lfs-vm.sh --kernel <kernel> --initrd <image> [--disk rootfs.ext2] [--graphic]`
- Baseline capture: `scripts/capture-baseline.sh`
- Main docs: `README.md`, `docs/THESIS.md`, `docs/PHASES.md`, `docs/BUILD-REAL-LFS.md`, `docs/INTEGRATION.md`, `docs/VIRTIO-STATUS.md`, `docs/GUI-STACK.md`