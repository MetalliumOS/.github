# MetalliumOS developer portal

Build apps for MetalliumOS in Rust. This page takes you from nothing to an app running on your screen, then points you to the details.

[Before you start](#before-you-start) · [Your first app](#your-first-app) · [Put it on a phone](#put-it-on-a-phone) · [How the code works](#how-the-code-works) · [Words used here](#words-used-here) · [Guides](#guides) · [Reference](#reference)

> **Status: early.** The API level is 1 and still changes. There is no app store yet: you build an app into the emulator's system image, or sideload it onto a phone over USB.

## Before you start

You need Linux with:

- `git`, `make` and `python3` with the `cryptography` package (it signs your app)
- `qemu-system-aarch64` (the emulator)
- Rust nightly, with the `aarch64-unknown-none-softfloat` target
- `aarch64-linux-gnu-objcopy`

The first build downloads dependencies and takes a few minutes.

## Your first app

**1. Get the system and start it once.**

```sh
git clone --recursive https://github.com/MetalliumOS/MetalliumOS
cd MetalliumOS
make run
```

A window opens. Choose a passphrase for the emulator's account, and you are on the start screen. Close the window.

**2. Create an app** (still in the `MetalliumOS` folder).

```sh
export PATH="$PWD/Metallium-kernel/tools:$PATH"   # so `cargo metallium` is found
cargo metallium new hello
```

**3. Build it.**

```sh
cd hello
cargo metallium build
cd ..
```

**4. Run it.**

```sh
make run APPS="$PWD/hello/target/metallium/pkg"
```

Sign in, scroll to the end of the start screen and tap **Hello**. You see a counter and a button.

**5. Change it.** Edit `hello/src/bin/hello.rs`, for example the button's text. Then repeat steps 3 and 4. Your account and data are kept.

## Put it on a phone

You can sideload a built app (a `.map` file) onto a phone that runs MetalliumOS, without flashing it again.

**The phone needs**

- A developer build of MetalliumOS (built with USB push, as the board repository's image script does), made from the **same checkout** you build your app with: the phone only accepts packages signed with a key it trusts.
- Settings > Developer options > **USB control** turned on.
- Someone logged in, and a USB cable to your computer.

**Install**

```sh
cd hello
cargo metallium build
cargo metallium install                     # everything just built
cargo metallium install path/to/app.map     # or any .map file
```

The phone answers, for example `[push] hello: installed`. The app appears on the start screen and stays after a restart, for the user who was logged in. Run `install` again to update it.

**Or install from the phone itself**

1. Turn on internal storage access (Settings > Developer options) and copy your `.map` file to the phone, from `target/metallium/maps/`. The top folder or a folder in it both work.
2. On the phone open Settings > Apps > **Install from storage**.
3. Tap your app, read what it asks for, and tap **Install**.

The same checks apply as over USB, and the file must be 4 MiB or smaller. Your file stays where you put it.

**Remove it** in Settings > Apps.

**Refused?** The answer says why:

| Message | Meaning |
|---|---|
| signed with a key this phone does not trust | Your checkout is not the one the phone's image was built from |
| the name is taken by the system, or it asks for a system role | Choose another `id`; sideloaded apps cannot be the shell or see all files |
| signed with another key is installed | Uninstall the old app first |
| The administrator has not allowed this | A child account is signed in: the administrator allows installs in Settings > Child accounts |
| no answer from the phone | Check the cable, USB control, and that it is a developer build |

The port is `/dev/ttyACM0` by default; use `--port` for another.

## How the code works

Your app has three files that matter:

| File | What it is |
|---|---|
| `src/bin/hello.rs` | The code |
| `packages/hello.manifest` | The app's name, and what it is allowed to do |
| `packages/hello.res/icon` | Its icon |

The code has two parts. A **view** draws the window and reacts to touches:

```rust
impl View for Page {
    fn draw(&mut self, f: &mut Frame) {
        let safe = f.safe();               // the window without the system bars
        let m = f.margin();
        let mut y = safe.y + m;
        y += f.heading(m, y, &format!("Tapped {} times", self.count)) + m;
        self.button = Rect::new(m, y, safe.w - 2 * m, 120);
        f.button(self.button, Tone::Accent, "Tap me", self.pressed);
    }

    fn pointer(&mut self, _id: u8, phase: Phase, x: i32, y: i32) -> bool {
        // count a tap on the button; return true to draw again
    }
}
```

The **app** opens the window when it is created:

```rust
impl UIAbility for Hello {
    fn on_create(&mut self, ctx: &AppContext) {
        self.window = Some(app::open(ctx, "Hello", page));
    }
}
```

And the manifest:

```text
id = hello
name = Hello
version = 0.1.0
heap_pages = 256          # memory, in pages of 4 KiB
class = interactive
permission = display      # it has a window
ability = main ui bin/hello
```

Draw only with the toolkit's controls: your app then follows the user's theme by itself. Among them are buttons, switches, checkboxes (`f.checkbox(r, "Label", checked, true, pressed)`), radio buttons, dropdowns, number steppers, sliders, rows, text fields (also password, number and email), menus, tabs, a search box, a spinner, grids, sideways strips, rows that swipe, can be chosen together or dragged, and pictures you can pinch; the Toolkit app on the phone shows every one.

For a page that scrolls, use `f.scrolled(...)`; the system handles the scrolling. If your app stops with `memory allocation ... failed`, give it more memory with `heap_pages` in the manifest (new apps with a window start with 1024, which is 4 MiB). If you built your app earlier, build it again to get the latest toolkit fixes.

To ask for a date, a time, one of a list or a colour, do not build a page for it: call `window.pick(tag, Pick::Date { .. })` and take the answer in your view's `picked(tag, value)`. To confirm something, call `window.dialog(tag, Dialog::new("Delete?", "It cannot be undone."))` and take the answer in `answered(tag, ok)`. For a short list of things to do, slide up a sheet (`window.sheet(...)`, answered in `sheet_chosen`); to say "Saved", use `window.notice("Saved")`.

The user can choose larger text, high contrast and another language in Settings. Your app follows by itself; only your own words need translating (`metallium_window::lang::word`).

The system clock (`SystemTime`) is UTC. To show a time or date, turn it into the user's time zone first: `metallium_window::clock::local(utc_secs)`, then `clock::civil(...)`. Your window is drawn again when the user changes the zone.

Pull down to refresh comes with the window. Load your data again in `fn refresh(&mut self)`; the system does the movement. If your app uses downward drags for something else, such as drawing, return `false` from `fn can_refresh(&self)`.

**Good to know**

- The `id` must be new: the tool refuses names the system already uses.
- `cargo metallium new NAME --service` makes an app without a window.
- Several apps: `APPS="/path/one/target/metallium/pkg /path/two/target/metallium/pkg"`. Use full paths.

## Words used here

| Word | Meaning |
|---|---|
| **MAR** | The Metallium App Runtime: it installs, starts and confines apps |
| **Package** | Your app as one signed `.map` file |
| **Ability** | An entry point of an app: `ui` (with a window) or `service` (without) |
| **Manifest** | The file that says what the app is and what it may do |
| **Permission** | A right the manifest asks for. The sensitive ones are also asked of the user |
| **Magic** | The system's look for what is chosen or on, and for tiles, headings and sliders: the wallpaper showing through. Buttons are plain grey. The wallpaper is two colours drifting slowly, and the user picks both, how soft their overlap is and how fast they move |

## Guides

**Your app on the start screen**

| I want to... | Read |
|---|---|
| Give it an icon | [An app's icon](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#an-apps-icon) |
| Show information on its tile | [Live tiles](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#live-tiles) |
| Choose the tile's size | [A tile's size](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#a-tiles-size) |

**What it can do**

| I want to... | Read |
|---|---|
| Save data and settings | [The application SDK](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#the-application-sdk-programssrcapprs) |
| Do work without blocking | [Async tasks](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#async-tasks-programssrcasync_rtrs) |
| Use the camera, photos, microphone, contacts or network | [Asking the user](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#asking-the-user-programssrcpermissionsrs-in-progmgr-and-systemui) |
| Open other apps and send notifications | [Intents and notifications](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#intents-and-notifications-programssrcintentsrs-notificationsrs-msgrs-in-progmgr-runtime-phase-4) |
| Run while closed | [Background tasks](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#background-tasks-programssrctasksrs-in-progmgr-runtime-phase-4) |
| Let the user pick or share a file | [Picking and sharing files](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md#picking-and-sharing-files-programssrcpickerrs-in-progmgr-the-picker-is-metallium-window-serviceossrcbinpickerrs) |
| Use Rust's standard library | [Metallium-std](https://github.com/MetalliumOS/Metallium-std#readme) |

**Learn from real apps.** The built-in apps are in [`os/src/bin`](https://github.com/MetalliumOS/Metallium-window-service/tree/main/os/src/bin). Start with [`calculator.rs`](https://github.com/MetalliumOS/Metallium-window-service/blob/main/os/src/bin/calculator.rs).

## Reference

These are detailed documents, written for people working on the system.

| Document | What it is |
|---|---|
| [Programs and the app runtime](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PROGRAMS.md) | Everything about MAR |
| [ABI](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/ABI.md) | System calls, capabilities, memory, threads |
| [Security](https://github.com/MetalliumOS/Metallium-kernel/blob/main/SECURITY.md) | The threat model and known findings |
| [Developing MetalliumOS](https://github.com/MetalliumOS/Metallium-kernel/blob/main/DEVELOPMENT.md) | Build, tests and conventions for the system itself |
| [Porting](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/PORTING.md) and [the board contract](https://github.com/MetalliumOS/Metallium-kernel/blob/main/docs/BOARD-SYNC.md) | Bringing it to new hardware |

## Getting help

Open an [issue](https://github.com/MetalliumOS/Metallium-kernel/issues).
