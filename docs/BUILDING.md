# Building SmashUltimateiOS

From your own game files to an app on your iPhone.

## What you need

| | |
| --- | --- |
| **Mac** | Apple silicon, macOS 27.2 or later, about 75 GB free besides the game files |
| **Xcode** | 27.2 or 27.3, with its iOS platform (Xcode › Settings › Components) |
| **Tools** | [Homebrew](https://brew.sh), Python 3.12 or later |
| **iPhone** | iPhone 18 or later or iPhone Duo, iOS 27.2 or later, about 25 GB free, Developer Mode on |
| **Game** | Super Smash Bros. Ultimate, title ID `01006A800016E000`, from your own console |
| **Update** | **13.0.5** (`v2031616`). The cheats are for this version |
| **Keys** | `prod.keys` from your own console |

Put the game, the update and any DLC you own in one folder with nothing else in it. This port was built from `.nsp` files; the DLC files must lie **directly beside the game**, because files in a folder inside it are not read. The build prints one `DLC index` line for each one it found.

## 1. Get the tools

```sh
sudo xcode-select -s /Applications/Xcode.app
xcodebuild -downloadComponent MetalToolchain
brew install xcodegen zstd

git clone https://github.com/ibuhs/SmashUltimateiOS.git
cd SmashUltimateiOS
tools/setup.sh
```

`setup.sh` downloads NX 18 into `nx18/` at commit `dfe31fc3`, applies the three patches, and makes a Python environment inside that folder. If your `python3` is older than 3.12, name a newer one: `PYTHON=/opt/homebrew/bin/python3 tools/setup.sh`.

`tools/test.sh` runs the engine tests for this port's changes. It needs no game files. Three of them fail on NX 18's own commit too (`test_entry_forms`, `test_index_is_current` and `test_smash_switches`); the script says so and goes on.

## 2. Build

```sh
tools/build.sh ~/Games/Smash ~/Games/prod.keys
```

The result is `local/SuperSmashBrosUltimate.ipa`, 18.1 GB and not signed. The [cheats](CHEATS.md) are in it, all off. Put `NO_CHEATS=1` in front of the command to leave their list out.

On an M5 Max with the game already unpacked, the shaders took 11 minutes, building the app 14 and packing it 1. Rewriting the game's code adds 5 to 8 minutes.

## 3. Sign and install

The app needs two entitlements, because the game uses more memory and address space than iOS gives an app by default:

- **Increased Memory Limit**
- **Extended Virtual Addressing**

With a paid Apple Developer account, make an App ID with both, then a development profile for it and your phone:

```sh
IDENTITY="Apple Development: Your Name" \
PROFILE=~/Downloads/smash.mobileprovision \
BUNDLE_ID=com.example.smash \
DEVICE=<id from: xcrun devicectl list devices> \
tools/sign.sh
```

Leave `DEVICE` out to sign without installing. Use a cable, and keep the phone unlocked until it is done: a large install to a locked phone can stop halfway. It took about 3 minutes here. Delete `local/signed` afterwards to get 20 GB back.

With AltStore, SideStore or another sideloading tool, use the IPA as it is and see NX 18's notes on the [Increased Memory Limit](https://github.com/kencalx/NX18#increased-memory-limit).

An update installed over an older build with the same bundle ID keeps your save.

## 4. Play

The first start prepares the graphics behind a progress screen, 17 seconds on an iPhone Duo. Connect a controller before you start, or use the touch controls. The game is offline only.

## Testing on a Mac

```sh
tools/build.sh ~/Games/Smash ~/Games/prod.keys mac
```

It prints the command that starts the game. Don't run the Mac version while an iPhone build of the game is going.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| `setup.sh` stops while fetching | Run it again: it goes on where it can |
| `setup.sh` stops at a patch | Delete the `nx18` folder and run it again. The patches fit commit `dfe31fc3` only |
| The build stops and names the Metal compiler | Select Xcode 27.2 or 27.3 with `xcode-select`, and install the Metal toolchain (step 1) |
| iOS closes the game | An entitlement is missing. Check the profile for both from step 3 |
| A cheat does nothing | Check that the game is 13.0.5, and [how that cheat behaves](CHEATS.md) |
| `No space left on device` while signing | Unpacking needs about 20 GB beside the IPA. Delete `local/signed` from an earlier try |

Still stuck? **[Ask on Discord](https://discord.gg/Y5zKSrMETU)**.
