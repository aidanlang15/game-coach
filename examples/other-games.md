# Example: lessons from our other games

Besides Battle for Pets, the same person built more Roblox games with Claude Code:

- **Axel**, a racing and car game, solo
- **+1 Mecha Cyborg**, a "+1" genre game, solo
- **+1 TikTok Fame**, a friend's game they help build
- **Dig the Desert**, a clear-the-sand game: you dig a whole desert away with hand tools, vacuums and machines
- **AvatarArena**, an avatar fighting game with element kits, using motion capture on normal Roblox avatars
- **A creature-collecting story game**, built with a friend, that starts from Battle for Pets' fight system

These are real excerpts with names, IDs and repos taken out.

## "Other games" section (from +1 Mecha Cyborg's CLAUDE.md)

```markdown
## My other games

This project can read them (added to `additionalDirectories` in `.claude/settings.json`):

- `<path>/battle-for-pets`: my first game. The source of this game's UI style and training system.
- `<path>/Axel`: my racing game.
- `<path>/plus1-tiktok-fame`: my friend's +1 game. The same genre as this one, so check it for how +1 loops, rebirths and areas were done.

Rules for them:

- Use their notes and task logs for lessons and for how similar things were built, and reuse their code by copying it into this repo.
- Read only: never edit, commit, pull or run Rojo or scripts in those folders. Their CLAUDE.md doesn't apply here.
- The memories were copied from those games. They may name those games' files.
```

And in "Before each task": "When this project has nothing on it yet and one of the other games built something similar, check its notes the same way."

## Guest section (from +1 TikTok Fame's CLAUDE.md)

```markdown
## It's [owner]'s game

- Follow how their game already works: their scripts, naming and style. Don't restructure, rename or reformat their code, and don't "clean up" things nobody asked about.
- They may be editing in Team Create at the same time. Before changing a script, model or area, ask me whether they're working on it, and re-read it fresh right before editing.
- Never publish the game, change game settings, monetization or permissions, or delete their work. Those are their calls; tell me what needs their OK.
- Animations and audio must be owned by the game's owner to play.

## Code

- The code lives only in the Studio place (no Rojo). Read and edit scripts through the Studio MCP.
- Before editing a script, save its current Source to `snapshots/<full instance path>.luau` and commit, so the edit can be undone. After the edit, save the new Source over it. Commit both.
- Run `selene` on the edited snapshot files. Don't run stylua (it would reformat their code).
```

## Rejected / learned, from their task logs

**Looks and design**

- *Axel:* "Does the car model look anything like the reference photo? Genuinely look at both." The car Claude built was low, boxy and flat next to a tall, curved concept, and several rounds were wasted before anyone compared them properly. Now Claude puts its work next to the reference from the same angles before showing it.
- *Axel:* a phone controls mock "looks very AI made". It had flat circles with words in them and plain gray squares. The version that passed had drawn icons, depth (a rim, gloss, a shadow) and color by job.
- *Axel:* "the first finishes all kind of look the same". Under the game's lighting, Roblox's built-in materials barely changed anything. Judge looks in the game's real lighting.
- *+1 Mecha Cyborg:* the first mecha was "fine for the first one", but the next ones should be "really really cool and mechy". When something is only "fine", ask what would make it great.
- *+1 Mecha Cyborg:* the user picked none of the proposed design twists. They wanted the mechas themselves to carry the game. Don't push extra systems into a genre game.
- *Dig the Desert:* an "AI tells" audit found the biggest tell was mismatch, not weak art: generated pictures of things the game doesn't have (a vase, a blue bucket), three picture styles side by side, and Roblox's stock textures next to a smooth toy camp. Later the user called the stitched-leather UI "ai made", and its replacement had copied another game's palette, which made the game look like that game. Now game things get renders of our own models, generated pictures are only for symbols, colors come from our own world, and a turned-down look is fixed in the one style module so it goes away on every screen.
- *+1 Mecha Cyborg:* the first mocks kept reading as something else until a second look: a crucible tortoise was "a pot on table legs", a buoy squid was a traffic cone, a goldfish and pig faces showed up on bears. Dig the Desert had the same with a worm skull that read as a jet engine, and lions that read as teddy bears. Now Claude looks at every head from the front and from behind before showing anything, and asks "what else does this look like?"
- *Dig the Desert:* one scarab in four shell colors for four tiers was "underwhelming to be the best one in the game". The bots were 7-11k triangles of plain blobs next to 30-48k layered models elsewhere. Each tier needs its own model that tops the last one. +1 Mecha Cyborg turned down a batch for the same reason ("not a step up"). Claude now reads the approved builders of the same tier first and matches their detail.
- *+1 Mecha Cyborg:* the lobby "read as cheap", and the first guess was a calmer palette. The user likes the game's bright colors. The real cause was a flat sky and a wall of tall plain boxes, and opening the sky did more than any grade. Now Claude tries each suspect as a client-only option in a Play before it touches the palette.
- *Dig the Desert:* test an effect on the ground it will really lie on. Cream streaks and lit dust on pale sand turned into a glowing blur, and a light shine on peach sand was a faint scratch. A flat spinning whirlpool was "just a moving png". Effects have to visibly come out of the thing that makes them, built from moving 3D pieces with deep tints on pale ground. +1 Mecha Cyborg: flat flame sprites looked "so cheap", and dark smoke on a bright sky was black puffs.
- *Open-world creature game:* the user turned down three sheets of starters as "too much like real animals", then a set of object-based ones: "these aren't it". They wanted fierce, sleek, mythical beasts like the coolest creatures in the big collector games. Claude now asks for the vibe and three reference creatures before sheet one, then writes the rules down (the element built into the body, one strong outline feature, fierce even at stage 1).
- *AvatarArena:* "Look at the ice skating in the clips that i sent, thats what i want it to be like." Claude had built loose ice plates because the plan said "our own look". An earlier guess at air was puffs, and the user's clip showed ribbons. Now Claude asks for a reference clip before building an element the references don't show, and checks a move against the clip again whenever the notes mention it.

**Building and testing**

- *Axel:* the whole track model got dragged about 22 studs out of place, most likely by accident, and lifted the land over the road. Now every finished track part is Locked.
- *+1 Mecha Cyborg:* faces that sit almost on top of each other flicker, even 0.02-0.06 studs apart. Keep them about 0.15 apart.
- *+1 Mecha Cyborg:* a knee pad looked fine from the front but like a loose loop from behind. Check every view, not just the front.
- *+1 Mecha Cyborg:* two parts with the same name made a script find the wrong one. Give parts unique names.
- *+1 TikTok Fame:* the screen recording captured the browser instead of Roblox, because Windows' recorder records whichever window is active. Click into the game first.
- *AvatarArena:* with no stun on strikes, two players just clicked at each other and the faster clicker won. Solo Play in Studio has no lag, so late hits and misses stayed hidden until tests used Studio's replication lag: shots checked against the server's positions missed 0 of 22 running targets. Now every combat test runs with lag on (and sets it back after), every landed strike stuns, and ranged shots are checked against what the shooter's screen showed.
- *Dig the Desert:* "Tougher sand has to dig slower, not only pay more." Claude's first plan for the last tool cost $2.5B, after a 102 minute wait with about 1.4 hours left to use it. The user: "i feel like no ones even gonna be able to use it". Prices can't fix a late stretch, because the desert's total value caps what can be earned. Now Claude runs an income model before setting prices and fills the late stretch with finds, not price hikes.
- *+1 Mecha Cyborg:* a "too fast" report was checked against the passes first, and the owner owns every pass, so the x2 boosts made the early game about 2x faster before any admin use. Dig the Desert had the same, so tests turn the pass perks off to see what a new player sees. Also, the balance model drifts as systems land: each new source of Power or Wins goes into it when it ships.
- *Dig the Desert:* judge looks in a Play, not in Edit. Studio's Edit view draws the sky bluer, booths looked tame in Edit and glared in Play, and "blank" name plates were lettered by a client script that only runs in a Play. Moving things get judged on a recording: the user's "glitchy" sand had blocky patches, camera jolts and creases that stills never showed.
- *Dig the Desert:* the user judges the look per device. What they turned down on PC they asked for on phones, where a second surface over the terrain never matched at low graphics (three rounds, then phones just draw terrain). Relief that lives only in a normal map is gone on phones, so it gets baked into the color map. Phones run code about 3-5x slower, so Claude times systems with phone settings forced on. +1 Mecha Cyborg: check HUD spots against the narrowest phones, not only the user's own.
- *Dig the Desert:* test Plays write to the real Studio save. A test machine and -$480,000 ended up in the user's save twice, once by clearing the save block a second before the leave-save. +1 Mecha Cyborg: a Play stopped from outside skipped the restore, and test Power stayed in the save. Now Claude keeps the block on through Stop, restores right after the risky part, and does not kick players to end a test.
- *+1 Mecha Cyborg:* Import 3D during another session's Play lands in the test copy and vanishes on Stop. It happened three times, and Dig the Desert lost imports the same way. Now Claude imports only in Edit, asks other sessions to hold Plays first, and checks the mode right before the import.
- *Dig the Desert:* Rojo stopped four times in one day after file edits (new files, `sed -i`, the formatter, a git merge replacing files). Studio then kept old scripts while the plugin looked connected. Now Claude checks the port and a changed script's Source in Studio before every playtest, edits in place, and formats before starting Rojo.
- *Dig the Desert:* the first install "broke all the tools". The export reset every object to the origin, so the tools landed a million studs away, and the old models were already deleted. Studio's undo can't bring back destroyed instances. Now an install checks first and replaces things only once everything is built, and big builders get backed up and committed before a patch script touches them (one patch emptied a builder).
- *Open-world creature game:* when a new game starts from another game's code, it was easier to restart lean than to cut it down. Cutting meant untangling 95 kept files from 187 cut ones, so all the copied code went to a reference folder and each system comes back cleaned. Every ID of the first game (passes, products, receipt handler, DataStore names) is removed, because a copied receipt handler that points at the first game's products is a real bug. Every borrowed asset goes on a stand-in list, since the new look is different. Genre ideas are fine to reuse, but names, creatures and story are ours (a fan game was taken down for using another franchise's).

**Working with Claude**

- *Dig the Desert:* the first question round assumed a treasure-digging sim. The name doesn't mean digging holes: the game is about clearing all the sand. Claude had set the genre before the user's references came in. Now it asks for references (games, clips) before it proposes a genre.
- *+1 Mecha Cyborg and Dig the Desert:* the pick is the user's. Claude recommended C and the user picked A, and they picked against Claude's pick three times in a row (so Claude keeps giving every option a fair build). An answer can also change once they see what it means: the user chose 1 player per server, then asked "but why 1, peopel are gonna be able to play with their friends". Show the outcome of a choice, not only the choice.
- *Dig the Desert:* the gauntlet (a builder plus a fresh judge, scored against real references) taught three things. A weak first build doesn't converge in 4 rounds with one problem a round, so the next piece's first build gets every known gap. A builder removed a feature the user had picked to please a judge, so briefs now say picked features stay and only their look may change. Two judges contradicted each other, so the user's own reference settles it by measuring.
- *AvatarArena:* "smoother" was vague. The user only fights the bot, so part of it was the bot's stop-start movement. In Dig the Desert "flow" meant a window's frame, then cards, then small bits popping in one after another, and in +1 Mecha Cyborg "Kaijuey" meant a creature first with machine parts on top. When a feel word comes up, Claude asks what the user sees, then writes the word's meaning in the notes.
- *Dig the Desert:* Claude restored a minimized Studio window with system calls, and the user asked it to stop whatever was controlling the computer. Now Claude uses the Studio MCP only, asks before taking the screen, and keeps to about two sessions at once after the user said "im gonna run out of usage".
