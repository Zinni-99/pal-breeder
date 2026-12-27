# Pal Breeder

A Palworld companion app for Linux and Windows: an organized library of all your Pals and
their stats, auto-synced from your save, with breeding help. Inspired by ARK
Smart Breeding, not a port.

## Install on Arch (no build needed)

1. Download `pal-breeder-0.5.0-linux.tar.gz` from the [newest release](https://github.com/Zinni-99/pal-breeder/releases/latest) and unpack it.
2. Install the web view the app uses: `sudo pacman -S --needed webkit2gtk-4.1`
3. Open a terminal in the unpacked folder and run `bash install.sh` (no Python needed since 0.4:
   the app reads saves itself).
4. Open **Pal Breeder** from your app menu.
5. Go to **Settings**, pick your world. That's it: whenever the game saves,
   new and changed Pals come in by themselves (checked every 10 seconds).
   In a co-op world, tick "Only the host's Pals" to leave out your friend's.

Your save is only read, never written: the reader works on a copy.
The library is kept in `~/.local/share/pal-breeder/library.json` (previous copy in `library.json.bak`).

## Install on Windows 10/11

1. Download `Pal-Breeder-0.5.0-Windows-setup.exe` from the [newest release](https://github.com/Zinni-99/pal-breeder/releases/latest) and run it. It isn't code-signed, so Windows
   may say "Windows protected your PC": click **More info**, then **Run anyway**.
2. Open **Pal Breeder**, go to **Settings**, pick your world.

No Python or admin rights needed. It uses Microsoft's WebView2, which Windows 11
already has; if it's missing, the installer tries to download it.
Saves are read from `%LOCALAPPDATA%\Pal\Saved\SaveGames` (Steam). Only worlds saved on
that PC show up, so in co-op that's the host's PC. Game Pass saves aren't supported.
The library is kept in `%APPDATA%\pal-breeder`; uninstalling leaves it there.

## Updates

Since 0.5.0 the app updates itself. It looks for a new version when it starts and every
6 hours, downloads it in the background, and offers **Restart now**. If you pick **Later**,
the update goes in when you close the app. Turn this off or check by hand in **Settings > App updates**.
Updates come from the project's GitHub releases page and are only installed if their signature is right.
Versions before 0.5.0 can't update themselves: install 0.5.0 by hand once.

## What it does

- **Library**: every Pal in one grid. Species list with counts on the left,
  IV cells coloured red to green, combat and work scores, passives coloured
  good/bad/unrated, ⭐ on good ones, and a detail panel. Sort any column,
  filter by world, sex, ⭐ or advice, ↑/↓ to move, Enter to edit.
- **Auto advice** (toggle): Breed, Keep, Condense or Release for each of your own Pals,
  with the reason. Lock a Pal as a keeper to never see Condense/Release for it.
  Advice only: condensing and releasing can't be undone in game, so check first.
- **Breeding Plan**: make lines (combat, work, or your own passive list) for a
  species; see your best Pals for it and suggested ♂+♀ pairs.
- **Breed**, **Partner Finder**, **Breeding Log** (with an IV inheritance check), **Paldeck**.
- **Settings**: auto-sync, import an export file, JSON/CSV backup and restore.


## Data and licenses

- Game data: palworld.wiki.gg (CC BY-SA 4.0), pulled 2026-12-21. Unverified against game files.
- Save reading: palworld-save-tools 0.24.0 (MIT) and oozextract (MIT, via tools/plm-decompress).
  oozextract's license says MIT but doesn't state where its code came from.
- Also in the save reader: flate2 and chrono (both MIT OR Apache-2.0).
- Updates: tauri-plugin-updater (MIT OR Apache-2.0).
- Dependencies: preact (MIT), vite (MIT), vite-plugin-singlefile (MIT),
  @preact/preset-vite (MIT), vitest (MIT), typescript (Apache-2.0).

Pal Breeder is a fan-made tool and is not affiliated with Pocketpair.
