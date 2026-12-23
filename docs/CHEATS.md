# Cheats

25 cheats come with the app, all off at first. Open the in-game menu › **Cheats** and turn on what you want.

Every one was tried in the game on a Mac except **Bosses Stand Still**, which needs a boss fight.

> [!WARNING]
> **Gold** and **Spirit Points** change your save, and the amounts stay after you turn them off. Leave them off to keep your own.

| Player 1 | |
| --- | --- |
| Damage Stays at 0% | Your damage is set back to 0 all the time. The number on screen follows at the next hit |
| Invincible | Attacks on player 1 don't count. The others can still be hurt |
| Attack Power x2, x5, x10 | Your attacks do more damage |
| Attack Reach x2, x3 | Your attacks cover a larger area, from the next attack on |
| 99 Stocks | You always have 99 |

| Collection | |
| --- | --- |
| Gold: 999999 | Shown in the Shop |
| Spirit Points: 999999 | Shown on the Spirits pages |

| Opponents (players 2 to 8) | |
| --- | --- |
| Damage Stays at 300% | They fly at the first good hit |
| Last Stock | They are always on their last one |

| Computer players and bosses | |
| --- | --- |
| Computer Players Stand Still | They stop deciding. One that was holding its shield keeps holding it |
| Bosses Stand Still | Not tried |

| Everyone | |
| --- | --- |
| One-Hit KO | One hit is enough, for you too |
| Run Speed x1.25, x1.5, x1.75, x2 | Everyone runs faster |
| Jump Height x1.25, x1.5, x1.75, x2 | Everyone jumps higher |
| Knockback x2, x31 | Hits send everyone further |

**Attack Power** and **Attack Reach** come as an "on" and an "off" entry: "off" puts the game's own value back.

## How they were checked

On a Mac, in four-player battles against computer players, with the same cheat on and off:

- **Invincible:** player 1 stayed at 0% for about 30 seconds while two of the computer players were hurt up to 77% and 58%.
- **Attack Reach x3:** a jab from the same spots hit 4 of 10 times, and 1 of 10 without it.
- **Attack Power:** the value reaches the attack and goes back with "off". The damage of an x10 hit was not measured.
- **Gold and Spirit Points:** both show 999,999 in the game.

On the iPhone the app's log shows the whole list loaded, but not which cheats were used.

## Why they work on an iPhone

iOS doesn't let a signed app change its own instructions, which is what most public Smash cheats do. Here those changes are [built into the game's code as switches](FIXES.md#1-cheats-a-signed-app-can-use) while the app is made, and the cheat menu only flips a number the switch reads. The rest write to the fighters' or the save's data, and wait until it exists.

They are for version **13.0.5** only (main build `21450C647B8C5940`). To build without the list, put `NO_CHEATS=1` in front of `tools/build.sh`.

## Sources

The code changes come from the public lists for 13.0.0 to 13.0.4. Each place was read in 13.0.5 before it was used. The cheats for a player's damage, power, reach and stocks, and those for gold and spirit points, were made for this port.

- [CheatsHunter](https://github.com/xenocard/CheatsHunter)
- [nx-cheats-db](https://github.com/sthetix/nx-cheats-db)

Left out, because they don't do what they say in 13.0.5: the public gold and spirit point codes, a "0% damage" pointer from 9.x, and "999999D Money".
