<div align="center">

<img src="assets/banner.svg" alt="SmashUltimateiOS: Super Smash Bros. Ultimate, native on iPhone" width="100%">

<br>

[![Discord](https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/Y5zKSrMETU)
![Platform](https://img.shields.io/badge/platform-iOS%2027.2-black?logo=apple)
![CPU](https://img.shields.io/badge/CPU-native%20ARM64-blue)
![Graphics](https://img.shields.io/badge/graphics-Metal%204-orange)
![iPhone Duo](https://img.shields.io/badge/iPhone%20Duo-60%20FPS-brightgreen)
![Version](https://img.shields.io/badge/game-13.0.5-6f5bd6)

**The Nintendo Switch version of Super Smash Bros. Ultimate, as a native iPhone app.**<br>
60 FPS on an iPhone Duo, with 25 cheats and no emulated CPU.

[Build it](docs/BUILDING.md) · [What was changed](docs/FIXES.md) · [Cheats](docs/CHEATS.md) · [Discord](https://discord.gg/Y5zKSrMETU) · [Mario Kart World](https://github.com/ibuhs/MarioKartWorldiOS) · [Tears of the Kingdom](https://github.com/ibuhs/TearsOfTheKingdomiOS) · [More native iOS ports](https://github.com/ibuhs/NativeiOSPorts)

</div>

---

The Switch and the iPhone both run ARM64. [NX 18](https://github.com/kencalx/NX18) uses that: it rewrites the few instructions iOS refuses, stands in for the console's system, and draws the game with Metal. NX 18 already plays Smash Ultimate. This repository adds **cheats that work in a signed iPhone app**, two engine fixes shared with our other ports, and the tools and steps to build, sign and install it.

> [!IMPORTANT]
> **Bring your own copy of the game.** There is no game code, art, sound or key in this repository. You build the app on your Mac from the game you dumped from your own console. Don't share the app you build: it contains your copy of the game.

## At a glance

| | |
| --- | --- |
| 🥊 **Frame rate** | 60 FPS on a warm iPhone Duo |
| 🧪 **Cheats** | [25 of them](docs/CHEATS.md), in the in-game menu, all off at first |
| ✨ **Shaders** | All 35,012 are translated on your Mac, not on the phone |
| 🕹️ **Controls** | Game controllers, and NX 18's touch controls |
| 💾 **Memory** | 3.0 GB at most in the sessions below |
| 📦 **App size** | 18.1 GB |

## Performance

Two sessions on an iPhone Duo, one after the other, both at heat level 1 (warm). Averages leave out the first minute, which is startup and loading.

| Session | Average | Dropped frames | Most memory |
| --- | --- | --- | --- |
| First, 4 minutes 23 seconds | **59.7 FPS** | 21 of 11,935 | 3.0 GB |
| Second, 3 minutes 33 seconds | **59.5 FPS** | 8 of 8,932 | 3.0 GB |

There was no crash in either. The first start prepared the graphics behind a progress screen in 17 seconds, the second in 5.

On a Mac with an M5 Max, a 10-minute session of menus and battles held **60.0 FPS** with no dropped frames.

## What was changed

Written up in **[docs/FIXES.md](docs/FIXES.md)**.

| | Problem | Answer | Patch |
| --- | --- | --- | --- |
| 1 | iOS doesn't let a signed app change its own code, so most public cheats do nothing | They are built into the game's code as switches | [0002](patches/0002-built-in-cheats.patch), [0003](patches/0003-smash-ultimate-13.0.5.patch) |
| 2 | The public Invincible cheat protected player 2 as well | It now looks at who is being hit | [0003](patches/0003-smash-ultimate-13.0.5.patch) |
| 3 | The public gold and spirit point codes do nothing in 13.0.5 | New ones, found in this version | [The cheat list](mods/cheats/21450C647B8C5940.txt) |
| 4 | Clear voices, no stray white pixels | Engine fixes shared by all these ports | [0001](patches/0001-shared-engine-fixes.patch) |

## Getting started

**You need**

- an Apple silicon Mac on macOS 27.2 or later, with Xcode 27.2 or 27.3, [Homebrew](https://brew.sh) and Python 3.12 or later
- an iPhone 18 or later or an iPhone Duo, on iOS 27.2 or later (played on the Duo)
- your own dump of the game with its **13.0.5** update, any DLC you own, and your console's `prod.keys`
- about 75 GB free on the Mac besides the game files, and 25 GB on the phone

```sh
brew install xcodegen zstd
git clone https://github.com/ibuhs/SmashUltimateiOS.git
cd SmashUltimateiOS

# get NX 18 and apply the patches
tools/setup.sh

# build local/SuperSmashBrosUltimate.ipa
tools/build.sh ~/Games/Smash ~/Games/prod.keys
```

Then sign and install it with your own Apple account. **[The build guide](docs/BUILDING.md)** has every step, the two entitlements the app needs, and what to do when something goes wrong.

## How it works

```mermaid
flowchart LR
  subgraph Mac["On your Mac"]
    A["Your game at 13.0.5"] --> B["Rewriter<br/>replaces what iOS refuses,<br/>builds in the cheat switches"]
    A --> C["Shader translator<br/>35,012 shaders to Metal"]
    B --> D["Signed app"]
    C --> D
  end
  subgraph Phone["On your iPhone"]
    D --> E["The game's own ARM64 code<br/>and its 98 fighter and item modules"]
    E --> F["System stand-in<br/>files, users, sound, input"]
    E --> G["NVN graphics on Metal 4"]
  end
```

| Part | Approach |
| --- | --- |
| **CPU** | The game's own machine code, run directly. Nothing is emulated and no JIT is needed |
| **GPU** | The Switch's NVN graphics calls are carried out with Metal; shaders are translated ahead of time |
| **Fighters** | The game loads their code as you pick them. NX 18 packs all 98 modules into the app |
| **System** | Reimplemented by NX 18: files, accounts, sound, input, fonts |
| **Cheats** | Switches in the game's code, and guarded writes to its data |

## In this repository

| Path | What it is |
| --- | --- |
| [patches/](patches) | Three patches for NX 18, applied in order |
| [tools/](tools) | `setup.sh`, `build.sh`, `sign.sh` and `test.sh` |
| [mods/](mods) | The cheat list the app is built with |
| [docs/BUILDING.md](docs/BUILDING.md) | From a new Mac to the first battle |
| [docs/FIXES.md](docs/FIXES.md) | What was changed, why, and how it was checked |
| [docs/CHEATS.md](docs/CHEATS.md) | What each cheat does and which were seen working |
| `nx18/`, `local/` | The engine and your private builds. Ignored by git |

## Community

Questions, builds and other ports: **[join the Discord](https://discord.gg/Y5zKSrMETU)**. Found a bug? Open an issue with your device, the mode, fighters and stage, and the log from the in-game menu › **Share log**.

## Credits

- **[NX 18](https://github.com/kencalx/NX18)** by kencalx and contributors: the engine this port runs on, and the Smash Ultimate profile that makes the game play.
- **[NXNative](https://github.com/seedds/nxnative)** by seedds and contributors: the project NX 18 is built on.
- Everyone who found and shared the [public cheats](docs/CHEATS.md#sources).

## License

The patches change NX 18, which is under the MIT License. They are offered under the same terms, and its [notice](third-party/NX18-LICENSE) is included.

Super Smash Bros. is a trademark of Nintendo, and the game and its characters belong to Nintendo and their other owners. This is an unofficial fan project. It is not affiliated with or endorsed by Nintendo or Apple.
