# Gameplay and Worlds

Every Blockiverse VR world is generated from a seed, shaped by the options you pick on the New World screen, and saved on your headset. This page covers the two game modes, the world presets, how seeds and saves work, the day/night cycle and weather, and the creative toolset. For the New World screen walkthrough, see [[Getting Started|Getting-Started]]; for the button mapping, see [[Controls|Controls]].

## Two Ways to Play

You choose a world's game mode when you create it — the mode is part of the world.

| | Creative | Survival |
|---|---|---|
| **Blocks** | Unlimited, straight from the full catalog | Mined, gathered, and crafted |
| **Breaking** | Instant | Takes time and the right tool |
| **Health, hunger, thirst** | You're immune — vitals never drop | Very much your problem |
| **Movement** | Walking, plus flight | Walking (and sprinting, while your stamina lasts) |
| **Extras** | Region tools, spawners, time and weather controls | Crafting stations, farming, structures with loot |

### Creative Mode

Creative mode is for building. Every block in the game is available in unlimited supply from the block catalog, blocks break instantly with no tool required, nothing can hurt you, and you can fly — double-tap jump to toggle flight (see [[Controls|Controls]]). Creative worlds also unlock the Creative Tools screen and the catalog browser described below.

### Survival Mode

Survival mode makes you earn every block: mine with the right tool, manage health, hunger, thirst, and stamina, craft your way up the tool ladder, farm, and explore for loot. The whole loop has its own page — see the [[Survival Guide|Survival-Guide]].

A couple of boundaries between the modes:

- Survival worlds require the **Survival Terrain** preset. Flat Builder is available in Creative.
- LAN co-op plays in its own shared world, which runs in survival mode — see [[Multiplayer|Multiplayer]].

## World Presets

The **World Preset** selector on the New World screen decides what kind of world is generated:

| Preset | What You Get |
|---|---|
| **Survival Terrain** | The full generated world: seven biomes (Meadow, Pinewild, Wetland, Drybrush, Dunes, Tundra, Highlands), caves, lakes and seas, ore veins, vegetation, and rare structures. The only preset survival worlds can use — and a great creative canvas too, if you want scenery. |
| **Flat Builder** | A perfectly flat meadow: a turf surface over a few layers of soil with stone beneath. No caves, no water, no plants — just a clean slate. Creative only. |

New single-player worlds start with a 384 × 384 block area. On **Survival Terrain**, you can keep walking beyond it. Terrain loads as you travel, up to 8,192 blocks from the center along each horizontal axis. Watch for a warning as you approach the outer limit. **Flat Builder** stays within the starting area.

## Seeds: Same Seed, Same World

Every world is built from its seed, and generation is fully deterministic:

- The New World screen fills in a fresh random seed each time. Keep it, or enter your own.
- A number is used exactly as typed (the headset number pad opens for numeric seeds). Any other text — a name, a phrase — is turned into a number in a stable way, so `my cozy valley` builds the same world on every headset, every time.
- Share your seed, preset and game version to let a friend start on the same map. Updates can change the landscape and move towns, even with the same seed.

Rumor has it at least one special seed generates a world of its own. Happy hunting.

## Texture Sets

Each world has a block art style, picked on the New World screen:

- **Enhanced** (the default)
- **AI Simplified**
- **AI**
- **Original**

The texture set is saved with the world, so it looks the same every time you load it.

## Day and Night

A full day/night cycle lasts **20 real-world minutes**. The sun rises on one horizon, arcs overhead, and sets on the opposite horizon, and the moon takes over the sky for the night. The soundtrack follows the clock too, with different music for day, night, and the deep caves, and so does the world around you — daytime meadow birds and insects give way to a night bed, and underground both are replaced by cave ambience.

Nights are dark but not blind: moonlight keeps the open world navigable, and how bright it is depends on the moon's phase. The moon cycles through **eight phases over eight in-game days** — a full moon lights the night at roughly a quarter of full daylight, and a new moon at about a fifteenth — so some nights are far darker than others. Open sky at night still reads clearly as night, with the landscape washed cool and blue.

In creative worlds, you don't have to wait for sunrise — the Creative Tools screen can set the time of day directly, speed the cycle up or slow it down, or pause it entirely.

## Light and Dark

Light behaves like light:

- **Light-giving blocks cast real light.** A placed **Glowwick** (the handcraft torch), **Lumen Lamp**, **Campfire**, or **Spark Flare** throws a pool of light onto everything around it, with brighter blocks reaching further — a Glowwick reaches about nine blocks, a Lumen Lamp fourteen. Molten **Emberflow** glows in the deep caves, and the natural **Lumen Quartz** and **Staropal** crystals you mine give off a faint glow of their own.
- **Light does not pass through solid blocks.** A torch on the far side of a wall, or on the surface above you, does nothing for the room you're in. Underground, the only light is what reaches you through an opening or what you bring with you.
- **Caves and sealed rooms are dark.** Walk into a tunnel and the daylight fades over the first dozen blocks until there's none left; a room with no window and no light source is black until you place something that glows.
- **Everything casts shadows.** The sun and moon throw shadows across the terrain and anything you build, and the nearest placed light casts its own — tracing the real shape of whatever stands in its way rather than the edges of the blocks around it. Shadows are kept short-range so the game stays smooth on the headset.

See the [[Survival Guide|Survival-Guide]] for how to craft lights.

## Weather

Weather shifts on its own as you play, moving between ten conditions: Clear, Partly Cloudy, Overcast, Light Rain, Heavy Rain, Thunderstorm, Light Snow, Heavy Snow, Blizzard, and Fog.

Weather isn't just scenery:

- Cloud cover, rain, and storms dim the world and thicken the fog.
- The same storm can be rain where you're standing and snow on the peak above you — what falls depends on how cold that particular spot is, not on the sky as a whole.
- In the tundra, snowfall piles up a snow layer on open ground, and it melts away again under clear skies.

### Thunderstorms

Thunderstorms are worth stopping to watch.

Bolts come down at **varying distances**. Some land close enough to fill your view; others are thin
silhouettes far off toward the horizon. Three things tell you how far away a strike was, and they
agree with each other:

- **The bolt itself** — closer strikes are bigger and brighter.
- **The flash** — a nearby strike washes out the whole sky for an instant; a distant one gives no
  flash at all.
- **The thunder** — this is the clearest cue. A close strike cracks almost immediately; a distant
  one takes a couple of seconds to reach you, and arrives quieter. If the sound seems late, that
  isn't lag — that's how far away the lightning was.

**No two storms are the same.** Each one has its own temperament: some grumble along with the
occasional distant strike, others are genuinely violent. Storms also build, peak, and taper rather
than firing at a steady rate, so a long storm surges and lulls.

**Lightning can't hurt you.** It's atmospheric — it won't damage you, your buildings, or anything
else. It does leave a mark where it lands: meadow turf chars to dry turf, and leafmoss burns away.
It never strikes near your spawn point, and never right on top of you or another player.

If flashing light is a problem for you, **Reduced Flash** in Settings turns off both the bolt and
the sky flash. You'll still hear the thunder, so you still know a storm is happening.

In creative worlds, the Creative Tools screen lets you cycle the weather through every condition on demand.

## Your Worlds and Saves

**Coming from an older Alpha?** Survival Terrain saves from before Alpha 52 use an earlier layout. If your save cannot open, choose **New World** and give it a different name. The original stays on your headset. The game does not move your buildings or residents to the new map. This applies to Creative worlds built on Survival Terrain too. Compatible saves, including Flat Builder worlds, can still open.

If you already saved an older world in Alpha 52, the game may no longer recognize its original layout. If buildings or towns look misplaced, keep that save and start a new world.

Worlds are saved on your headset as named slots, and saving mostly takes care of itself:

- A world is saved to disk the moment you create it.
- While you play, the game **autosaves every 5 minutes** (hosted multiplayer worlds autosave on the same schedule).
- **Save Game** in the pause menu saves on demand, and **Return to Title** saves before leaving the world.

A save remembers far more than your blocks: where you were standing and facing, your health, hunger, thirst, and stamina, your inventory, the time of day and the exact weather, growing saplings and crops, and even a kiln or forge mid-craft — everything picks up right where you left off. Saves only record what you've changed, and the rest of the world is rebuilt from the seed, so even big worlds stay small on disk.

From the title menu:

- **Continue** jumps into your most recently played world.
- **Load World** lists every save. Pick one to load it, or open **Details** to see its info and **Play**, **Rename**, **Duplicate**, or **Delete** it. Deleting asks you to confirm — it can't be undone.

One pre-release caveat: the save format is still evolving, and worlds saved by older alpha builds may fail to load in newer ones. See [[Known Issues and Support|Known-Issues-and-Support]].

## Creative Tools

In a creative world, the pause menu's **Creative Tools** screen is your heavy machinery. Everything here works on the block you're aiming at with your dominant hand.

### Region Tools

Mark two corners — **A** and **B** — by aiming at blocks, and the region between them becomes your selection:

- **Fill** the region with your selected block, **Replace** one block type with another, or **Delete** the region entirely (each up to 32,768 blocks at a time).
- **Copy** a region (up to 65,536 blocks) and **Paste** it wherever you're aiming — great for repeating builds.
- **Undo** and **Redo** step back and forward through your last 50 region edits.

Region tools work in single-player creative worlds only — they're disabled during LAN sessions.

### Spawners and Pick Block

- **Spawn Tree** grows a tree at the spot you're aiming at.
- **Spawn Ruin** drops a generated structure there.
- **Pick Block** puts the block you're aiming at straight into your hand — the fastest way to match an existing build.

### Environment Controls

Sliders and buttons for the world itself: set the time of day, speed up or slow down the day cycle, pause and resume it, and cycle the weather through every condition.

## Browsing the Block Catalog

In a creative world, the blocks menu on your support-hand grip opens the **catalog browser** — your palette for the whole game:

- **Categories** group every block — terrain, stone, wood, foliage, crops, saplings, ores, minerals, crafted blocks, lighting, storage, stations, fluids, and more. Cycle through them with the arrows.
- Each category shows a **3×4 grid** of blocks, with pages for the bigger categories.
- **Search** by name — the search field raises the headset keyboard.

Picking a block selects it in your hand, in unlimited supply — aim and place. If you want to wander without accidentally editing the world, toggle block editing off (see [[Controls|Controls]]).
