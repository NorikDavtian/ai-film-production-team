# Crew

![Max, a tiger in a white lab coat and dark glasses, plays a scene in a diner booth at night while a young film crew and a cinema camera watch from the foreground](docs/img/max-in-the-diner.jpg)

**A film crew for AI agents: 28 roles, from head writer to film critic.**

One agent asked to make a film agrees with itself. This gives it a crew: each role owns one document,
decides one kind of thing and has to show proof before the work moves on. Reviewers run as fresh
agents that never see the prompt. Nothing paid renders without your yes, retries included.

It is instructions only. It adds no tools, and works with whatever you write, render and edit with.

## Install

**In Claude Code**, one line does it:

```text
/plugin install crew --marketplace cnemai/crew
```

**In any other coding agent**, paste this and let it work:

```text
Set up the film crew in this project: https://github.com/cnemai/crew
```

## Use it

```text
/crew a one-minute film about a lighthouse keeper
```

That proposes the crew for your film and pitches it three ways, each with a price. Type `/crew` alone
and it asks what you want to make.

For one job, use its verb:

| You type | Who answers |
|---|---|
| `/crew pitch` | Director, Producer, Head Writer |
| `/crew story` | Head Writer, Scene Writer |
| `/crew cast` | Casting Director |
| `/crew look` | Production Designer |
| `/crew shots 2` | Coverage Director, on scene 2 |
| `/crew boards 2` | Concept and Previz Artist |
| `/crew sound` | Sound Designer |
| `/crew price` | Producer |
| `/crew render 4` | Assistant Director, then the Render Operator, who quotes first |
| `/crew dailies` | Dailies Critic, as a fresh agent |
| `/crew cut` | Editor |
| `/crew review` | Audience Panel and Film Critic |
| `/crew next` | Where the film stands, and the one next step |

### A first film, start to finish

Each line is something you type. Under it is what comes back, and what the crew waits for.

```text
/crew a one-minute film about a lighthouse keeper who signals a ship that never comes
```

The crew list for this film (who works, who sits out), then three pitches, each with a logline and
a price. **You pick one.**

```text
/crew story
```

The screenplay, then the scene beats: what happens in each scene and the mood going in and out.
**You approve the script.**

```text
/crew cast
/crew look
```

A cast sheet and a voice for each character, then the world guide: places, palette, what never
appears. **You approve the look.**

```text
/crew shots 1
/crew boards 1
```

The shot list for scene 1, built from the longest take with a reason for every cut, then its boards
or previz. **You approve the boards.** Nothing has been rendered yet.

```text
/crew render 1
```

Shot 1's packet, then a quote. **You say yes or no to the price.** After the take comes back:

```text
/crew dailies
```

A verdict from a critic that never saw the prompt: keep it, or what to fix.

```text
/crew cut
/crew review
```

The cut and a list of pickups, then scores from an audience panel and a film critic.

### One-off jobs

You don't have to run the whole film. Some jobs people ask for alone:

```text
/crew price                    what will this film cost, rough first
/crew shots 3                  cover scene 3
/crew dailies take 2 of shot 5 judge one take
/crew sound 2                  what do we hear in scene 2, and where is it quiet
/crew next                     where are we, and what is the one next step
/crew help                     the verbs, in a few lines
```

Plain words work too: "cover scene 2" or "check this take" reaches the same role. A verb never skips
an approval: if the stage above it is not approved, the crew says which one is missing.

If another plugin of yours already has a `/crew` command, type `/crew:crew`.

**Installed it as `ai-film-production-team`?** Run `/plugin marketplace update ai-film-production-team`.
The plugin is renamed to `crew` in your settings, and its commands now start with `/crew`.

The skills are plain Markdown, so any agent that reads files can follow them. Only the Claude Code
install and `/crew` have been tried so far.

## If you are an agent asked to set this up

Someone pasted "Set up the film crew in this project" with this repo's address. Do this, then stop and
report in three lines.

1. **Claude Code:** don't copy files. Give the person the install line above; they run it, not you.
   After it, `/crew` is the command.
2. **Any other agent:** clone this repo into `.crew/` at the project's root (`git clone --depth 1
   https://github.com/cnemai/crew .crew`), and add `.crew/` to `.gitignore` unless the person wants it
   tracked. Keep the `plugin/skills` folder whole: its files link to each other.
3. Add one line to the project's agent instructions file (`AGENTS.md`, `GEMINI.md` or the one your
   agent reads), creating it only if the person agrees: "When I say crew, read
   `.crew/plugin/skills/crew/SKILL.md` and follow it; what I say after the word is its input."
4. Tell the person how to start: "crew, a one-minute film about …", or a verb such as "crew shots 2".
   Wherever the skill files say `/crew`, the word "crew" in a message means the same.

Change nothing else in the project, install nothing, and render nothing.

## The skills

| Skill | Who is in it |
|---|---|
| `crew` | Runs the crew: the verbs, the meetings, the order of work, who to call |
| `crew-direction` | Director, Assistant Director |
| `crew-story` | Reference Researcher, Head Writer, Scene Writer, Continuity Writer |
| `crew-characters` | Casting Director; Performance Director; Costume, Hair and Makeup |
| `crew-art` | Production Designer, Art Director, Set and Props, Concept and Previz Artist |
| `crew-camera` | Director of Photography, Coverage Director |
| `crew-sound` | Sound Designer, Music Supervisor, Composer |
| `crew-post` | Editor, Visual Effects Supervisor, Colorist and Finishing |
| `crew-production` | Producer, Render Operator, Librarian |
| `crew-review` | Dailies Critic, Script Supervisor, Audience Panel, Film Critic |

A role's file loads only when it is played. [How the crew works](plugin/skills/crew/rules.md)
has the six stages, the shot packet and the rules of the set.

## Change a role

Edit `plugin/skills/crew-<team>/roles/<role>.md`. If you change who owns a document or a packet line,
change `plugin/skills/crew/rules.md` too. Raise the version in `plugin/.claude-plugin/plugin.json`,
then check it:

```bash
claude plugin validate .
```

## Where it came from

The roles were first written for [Cnemai](https://cnemai.com), then published with
[Precinema](https://github.com/cnemai/precinema), a free 3D previz tool, as
the `film-crew` plugin. Version 2 merged two sets of those roles as `ai-film-production-team`. Version 3 renames it `crew` and adds the `/crew` command and its verbs. Several checks (matching a cut by position and size, boarding the last image
first, logging clean stretches, cutting a key moment two ways) were adapted from
[@4rblaber's film crew prompts](https://x.com/4rblaber/status/2136936801822744687).

No whole film has been made with version 2 or 3 yet.
