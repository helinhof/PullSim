<p align="center"><img src="docs/icon.png" width="72" alt=""></p>
<h1 align="center">PullSim</h1>
<p align="center"><b>Icecrown Citadel boss practice, on repeat.</b></p>

An offline WoW 3.3.5a raid simulator: you plus 24 bots in best-in-slot gear that play their rotations and do the boss
mechanics. Pull, reset, pull again, as many times as you want. Practice your opener, or compare builds, gear and rotations.

<p align="center"><img src="docs/launcher.png" width="640" alt="PullSim window: pick your class and spec, then Start &amp; play"></p>

## Bosses

All fights are 25-man heroic.

- Lord Marrowgar
- Lady Deathwhisper
- Deathbringer Saurfang
- Festergut
- Rotface
- Professor Putricide
- Blood Prince Council
- Blood-Queen Lana'thel
- Sindragosa
- The Lich King (version 0.5.0 or newer)
- The Lich King - One Chamber (version 0.5.0 or newer): a faster kill, meant to need only one trip into Frostmourne

## Install

**Needs:** Windows 10/11 64-bit and a WoW 3.3.5a (12340) client, in any language.

1. Download **PullSim.exe** from the [latest release](../../releases/latest).
2. Put it in your WoW 3.3.5a folder, next to `Wow.exe`, and open it.
3. Pick your class and spec. You take that spec's place in the raid; tanking is left to the bots.
4. Optional: choose one of your existing characters to copy its interface, keybinds and macros.
5. Click **Start & play**. WoW opens and logs in by itself when the server is ready (if it doesn't: `PULLSIM` / `pullsim`).
6. Create a character of that class and enter the world. Your raid is waiting at the boss.

The first start takes several minutes, once. Later starts are much faster.

Everything stays in a `PullSim` folder next to the exe, and your normal WoW setup is put back when PullSim stops.

## In game

<p align="center"><img src="docs/addon.png" alt="The in-game PullSim panel: Fight, Bots, Settings and Character tabs"></p>

- **Fight:** pick the boss, then **Pull** and **Reset**. `/dbm pull 15` works too. The buttons below give you Battle
  Squawk, Hysteria, Tricks of the Trade, Power Infusion or Bloodlust / Heroism.
- **Bots:** how hard the bots hit, for all of them or by class. Your own damage is never changed.
- **Settings:** pull countdown, auto reset, ICC buff, Bloodlust at the pull, Demonic Pact, damage taken and healing.
- **Character:** import gear, gems, enchants, talents and glyphs from the Warmane armory by name or link. Pick
  professions, get any item or buff, or reset your talents.

`/pullsim` shows or hides the panel.

## Update or uninstall

- **Update:** close PullSim and replace `PullSim.exe` with the new one. It updates its own files the next time it starts.
- **Uninstall:** close WoW and PullSim, then delete `PullSim.exe` and the `PullSim` folder.
