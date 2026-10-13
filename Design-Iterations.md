# Design Iterations

## Process

We ran a **Design Sprint** structure (Map → Lightning Demos → Crazy 8s → Solution Sketch →
Storyboard → Prototype → Scorecard), twice.

| Round | Focus | Outcome |
|---|---|---|
| Sprint 1 | Gamified deadline visualisation. The user is a surfer; approaching deadlines are sharks closing in behind them, pushed back by making progress on the task | Abandoned. See below |
| Sprint 2 | Tangible time tokens + shared tower | Current direction |

### Why Sprint 1 was abandoned

The shark concept came out of the 23 August meeting and was popular in the room. It kept
gaming legitimate, which mattered to us: a player could keep playing and still see the
deadline approaching, so the system never had to say that gaming was the wrong choice.

Three things stopped it. The first was input. Nothing in the concept answered how progress
on a real task would get into the system, and every answer we tried was some version of the
user telling it, which is the self-reporting burden that the tracking apps in our interviews
already fail at. The second was that a pursuing threat is a pressure device. Our research
said people already turn to games when pressure rises (F4), so a design that adds pressure
at exactly that moment works against itself. The third was that the social layer was bolted
on. We could imagine seeing a friend's sharks, but that is watching someone else's anxiety,
not shared awareness.

What survived into Sprint 2 was the commitment underneath it: make the competing claim on
your time visible, and leave the decision to the person.

A second concept, **Time Bank**, sat between the two sprints. Time as a resource you budget
and spend across activities, managed through a task-style interface. It carried the right
idea in the wrong form, because it asked people to maintain their time in yet another
interface.

The **design-concepts exploration** on the Miro board (8 September 2026) is what moved Time
Bank off the screen. Working through Slow Technology, Tangible Interaction and Speculative
Design, *Tangible Task Blocks* — physical blocks moved between Later, Today and Done — turned
out to be the direct ancestor of the Token, and Slow Technology is where the commitment to
gradual, ambient feedback over immediate correction came from. Full record:
[`/design/Miro_Design_Concepts.md`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/design/Miro_Design_Concepts.md).

<!-- TODO: add screenshots from the Miro board for each stage. Images carry a lot of the
     marks here — caption each one with what decision it led to. -->

## Concept origin

The concept draws on ***In Time* (2011)**, in which people transfer time by touching wrists
or devices, and time is stored and exchanged like currency. We took the *gesture* and the
*tangible container* from this reference, while deliberately rejecting its economic framing
(see [Ethical Considerations §4.5](Ethical-Considerations)).

A second reference is ***Daily Stack*** (2010, Anders Hojmose & Sebastian Rønde Thielke,
CIID): wooden bricks, each standing for a task type and a span of time, physically stacked
on a base as you work. Daily Stack established for us that a stack is legible on its own —
height, colour mix and shape can be read across a room with no screen and no numbers. It
kept the record personal, on one desk; moving that stack into a space other people share is
where our project departs from it.

## Current concept — Time Tokens & Time Tower

**Time Tokens** — physical cubes, one face per activity category (Work/Study, Entertainment,
Rest). Flipping a cube onto a face starts a timed block; an LED grid shows progress. Haptic
feedback at the end of a block is specified but **not yet working** — the purchased
vibration module does not respond, so the completion signal is currently visual only.

**Time Tower** — a shared floor/shelf device in the common area. A completed block is
deposited into the Tower, which accumulates as a vertical stack of coloured blocks — one
block, one hour. The transfer from Token to Tower is **designed but not yet integrated**:
the ESP32 hardware is in place and space is reserved, but the communication path has not
been verified end to end.

**Social layer** — intended for share-houses: every resident has tokens, and the Tower is
visible to all, creating mutual awareness and light accountability. This is a design
intention, not a demonstrated effect — the prototype has only been tested with one person at
a time (see [User Evaluation](User-Evaluation)).

![Concept sheet](TODO-upload-image)
*Caption: TODO*

![Rendered concept](TODO-upload-image)
*Caption: TODO*

## Physical iterations

Four rounds of enclosure development, each triggered by a constraint found in the one
before. Build record and photographs:
[`/prototype/README.md`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/prototype/README.md).

| # | What changed | Why |
|---|---|---|
| 1 | Enclosure built directly around the purchased components | First assembly — established that the parts fit together at all |
| 2 | Shell reduced to 60 mm; cable clearance added | The first shell was larger than it needed to be, and wiring had nowhere to sit |
| 3 | LED kit replaced; front retention redesigned | The original LED module could not be held reliably, and there was no room for screws at the front |
| 4 | Final exterior and internal assembly | Consolidated the above into the version used for testing |

The Tower developed in parallel: a three-part body, LED rails for the 8 × 32 panel, and
support platforms for the control boards. Structural problems identified during that work
are logged in the build record.

## Decisions and what changed

| Decision | Why | Evidence |
|---|---|---|
| Shifted from screen-based app to tangible object | Interviews found that self-imposed limits and tracking apps lasted days; the methods that worked were environmental rather than rule-based. A physical object changes the environment instead of adding another thing to manage | [User Research](User-Research) F1, F3; Miro concept exploration (Tangible Interaction) |
| Shifted from individual tracking to shared display | Other people were the most reliable regulator of when play starts and stops — more reliable than self-control | [User Research](User-Research) F3 (7 of 14 interviews) |
| Removed leaderboard / scoring | Ethical risk of shaming. Our own speculative exercise — a "Responsibility Score" visible to friends — was deliberately uncomfortable, and showed us the line we did not want to cross | [Ethics 4.3](Ethical-Considerations); Miro Speculative Design outcome |
| Rejected the economic framing of *In Time* | The Tower accumulates rather than depletes; no balance, debt or spending vocabulary. A depleting display would turn time into a thing you can run out of in front of your housemates | [Ethics 4.5](Ethical-Considerations) |
| Reliability prioritised over new features | An unregistered flip is indistinguishable from a wrong gesture, which breaks the one interaction the whole concept rests on | [User Evaluation](User-Evaluation) E1 |
| Three distinct display states (waiting / timing / complete) | A single progress line was being asked to communicate three different states, and participants could not tell them apart | [User Evaluation](User-Evaluation) E3 |

## Open questions

Carried forward rather than resolved:

The hourly unit is the big one. Participants understood the flip and still did not want to
repeat it every hour, so a session that runs longer than an hour needs a start/end
interaction we have not designed yet ([User Evaluation](User-Evaluation) E5).

The Tower also still shows activity type rather than who contributed. Several participants
asked for separate columns before they would be comfortable putting anything on it
([User Evaluation](User-Evaluation) E4).

## Limitations of the current design

- Token-to-Tower transfer is not integrated; the two devices have been developed and tested
  separately.
- Haptic feedback does not function.
- Only the Work/Study token has been built and tested; Entertainment and Rest exist as
  designed lid variants.
- The Token runs on external USB power — there is no battery in this version, so it is not
  yet portable in the way the concept assumes.
- Multi-user operation has not been demonstrated. Three activity tokens is not three users.
- The Tower displays blocks in the order they were submitted, which is not necessarily the
  order the activities happened in.