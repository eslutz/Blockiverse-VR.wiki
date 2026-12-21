# Known Issues and Support

Blockiverse VR is in pre-release testing. It is not on the Meta Horizon Store yet — builds reach invited testers through the Meta alpha channel. Rough edges are expected right now, and your reports genuinely shape what gets fixed next. This page covers what's limited in the current build, what was recently fixed, and how to reach the developer.

## Current Limitations

These are known, intentional limits of the current build — not bugs:

- **Multiplayer requires a host.** Two headsets can play together on the same network. A group can also join a self-hosted dedicated server running the same game version. There is no public matchmaking. See [[Multiplayer]] for setup.
- **The co-op world is its own save.** Hosting a session uses a dedicated multiplayer world. You can't host one of your single-player saves for a friend yet.
- **No in-app voice or text chat.** Use Meta Quest party chat to talk while playing together.
- **Worlds have borders.** Survival Terrain loads as you travel and warns you near the outer limit. Flat Builder has a fixed border.
- **Earlier Survival Terrain saves need a fresh world.** Keep your old save and create a new one if the layout has changed. A world saved again in Alpha 52 can lose the information needed to spot an older map. See [[Gameplay and Worlds|Gameplay-and-Worlds]] for details.
- **Controllers are required.** Playing with hand tracking alone isn't supported in this release.

## Recently Fixed

Highlights from the latest test builds:

- Connected guests keep their resident progress and pets during a tracking interruption, even when the host has many past visitors.
- Both halves of beds and persistent leaves survive crossing into newly loaded areas or joining a session late.
- Partly used Spark Flares burn down after you return. Rain, snow, lightning, waterfall effects and nearby lamps work across terrain boundaries.
- Switching hands restores the pointer dot. Aiming at a resident's shoulder selects the same target the dot shows.

- **Menus are much more stable on Quest.** All menus were rebuilt as in-world panels, fixing a string of display and interaction problems — including the controller menu ray misbehaving and typing on the system keyboard landing in the wrong field.
- **The pause menu behaves again.** The Creative Tools entry opens its screen once more, and Return to Title now saves your world and takes you back to the title screen instead of closing the game.
- **Night is no longer pitch black, and lights actually light.** Earlier test builds rendered night at a few percent of daylight and placed torches and lamps gave off no light at all. There is now a moon with an eight-day phase cycle, Glowwicks and Lumen Lamps cast real pools of light, light stops at walls and the ground instead of shining through them, caves and sealed rooms are genuinely dark, and the sun, moon, and nearby placed lights cast shadows. See [[Gameplay and Worlds|Gameplay-and-Worlds]] under *Light and Dark*.
- **Torch shadows trace real shapes.** The shadow cast by a nearby Glowwick or lamp used to have a hard, blocky edge that snapped to the corners of the blocks around it — a stair-step rather than a shadow, most obvious with a torch tucked into a cave ceiling corner. The nearest placed light now traces the actual shape of whatever is blocking it. Lights further away still use the simpler block-level version, which is what keeps a room full of torches affordable on the headset.
- **Lightning is finally visible.** Storms have always thrown lightning, but you could play for hours and never see one: strikes were placed anywhere in the world and then skipped if they landed near you, so they always happened somewhere you weren't looking. What passed for a flash was a handful of tiny particles high overhead. Thunderstorms now put real bolts down at a range of distances around you, the sky flashes when they land, and the thunder arrives late and quiet for a far strike and instantly for a close one. Storms also vary in violence instead of striking at one fixed rate.
- **Effects have their proper colours.** Block-break dust, sparks, embers, rain splashes and snowflakes were all being drawn plain white regardless of what they were meant to look like. They now render in their intended colours.
- **Lumen Quartz and Staropal glow.** The natural cave crystals now give off light, as they were always meant to.
- **Real sound.** Every sound effect has been replaced with recorded audio. Breaking and placing blocks now sounds like the material you are working with — soil crumbles, stone cracks, wood splinters, glass shatters, snow compacts — and footsteps change with the ground under you across turf, stone, gravel and sand, wood, leaves, snow, and water. Mining rotates through several takes instead of repeating one clip. Weather, cave, and day/night ambience are proper recordings that run long enough not to loop obviously. Eating, drinking, scooping water from a river, splashing into water, going under, standing near lava, and landing from a fall all have sounds for the first time; so do taking damage, running low on health, and dying, which previously borrowed unrelated cues. Prefer the old block sounds? Turn on **Classic Block Sounds** in Settings → Audio & Feedback.
- **Sounds now fade with distance.** Torches, campfires, containers, and other players' block edits were audible from anywhere in the world. They now fall off properly with distance, and changing a volume slider takes effect immediately instead of waiting for the current sound to restart.
- **Walk head-bob works consistently, and footsteps land on it.** The optional head-bob comfort setting used to cut in and out at random while walking; it now runs steadily whenever you're moving on the ground, and footstep sounds are timed to the step itself instead of drifting against it. Footsteps also stop correctly while flying in creative mode and while a menu is open.
- **Creative Tools buttons no longer over-fire.** A long-standing wiring fault made every button on the Creative Tools panel — Fill, Replace, Delete, Copy, Paste, Undo, Redo — apply its action many times per click, so a single Undo could blow through your recent edits. Each button now fires exactly once.

If you hit something this list says is fixed, please report it — that's exactly what pre-release testing is for.

## Reporting a Problem

The best place to report bugs is the project's issue tracker:

**[Open a GitHub issue](https://github.com/eslutz/Blockiverse-VR/issues)**

For questions and ideas rather than bugs, use [GitHub Discussions](https://github.com/eslutz/Blockiverse-VR/discussions). If you'd rather not use GitHub, email [support@blockiversevr.com](mailto:support@blockiversevr.com).

### What to Include

The more of this you can share, the faster the problem gets found:

- Your headset model — Quest 3 or Quest 3S
- The app version or build, if you know it
- What you were doing when it happened, and steps to make it happen again
- Which mode you were in — Creative or Survival, single-player or a LAN session
- What you expected, and what happened instead
- A screenshot or video captured on your headset, if you can grab one

Everything the game records — saves, settings, logs — stays on your headset and is never sent anywhere automatically. If a save or log file would help with your report, you'll be asked for it in the issue thread, and sharing is always your choice. See the [[Privacy Policy|Privacy-Policy]] for details.

## What to Expect

Blockiverse VR is built by one person. Every report gets read, and responses are best-effort — there's no guaranteed response time. Clear reports with steps to reproduce tend to get fixed first.
