# What was changed for Super Smash Bros. Ultimate

What was changed, why, and how it was checked. The changes are in [patches/](../patches), made against [NX 18](https://github.com/kencalx/NX18) commit `dfe31fc3` (its `x3-preview` branch).

| | |
| --- | --- |
| Game | Super Smash Bros. Ultimate, `01006A800016E000`, 13.0.5 (`v2031616`), main build `21450C647B8C5940` |
| Engine | Bandai Namco's own, with NVN graphics |
| Starting point | NX 18's profile for 13.0.5, which already plays the game on an iPhone |

**Contents:** [1 Cheats](#1-cheats-a-signed-app-can-use) · [2 Invincible](#2-an-invincible-that-protected-the-wrong-players) · [3 Gold and spirit points](#3-gold-and-spirit-points) · [4 Rebuilds](#4-a-changed-cheat-that-stayed-the-same) · [5 Shared fixes](#5-fixes-shared-with-other-games) · [What was tested](#what-was-tested) · [Known issues](#known-issues)

## 1. Cheats a signed app can use

- **Problem:** the public cheats for running, jumping, knockback, one-hit KOs and standing still replace instructions. iOS refuses that in a signed app, so they do nothing.
- **Answer:** while the app is built, each of those places gets a branch to a small piece of code that looks at a switch. Off, it runs the game's own instruction. On, it runs the cheat's. The cheat menu only writes the switch, which is data. The table is [`cheats_13.0.5.tsv`](../patches/0003-smash-ultimate-13.0.5.patch): 14 switches at 8 places.
- **Player cheats** follow pointers from the game's fighter manager to the fighter. Each step is checked, so nothing is written before a battle has begun.
- **Checked by:** trying each cheat in battles on a Mac, on and off ([what was seen](CHEATS.md#how-they-were-checked)). `t_cheats` covers the engine part.
- **Patches:** [0002](../patches/0002-built-in-cheats.patch) for the engine, [0003](../patches/0003-smash-ultimate-13.0.5.patch) for this game

## 2. An Invincible that protected the wrong players

- **Symptom:** with the public Invincible on, players 3 and 4 could not hurt player 2 either.
- **Cause:** it drops the hit without looking closely enough at who is being hit.
- **Fix:** the hit is dropped only when it lands on player 1.
- **Checked by:** a four-player battle: player 1 stayed at 0% for about 30 seconds while the computer players went on hurting each other.

## 3. Gold and spirit points

- **Symptom:** the public codes change nothing.
- **Cause:** they are the ones for 1.0.0. No code in 13.0.5 uses that address.
- **Fix:** the game keeps its save in memory in the same order as in the file. The two numbers were found there, behind one pointer (`main+0x5314508`).
- **Checked by:** 999,999 in the Shop and on the Spirits pages.

## 4. A changed cheat that stayed the same

- **Symptom:** after the cheat table was changed, the next build still had the old code.
- **Cause:** NX 18 skips the rewriting step when nothing it depends on has changed, and it didn't know about the cheat table.
- **Fix:** the table now counts.
- **Checked by:** the next build rewrote the code, and the new instructions were in it.

## 5. Fixes shared with other games

Patch [0001](../patches/0001-shared-engine-fixes.patch) is used in our other NX 18 ports too: each part of a game keeps its own sound decoder internals (clear Opus voices), and leftover data in new textures and buffers can't show up as white pixels. They come from [HogwartsiOS](https://github.com/ibuhs/HogwartsiOS). Smash was not tested without them.

## What was tested

- **On a Mac:** five sessions without a crash: the opening, the menus, a one-on-one battle to its results, four-player battles, leaving a battle, the Shop, the Spirits pages, and a save loaded after a restart.
- **On an iPhone Duo:** two sessions, 8 minutes together. Their figures are in the [README](../README.md#performance).
- **Not tested:** boss fights, World of Light, several controllers, and long sessions on a hot phone.

## Known issues

- **No 30 FPS mode.** The game moves one step per picture, so at 30 FPS it would run at half speed. NX 18 therefore doesn't hold it at 30 on a hot phone as it does with other games.
- **Offline only.** There is no online play.
