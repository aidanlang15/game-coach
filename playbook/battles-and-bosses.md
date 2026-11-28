# Battles and bosses

How to build action fights ("brawls"), capture, bosses, a co-op event boss, PvP duels and training in a Roblox game with Claude Code. Comes from Battle for Pets (the deep source), with a short look at combat in +1 Mecha Cyborg and AvatarArena.

Battle for Pets changed its whole fight system halfway through. Until Nov 11 battles were Pokemon GO style: you pressed buttons and two pets traded hits. Then we built **brawls**: you become your pet, move it yourself and fight in a ring. It went live Nov 17 for wild pets, the nine area bosses, the Kraken event and PvP duels. Most of this guide is about brawls. The parts that didn't change (stats, capture, XP, gates, training) stay short.

## What we built

### Brawls: you become your pet

- Walk up to a wild pet and press BATTLE. Your character turns into your first team pet, a ring appears round the two of you and the camera **locks on** to the foe. You move with the normal controls and the camera keeps the foe in view.
- Buttons: **ATTACK** (a combo of light hits), **CHARGED** (spends energy built by hitting, a big hit in the pet's own shape), **DASH** (a quick hop with a short cooldown), a **special** per style, switching to your other two pets, and supplies (potions, revives).
- **Every foe attack is announced** on the ground: a red marker shows where it lands, then it turns **yellow**, which means "dash now". A dash after yellow always clears it. A dash right at the last moment is a **perfect dodge**: a full second of purple slow motion and the foe dizzy for a moment.
- **Three styles** from the pet's existing fast move (no new upgrade layer): Swift (quick, a Blink Strike special that teleports behind the foe), Striker (an Uppercut that stops any wind-up) and Heavy (a Guard that blocks and slams back, shattered by a charged hit). Wild pets use their specials too.
- **Five charged shapes**, one per pet: ball, wave (a fan), slam (a ring), rush (a charge along a lane) and beam (a line). Each of the 94 pets got one that fits its body, and its own hit effect fitted to it.
- **The ring is a wall.** A dash or a knockback stops at the edge. An early version ended the fight if you left the ring, and long fights ended on one unlucky backward dash.
- **The camera fits the matchup.** A big pet against a small one goes higher and out to the side, a much taller foe pushes it back, and your pet fades when it hides the foe or the marker at your feet.
- Winning hands the fight to the old battle code in its capture phase, so rewards, the capture screen and cooldowns are all reused and nothing is granted twice.
- Health and team still work as before: pets keep their damage after a fight, hurt pets heal, fainted pets heal at the ranch.
- **The first fight is a lesson.** New players watch a "phone video" from a YouTuber character showing a cool pet, then play a guided brawl. One lesson engine runs a step list. The server holds the foe to what each step teaches, so a step can't be skipped or failed into a loss.

### Stats and damage

- Health and attack come from **rarity base x area step x species shape x mutation x level**. The level multiplier is `1 + 0.08 x (level - 1)`.
- Brawls are faster than the old battles: an even brawl first ended in 3 to 8 seconds. Wild pets got **x4.5 health and x1.5 attack in brawls only**, which put even fights at 16 to 24 seconds. The owner picked "harder" over the recommended x1 damage.

### Capture

- Beating a wild pet opens a **capture screen**: a tilted card with the pet live, its catch chance in big gold numbers, and the capsules as a hand of cards. Up to 3 throws. Failing all three frees the pet for others.
- The catch chance has a level penalty: `max(0.40, 1 - 0.015 x (level - 1))`.
- Capsules are bought or crafted, and each tier unlocks after a boss.
- The tutorial's first throw always catches. The server decides that from its own saved flag.

### XP

- XP per wild win: one level's worth at the wild pet's level, times a rarity multiplier (x1 Common up to x3 Mythic). Pets that fought get all of it, the bench gets half. It shows as a designed XP card.

### Bosses: boss brawls

- Each area ends with a boss. **The first win is saved on the server and opens the next area.** Gates are a client wall plus a server check that puts back anyone found past a locked gate.
- Boss fights are **private copies**, so any number of players fight the same boss at once. Each boss is fought in **its own themed arena** far off the map (the owner played the boss's clearing and a built arena for the first boss, and picked the arena).
- The design was "Elden Ring style", and every boss follows the same rules:
  - **A giant.** It walks and turns slowly, so you can circle to its side or back. It never flinches from your hits.
  - **Every attack is announced** with a long wind-up on its body and a red-then-yellow marker on the ground.
  - **Openings.** After each big attack it is stuck for a moment (claws in the ground, catching its breath), glowing gold on the part to hit, with a word like OVERHEATED! or TONGUE STUCK!. That is when you attack.
  - **Three phases** at 60% and 30% health, each with a roar you dash through and bigger, quicker attacks.
  - **A signature move** per boss (a tongue grab, a black hole you run from, clones you find by hitting the real one).
- The target: the recommended team wins in about 2 minutes if it dodges the big attacks. Never dodging loses.
- **Difficulties** were added later: Normal, Hard and Nightmare on the boss card. Only health, hits and pace change, no new moves. Hard unlocks by beating Normal, per player and per boss. Each tier's first win pays once (capsules, materials, a title). Bots set each boss's own numbers.
- A cinematic boss bar: the name in big lettering over one long thin bar with phase notches, gold while the boss is open.

### The Kraken: a co-op event boss

- Every 30 minutes on the real clock the Coast darkens and a giant Kraken rises. Players tap JOIN and are teleported to the beach.
- Phase 1: each player brawls a tentacle. Phase 2: brawl ink minions to break a shield. Phase 3: everyone fights the whole Kraken with **one shared health bar**, its arm slams marked on the sand.
- Tentacle and minion health **scale to each player's own team**. The whole-boss health grows only slowly with team strength, so strong teams finish faster and earn the top-damage reward.
- Rewards are granted once per event id. A player who disconnects at the end gets a **pending reward**, claimed on rejoin.
- We weighed four designs first (your own ring all the way, a full raid, one big brawl, and the mix we built). The full raid was the most co-op but the most new work and risk.

### PvP duels and the Endless Tower

- **Duels** are brawls between two players in an Arena place, scored by the old duel code. Each side's hits are judged from both sides' tracked positions with each side's own lag. Bots fill empty seats and press the same buttons through the same checks.
- Wild-pet punishments were too long against a person: a 2.5 s dizzy and a shove on every light hit froze the owner's pet most of a duel. Duels use 1.2 s and shove only on big hits.
- 2v2 was designed and then skipped for the release ("We're gonna skip the 2v2 for now").
- **The Endless Tower** is a run of foes inside **one** brawl: the foe swaps, the ring, camera and your pet stay. A brawl per foe would close and reopen everything between foes.

### Training

- Pets level on the player's own pad. The server checks ranch ownership and position every 0.25 s. No offline XP. Levels cap by boss.

### Combat in other games (short)

- **+1 Mecha Cyborg:** the server owns combat. A punch is a remote with a 4-per-second limit and the server picks the nearest enemy in reach. Enemy numbers are written **relative to the stage's recommended Power**. Enemies **take turns**: one attack may start per player every 0.6 s, shared by the wave.
- **AvatarArena:** avatars fighting with motion-captured moves on R15 characters. Same rule: the client asks, the server judges.

## How we did it

1. **A prototype first.** Claude built a rough brawl with both control modes (free roam and lock-on) and a live switch between them. The owner played both and picked lock-on "for sure". Free roam was dropped.
2. **A full plan before building.** For something this big the owner asked: "I wanna make sure its done right and I know all the steps." Claude wrote one plan note with every decision, a **status table**, and a brief per session (B1 movement, B2 combat core, B3 styles, ... B15 release checks, then bosses B16-B24, the Kraken, PvP). Teammates claim a session in the table before starting. No target date: "lets just move along and see how it goes."
3. **A quality order.** Feel first, then look, then the real battle screen, then the full fight (team, capture), balance, tutorial, then bosses, Kraken and PvP, then release.
4. **Mocks for every screen.** The battle screen had three looks. Round one was turned down as "AI made". The owner picked one, then asked for it bolder. Later mocks were built **inside the real game** behind a Studio-only switch and captured in real fights, so the picked one was already built.
5. **Design questions with defaults for every boss.** Most bosses ran as a "relay" while the owner was away: Claude took every default, wrote each one in the task log, and the owner played them later.
6. **Bots for balance.** A test bot fights through the real remotes: one that only taps ATTACK, a "typical" one, a "skilled" one. About 40 bot fights take 25 minutes. Lent teams and a measuring flag mean bot fights grant nothing.
7. **The owner plays everything.** Every session ended with "the owner plays it". Feel and look were judged by a person, numbers by bots.
8. **A release switch.** Brawls were admin-only (`BrawlConfig.Live` off) until release. On release day Claude traced the switch to every entry point and found that only the tutorial was wired to it.
9. **A task log after each task**, with a "Rejected / learned" section.

## Rules we follow now

- **The server decides every outcome.** The client sends a button name. It never sends damage, a result or a "caught it" flag.
- **Start what the player triggers on their screen, and let the server confirm.** A perfect dodge's slow motion that waited for the server came too late to show the dodge. Live, a feel that was right in Studio was a round trip late. Studio hides network lag.
- **Judge position from where the pet could be, don't snap the player back.** The server keeps its own point that can't outrun the pet, so lying about position gains nothing and honest players on bad connections aren't rubber-banded.
- **Every allowance is a free move.** A movement slack of 0.35 s (11 studs) was enough to blink out of a swing. Now 0.15 s. A special that moves you gets its spot picked by the server.
- **Lag forgiveness means judging later, not looser.** Waiting one ping before judging a dodge gives a laggy player exactly the dodges they made. Widening the window helps cheaters too.
- **A color that means "go" must be honest.** If yellow means "dash now", any dash after yellow clears the attack.
- **An opening has to show on the boss itself.** The owner didn't notice one shown only by the bar's gold. Now: a big stuck pose, a gold glow on the part to hit and a word.
- **Boss motion must be big and readable.** "A boss that only rotates to face you reads as motionless." Turning needs its own stepping clip, and a giant's walk needs big steps and body motion.
- **Tune each boss with its own bot fights**, and rerun the previous boss as a reference in the same session. The same numbers won 3 of 3 early and lost 2 of 2 later in the same day.
- **Keep wild fights simple, save skill for bosses and PvP.** The owner's first idea was a competitive system; they chose simple for wild battles.
- **No new progression layers.** Styles came from the existing move shapes and add nothing to level or save.
- **Design new pets for the fight.** From Nov 23 every new pet gets its brawl kit (style, charged shape, how it moves, its special) before a model. The attacking limb is big and readable, and the back reads well because the camera sits behind it.
- **The server decides the first-win save** and drives gates from it.
- **Don't build what wasn't asked**, and ask when a structure answer can be read two ways.

## Mistakes and gotchas

- **A stun on a cycle shorter than the foe's recovery is a lock.** Any finisher that reels a foe landed again before its next attack. Fix it by rule (the foe braces), not by tuning numbers.
- **A bot that only taps ATTACK is the quickest balance test.** If it wins untouched, a child will find that too.
- **A bot that reads event timing is superhuman.** In PvP the bench bot dashed every swing right before it landed. Bots need a person's reaction time.
- **A bot that times its dash from the announcement fails against a moving boss.** Watch the threat each frame and dash on its distance.
- **Bots don't see the screen.** A missing marker broke without the bot noticing. Check new markers with a capture at their moment.
- **A timed push overshoots on a slow frame.** A rush stopped by `task.delay` ran 8 studs past its end at 15 FPS. Steer to the end point every frame.
- **x2 boss health was right for one boss and a slog for another.** Bosses with shields or armor already run long, so their hits carry the difficulty instead of their health.
- **A grab that only threatens is easier than a lash that hits.** Bots dashed free every time, so being caught has to hurt on its own.
- **Never anchor a player's character on the client to move it.** The server doesn't see it move, and the anti-teleport check ends the fight.
- **Teleport across the map from the server, after `RequestStreamAroundAsync`.** A client move raced the locked-area check and the far area streamed in with "Gameplay Paused".
- **A screen hidden by one script, turned back on by another.** Whoever needs a screen hidden for a while keeps watching it, not sets it once.
- **A release switch's comment isn't proof.** Trace it to every entry point.
- **Rings and giants don't fit the open world everywhere.** A 58-stud ring ran over paths and up to buildings, which is part of why bosses got their own arenas.
- **Studio two-player tests can't judge PvP feel** on a laptop: three game windows ran at 11 FPS. Use them for "does it work", judge feel in a live server.

### Studio MCP testing gotchas

- `require` of a server module from `execute_luau` gives a **separate, unstarted copy**. A Studio-only value in `ServerStorage` read by the real script reaches the game. So does a `Script` created from the call.
- Each `execute_luau` call times out around 60 to 90 s, and threads started inside it die when it ends. Split long waits.
- Unfocused Studio draws about 15 FPS while scripts run at 60. A locked screen stops the render step entirely, and with it client code like the dash. Compare script time per second, not FPS, and bring Studio to the front for anything frame-sensitive.
- Studio's Incoming Replication Lag setting delays replication but `GetNetworkPing` doesn't see it. Stand in for lag with your own Studio-only setting, and set it back to 0 after.
- `screen_capture` lands about 2 s after a call, too late for a 0.5 s effect. Slow the effect down for stills.
- `VirtualInputManager` can't be called from the MCP and the keyboard tool can't be timed to a tenth of a second. A Studio-only hook in the client script solves both.
- Test fights give the test account real rewards. Back up the save first and restore it after, or lend test teams that grant nothing.
- Another session may be running a Play in the same Studio. Check whose Play it is before stopping it.
- **Debug commands:** a `BindableFunction` in `ServerStorage` that exists only in Studio (`give`, `spawn`, `reset`, `beatBoss`, `kraken`, `duel`). Clients can't reach it.

## Code snippets

### 1. A brawl action handler: limit, check, then act

```lua
-- The client only sends a button name. Every check happens here.
local canAct = Remotes.limiter(15) -- token bucket, see the security guide
local TOLERANCE = 0.1              -- seconds of lag we forgive

actionRemote.OnServerEvent:Connect(function(player, action)
	if type(action) ~= "string" or not canAct(player) then
		return
	end
	local b = brawls[player]
	if not b or b.ended then
		return
	end
	local now = os.clock()
	if action == "attack" then
		if now + TOLERANCE < b.attackReadyAt then
			return
		end
		b.attackReadyAt = math.max(now, b.attackReadyAt) + b.style.comboGap
		b.queued = "attack" -- the step lands it; only the latest press is kept
	elseif action == "dash" then
		if now + TOLERANCE < b.dashReadyAt then
			return
		end
		b.dashReadyAt = now + DASH_COOLDOWN
		b.dashAt = now - b.lag -- judged as of when the player pressed it
	end
end)
```

### 2. Judge position from where the pet could be

```lua
-- The server keeps its own point for the pet. The client's reported position
-- only counts as far as the pet could really have moved. No snapping back.
local SLACK = 0.15 -- seconds of running we allow; more is a free move

local function stepPoint(b, reported, dt)
	local maxStep = b.speed * (dt + SLACK)
	local offset = reported - b.point
	if offset.Magnitude > maxStep then
		offset = offset.Unit * maxStep
	end
	b.point = clampToRing(b.point + offset, b.ring) -- the ring is a wall
end

-- Hits are judged against b.point, never against the client's claim.
local function hitLands(attack, b)
	return attack.shape:contains(b.point, b.bodyRadius)
end
```

### 3. A warned attack: red, then yellow, then judged

```lua
-- Server: announce first, judge later, using server time.
local function startFoeCharged(b, now)
	local warn = ChargeWarning[b.foe.rarity] -- longer for common pets
	local yellow = 0.4                       -- "dash now" window
	b.pending = { hitAt = now + warn + yellow, yellowAt = now + warn, shape = b.foe.shape }
	send(b, "warn", { at = serverTimeIn(0), yellowAt = serverTimeIn(warn), shape = b.foe.shape })
end

local function stepPending(b, now)
	local p = b.pending
	if not p or now < p.hitAt then
		return
	end
	b.pending = nil
	-- an honest "go": any dash pressed after yellow clears it
	if b.dashAt and b.dashAt >= p.yellowAt then
		if p.hitAt - b.dashAt < PERFECT_WINDOW then
			dizzy(b.foe, 1)
		end
		return
	end
	if hitLands(p, b) then
		applyDamage(b, b.foe.attack * p.shape.multiplier)
	end
end
```

### 4. Enemies take turns (a shared attack gap)

```lua
-- One attack may start per player every GAP seconds, shared by the whole wave.
-- Without this, damage grew with the number of enemies in reach.
local GAP = 0.6
local function tryEnemyAttack(run, enemy, now)
	if now < run.nextAttackAt then
		enemy.retryAt = now + 0.2 + math.random() * 0.4 -- wait your turn
		return
	end
	run.nextAttackAt = now + GAP
	beginWindup(enemy)
end
```

### 5. A capture throw the client can't cheat

```lua
-- Validate, spend the capsule and roll with NO yield in between.
local function tryCapture(battle, arg)
	if type(arg) ~= "table" or arg.battleId ~= battle.id then return end
	-- a repeated attempt number gets the same answer back, never a second roll
	if battle.lastResponse and arg.attempt == battle.lastResponse.attempt then
		send(battle, "captureResult", battle.lastResponse)
		return
	end
	local tier = CaptureConfig.tier(arg.capsuleKey)
	if not tier or not PlayerData.canUseCapsule(player, arg.capsuleKey) then return end
	local level = battle.wild.level
	local chance = tier.chance[battle.wild.rarity] * math.max(0.40, 1 - 0.015 * (level - 1))
	local guaranteed = battle.guaranteed and PlayerData.firstCatchReady(player) -- server flag only
	local result = CaptureRules.attempt(battle.capture, arg.attempt, if guaranteed then 1 else chance, rng:NextNumber())
	assert(PlayerData.useCapsule(player, arg.capsuleKey))
	if result == "success" then
		PlayerData.addPet(player, battle.wild.species, battle.wild.mutation)
	end
end
```

## Prompts that worked

**Real (cleaned): try a big change as a prototype first.**

```text
I want battles to be action fights where you become your pet and move it yourself. Build a rough prototype for admins only, with both free roam and a lock-on camera and a switch between them, so I can play both and pick. Don't touch the real battle code yet.
```

**Real (cleaned): plan before building.**

```text
I wanna make sure it's done right and I know all the steps. Write the full plan in one note: every decision, a status table, and a short brief for each session in order, so my friend's Claude can take a session too. Ask me the design questions first, with a default for each.
```

**Real (cleaned): a boss while I'm away.**

```text
Build the next boss brawl the same way as the last one. Take your default for every question and write each default in the task log so I can check it when I play. Tune it with the bots against the previous boss as a reference, run in this same session.
```

## Do it in your game

1. **Write the fight on paper first.** What does one fight look like, how many seconds, which buttons? Decide button-based or "you move the character".
2. **Prototype both versions of the hardest choice** (camera, controls) and play them before planning.
3. **Put every number in one config** and make the server own the fight. The client sends button names.
4. **Announce every enemy attack** with a marker and an honest "dash now" cue. Start the player's own moves on their screen and let the server confirm.
5. **Start with one enemy in one place.** Get fight, win, reward and save working. Then capture, then XP, then a boss with a gate.
6. **Add a test bot and a Studio-only debug hook** so Claude can balance and test through the MCP without clicking.

```text
I'm building a Roblox combat system for my game. [fill in: your game in one sentence, button-based or move-the-character, what you can fight (wild creatures, bosses, players)]. I want the server to own the fight, the client to only send button presses, every enemy attack announced on the ground, every number in one config, and a test bot that fights through the real remotes. Please read my CLAUDE.md and notes first, then ask me design questions with a default for each before you plan the sessions. What questions do you have for me so I can help you implement this feature as best as possible?
```
