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

3. If the game is running, quit it completely and start it again. WoW only
   loads an addon's files when it starts or reloads, and a `/reload` may miss
   newly added ones.

To update, delete the old `PTrack` folder and unzip the new one in its place.
Your recorded fights are kept: they are saved elsewhere.

## Using it

There is nothing to set up. From when you install it, each fight in which you do
damage or healing is recorded when combat ends. Earlier fights cannot be added.
It takes its figures from the game's built-in damage meter; if nothing is being
recorded, check that the meter is turned on in the game's options.

Click the **minimap button**, or type **`/pt`** (or `/ptrack`), to show or hide
the graph. Right-click the button for the options; drag it to move it.

- **One character:** every fight as a dot, grouped by level, with each level's
  median and one trend line across the levels shown. Dots are coloured as solo,
  party, raid or PvP. PvP means you targeted an enemy or duelling player during
  the fight.
- **Item level:** underneath, your average item level, with a dot where your gear
  changed. Point at a dot to see the item level and items before and after.
- **Stats:** an optional graph of your attributes and other figures as they stood
  going into each fight: strength, attack power, crit, armour and so on. Tick
  **Stat graph** in the options, then click **(change)** under it and pick as many
  as you like. With more than one, **each line has its own scale**, so compare
  their shapes, not their heights; they are set slightly apart so that none hides
  another. Buffs are included in the figures; point at the graph to see which were
  on. Stats are recorded from version 1.2.0; earlier fights have none.
- **All characters:** a line for each character's median at each level, in class
  colours.
- **Hover** over a fight for its details.
- **A new fight** flashes with its figure while the window is open. If your
  settings hide it, it says why.
- **HPS:** fights with no healing get no dot and do not count towards the median
  or trend. They keep their place, so the DPS and HPS graphs line up.

**Options:** click the cog, or type `/ptrack options`.

- **View:** this character or all characters; the item level and stat graphs on
  or off; size levels by their number of fights. Comparing all characters, the
  stat graph shows one stat: the one you picked most recently.
- DPS or HPS, hiding very short fights and, in DPS, those below a minimum DPS.
- **Include:** which of solo, party, raid and PvP to show.
- A range of levels, with the two-handled slider.
- How see-through the background is and, separately, the graphs and text.

**Window:** drag it to move it; drag the bottom-right corner to resize it, and
right-click that corner for the standard size. **lock**, in the same corner,
holds it in place. Small windows leave out the captions and the lower graphs;
where there is room for only one lower graph, the stat graph takes it if ticked.
Escape shuts the options, but not the graph: use the cross, the minimap button or
`/pt` for that.

DPS and HPS are your damage or healing divided by the time *you* spent in
combat, so they may not match the damage meter. Where your combat time is not
known, the meter's own figure is used. Very short fights give jumpy numbers.

`/ptrack status`, `/ptrack dump` and `/ptrack chars` show the recorded data in
chat.

## Your data

PTrack sends nothing to anybody. It saves your characters' names and classes and
their fights (time, level, damage, healing, enemy name and level, gear, your
stats and the buffs on you going in) on your own computer. The game writes this to disk when you log out or `/reload`.
"All characters" means those recorded by that installation under the same WoW
account.

## Not yet tested

This is an early release, tried mainly on solo play in the open world.

- **Dungeons, raids and PvP** have not been tried, so the raid and PvP colours
  have not been seen working.
- **Pet damage:** we have not checked whether your figures include it.
- **Enemy colours** in the fight details have had only limited checking; please
  report any that differ from the game's. An enemy you never targeted shows no
  level.
- **The stat graph** with several lines is new and had not been tried in the game
  when released.
- **Gear change details** may show an item number instead of its name.
- **The minimap button** assumes a round minimap.

## Reporting something

Open an [issue](https://github.com/Hartkase/PTrack-releases/issues) — say what
you were doing and what you expected instead. If the addon showed an error, the
text from BugSack or BugGrabber is a great help.
