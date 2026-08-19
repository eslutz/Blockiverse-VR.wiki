# Known Issues and Support

Blockiverse VR is in pre-release testing. It is not on the Meta Horizon Store yet — builds reach invited testers through the Meta alpha channel. Rough edges are expected right now, and your reports genuinely shape what gets fixed next. This page covers what's limited in the current build, what was recently fixed, and how to reach the developer.

## Current Limitations

These are known, intentional limits of the current build — not bugs:

- **Multiplayer is local network only.** Co-op supports two players — you plus one friend — on the same Wi-Fi network, joining by the host's IP address. There is no online matchmaking and no cloud-hosted worlds yet. See [[Multiplayer]] for setup.
- **The co-op world is its own save.** Hosting a session uses a dedicated multiplayer world. You can't host one of your single-player saves for a friend yet.
- **No in-app voice or text chat.** Use Meta Quest party chat to talk while playing together.
- **Worlds have borders.** Every world is generated at a fixed size — terrain doesn't stretch on forever.
- **Older test saves may stop loading.** While the game is pre-release, a save-format change can make worlds from earlier test builds unloadable. The game refuses an old save with a clear error rather than trying to convert it.
- **Controllers are required.** Playing with hand tracking alone isn't supported in this release.

## Recently Fixed

Highlights from the latest test builds:

- **Menus are much more stable on Quest.** All menus were rebuilt as in-world panels, fixing a string of display and interaction problems — including the controller menu ray misbehaving and typing on the system keyboard landing in the wrong field.
- **The pause menu behaves again.** The Creative Tools entry opens its screen once more, and Return to Title now saves your world and takes you back to the title screen instead of closing the game.
- **Night is no longer pitch black, and lights actually light.** Earlier test builds rendered night at a few percent of daylight and placed torches and lamps gave off no light at all. There is now a moon with an eight-day phase cycle, Glowwicks and Lumen Lamps cast real pools of light, light stops at walls and the ground instead of shining through them, caves and sealed rooms are genuinely dark, and the sun, moon, and nearby placed lights cast shadows. See [[Gameplay and Worlds|Gameplay-and-Worlds]] under *Light and Dark*.
- **Lumen Quartz and Staropal glow.** The natural cave crystals now give off light, as they were always meant to.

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
