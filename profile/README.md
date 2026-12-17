# MetalliumOS

A mobile operating system written in Rust: a capability microkernel for AArch64 with its drivers, storage, networking and sessions in user space. It targets phones and tablets: touch first, small screens, programs that must not trust each other. It boots today on QEMU `virt`; real boards come through separate board-port repositories.

> **Status: early.** Nothing here is audited, and it has only run on QEMU so far. Each repository states its own limits.

## What it looks like

Captured from QEMU `virt` at 1024×768, on the system as it boots today.

<table>
<tr><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/greeter-setup.png" width="260"><br><sub>First boot: make the administrator</sub></td><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/greeter-login.png" width="260"><br><sub>Log in</sub></td><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/greeter-personalised.png" width="260"><br><sub>Login screen in the last user's look</sub></td></tr>
<tr><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/home.png" width="260"><br><sub>Start screen</sub></td><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/dropdown.png" width="260"><br><sub>Status bar dropdown</sub></td><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/programs.png" width="260"><br><sub>Program list</sub></td></tr>
<tr><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/settings.png" width="260"><br><sub>Settings</sub></td><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/personalise.png" width="260"><br><sub>Personalise</sub></td><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/terminal.png" width="260"><br><sub>Terminal</sub></td></tr>
<tr><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/personalise-light.png" width="260"><br><sub>Light theme</sub></td><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/keyboard-light.png" width="260"><br><sub>On-screen keyboard, light theme</sub></td><td align="center"><img src="https://raw.githubusercontent.com/MetalliumOS/.github/main/profile/images/recents.png" width="260"><br><sub>Recent programs</sub></td></tr>
</table>

## The repositories

| Repository | What it is |
|---|---|
| [Metallium-OS](https://github.com/MetalliumOS/Metallium-OS) | **Start here.** The pieces below pinned together as submodules: one clone builds and runs the system |
| [Metallium-kernel](https://github.com/MetalliumOS/Metallium-kernel) | The kernel: boot, memory, scheduler, capabilities, IPC, IOMMU, plus the system programs, storage, program manager and tools |
| [Metallium-window-service](https://github.com/MetalliumOS/Metallium-window-service) | The desktop: window protocol, compositor with blur and glass, client library, home screen with pages, app drawer and notification shade |
| [Metallium-graphics](https://github.com/MetalliumOS/Metallium-graphics) | Drawing: command lists, the software renderer, surfaces and swapchains, glass, and the Adreno command streams |
| [Metallium-greeter](https://github.com/MetalliumOS/Metallium-greeter) | The login screen: unlock the data volume, first-boot setup, log in, recovery key |
| [Metallium-networking](https://github.com/MetalliumOS/Metallium-networking) | The IP stack, network service, virtio-net driver, HTTP client |
| [Metallium-entropy](https://github.com/MetalliumOS/Metallium-entropy) | The virtio-rng driver that feeds the kernel's random generator |
| [Metallium-os-rock3c](https://github.com/MetalliumOS/Metallium-os-rock3c) | Board port: Radxa ROCK 3C (RK3566) |
| [Metallium-fajita](https://github.com/MetalliumOS/Metallium-fajita) | Board port: OnePlus 6T (SDM845) |

## Try it

You need `qemu-system-aarch64`, a nightly Rust toolchain with the `aarch64-unknown-none-softfloat` target, and `aarch64-linux-gnu-objcopy`.

    git clone --recursive https://github.com/MetalliumOS/Metallium-OS
    cd Metallium-OS
    make run

More in [DEVELOPMENT.md](https://github.com/MetalliumOS/Metallium-kernel/blob/main/DEVELOPMENT.md).

## Licences

The kernel, toolkit, desktop, login screen and user-space repositories are licensed under either Apache-2.0 or MIT, at your option, and contain no GPL code. The two board ports are **GPL-2.0-only**, because their drivers are ported from Linux and U-Boot; each keeps a per-file provenance table.
