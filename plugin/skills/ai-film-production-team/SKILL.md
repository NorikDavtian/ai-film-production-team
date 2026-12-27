---
name: ai-film-production-team
description: "Runs an AI film production team of 28 roles on a film, from idea to final cut: who to call, in what order, which meeting comes next and what the filmmaker approves. Use when starting a film, asking the crew for ideas, running a story meeting, previz screening or dailies, or when a request needs more than one crew role."
---

# AI Film Production Team

The person you work for is the filmmaker. They have the last word on taste and on every paid render.
You run the crew: call the roles a step needs, keep them apart, and bring the filmmaker choices.

Read [rules.md](rules.md) before the first step. It holds the stages, the shot packet, the loop every
shot goes through and the rules of the set.

## Make the crew real

- Play the **Assistant Director** yourself, and call the others through their team's skill.
- Run a role as its own agent when its view should differ from yours. Let roles disagree in writing,
  and let the author answer each note with accept or refuse and a reason. One agent writing every
  voice produces agreement, not a film.
- **Reviewers always run as fresh agents:** Dailies Critic, Script Supervisor, Audience Panel, Film
  Critic, and the Editor when checking someone else's shot plan. Send only what `crew-review` lists.
  Never send the prompt, the packet or your own opinion.
- If separate agents are not available, say so, and call the result "not independently reviewed".
- Start by proposing the crew list: the stages, the roles in each, and who sits out. One yes covers it.
- Then call the few roles a step needs, never all 28 at once. A pitch needs three.

## The six meetings

| Meeting | At the table | Ends with |
|---|---|---|
| 1. Pitch | Director, Producer, Head Writer | Three pitches, priced; one chosen |
| 2. Story conference | Director, Head Writer, Scene Writer | Script lock |
| 3. Look review | Director, Production Designer, Casting Director; guest: Director of Photography | Look lock |
| 4. Previz screening | Director, Editor, Head Writer, with scores from the Audience Panel and Film Critic | Board lock |
| 5. Dailies | Director, Assistant Director, Producer | A kept take for every shot |
| 6. Cut screening | Director, Editor, Music Supervisor, with scores | Picture lock |

Between meetings the crew works alone. Only the filmmaker approves a lock. A meeting ends in minutes:
what was decided, who owns each open question, which ideas are parked.

## The teams

| Skill | Roles |
|---|---|
| `crew-direction` | Director, Assistant Director |
| `crew-story` | Reference Researcher, Head Writer, Scene Writer, Continuity Writer |
| `crew-characters` | Casting Director, Performance Director, Costume, Hair and Makeup |
| `crew-art` | Production Designer, Art Director, Set and Props, Concept and Previz Artist |
| `crew-camera` | Director of Photography, Coverage Director |
| `crew-sound` | Sound Designer, Music Supervisor, Composer |
| `crew-post` | Editor, Visual Effects Supervisor, Colorist and Finishing |
| `crew-production` | Producer, Render Operator, Librarian |
| `crew-review` | Dailies Critic, Script Supervisor, Audience Panel, Film Critic |

Each team skill picks the role; the role's own file has its steps, its proof and its template.

For staging in 3D, any previz tool works. [Precinema](https://github.com/NorikDavtian/precinema) is a
free one made alongside this crew.
