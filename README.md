# Game Coach

A coach for building Roblox games with Claude Code. It trains you to get great results from Claude: better prompts, a CLAUDE.md that sets the rules, memories that teach Claude your taste, and notes that keep every chat up to date. It's built from the Roblox games we made with Claude Code (**Battle for Pets**, **Axel**, **+1 Mecha Cyborg**, **+1 TikTok Fame**, **Dig the Desert**, **AvatarArena** and a creature-collecting story game), with real examples from them.

It's a Claude Code **skill**: your own Claude turns into the coach when you type `/game-coach`. It coaches, it doesn't build your game, and it asks before writing any file.

## Install

Paste this into Claude Code:

```text
Install the Game Coach skill: git clone https://github.com/aidanlang15/game-coach into my personal skills folder (~/.claude/skills/game-coach). Then tell me to start a new chat.
```

Or run it yourself (Git Bash, macOS or Linux):

```bash
git clone https://github.com/aidanlang15/game-coach ~/.claude/skills/game-coach
```

Windows PowerShell:

```powershell
git clone https://github.com/aidanlang15/game-coach "$env:USERPROFILE\.claude\skills\game-coach"
```

Start a new chat in your game's folder and type `/game-coach`.

**Updates:** the coach updates itself. Every `/game-coach` command first runs `git pull` in its folder, and the new version loads in your next chat. If you installed it before self-updating was added, update once by hand: ask Claude to "git pull in ~/.claude/skills/game-coach".

## Use

| Command | What it does |
| --- | --- |
| `/game-coach` | Asks 4 quick questions the first time, then suggests what to do next |
| `/game-coach setup` | Sets Claude up for your game: CLAUDE.md, a notes folder, a session start prompt |
| `/game-coach review <your prompt>` | Grades a prompt before you send it, rewrites it, and teaches one habit |
| `/game-coach lesson` | The next lesson (or `lesson 4`, `lesson memory`), each with a short exercise |
| `/game-coach checkup` | Looks over your CLAUDE.md, memory and notes and suggests the top 3 fixes |
| `/game-coach how <topic>` | Shows how we built that part of our games (`how world building`, `how did you make your combat?`) and writes you a build prompt for it |

Good order: `setup`, then lessons 1, 2, 3 and 5, then `review` before your real prompts for a few days. Use `how` whenever you start something new.

## The playbook

`playbook/` has a guide for each part of our games: what we built, how we worked with Claude on it, the rules we follow now, the mistakes, code snippets and prompts that worked. Any chat can read one: tell Claude "first read ~/.claude/skills/game-coach/playbook/vfx.md". A CLAUDE.md made by `setup` tells Claude to check the playbook by itself before new kinds of work.

World building, battles and bosses, saving and security, models in Blender, rigging and animation, VFX, sound, UI, onboarding, economy and Robux items, launch and growth, live events, and testing in Studio. The list with what each covers is in [playbook/index.md](playbook/index.md).

## The lessons

1. How an agent works, and why Claude forgets
2. Writing a task prompt
3. CLAUDE.md: rules every chat reads
4. Memory: teaching Claude your taste
5. Notes and task logs: the project's brain
6. Picking the model and effort
7. Design questions, options side by side, mocks
8. Checking the work, git and saving
9. Making your usage last
10. Skills: turning a routine into a command
11. Starting your next game: carry the lessons over
12. Helping on a friend's game

Your progress is saved in `notes/Coach Progress - <your name>.md` in your project, one file per person, so teammates who share the notes folder each keep their own.
