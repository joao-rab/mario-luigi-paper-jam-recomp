# Mario & Luigi: Paper Jam · Native PC Kit

> **AI disclosure** — This kit was developed with the help of artificial intelligence (AI).

Build a native Windows version of *Mario & Luigi: Paper Jam* from your own Nintendo 3DS copy. The game's ARM code is recompiled to C by [3dsrecomp](https://github.com/fearkov/3dsrecomp) and compiled on your PC. [Zakuro](https://github.com/fearkov/zakuro) runs it with its own kernel, services, GPU and sound. This kit targets the **USA release (`0004000000132700`)** and runs it at 60 frames a second. The kit contains no game code or data.

[Requirements](#requirements) · [Installing](#installing) · [Install folder](#the-install-folder) · [60 FPS and D-pad](#60-fps-and-d-pad) · [Shortcuts](#shortcuts) · [Controls](#controls) · [Fast forward](#fast-forward) · [Textures](#textures) · [Cheats](#cheats) · [Saves and save states](#saves-and-save-states) · [Command line](#command-line) · [Building](#building-from-source) · [Credits](#credits)

## Requirements

| Item | What you need |
| --- | --- |
| System | Windows 10 or 11 x64 |
| GPU | A Vulkan-capable GPU with current drivers. Custom textures need the 3D drawn on the GPU. |
| Game | Your own **decrypted** copy (`.cci`, `.3ds` or `.cxi`). The setup checks the copy and refuses encrypted ones. |
| C compiler | Optional on Windows. With the field empty the setup uses Zig: one Zakuro already downloaded, or it offers to download Zig (about 100 MB). Pick `clang.exe`, `gcc.exe` or `zig.exe` to use your own. |
| Disk space | About 1 GB free for the build, plus space for the game |

**On Windows you do not need to install a compiler.** With the compiler field empty, the setup downloads Zig 0.17.0 into the install folder's `_build`, first from Zig's community mirrors and then from ziglang.org. It checks the download against its SHA-256, uses it only for this install and deletes it at the end.

Other regions may run, but the 60 FPS and D-pad codes are made for the USA copy only: on any other copy they are not installed.

## Installing

1. Download the release ZIP from this project's **Releases** page and extract all of it. Keep `MarioLuigiPaperJam-Setup.exe` beside the `files` folder.
2. Open **`MarioLuigiPaperJam-Setup.exe`**. Use the menu in the top-right corner to pick English, Brazilian Portuguese, Spanish, French, German, Italian or Japanese. This changes the setup's language only.
3. Fill in the three fields. Use **Browse** to change a path.
4. Click **Install**. The progress bar and the **Build log** show each step. Recompiling takes about ten minutes. When it finishes, click **Play**, or run `MarioLuigiPaperJam.exe` from the install folder.

| Setup field | What to select |
| --- | --- |
| **Game** | Your decrypted `.cci` / `.3ds` |
| **C compiler** | Leave it empty to use Zig, or pick `clang.exe`, `gcc.exe` or `zig.exe` |
| **Install folder** | A separate, writable folder for the finished game |

The setup checks the game and the compiler, copies the program and the game, recompiles the game, installs the recompiled code and cleans up.

**Keep build files (about 1 GB)** keeps `_build` after the install. Leave it off unless you are debugging the recompiler.

**Nothing is written outside the install folder.** The setup runs 3dsrecomp with AppData and Zig's cache pointed inside `_build`, and the game keeps its settings and caches in `data\`. Nothing goes to AppData or the registry.

### Updating and recompiling

Run the setup again over the same folder to update or recompile. Saves, settings, textures, cheats and save states stay. While you play, Zakuro writes hints about code the first build missed (`recompiled\*.hints`). The next build uses them, so it covers more of the game.

## The install folder

```text
MarioLuigiPaperJam\
├─ MarioLuigiPaperJam.exe   opens the game directly (no library window)
├─ SDL3.dll                Switch Pro input on Windows (keep SDL3-LICENSE.txt beside it)
├─ game\                   your copy of the game
├─ recompiled\             0004000000132700.dll (the recompiled code) and the hints Zakuro adds while you play
├─ saves\                  save data
├─ states\                 save states (slots 1 to 9)
├─ cheats\                 60 FPS, D-pad and your own cheats (0004000000132700.txt, Citra format)
├─ textures\               custom texture packs (Citra / Azahar format)
├─ texture-dump\           textures dumped while you play
├─ logs\                   zakuro.log and zakuro.previous.log
└─ data\                   settings and shader caches
```

## 60 FPS and D-pad

The setup writes two cheats to `cheats\0004000000132700.txt`, both on. Turn them off in **Esc → Cheats**.

| Cheat | Does |
| --- | --- |
| **60 FPS v0.3 USA** | 60 frames a second at the game's normal speed, in menus, on the field and in battle |
| **dpad analog** | The D-pad walks like the circle pad |

## Frame rate and CPU clock

**Settings → Display → Frame rate** offers 30, 60, 90 and 120. Keep the 60 FPS cheat on. **30** is the original game, for getting past a bug: it holds the cheat back while it's picked, so there's no need to turn it off, and 60 brings it back. **Experimental:** above 60 most of the game's time steps are scaled to the new rate, but not all, so some things still run faster than they should, or may get stuck. The changed functions run in Zakuro's interpreter, which costs speed. 60 is the normal speed. Above 60 the kit also keeps the title screen answering **A** and the touch screen, and keeps the Bros. Attack ball visible. Known: in the giant battles the menu cursor, the dancing Toads and the Toad meter's blink still go faster above 60. A built-in enhancement, "Boss camera fix", keeps a boss battle's camera from running twice as fast at 60 and above. Another, "Giant battle 60 FPS", runs the papercraft battles at 60; their intro cutscenes stay at 30.

**Settings → Display → VSync** has three choices: Off, **Classic** (plain FIFO: pictures wait in a queue) and **No queue** (the newest picture at each refresh of the monitor; where the graphics card can't, it is like Classic). It changes at once. Fast forward never waits for the monitor. It is off by default. The FPS counter shows the new pictures the game draws.

Changing the internal resolution also takes effect at once.

**Settings → System → CPU clock** (100% to 300%) lets the console's CPU do more between two refreshes.

## Shortcuts

Press **Esc** or **F1** while playing to open Zakuro's menu over the game: settings, cheats, save states and the list of current shortcuts.

The menu's **Help** button says what the program is, copies the details a bug report needs, opens the logs folder and links to this page. The menus come in English, Português (Brasil), Español, Français, Deutsch, Italiano and 日本語: pick one in **Settings > Display > Language**. It changes at once and starts as the system's language.

**Menus with a controller:** the D-pad or the left stick moves between items (hold to repeat), left and right also change a slider's value, **A** confirms, **B** closes a list or the window, **L** / **R** switch tabs in Settings. The item in focus has a white ring. What you hold in a menu doesn't reach the game. **Settings → Controls → Swap confirm and cancel** (off by default) makes B confirm and A cancel, for PlayStation controllers where X should confirm and O cancel.

| Key | Controller | Action |
| --- | --- | --- |
| **F1** / **Esc** | **Home** | Menu (closes Settings or Cheats first) |
| **F2** | — | Save state to the current slot |
| **F3** | — | Next save slot (9 wraps to 1; a popup shows the slot) |
| **F4** | — | Load state from the current slot |
| **F5** | — | Custom textures on / off |
| **Tab** | **R3** | Toggle fast forward |
| **F9** | — | Next screen layout |
| **F10** | — | Texture dump on / off |
| **F11** | — | Fullscreen |
| **M** (held) | — | Blow into the microphone |
| Right mouse drag | — | Tilt the console |

### Changing shortcuts

Open **Settings → Shortcuts**. Each shortcut has a keyboard cell and a controller cell.

- **Keyboard:** click the cell, then press the key.
- **Controller:** click the cell, hold one button or two buttons together (L2 + R2, L3 + R3…), then let go. The first two buttons pressed count.
- **×** next to a cell unbinds it. **Default shortcuts** restores all of them. **Esc** cancels a change.

A key or combination that another shortcut had moves to the new one; L2 + R2 and R2 + L2 are the same combination. While a combination is held its buttons don't reach the game, so a shortcut on L2 + R2 doesn't also press ZL / ZR. A two-button combination wins over a single-button shortcut on one of its buttons. **Esc** always opens the menu and can't be rebound.

## Controls

Open **Settings → Controls**. Click a binding, then press and release a key or button; Esc cancels. The **Held now** line at the top shows the 3DS buttons you are pressing. Controller buttons that Windows has no name for are saved by number.

**Switch Pro controllers** (057e:2009) are read through SDL3, both in the game and in the menu. Plus is Start and minus is Select. L/R and ZL/ZR map to the matching 3DS buttons. The left stick moves the Circle Pad and the right stick moves the C Stick. L3/R3 can be assigned to any action. Other controllers use Windows.Gaming.Input through gilrs. The log shows `SDL3 Switch Pro connected` when the dedicated reader opens the controller.

## Fast forward

Press **Tab**, or the controller shortcut (R3 by default), to switch between normal speed and fast forward. Set the limit in **Settings → System → Fast forward limit**: at least 100%, 200% (twice normal speed) by default. The overlay shows the limit; the speed you actually reach depends on your PC.

**The sound speeds up with the game and keeps its pitch** (2x at 200%, up to 8x). If your PC can't reach the limit, the sound follows the real speed instead of cutting out, and when you turn fast forward off it eases back to normal speed. Each session starts at normal speed and remembers the limit.

## Textures

Custom textures use the **Citra / Azahar format** (`tex1_WxH_HASH_FMT.png`). They need **Settings → Graphics → Draw the 3D on the GPU**.

1. Copy the pack's textures into `textures\` in the install folder. A pack made for Citra or Azahar keeps them in `load/textures/<title id>/`; copy what is inside that folder.
2. Turn on **Settings → Textures → Use custom textures**, or press **F5** while playing.

If the pack has a `pack.json`, Zakuro reads its `use_new_hash`, `flip_png_files` and `textures` (hash → file) entries. `skip_mipmap` is ignored: Zakuro always makes the mip levels.

To start a pack of your own, turn on **Dump textures** in the same tab. Textures go to `texture-dump\` as the game uploads them, at the **Dump size** you choose. **Open the textures folder** and **Open the dump folder** open both folders.

## Cheats

Cheats use the **Citra format** and live in `cheats\0004000000132700.txt`. Open **Esc → Cheats** to turn entries on or off. Add your own entries to the file: a `[Name]` line, an optional `*citra_enabled` line to start it on, then the code lines. The setup only writes the file when it is missing. The game writes it back when it closes, so edit it with the game closed.

## Saves and save states

- **Saves** are in `saves\`. Back up the whole folder before reinstalling or trying a new build.
- **Save states** are in `states\0004000000132700\1.state` to `9.state`. **F2** saves, **F4** loads and **F3** picks the slot; the menu's save-state card does the same. A save state holds the running code, so after a recompile prefer the game's own saves.
- **Logs** are in `logs\zakuro.log`, with the previous session in `logs\zakuro.previous.log`. Remove personal paths before posting excerpts.
- **Setup errors** appear in the build log. Click **Copy** before closing the setup window.

## Command line

Arguments given to `MarioLuigiPaperJam.exe` go on to Zakuro:

| Argument | Does |
| --- | --- |
| `--fullscreen` | Starts in fullscreen |
| `--interpreter` | Runs the game's code in Zakuro's interpreter instead of the recompiled DLL (slow; for debugging) |
| `--fast-forward N` | Fast forward at N times the normal speed for this session, over the setting |

Environment variables for troubleshooting:

| Variable | Does |
| --- | --- |
| `ZAKURO_TRACE_FRAMES=1` | Every 5 seconds, logs the pictures a second and the game's waits by caller |
| `ZAKURO_TRACE_WATCH=<hex>,<hex>` | With the above, also logs every new value of those memory words |
| `RUST_LOG=info` | The log's level of detail |

## Building from source

```text
kit\zakuro-local.patch   every change to Zakuro 0.2.33
kit\setup\               the setup's source
.github\workflows\       builds the release ZIP on GitHub
files\                   the licenses of SDL and Zakuro
```

The release ZIP also carries `files\3dsrecomp.exe` (the recompiler, at the commit Zakuro pins, 730fbac3) and `files\SDL3.dll` (SDL 3.4.16 for Windows x64). Neither is kept in the repository: the workflow builds the first and downloads the second.

**1. Zakuro with the patch**

```bash
git clone https://github.com/fearkov/zakuro.git
cd zakuro
git checkout 14e5786904727f8438600741e6b74b65be5e9f42   # 0.2.33
git apply --whitespace=nowarn ../kit/zakuro-local.patch
```

**2. The game program.** With the Rust x86_64-pc-windows-gnu or MSVC toolchain:

```bash
cargo build --release -p zakuro-game
```

The result is `MarioLuigiPaperJam.exe`; the game's title id and name are its defaults.

**3. The setup.** It needs mingw-w64 or LLVM-MinGW and carries the game program inside it:

```bash
GAME_EXE=<path to the built MarioLuigiPaperJam.exe> sh kit/setup/build_setup.sh
```

## Credits

| Project | Contribution |
| --- | --- |
| [fearkov · Zakuro](https://github.com/fearkov/zakuro) | 3DS runtime: kernel and services (HLE), Vulkan GPU renderer, sound, cheats, texture packs, save states |
| [fearkov · 3dsrecomp](https://github.com/fearkov/3dsrecomp) | 3DS static recompiler (ARM to C) |
| [SDL](https://libsdl.org/) | Switch Pro controller input on Windows |
| [Zig](https://ziglang.org/) | The C compiler the setup can download |
| Citra / [Azahar](https://github.com/azahar-emu/azahar) | The texture pack and cheat formats |

## License

The kit's setup and the changes to Zakuro in `kit/zakuro-local.patch` are licensed under the [GNU General Public License v3.0 or later](LICENSE). Zakuro and 3dsrecomp are MIT-licensed; their notices stay with their code. See `files\SDL3-LICENSE.txt` for SDL's license (zlib).

*Mario & Luigi: Paper Jam* belongs to Nintendo. Use your own legally obtained copy of the game. Keep the game files, saves and the generated install folder private.
