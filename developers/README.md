# MetalliumOS developer portal

Everything you need to build apps for MetalliumOS with the **Metallium App Runtime (MAR)**: the runtime that packages, starts, confines and supervises programs.

[Quick start](#quick-start) · [How an app works](#how-an-app-works) · [Guides](#guides) · [Reference](#reference) · [Platform development](#platform-development)

> **Status: early.** The API level is 1 and still changes. There is no app store and no hosted documentation yet: the guides below link into the repositories.

## Quick start

1. **Get the system.** Clone and run it in the emulator ([set-up details](https://github.com/MetalliumOS/Metallium-kernel/blob/main/DEVELOPMENT.md)):

   ```sh
   git clone --recursive https://github.com/MetalliumOS/MetalliumOS
   cd MetalliumOS && make run
   ```

2. **Create an app.** `cargo-metallium` is in the kernel repository's `tools/`:

   ```sh
   cargo metallium new hello        # an app crate with a manifest
   cargo metallium build            # builds and signs target/metallium/maps/hello.map
   cargo metallium check            # the system's own package reader checks it
   ```

3. **Describe it.** The manifest says what the app is and what it may ask for:

   ```text
   id = notes
   name = Notes
   version = 1.0.0
   permission = files
   ability = main ui bin/notes
   ```

4. **Run it.** Built packages go into the system image through `METALLIUM_EXTRA_PACKAGES`; see [Developer tooling](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#developer-tooling-toolscargo-metallium).

## How an app works

| Concept | In short |
|---|---|
| **Package** | One signed `.map` file: a manifest, the programs and their resources. |
| **Ability** | An entry point of a package: `ui` (has windows, moves between foreground and background) or `service`. |
| **Permissions** | The manifest is the ceiling. Sensitive ones (camera, photos, notifications, network, location, microphone, contacts) are also asked of the user, who can take any away later. |
| **Confinement** | An app holds only the capabilities it was given: its own storage folder, and the services its permissions name. |
| **Lifecycle** | The program manager starts, suspends, resumes and restarts apps; the app saves state through the SDK. |
| **One look** | Apps draw through the system toolkit, so every app follows the user's theme. |

## Guides

**Start here**

| Guide | What it covers |
|---|---|
| [Programs and the app runtime](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md) | The main MAR document: everything below in one place |
| [The application SDK](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#the-application-sdk-programssrcapprs) | `UIAbility` and `ServiceAbility`, the app context, storage, preferences, async tasks |
| [Developer tooling](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#developer-tooling-toolscargo-metallium) | `cargo metallium new`, `build`, `check`, `info` |

**User interface**

| Guide | What it covers |
|---|---|
| [The UI toolkit](https://github.com/MetalliumOS/Metallium-window-service/blob/main/README.md) | `metallium_window::ui`: pages, buttons, switches, sliders, lists, text fields, menus, and the system look ("Magic") |
| [Live tiles](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#live-tiles) | Put a count and lines of text on your app's home tile |
| [A tile's size and color](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#a-tiles-size-and-color) | `res/widget`: fix the tile's size, give it your color |
| [An app's icon](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#an-apps-icon) | `res/icon`: a vector icon for the tile and the app list |

**Capabilities**

| Guide | What it covers |
|---|---|
| [Permission policy](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#permission-policy) | What the manifest declares, what the user can take away, HTTPS for apps |
| [Asking the user](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#asking-the-user-programssrcpermissionsrs-in-progmgr-and-systemui) | Requesting camera, photos, notifications, network, microphone, contacts |
| [Intents, notifications and background tasks](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md) | Talking to other apps, notifying the user, running while closed |
| [Camera](https://github.com/MetalliumOS/Metallium-kernel/blob/main/programs/src/media.rs) | The camera client: frames, exposure, focus, stills |
| [Rust's standard library](https://github.com/MetalliumOS/Metallium-std#readme) | `std` on MetalliumOS: files, network, threads, processes, audio, and what is not supported |

## Example: a live tile

```rust
use metallium_programs::tile;

tile::set(&tile::Content { count: 3, lines: ["Buy milk".into(), "Call Sam".into()].into() });
tile::clear(); // the icon and name alone again
```

The built-in apps are working examples: see [`os/src/bin`](https://github.com/MetalliumOS/Metallium-window-service/tree/main/os/src/bin) (Notes, Calculator, Camera, Gallery, Music, Settings and more) and the SDK sample [`notes.rs`](https://github.com/MetalliumOS/Metallium-kernel/blob/main/programs/src/bin/notes.rs).

## Reference

| Document | What it is |
|---|---|
| [ABI](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/ABI.md) | System calls, capabilities, memory, threads, the compatibility contract |
| [Desktop interface](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/DESKTOP-INTERFACE.md) | What the system expects of a desktop and its shell |
| [Kernel](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/KERNEL.md) | How the kernel is built |
| [Encryption](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/ENCRYPTION.md) | How user data is protected |
| [Security](https://github.com/MetalliumOS/Metallium-kernel/blob/main/SECURITY.md) | The threat model and known findings |

## Platform development

Working on the system itself, or bringing it to new hardware:

| Document | What it is |
|---|---|
| [Developing MetalliumOS](https://github.com/MetalliumOS/Metallium-kernel/blob/main/DEVELOPMENT.md) | Set-up, build, tests, conventions |
| [Porting](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PORTING.md) | What a new board has to supply |
| [The board contract](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/BOARD-SYNC.md) | Hooks, driver files and roles a board overlay provides |
| [Drivers as user tasks](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/DRIVER-PLAN.md) | How drivers are confined and how they talk to the system |
| [The GPU compositor](https://github.com/MetalliumOS/Metallium-window-service/blob/main/docs/gpu-compositor.md) | How windows reach the screen |

## Getting help

Open an issue in the repository the question is about. For anything about apps or MAR, that is [Metallium-kernel](https://github.com/MetalliumOS/Metallium-kernel/issues).
