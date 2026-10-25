# Design Iterations

How the concept moved from a reward-loop framing to three tokens and a two-column Tower,
and what each discarded version contributed.

> Full process record: [**Project Development Notebook**](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/process/DECO3500_Project_Development_Notebook.pdf) ·
> Build record and photographs: [`/prototype/README.md`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/prototype/README.md) ·
> Concept figure index: [`/design/initial_concepts/`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/design/initial_concepts/README.md)

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/interaction_flow/current-build-tower-and-tokens.jpg" width="420">

<sub>*Latest build — three Tokens, the Tower's accumulated activity traces, and the hook-and-loop planning strips down the side.*</sub>

---

# Part 1 · Framing

## 1.1 The brief we abandoned

The project began as *combatting computer game addiction*. Our first explanatory lens was the
Skinner Box: repeated actions strengthened by reinforcement, especially when rewards are
frequent, uncertain or socially meaningful. It was a useful way in and too narrow to hold.
Games do not retain people through reward alone — they also create obligations, accumulated
investment and relationships that make stopping hard even when play has stopped being
enjoyable.

| Mechanism | What it suggested we ask |
| --- | --- |
| Reinforcement / reward loop | What makes a player start another session or another match? |
| Temporal obligation | Does the player feel they lose something by not returning? |
| Sunk cost / collection | Does accumulated investment influence the decision to continue? |
| Social obligation | Is continued play a personal choice, a social commitment, or both? |

## 1.2 Separating four things that get collapsed into one

Enjoyment, high engagement, compulsive engagement and disorder are not the same, and the
boundary between them cannot be a number of hours. Someone may spend many hours on a chosen
hobby without conflict; someone else may play less, repeatedly avoid urgent responsibilities
and be unable to stop. That gave us four questions worth designing around:

- Is gaming still an active choice? *(autonomy, rather than judging the activity)*
- Does it conflict with the person's intended life? *(study, work, sleep, relationships)*
- Does the behaviour persist despite harm or regret? *(a pattern, not a preference)*
- Can the person reconsider at meaningful moments? *(reflection, not restriction)*

## 1.3 The questionnaire we threw away

Version 1 was MOBA-only. We expected ranked matches, team dependence and continuous rounds to
produce a mechanism specific to the genre. They did not — the same experiences turned up in
RPGs, sandbox games, casual games and online communities — and we could not justify why MOBA
should be the only genre in scope.

Version 2 was genre-agnostic and participant-led: warm-up, motivation, decision points,
conflict, counter-examples, design prompts. It deliberately included people who played rarely
or not at all. Those negative cases are what stopped us assuming gaming behaviour has one
universal meaning.

---

# Part 2 · From transcripts to a design opportunity

## 2.1 Seven story clusters

Fourteen interviews, compared across participants rather than counted. We preserved
contradictions deliberately — the same number of hours was described as meaningful leisure by
one participant and avoidance by another.

1. Social gaming changes when people start and stop — leaving affects teammates, not just you.
2. Competition and immediate feedback support competence; "one more game" makes stopping feel premature.
3. Immersion creates an unfinished experience — the world, not the reward, is what continues.
4. Collection and self-set goals create commitment that outlasts enjoyment.
5. Live-service systems turn play into routine; absence feels like loss.
6. Gaming becomes an attention shelter from stress, uncertainty or difficult tasks.
7. High playtime is not the same as addiction.

These were clusters, not personas and not seven design directions. Their job was to make the
range visible before we converged.

## 2.2 The two that did the work

The clusters still described mechanisms more than consequences, so we went back to the
transcripts and built story cards — situation, apparent behaviour, hidden tension, design
implication. Two of them attacked time-based judgement from opposite sides.

**Story 1 — reduced gaming time does not mean the problem is resolved.**
External limits can reduce visible play without touching why the activity is compelling.
Remove the restriction and the pattern returns; or the player substitutes another avoidance
behaviour. This moved our attention from suppressing behaviour to helping the player
understand the choice, the desire and the competing priority.

**Story 5 — the same engagement means different things in different lives.**
A long session may be a deliberate, satisfying leisure choice. It may equally be connected to
low confidence, stress, avoidance or a lack of rewarding alternatives. Time alone cannot tell
you which. Support has to help people interpret their own activity rather than impose one
threshold.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/initial_concepts/01-stories-to-design-opportunity.jpg" width="760">

<sub>*Refined Stories 1 and 5 converging into the design opportunity. Team analysis board.*</sub>

## 2.3 Combined insight

Story 1 showed that controlling time does not change the relationship with gaming. Story 5
showed that time cannot diagnose the problem in the first place.

> **Time is not the central variable in anti-addiction design. Priority judgement is.**

The opportunity became: help people compare the immediate reward of continuing against the
delayed value of study, work, sleep or recovery — and make that comparison available while the
decision is still open. The system does not decide what the user should value.

## 2.4 Values carried into every later decision

| Value | What it meant in practice |
| --- | --- |
| **Autonomy** | The user chooses the allocation and can change it. The object never locks access |
| **Awareness** | Current and intended allocation are visible before time disappears unnoticed |
| **Personal priorities** | Work, gaming and rest are read against the user's own situation |
| **Reconsideration** | The most important interaction is a pause that supports a fresh choice |
| **Non-judgement** | Gaming stays legitimate. The problem is unresolved conflict, not entertainment |

---

# Part 3 · Concept attempts

Five criteria came out of the research and we used them to compare every concept: the user
sets their own commitment; the design creates a visible decision point; progress is
understandable without detailed task measurement; the interaction is tangible and
low-friction; any social layer gives awareness rather than competition.

## 3.1 Odyssey Escape / Deadline Shark

Deadline pressure as a spatial threat. A boat moves toward a sea monster when no progress is
made and toward a lighthouse when real-world work is completed. A multiplayer version let
friends see each other's positions and send lightweight encouragement.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/initial_concepts/02-odyssey-escape.jpg" width="760">

<sub>*Odyssey Escape — core mechanic, input and multiplayer state. Concept visualisation produced during ideation, not an engineering drawing.*</sub>

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/initial_concepts/03-deadline-shark-nautical.jpg" width="760">

<sub>*The same direction as a physical object: the boat sits between the danger zone and the lighthouse.*</sub>

It was the most popular idea in the room and we spent real time on it. Three things killed it.
Implementation depended on measuring real-world task progress, and hours, subtasks and
percentages do not compare across different tasks and people — every answer we tried came down
to the user reporting by hand, which is the self-reporting burden the tracking apps in our
interviews already fail at. A pursuing threat is a pressure device, and our research said
people reach for games when pressure rises, so it would have pushed hardest in the wrong
direction. And the social layer amounted to watching someone else's deadlines close in, which
is shared anxiety rather than shared awareness.

**What survived:** make the competing claim on your time visible, and leave the decision to the
person.

## 3.2 Revolver commitment

This one changed the unit of measurement. Instead of the system estimating task progress, the
user declares how much effort they are willing to commit that day: consider your state,
deadlines and need for rest; load one to six rounds, each a work or study unit; fire a round
only once the corresponding unit is done; at day's end the system checks the commitment you
set for yourself.

Stronger, because it measures commitment completion rather than claiming to measure the value
of a task — the judgement stays personal and adjustable. The weapon metaphor was not kept.
**Its mechanism was: self-selected units that become tangible.**

## 3.3 Conquest Wheel (讨伐之轮)

The loaded rounds became characters placed around a rotating schedule. Each character is a
planned period; when its time arrives, completing the plan launches it into a central battle.
Commitment and progression preserved, gun replaced with a fantasy board game.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/initial_concepts/04-conquest-wheel.jpg" width="760">

<sub>*Conquest Wheel — rotating schedule, character roles, internal mechanism study.*</sub>

Strong narrative, clear daily ritual — and a great many mechanical parts, character meanings
and rules. The spectacle competed with the reflective choice it was supposed to support.

## 3.4 Time as a Physical Landscape

The combat metaphor removed entirely. Modular blocks represent study, gaming, rest and social
activity. The user arranges a planned timeline, then builds the actual timeline as the day
unfolds — a physical comparison between intention and lived experience.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/initial_concepts/05-physical-landscape.jpg" width="760">

<sub>*Planned and actual time as parallel rows of modular activity blocks.*</sub>

Simpler and more legible. It treated entertainment and rest as legitimate parts of the day,
made planned and actual directly comparable, and dropped the punitive vocabulary. It also
preserved the strongest idea from the revolver: time commitments chosen and handled as
discrete units.

## 3.5 Comparison

| Direction | Contributed | Main limitation | Outcome |
| --- | --- | --- | --- |
| **Odyssey Escape / Deadline Shark** | Visible pressure, movement, social presence | Needs task-progress estimation; may increase anxiety | Not selected |
| **Revolver commitment** | Self-selected daily commitment in discrete units | Weapon metaphor; narrow focus on work completion | Mechanism retained |
| **Conquest Wheel** | Planning ritual, time sequence, playful physical action | Mechanically complex and metaphor-heavy | Not selected |
| **Physical Landscape** | Planned/actual comparison across work, gaming and rest | Large device, too many loose parts | **Direction selected** |

The strongest concept was not the most dramatic one. Threat → commitment → visible allocation
moved the prototype steadily closer to the interview finding: people need support to judge
priorities, not a device that judges them.

## 3.6 Theory that shaped the form

The design-concepts exercise on the Miro board (8 September) is where the idea came off the
screen. Working through **Slow Technology**, **Tangible Interaction** and **Speculative
Design** produced *Tangible Task Blocks* — physical blocks moved between Later, Today and Done
— the direct ancestor of the Token. Slow Technology is where our commitment to gradual,
ambient feedback over immediate correction came from. Full record:
[`/design/frameworks/Miro_Design_Concepts.md`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/design/frameworks/Miro_Design_Concepts.md).

Two external references shaped the object. ***In Time*** (2011) gave us the gesture and the
tangible container, with its economic framing deliberately rejected: the Tower accumulates
rather than depletes, and the interface avoids balance, debt and spending vocabulary
([Ethics §4.5](Ethical-Considerations)). ***Daily Stack*** (2010, Anders Hojmose & Sebastian
Rønde Thielke, CIID) established that a stack is legible on its own — height, colour mix and
shape read across a room with no screen and no numbers. Daily Stack kept the record on one
desk; moving it into shared space is where we depart from it.

---

# Part 4 · Building it

## 4.1 Reducing the Landscape

The Physical Landscape became a smaller system: separate tokens for Study, Exercise and
Gaming, each turning a chosen hour into a tangible unit, and a Tower that collects completed
units so the day reads as a mixture of activities rather than one productivity score.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/design_sprints/06-time-tokens-and-tower.jpg" width="760">

<sub>*Final system direction — Token states and Tower record.*</sub>

**Core cycle: Flip → Track → Transfer → Reflect & Restart**

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/interaction_flow/interaction-flip-track-transfer.jpg" width="760">

<sub>*Flip prompt, timing, and transfer confirmation on the built Token.*</sub>

| Step | User action | System response | Purpose |
| --- | --- | --- | --- |
| Choose | Select the token matching the next activity | Activity icon and available unit shown | Make intention explicit |
| Flip | Turn the token onto its active face | One-hour timer begins once orientation is stable | A deliberate physical gesture |
| Track | Continue the activity | 8×8 matrix shows progress | Time visible without a phone |
| Notify | Reach the end of the unit | Display changes; token vibrates | Create a decision point |
| Reconsider | Flip back, continue, or pick another token | Completed unit is recorded | Restore active choice |
| Transfer | Unit goes to the Tower | The day accumulates visually | Reflection, and shared awareness |

## 4.2 Form exploration

Three sketched forms before committing: a capsule with a moving section, a triangular body,
and a cylinder with simple LEDs. Sketching separated the interaction problem from the styling
problem.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/iterations/07-form-sketches.jpg" width="620">

<sub>*Capsule, triangular body and cylinder.*</sub>

## 4.3 The cylinder, and what it exposed

The cylinder was built first as a minimal flip-to-time object: three LEDs for accumulated
units, a ball tilt switch for upright/flipped. Clear enough to discuss, and it exposed three
limits — a cylinder rolls, its resting direction is ambiguous, and three LEDs can only show a
small set of discrete states.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/design/iterations/08-cylinder-minimal-prototype.jpg" width="760">

<sub>*Minimal cylindrical flip-to-time Token with exploded internal view. Intermediate design, not the final implementation.*</sub>

We also examined a Small Battery Box manual as a reference for a capsule that could twist or
separate to reveal an internal section. Not adopted: more custom mechanical design, more
failure points, and attention pulled away from the flip interaction the concept existed to
test.

## 4.4 Implementation decisions

| Earlier option | Issue found | Final decision |
| --- | --- | --- |
| Capsule twist / pull mechanism | Mechanically complex, unrelated to the flip | Fixed enclosure, no moving outer mechanism |
| Cylindrical body | Rolls; weak orientation cues | Rounded cuboid with two stable faces |
| Three independent LEDs | Three discrete units, thin feedback vocabulary | 8×8 LED dot matrix — icon, progress, completion |
| Ball tilt switch | Noisy binary tilt signal | Tri-axis digital orientation sensor |
| Automatic task measurement | Tasks cannot be compared reliably | Time the commitment the user chose |
| Punitive lock-out | Conflicts with autonomy; does not change desire | Notify and invite reconsideration; never prevent play |

Activity meaning must not rely on colour alone — the matrix carries an icon as well.

## 4.5 Enclosure iterations

Four rounds, each triggered by a constraint found in the one before.

| # | What changed | Why |
| --- | --- | --- |
| 1 | Enclosure built around the purchased components | First assembly — establish that the parts fit at all |
| 2 | Shell reduced to 60 mm; cable clearance added | First shell was larger than needed; wiring had nowhere to sit |
| 3 | LED kit replaced; front retention redesigned | Original module could not be held reliably; no room for front screws |
| 4 | Final exterior and internal assembly | Consolidated into the tested version |

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/prototype/figures/figure-09.png" width="440"> <img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/prototype/figures/figure-11.png" width="440">

<sub>*Left: first enclosure, built around the original components. Right: the 60 mm revision with lowered LED and upper retainer.*</sub>

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/prototype/figures/figure-13.png" width="440"> <img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/prototype/figures/figure-16.png" width="440">

<sub>*Left: tray, supports and USB-C opening reinforced after print testing. Right: the final three lids, rounded vertical edges with flat top and bottom.*</sub>

The Tower developed in parallel: three-part body, LED rails for the 8×32 panel, support
platforms for the control boards.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/prototype/figures/figure-19.png" width="620">

<sub>*Three printed Tower parts and the continuous LED panel.*</sub>

## 4.6 Interaction states

| State | Entry | Behaviour | Exit |
| --- | --- | --- | --- |
| **Ready** | Upright and stable | Activity identity and availability | Stable flip to active face |
| **Running** | Active orientation confirmed | Timer runs; matrix updates | Unit completes, or user flips back |
| **Complete** | Chosen unit reaches zero | Completion pattern and vibration | User acknowledges by flipping |
| **Paused / cancelled** | Flipped back before completion | Elapsed state held or cancelled per test setting | Flip again or reset |
| **Review** | Completed unit recorded | Daily count shown, or transferred to Tower | Select next activity |

---

# Part 5 · Current build

**Three tokens.** Study, Exercise and Gaming are all built and working. Flip starts the
one-hour unit, the 8×8 matrix shows progress and completion, and completed units transfer to
the Tower automatically.

**Two columns.** The Tower runs a left and a right column, so two people's records sit side by
side and stay attributable. This is a direct response to evaluation — participants asked for
separation before they were willing to put anything on a shared display.

**Planning strips.** Hook-and-loop strips down the Tower's side hold coloured plan markers,
placed beside the traces that actually accumulated. This brings back the one thing the
Physical Landscape had and the reduced system had lost — planned next to actual — without
returning to a large device covered in loose parts. The Tower is no longer only a record of
what happened; it holds what someone meant to do as well.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/prototype/figures/figure-01.png" width="620">

<sub>*The three Token lids — one raised symbol per activity.*</sub>

## Decisions traced to evidence

| Decision | Why | Evidence |
| --- | --- | --- |
| Screen-based app → tangible object | Self-imposed limits and tracking apps lasted days; what worked was environmental, not rule-based. A physical object changes the environment instead of adding another thing to manage | [User Research](User-Research) F1, F3; Miro (Tangible Interaction) |
| Individual tracking → shared display | Other people regulate when play starts and stops more reliably than self-control | [User Research](User-Research) F3 (7 of 14) |
| No leaderboard or score | Ethical risk of shaming. Our own "Responsibility Score" speculative exercise was deliberately uncomfortable and showed us the line | [Ethics §4.3](Ethical-Considerations); Miro Speculative Design |
| Rejected the economic framing of *In Time* | The Tower accumulates rather than depletes. A depleting display turns time into something you run out of in front of other people | [Ethics §4.5](Ethical-Considerations) |
| Reliability before new features | An unregistered flip is indistinguishable from a wrong gesture, and the whole concept rests on that one interaction | [User Evaluation](User-Evaluation) E1 |
| Three distinct display states | One progress line was communicating three different things | [User Evaluation](User-Evaluation) E3 |
| Two separate columns on the Tower | Participants wanted their records attributable before they would contribute | [User Evaluation](User-Evaluation) E4 |
| Kept the hourly checkpoint | It is the reconsideration moment the design exists for — retained deliberately, with its effectiveness recorded as unverified | [User Evaluation](User-Evaluation) E5 |

---

# Open questions

**The hourly unit.** Participants understood the flip and still said they would not repeat it
every hour. We kept it rather than removing it, because the checkpoint is the mechanism — but
whether it produces reflection or interruption is unverified, and a session running longer
than an hour still needs a start/end interaction we have not designed.

**Incomplete hours.** The system records whole units only. A session that ends at forty
minutes leaves no trace at all, and partial sessions are exactly what participants described
most often.

**Identity on the display.** Two columns make records separable, but symbols and user identity
were still unclear in testing. Separable is not the same as legible.

**Privacy against interpretation.** More detail helps people read the record and increases what
they expose. These pull in opposite directions and we have not resolved the balance.

# Limitations of the current design

- Multi-user operation is **supported but not demonstrated**: two columns exist; two people who
  actually share a space have not used them.
- Only whole hours can be recorded.
- Portability is unresolved for the Exercise token, which is the one most likely to leave the room.
- Local feedback on the Token is weak enough that uncertain users flip repeatedly when the
  Tower is out of sight.
- The Tower displays traces in submission order, which is not necessarily the order the
  activities happened in.