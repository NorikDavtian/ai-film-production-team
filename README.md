# AI Film Production Team

![Max, a tiger in a white lab coat and dark glasses, plays a scene in a diner booth at night while a young film crew and a cinema camera watch from the foreground](docs/img/max-in-the-diner.jpg)

**A film crew for AI agents: 28 roles, from head writer to film critic.**

One agent asked to make a film agrees with itself. This gives it a crew: each role owns one document,
decides one kind of thing and has to show proof before the work moves on. Reviewers run as fresh
agents that never see the prompt. Nothing paid renders without your yes, retries included.

It is instructions only. It adds no tools, and works with whatever you write, render and edit with.

## Install

In Claude Code:

```text
/plugin install ai-film-production-team --marketplace NorikDavtian/ai-film-production-team
```

Then say what you want to make: "Use the AI film production team. I have an idea for a one-minute film about…"

Using another agent? The skills are plain Markdown. Point it at
[the main skill](plugin/skills/ai-film-production-team/SKILL.md) and keep the `skills` folder together, because
the files link to each other. Only the Claude Code install has been tested.

## The skills

| Skill | Who is in it |
|---|---|
| `ai-film-production-team` | Runs the crew: the meetings, the order of work, who to call |
| `crew-direction` | Director, Assistant Director |
| `crew-story` | Reference Researcher, Head Writer, Scene Writer, Continuity Writer |
| `crew-characters` | Casting Director; Performance Director; Costume, Hair and Makeup |
| `crew-art` | Production Designer, Art Director, Set and Props, Concept and Previz Artist |
| `crew-camera` | Director of Photography, Coverage Director |
| `crew-sound` | Sound Designer, Music Supervisor, Composer |
| `crew-post` | Editor, Visual Effects Supervisor, Colorist and Finishing |
| `crew-production` | Producer, Render Operator, Librarian |
| `crew-review` | Dailies Critic, Script Supervisor, Audience Panel, Film Critic |

A role's file loads only when it is played. [How the crew works](plugin/skills/ai-film-production-team/rules.md)
has the six stages, the shot packet and the rules of the set.

## Change a role

Edit `plugin/skills/crew-<team>/roles/<role>.md`. If you change who owns a document or a packet line,
change `plugin/skills/ai-film-production-team/rules.md` too. Raise the version in `plugin/.claude-plugin/plugin.json`,
then check it:

```bash
claude plugin validate .
```

## Where it came from

The roles were first written for [Cnemai](https://cnemai.com), then published with
[Precinema](https://github.com/NorikDavtian/precinema), a free 3D previz tool, as
the `film-crew` plugin. Version 2 merges two sets of those roles under a new name. Several checks (matching a cut by position and size, boarding the last image
first, logging clean stretches, cutting a key moment two ways) were adapted from
[@4rblaber's film crew prompts](https://x.com/4rblaber/status/2136936801822744687).

No whole film has been made with version 2 yet.
