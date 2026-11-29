# PTrack — Power Tracker

Records your DPS and HPS for each fight over a character's whole career, and
graphs it against level and gear. For **WoW Forever** only.

**[Download the latest version](https://github.com/Hartkase/PTrack-releases/releases/latest)**

This repository holds downloads only. The source lives in a private repo.

## Installing

1. On the [releases page](https://github.com/Hartkase/PTrack-releases/releases/latest),
   download **`PTrack-<version>.zip`** from the Assets list.

   Not the green *Code* button, and not "Source code (zip)" — those do not
   contain the addon.

2. Unzip it into your AddOns folder, so that you end up with a folder called
   exactly `PTrack`:

   ```
   World of Warcraft\_forever_\Interface\AddOns\PTrack\PTrack.toc
   ```

3. Restart the game, or type `/reload` if you are already logged in. WoW only
   loads addon code at login, so a copied folder does nothing until then.

To update, delete the old `PTrack` folder and unzip the new one in its place.
Your recorded fights are kept: they are saved elsewhere.

## Using it

There is nothing to set up. From when you install it, each fight in which you do
damage or healing is recorded when combat ends. Earlier fights cannot be added.
It takes its figures from the game's built-in damage meter; if nothing is being
recorded, check that the meter is turned on in the game's options.

Type **`/ptrack`** to open the graph.

- **One character:** every fight, grouped by level, with each level's median and
  one trend line across the levels shown. Underneath: your average item level,
  with a mark where your gear changed.
- **All characters:** a line for each character's median at each level, in class
  colours.
- **Hover** over a fight for its details.

**Options:** click the cog, or type `/ptrack options`, to choose DPS or HPS, hide
very short fights, show all characters, size levels by their number of fights,
pick a range of levels with the two-handled slider, and make the background more
see-through.

**Size:** drag the bottom-right corner. Right-click it for the standard size.
Small windows leave out the captions and the item level section.

DPS and HPS are your damage or healing divided by the time *you* spent in
combat, so they may not match the damage meter. Where your combat time is not
known, the meter's own figure is used. Very short fights give jumpy numbers.

`/ptrack status`, `/ptrack dump` and `/ptrack chars` show the recorded data in
chat.

## Your data

PTrack sends nothing to anybody. It saves your characters' names and classes and
their fights (time, level, damage, healing, enemy name and level, gear) on your
own computer. The game writes this to disk when you log out or `/reload`.
"All characters" means those recorded by that installation under the same WoW
account.

## Not yet tested

This is an early release, tried mainly on solo play in the open world.

- **Dungeons and raids** have not been tried.
- **Pet damage:** we have not checked whether your figures include it.
- **Enemy colours** in the fight details have had only limited checking; please
  report any that differ from the game's. An enemy you never targeted shows no
  level.
- **Gear change details** may show an item number instead of its name.

## Reporting something

Open an [issue](https://github.com/Hartkase/PTrack-releases/issues) — say what
you were doing and what you expected instead. If the addon showed an error, the
text from BugSack or BugGrabber is a great help.
