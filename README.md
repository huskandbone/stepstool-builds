# Step Stool

**A joke plugin for FINAL FANTASY XIV that makes fun of the height meta.** Made by Husk & Bone.

> ### This is a joke.
> It exists to make fun of people who take the height thing way too seriously.

![Six step stools: painted roses, rose china mosaic, metal, black, moon and stars, and pastel moon and stars](images/looks.png)

The height meta has gotten ridiculous. Somewhere along the way, girls started standing on little boxes just to keep up
with it, which is silly and infantilizing. So if you need to be tall that badly, here: get a step stool.

You pull it out, climb it one step at a time, and stand up there as if nothing happened. Your own idles, poses and dances
keep playing on top. It's a joke, but it's a joke that works.

There's a sticker under the top step, for everyone looking up at you:

![Under the top step, a sticker reads: This is a joke. People, stop being 12 feet tall.](images/sticker.png)

## What you need

- FINAL FANTASY XIV started through XIVLauncher, with Dalamud (API 15)
- [Penumbra](https://github.com/xivdev/Penumbra), which shows the stool and the climb
- SimpleHeels, which does the lifting (in Dalamud's own plugin list)
- The **Plush Cushion** minion, which becomes the stool

## Install

1. In game, type `/xlsettings` and open **Experimental**.
2. Under **Custom Plugin Repositories**, paste this link, press **+**, make sure it's ticked, then **Save and Close**:

   ```
   https://raw.githubusercontent.com/huskandbone/plugins/main/repo.json
   ```

3. Type `/xlplugins`, search for **Step Stool**, and press **Install**.
4. The Step Stool window opens by itself. Press **Install the stool**: it downloads the stool mod (39 MB), gives it to
   Penumbra and switches it on.

Would you rather install the mod yourself? Get
[StepStool-mod-1.2.0.pmp](https://github.com/huskandbone/stepstool-builds/raw/main/StepStool-mod-1.2.0.pmp) and drop it
into Penumbra.

## Using it

<img src="images/window.png" alt="The Step Stool window, with buttons to climb, three sizes, four widths and six looks" width="360">

Press **Bring out the stool and climb up**. That's it.

| Size | Steps | How much taller |
|---|---|---|
| Small | 2 | 14 inches (36 cm) |
| Medium | 3 | 33 inches (84 cm) |
| Large | 4 | 47 inches (120 cm) |

**How wide** is up to the stool: **Fits you** picks a wider one for bigger bodies, and you can pick one yourself. It never
gets taller, only wider.

![The same step stool in four widths: normal, wide, extra wide and giant](images/widths.png)

- **Change size, width or look** while you're up there and you climb down, swap stools and climb back up.
- **Walked off by accident?** Stay close and press **Climb back on**.
- **A newer stool?** The window says so. Press **Update the stool** and it's swapped in. Your settings stay.
- **Your look:** the window follows LE-C UI's look if you use it. Otherwise pick one with the palette button at the top.

| Command | What it does |
|---|---|
| `/stool` | Opens the window |
| `/stool up` | Brings out the stool and climbs it |
| `/stool down` | Climbs down |
| `/stool back` | Climbs back on after you walked off |
| `/stool away` | Puts the stool away |
| `/stool size 1` to `3` | Picks a size |
| `/stool width 1` to `4` | Picks a width: normal, wide, extra wide or giant |
| `/stool width fit` | Picks the width that fits you |
| `/stool look 1` to `6` | Picks a look |

## Good to know

- **Who sees it:** you, and people you sync mods with. To everyone else you're standing next to a cushion.
- **While the mod is on**, the emotes Stagger and Upset are the climb, and the Plush Cushion is a stool.
- **Lalafell** can use the stool but have no climbing animation yet.
- If another mod uses the same minion or emotes, the window says which one. **Fix the mod** puts the stool first.

## Something wrong?

[Open an issue](https://github.com/huskandbone/stepstool-builds/issues) and say what you pressed, what happened, and your
character's race.

## Credits

The climb is based on motion captures from the Carnegie Mellon University Graphics Lab
([mocap.cs.cmu.edu](http://mocap.cs.cmu.edu)), created with funding from NSF EIA-0196217. The window's fonts are under
the SIL Open Font License, with their licences in the plugin's Fonts folder.

Step Stool is a fan-made tool and isn't affiliated with or endorsed by Square Enix.
FINAL FANTASY XIV © SQUARE ENIX CO., LTD.
