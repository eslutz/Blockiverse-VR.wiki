# Blockiverse VR

Blockiverse VR is a Quest-first VR voxel sandbox for Meta Quest 3 and Meta Quest 3S. The project goal is a comfortable, controller-driven voxel game with creative building, survival crafting, ruleset-defined worlds, local LAN co-op, original art/audio, and a release path through Meta release channels and the Meta Horizon Store / Early Access.

## Project Principles

- Treat the committed execution plan and rulesets as the source of truth.
- Build for Meta Quest 3 / Quest 3S first.
- Preserve comfort: teleport, snap turn, height reset, readable VR menus, and no forced smooth locomotion.
- Use original names, textures, sounds, UI, structures, vegetation, creatures, and branding.
- Keep single-player and local LAN multiplayer reliable before promoting cloud private worlds.
- Use Meta Quest party chat for voice; do not add in-app voice chat unless the roadmap and rulesets change.
- Keep `main` protected and releasable; use short-lived branches and pull requests.

## Current Status

Blockiverse VR is in active development. The repository contains the Unity 6 Quest project, canonical rulesets, local validation scripts, generated original assets/audio, store-readiness notes, and GitHub Actions for repository checks, release APK packaging, store-candidate validation, and website deployment.

The public website is [blockiversevr.com](https://blockiversevr.com). Community questions, ideas, and feedback live in [GitHub Discussions](https://github.com/eslutz/Blockiverse-VR/discussions).

## Wiki Pages

- [[Getting Started|Getting-Started]]
- [[Gameplay and Worlds|Gameplay-and-Worlds]]
- [[Game Design and Rulesets|Game-Design-and-Rulesets]]
- [[Architecture|Architecture]]
- [[Roadmap|Roadmap]]
- [[Testing and Verification|Testing-and-Verification]]
- [[Art Direction|Art-Direction]]
- [[Release and Store Readiness|Release-and-Store-Readiness]]
- [[Privacy Policy|Privacy-Policy]]
- [[Support|Support]]
- [[Contributing|Contributing]]
- [[Discussions|Discussions]]

## Source Documents

The source repository remains the authority for implementation details:

- [`README.md`](https://github.com/eslutz/Blockiverse-VR/blob/main/README.md) - compact project summary.
- [`AGENTS.md`](https://github.com/eslutz/Blockiverse-VR/blob/main/AGENTS.md) / [`CLAUDE.md`](https://github.com/eslutz/Blockiverse-VR/blob/main/CLAUDE.md) - maintainer and agent workflow policy.
- [`docs/roadmap/blockiverse_vr_execution_plan.md`](https://github.com/eslutz/Blockiverse-VR/blob/main/docs/roadmap/blockiverse_vr_execution_plan.md) - canonical milestone and phase plan.
- [`docs/rulesets/`](https://github.com/eslutz/Blockiverse-VR/tree/main/docs/rulesets) - canonical gameplay, save, menu, multiplayer, environment, structure, vegetation, audio/VFX, and known-good rulesets.
- [`docs/adr/`](https://github.com/eslutz/Blockiverse-VR/tree/main/docs/adr) - accepted architecture decisions.
- [`CHANGELOG.md`](https://github.com/eslutz/Blockiverse-VR/blob/main/CHANGELOG.md) - completed work log.
