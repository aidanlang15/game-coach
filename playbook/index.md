# The playbook

How we built our Roblox games with Claude Code: Battle for Pets (pet collecting and action pet fights, by two friends), Axel (racing), +1 Mecha Cyborg, +1 TikTok Fame, and the newer Dig the Desert, AvatarArena and a creature-collecting story game. Battle for Pets is the deep source; lessons from the others are in `examples/other-games.md`. Each guide covers what we built, how we worked with Claude on it, the rules we follow now and why, the mistakes, short code snippets, prompts that worked, and how to start the same thing in your game.

The guides come from our notes and task logs, so "the user" in them means us, the people telling Claude what to build, and the quotes are our own words to Claude.

The guides are written at our scale, with our game's names: Clover Meadow, Seashell Coast and Starfall are areas or updates in Battle for Pets, and the Kraken is a boss. If you're new, start with each guide's "Do it in your game" section and come back to the rest when you need it.

Pick the guide by what you're about to build. Any chat can use these: tell Claude "first read ~/.claude/skills/game-coach/playbook/<guide>.md", or ask the coach with `/game-coach how <topic>`.

| Guide | Use it for |
| --- | --- |
| [world-building.md](world-building.md) | Maps, zones, areas and gates, terrain, lighting, generated layouts, race tracks, event zones |
| [battles-and-bosses.md](battles-and-bosses.md) | Combat: action fights where you move as your pet (brawls), lock-on, dodging, wild encounters, catching, bosses and difficulties, the co-op Kraken, PvP duels, training |
| [saving-and-security.md](saving-and-security.md) | DataStore saving, save versions and backups, server authority, remotes, rate limits, exploits, admin tools |
| [models-blender.md](models-blender.md) | 3D models: pets, mounts, cars, mechs, bosses; Blender scripts, art style, importing into Studio |
| [rigging-animation.md](rigging-animation.md) | Rigs and bones, animations, boss moves, cutscenes, NPCs |
| [vfx.md](vfx.md) | Attack effects, particles, beams, custom effect meshes, mutation looks, effect performance |
| [sound.md](sound.md) | Music, ambience, sound effects, finding licensed audio |
| [ui.md](ui.md) | HUD, menus, shop windows, the UI style, mocking in Figma, phone layouts |
| [onboarding.md](onboarding.md) | The first minute, tutorials, quests and task lists, badges |
| [economy-monetization.md](economy-monetization.md) | Currencies, crafting, upgrades, boosts, Robux items, safe purchases |
| [launch-and-growth.md](launch-and-growth.md) | Thumbnails and icons, ads, Roblox discovery, TikTok, Discord, analytics |
| [live-events.md](live-events.md) | Updates and events, roadmaps, the release checklist, codes, announcements |
| [studio-testing.md](studio-testing.md) | The Studio MCP, playtests, performance checks, Rojo and Team Create, checks before publishing |

Our way of working (prompts, CLAUDE.md, memory, notes) is in the coach's lessons, not here. Start with `/game-coach lesson` if you haven't.
