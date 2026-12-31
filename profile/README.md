# MetalliumOS

A mobile operating system written in Rust: a capability microkernel for AArch64 with its drivers, storage, networking and sessions in user space. It targets phones and tablets: touch first, small screens, programs that must not trust each other. The system is not tied to one device. It boots on QEMU `virt` and, through a board port, on a phone (display, touch, storage, the Adreno GPU with a GPU compositor, the camera, and Wi-Fi with DHCP, DNS and HTTPS are working there; audio is experimental and mobile data is not done); a second port, for a single-board computer, is parked for now.

> **Status: early.** Nothing here is audited. Each repository states its own limits.

## The repositories

| Repository | What it is |
|---|---|
| [MetalliumOS](https://github.com/MetalliumOS/MetalliumOS) | **Start here.** The pieces below pinned together as submodules: one clone builds and runs the system |
| [Metallium-kernel](https://github.com/MetalliumOS/Metallium-kernel) | The kernel: boot, memory, scheduler, capabilities, IPC, IOMMU, plus the system programs, storage, program manager and tools |
| [Metallium-window-service](https://github.com/MetalliumOS/Metallium-window-service) | The desktop: window protocol, compositor, the apps' UI toolkit, start screen with tiles, status bar and notification shade, lock and login screen, and apps |
| [Metallium-graphics](https://github.com/MetalliumOS/Metallium-graphics) | Drawing: command lists, the software renderer, surfaces and swapchains, glass, and the Adreno command streams |
| [Metallium-networking](https://github.com/MetalliumOS/Metallium-networking) | The IP stack, network service, virtio-net driver, HTTP client, TLS and the Wi-Fi (802.11/WPA2) stack |
| [Metallium-entropy](https://github.com/MetalliumOS/Metallium-entropy) | The virtio-rng driver that feeds the kernel's random generator |
| [Metallium-std](https://github.com/MetalliumOS/Metallium-std) | Rust's standard library for MetalliumOS apps |
| [Metallium-camera](https://github.com/MetalliumOS/Metallium-camera) | The camera stack |
| [MetalliumOS-rock3c](https://github.com/MetalliumOS/MetalliumOS-rock3c) | Board port: a single-board computer (parked) |
| [Metallium-fajita](https://github.com/MetalliumOS/Metallium-fajita) | Board port: the phone (SDM845) |

## Try it

You need `qemu-system-aarch64`, a nightly Rust toolchain with the `aarch64-unknown-none-softfloat` target, and `aarch64-linux-gnu-objcopy`.

    git clone --recursive https://github.com/MetalliumOS/MetalliumOS
    cd MetalliumOS
    make run

More in [DEVELOPMENT.md](https://github.com/MetalliumOS/Metallium-kernel/blob/main/DEVELOPMENT.md).

## Licences

The kernel, graphics, desktop (with its login screen) and user-space repositories are licensed under either Apache-2.0 or MIT, at your option, and contain no GPL code. The two board ports are **GPL-2.0-only**, because their drivers are ported from Linux and U-Boot; each keeps a per-file provenance table.
