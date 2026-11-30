# PS Classics fPKG Builder

Creates **fake packages (fPKG)** of PS1, PS2 and PSP games for the PS4 and PS5. You give it the game files, it prepares the emulator, the icon, the background and the project, and builds a `.pkg` that you copy to the console.

> **Maintenance notice:** the original project was abandoned by its author, [SvenGDK](https://github.com/SvenGDK/PS-Classics-fPKG-Builder). This fork **continues its development**: bug fixes, dependency updates, automated tests and documentation. All credit for the original work goes to SvenGDK.

**Current version: 2.2.5.** See the [Releases](https://github.com/Victor-Hugo-PZ/PS-Classics-fPKG/releases) page for the changelog of each version.

## Contents

- [Download](#download)
- [Quick start](#quick-start)
- [Features](#features)
- [Supported game files](#supported-game-files)
- [Linux and macOS](#linux-and-macos)
- [Known limitations](#known-limitations)
- [Checking a generated .pkg](#checking-a-generated-pkg)
- [Building from source](#building-from-source)
- [Running the tests](#running-the-tests)
- [Contributing](#contributing)
- [Credits and third-party tools](#credits-and-third-party-tools)
- [License](#license)

## Download

Get the package for your system from the [Releases](https://github.com/Victor-Hugo-PZ/PS-Classics-fPKG/releases) page. Every package includes the .NET runtime, the `Tools` folder and `PkgCheck`, a tool that checks a generated `.pkg`.

| System | File | How to start |
| --- | --- | --- |
| Windows 10/11 | `PS.Classics.fPKG.Builder.v2.2.5.Windows.zip` | Extract and run `PS Classics fPKG Builder.exe`. Nothing else to install. |
| Linux x64 | `PS.Classics.fPKG.Builder.v2.2.5.Linux-x64.zip` | Install Wine and winetricks, extract, run `./PSClassicsfPKGBuilder`, press **Wine setup** once. |
| macOS (Apple Silicon) | `PS.Classics.fPKG.Builder.v2.2.5.macOS-arm64.zip` | Install Wine and winetricks with Homebrew, open the app (see [macOS, first launch](#linux-and-macos)), press **Wine setup** once. |
| macOS (Intel) | `PS.Classics.fPKG.Builder.v2.2.5.macOS-x64.zip` | Same as Apple Silicon. |

### Windows, first launch

The Windows app is not code-signed yet, so Windows SmartScreen may show **"Windows protected your PC"** and block it. This is expected: the warning appears for any unsigned program downloaded from the internet, and it does not mean the app is harmful.

- To open the app: click **More info**, then **Run anyway**.
- To avoid the warning for the whole zip: right-click the `.zip` before extracting it, open **Properties**, tick **Unblock**, then extract it.

A free code-signing certificate from the SignPath Foundation was requested in November 2026 and declined because the project is still small. The request can be made again when the project is better known.

## Quick start

1. **Get the game files** you own (see [Supported game files](#supported-game-files)). A `.zip` or `.7z` of the game also works: drop it on the window.
2. **Open the app** and choose the platform: PS1, PS2 or PSP.
3. **Fill in the game:** the disc or ISO, the NP title (the 9-character ID, for example `SLUS00594`), the title and the game ID. The app looks for what it can find and shows a hint for every field (press the **(i)** button).
4. **Choose the images:** the icon and the background. **Find cover** downloads the cover of PS1 and PS2 games by game ID. PSP games use the images stored on the disc.
5. **Check the options:** the emulator preset (Recommended is the safe choice) and the game configs from the database are applied automatically.
6. **Build.** The app checks the files before building, builds the package and checks it again at the end. The result window tells you if the package is ready or what to fix.
7. **Copy the `.pkg`** to the console and install it with your console's package installer. The **Guide** button has a section on installing the package.

Use **Step-by-step mode** (in Settings) if you prefer one step at a time: Game, Images, Options, Review.

## Features

**Building**
- Creates PS1, PS2 and PSP packages for PS4 and PS5, on Windows, Linux and macOS
- Detects PS1 game protection (libcrypt) and can apply the required patch
- Automatic PS1 TOC generation for games with CDDA music, including discs with one BIN file per track (the tracks are joined automatically)
- Up to 4 discs on PS1 and up to 5 discs on PS2
- Automatic game configs from the database
- Emulator presets: **Recommended**, **Most compatible**, **Best looking** and **Other emulator** (PS2)
- Live preview of the icon and background on the PS4 / PS5 home screen

**Files and images**
- Drag and drop the game, images, configs or a `.pkg` anywhere on the window
- Add a game from a `.zip` or `.7z`: the archive is checked first (no game files, a track missing from the `.cue`, a password, not enough disk space), then extracted and the game files are found
- Icon and background from PNG, JPG, BMP, GIF or WebP (converted automatically)
- Titles: PSP games get their title from the disc; PS1 and PS2 games that are not in the title list get theirs from the Redump database. A title you typed is never replaced.

**Help and safety**
- Checks before building (missing files, invalid NP title, missing `.cue` tracks, free disk space), each with the fix
- Errors explained in plain words, with the technical details below and fix buttons where they apply
- The package is checked automatically after building, and **Full check** runs the SDK checker
- **Guide** window explaining every field and the installation on the console
- English and Portuguese (Brazil) interface, chosen in Settings (follows the system language by default)

**Working with many games**
- **Queue:** drop or add many `.zip` or `.7z` files and build them one after the other with no questions. Cover and title are looked up when enabled. A game that fails does not stop the others, and it can be tried again.
- **Settings per game in the Queue:** "Settings for all games" applies to every game. Select some games and press **Apply to selected** to give them another preset; the others keep following the settings for all games.
- **Create another game:** after a successful build, the result window offers to create another game. It clears the game fields and keeps your emulator options. The **New game** button does the same at any time.
- **History** of the packages you built, the options used and how each one ran on the console. Building a game that is already in the History (and its package is still on disk) shows a warning first.
- **Update notice** when a new version is released (can be turned off in Settings).

![PS Classics fPKG Builder on Windows: PS5 home screen preview of a PS1 game](docs/screenshots/windows-ps1-ps5-preview.png)

![PS Classics fPKG Builder on Windows: PS4 home screen preview of a PS2 game](docs/screenshots/windows-ps2-ps4-preview.png)

## Supported game files

| Platform | Accepted | Notes |
| --- | --- | --- |
| PS1 | `.bin` + `.cue` (one `.bin` for the whole disc, or one `.bin` per track), `.zip`, `.7z` | Multi-track discs are supported; the app joins the tracks for the TOC. |
| PS2 | `.iso`, `.zip`, `.7z` | |
| PSP | `.iso`, `.cso` (compressed), `.zip`, `.7z` | `.cso` files are converted to `.iso` automatically. The ZSO (LZ4) format is not supported. |

The app does not include any game, BIOS or console firmware. Use only copies of games you own.

Installing a fake package needs a PS4 or PS5 set up to run fake packages. That setup is outside the scope of this project.

## Linux and macOS

The PS4 publishing tools (`orbis-pub-cmd`, `gengp4`, `cue2toc`, `pspdecrypt`) are Windows programs, so the app runs them through [Wine](https://www.winehq.org/). Everything else (game IDs, CRCs, images, `param.sfo`, GP4) is done by the app itself.

1. **Install Wine and winetricks** once:
   - Ubuntu / Debian / Mint: `sudo dpkg --add-architecture i386 && sudo apt update && sudo apt install wine wine32:i386 winetricks`
   - Fedora: `sudo dnf install wine winetricks`
   - Arch: `sudo pacman -S wine winetricks` (multilib enabled)
   - macOS: `brew install --cask --no-quarantine wine-stable` and `brew install winetricks` (Apple Silicon asks for Rosetta 2: accept)
2. **Start the app** and press **Wine setup** (bottom left), then **Set up Wine**. It creates a Wine prefix only for the app (`~/.local/share/PSClassicsfPKGBuilder/wine-prefix` on Linux, `~/Library/Application Support/PSClassicsfPKGBuilder/wine-prefix` on macOS) and installs the Visual C++ 2008 runtime the tools need.
3. **Linux:** `./install-shortcut.sh` (in the extracted folder) adds the app to the applications menu.

**macOS, first launch:** the app is only ad-hoc signed (no Apple developer certificate), so macOS blocks the first launch. Move the app to Applications, right-click it and choose **Open**. On macOS 15 and later: try once, then go to **System Settings › Privacy & Security › Open Anyway**. Or in Terminal:

```
xattr -dr com.apple.quarantine "/Applications/PS Classics fPKG Builder.app"
```

Advanced: `PSFPKG_WINE` selects a specific Wine binary and `PSFPKG_WINEPREFIX` another prefix.

## Known limitations

- **Not signed:** the Windows `.exe` and the macOS `.app` are not signed with a trusted certificate, so each system shows a first-launch warning (see above).
- **ZSO (LZ4) PSP files** are not supported. Convert them to `.iso` or a normal `.cso` first.
- **Tested by code, not yet on real hardware:** the test suite and the CI cover the build logic, but some parts still need real files and real consoles:
  - a PSP `.cso` of a real game (tested with a `.cso` made in the tests);
  - the Queue with several real games found on the internet;
  - the New game / Create another game buttons and the Queue window, clicked on every system;
  - the Linux and macOS packages on real machines (the Linux build is tested by the CI with Wine; macOS is only built by the CI).
- **Open questions for a real console:** which background the home screen shows (the user image is written as `pic0.png`, while the emulators ship a `pic1.png`); PS2 `-vu0-opt-flags` (single dash in the original); the PS3 config (`--lopnor-config`) for database configs; and `disc2.toc` to `disc4.toc` for multi-disc PS1 games.

## Checking a generated .pkg

The app has a **Check a .pkg** button. It runs the checker of the PS4 publishing tools (`orbis-pub-cmd img_verify`, with the standard fake package passcode) plus structural checks (file size, `param.sfo`, `icon0.png`), and shows the result in two groups:

- **Problems:** findings that may stop the package from installing or running.
- **Expected for fake packages:** Sony certification rules that every fake package fails (`pronunciation.xml`, `changeinfo`, "test package, not for submission", SELF `sceversion` format…). They are safe to ignore.

### PkgCheck (command line tool)

`PkgCheck` is included in every release, next to the app (inside the `.app` bundle on macOS: `Contents/MacOS/PkgCheck`):

```
PkgCheck game.pkg                 full check with the SDK checker (can take minutes on large games)
PkgCheck game.pkg --quick         structural checks only, instant, no Tools folder or Wine needed
PkgCheck game.pkg --tool-output   also prints the complete output of the SDK checker
```

Exit code: `0` no problems, `1` problems found, `2` the check could not run (bad arguments, missing file or tools). That makes it usable in scripts.

The same check with the SDK tool directly: `Tools\PS4\mod-pub\orbis-pub-cmd-3.38.exe img_verify --passcode 00000000000000000000000000000000 game.pkg` (and `img_info` / `img_file_list --no_passcode` to inspect it). LibOrbisPkg's `PkgTool pkg_validate` is another option, but it always reports the three digests as invalid because packages are built with `--skip_digest`.

## Building from source

Requirements: the [.NET 10 SDK](https://dotnet.microsoft.com/download). To only run a release you need nothing: the packages include the .NET runtime.

```
git clone --recurse-submodules https://github.com/Victor-Hugo-PZ/PS-Classics-fPKG.git
cd PS-Classics-fPKG
dotnet build "Windows/PS Classics fPKG Builder.sln"          # Windows app
dotnet build CrossPlatform/PSClassicsfPKGBuilder.sln         # Linux / macOS app (also builds on Windows)
```

- [LibOrbisPkg](https://github.com/OpenOrbis/LibOrbisPkg) is a git submodule (`external/LibOrbisPkg`) and is compiled together with the app. If you cloned without `--recurse-submodules`, run `git submodule update --init`.
- The third-party tools and emulators are **not** part of this repository (they are git-ignored). Extract the `Tools` folder of a Windows release (this fork's or the [original one](https://github.com/SvenGDK/PS-Classics-fPKG-Builder/releases/tag/v1)) into the repository root (`Tools/`). The build copies it next to the executable when it exists.
- Run: `dotnet run --project "Windows/PS Classics fPKG Builder"` or `dotnet run --project CrossPlatform/PSClassicsfPKGBuilder`.

### Project layout

| Folder | What |
| --- | --- |
| `Shared/PSClassics.Core` | All the build logic (VB.NET, .NET 10, cross-platform). Used by every app. |
| `Shared/PSClassics.Core/Localization/pt-BR.tsv` | Portuguese (Brazil) translations of the interface. |
| `Shared/PSClassics.Core.Tests` | Unit and integration tests of the build logic (xUnit). |
| `Windows/PS Classics fPKG Builder` | Windows app (WPF + WPF-UI). |
| `Windows/PS Classics fPKG Builder.Tests` | Tests of the Windows interface. |
| `CrossPlatform/PSClassicsfPKGBuilder` | Linux and macOS app (Avalonia), same screens as the Windows app. |
| `Windows/PkgCheck` | `PkgCheck` command line tool (runs on every OS). |
| `scripts/` | Release scripts (Windows, Linux, macOS). |
| `legacy/` | The original Linux (Avalonia 11) and macOS (Swift) apps, replaced by `CrossPlatform/`. Kept for reference only. |

## Building a release

- Windows: `.\scripts\build-release.ps1 -Version 2.2.5` → `dist\PS.Classics.fPKG.Builder.v2.2.5.Windows.zip` (self-contained; `-FrameworkDependent` for a smaller zip).
- Linux: `scripts/build-release.sh 2.2.5 linux-x64` → `dist/PS.Classics.fPKG.Builder.v2.2.5.Linux-x64.zip`.
- macOS (on a Mac): `scripts/build-release.sh 2.2.5 osx-arm64` (or `osx-x64`) → `dist/PS.Classics.fPKG.Builder.v2.2.5.macOS-arm64.zip` with an ad-hoc signed `.app`.
- All four at once on GitHub: run the **Release packages** workflow (Actions tab) with the version. It builds the packages as artifacts and does not publish a release.

## Running the tests

```
dotnet test "Windows/PS Classics fPKG Builder.sln"     # Windows: Core tests + Windows UI tests
dotnet test CrossPlatform/PSClassicsfPKGBuilder.sln    # any OS: Core tests
```

- Unit tests cover the game databases, emulator configuration, `param.sfo`, GP4 editing, ISO/UDF helpers, image conversion, game ID / CRC detection and the PSP EBOOT patching.
- Integration tests run the real tools (`cue2toc`, `gengp4`, `orbis-pub-cmd`, through Wine on Linux/macOS) and build complete PS1, PS2 and PSP packages from small synthetic discs. They are **skipped** when the `Tools` folder (or, on Linux/macOS, a ready Wine prefix) is not available. The CI runs them on Linux with Wine.

## Contributing

- Work on a branch named `tipo/assunto` in English and kebab-case: `feat/` for features, `fix/` for bug fixes, `chore/` for maintenance, docs and CI, `release/` for version preparation.
- `main` is protected: changes enter through a pull request, and the branch is deleted after the merge.
- Keep the two apps in step: a field, text or tip added to one app is added to the other.
- Every new visible text goes through `Localizer.T` / `Localizer.F` and gets a line in `pt-BR.tsv`. The `TranslationCoverageTests` fail listing any missing translation.
- New logic goes into `Shared/PSClassics.Core`, with a test.
- [CLAUDE.md](CLAUDE.md) has the code conventions and the list of items that are not verified yet.

## Credits and third-party tools

PS Classics fPKG Builder uses the following tools from other developers:

| Tool | Created by | Repository |
| --- | --- | --- |
| `Cue2toc` | Goatman13 | [github.com/Goatman13/Cue2toc](https://github.com/Goatman13/Cue2toc) |
| `pspdecrypt` | John-K & More | [github.com/John-K/pspdecrypt](https://github.com/John-K/pspdecrypt) |
| `crc` | asahui | [gist](https://gist.github.com/asahui/a6af64606a9476a40442274335f5feaf) (now reimplemented in the app) |
| `Wine` | WineHQ | [winehq.org](https://www.winehq.org/) |
| `LibOrbisPkg` | OpenOrbis (LGPL-3.0) | [github.com/OpenOrbis/LibOrbisPkg](https://github.com/OpenOrbis/LibOrbisPkg) |
| `DiscUtils` | Kenneth Bell & contributors | [github.com/DiscUtils/DiscUtils](https://github.com/DiscUtils/DiscUtils) |
| `SkiaSharp` | Mono / .NET Foundation | [github.com/mono/SkiaSharp](https://github.com/mono/SkiaSharp) |
| `Avalonia` | AvaloniaUI | [github.com/AvaloniaUI/Avalonia](https://github.com/AvaloniaUI/Avalonia) |
| `WPF-UI` | lepoco | [github.com/lepoco/wpfui](https://github.com/lepoco/wpfui) |

The Sony publishing tools in `Tools/` (`orbis-pub-cmd`, `gengp4`) are third-party programs that are not part of this repository.

## License

- The code of this project is under the [MIT License](LICENSE). The original project is by SvenGDK.
- LibOrbisPkg, used as a git submodule, is under the LGPL-3.0 license.
- The other tools listed above keep the licenses of their authors.

## Project status

- [x] 2.2.5: create another game after a build (New game button), a different preset for some games of the queue, the output folder dialogs open in the last folder, a warning when a game was already built
- [x] 2.2.4: PSP `.cso` support, queue of several games, archive check, fix buttons, titles from the PSP disc and Redump
- [x] 2.2.3: PS1 games with one BIN file per track (for example Tekken 3) build; the game ID no longer keeps the folder of the BOOT file; the cover search reads the serials of multi-track games; drop a `.zip` or `.7z` to add a game
- [x] Fixed: PS1 discs 3/4 ignored, unterminated `--path-patches`, lost PS2 emulator fixes, pipe deadlocks, leaked file handles, working-directory dependent paths, PS1 TOC for every disc, PS2 game ID derived from the NP title when it is not detected
- [x] Windows app migrated from .NET Framework 4.8.1 to .NET 10, LibOrbisPkg built from source
- [x] Build logic in a cross-platform, tested library (`Shared/PSClassics.Core`), used by the Windows and the Linux/macOS apps
- [x] One Linux/macOS app (Avalonia) with the same screens and the same build code as Windows; `strings`, `7z` and `crc` replaced by managed code (same results, verified by tests against the original tools)
- [x] Fluent interface with a live PS4/PS5 home screen preview, help buttons, Required/Optional badges and hints
- [x] `.pkg` checker in the app and as `PkgCheck`
- [ ] Try the 2.2.4 and 2.2.5 features with real files (see [Known limitations](#known-limitations))
- [ ] Test the Linux and macOS packages on real machines
- [ ] Verify on a real console the open questions listed in [Known limitations](#known-limitations)
