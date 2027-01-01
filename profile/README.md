<div align="center">

# MetalliumOS

**A mobile operating system written in Rust, built on its own capability microkernel.**

[Get started](#get-started) · [Developer portal](https://github.com/MetalliumOS/.github/tree/main/developers#readme) · [Repositories](#repositories) · [Licences](#licences)

</div>

---

MetalliumOS is a complete system for phones and tablets, written from the boot code up: a microkernel for AArch64, with drivers, storage, networking and user sessions running as ordinary, confined programs. It is touch first and designed for apps that must not trust each other.

The system is not tied to one device. It runs on QEMU and, through a board port, on real phone hardware.

> **Status: early.** The system boots and runs apps in the emulator and on a development phone, but nothing here has been audited. Each repository states its own limits.

## Highlights

| | |
|---|---|
| **Microkernel** | Capabilities, IPC, scheduling and memory in the kernel. Nothing else: drivers and services are user tasks behind an IOMMU. |
| **Rust throughout** | Kernel, drivers, services, toolkit and apps. Rust's standard library is ported for apps. |
| **App runtime (MAR)** | Signed packages, declared and user-granted permissions, lifecycle, background tasks, intents, notifications, live tiles. |
| **Its own desktop** | A GPU compositor, a UI toolkit with one system look, a start screen with tiles, an action center, and a lock and login screen. |
| **Its own stacks** | TCP/IP, DHCP, DNS, TLS and Wi-Fi (WPA2); audio; camera; a file system with encryption and multiple users. |

## What works today

| Area | In the emulator | On the phone |
|---|---|---|
| Kernel, storage, sessions, apps | Yes | Yes |
| Display and touch | Yes | Yes, GPU composited |
| Networking | Yes (virtio) | Wi-Fi with DHCP, DNS and HTTPS |
| Camera | n/a | Viewfinder and photos |
| Audio | n/a | Playback and microphone recording |
| Mobile data | n/a | Not done |

## Get started

You need `qemu-system-aarch64`, a nightly Rust toolchain with the `aarch64-unknown-none-softfloat` target, and `aarch64-linux-gnu-objcopy`.

```sh
git clone --recursive https://github.com/MetalliumOS/MetalliumOS
cd MetalliumOS
make run
```

More in [DEVELOPMENT.md](https://github.com/MetalliumOS/Metallium-kernel/blob/main/DEVELOPMENT.md).

## Build apps

Apps are written in Rust against the **Metallium App Runtime (MAR)**. The [developer portal](https://github.com/MetalliumOS/.github/tree/main/developers#readme) has the quick start, the guides and the reference: packages and manifests, the SDK, the UI toolkit, permissions, tiles and icons.

## Repositories

**The system**

| Repository | What it is |
|---|---|
| [MetalliumOS](https://github.com/MetalliumOS/MetalliumOS) | **Start here.** Every piece pinned together as submodules: one clone builds and runs the system |
| [Metallium-kernel](https://github.com/MetalliumOS/Metallium-kernel) | The kernel, the system services, storage, the program manager, the app SDK and the tools |
| [Metallium-window-service](https://github.com/MetalliumOS/Metallium-window-service) | The desktop: window protocol, compositor, UI toolkit, start screen, status bar and action center, lock screen, and the built-in apps |

**Stacks and libraries**

| Repository | What it is |
|---|---|
| [Metallium-graphics](https://github.com/MetalliumOS/Metallium-graphics) | Drawing: command lists, the software renderer, surfaces, blur, and GPU command streams |
| [Metallium-networking](https://github.com/MetalliumOS/Metallium-networking) | The IP stack, the network service, HTTP, TLS and Wi-Fi |
| [Metallium-camera](https://github.com/MetalliumOS/Metallium-camera) | The camera stack and its image processing |
| [Metallium-entropy](https://github.com/MetalliumOS/Metallium-entropy) | The entropy driver that feeds the kernel's random generator |
| [Metallium-std](https://github.com/MetalliumOS/Metallium-std) | Rust's standard library for MetalliumOS apps |

**Board ports**

| Repository | What it is |
|---|---|
| [Metallium-fajita](https://github.com/MetalliumOS/Metallium-fajita) | A phone (SDM845): the first hardware target |
| [MetalliumOS-rock3c](https://github.com/MetalliumOS/MetalliumOS-rock3c) | A single-board computer (parked) |

## Licences

The kernel, graphics, desktop and user-space repositories are licensed under either **Apache-2.0 or MIT**, at your option, and contain no GPL code. The two board ports are **GPL-2.0-only**, because their drivers are ported from Linux and U-Boot; each keeps a per-file provenance table.
