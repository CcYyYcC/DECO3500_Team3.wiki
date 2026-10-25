# Ethical Considerations

Author: Yucheng Chen, Team 3
**Version 2, Week 12.** Updated after the second round of user evaluation. Version 1 was
written in Week 9, before the three-token build existed.

Completed worksheet:
[`Ethical_Disclaimer_Team3.pdf`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/process/decisions/Ethical_Disclaimer_Team3.pdf)

---

## Framework

We used the Ethical Disclaimer tool from
[Ethics for Designers](https://www.ethicsfordesigners.com/ethical-disclaimer) (Gispen). It works
in five steps: describe the situation, list the stakeholders, state the design intentions,
imagine what could go wrong, then sort those risks into the ones we take responsibility for and
the ones outside our scope.

We chose it because the device sits in people's homes and is meant to change how they behave.
The tool also treats the disclaimer as something to revisit at milestones. That turned out to
matter, because the design changed underneath this document.

**What changed between versions.** The worksheet was completed in Week 9, when the categories
were Work/Study, Entertainment and Rest and the setting was a share house. The build now has
**Study, Exercise and Gaming**, a two-column Tower for two people, and automatic transfer
instead of docking. Section 3.1 reopens the category question because of that. Sections 5 and 7
carry evidence from [Round 2](User-Evaluation#round-2). The worksheet images are left as the
dated Week 9 artefact and have not been re-rendered.

---

## What this document promised, and what the build does not do

Re-reading Version 1 against the current build turned up four mitigations that were written as
if they existed. They do not. They are listed here instead of in the sections that originally
claimed them, because the gap between a stated safeguard and a built one is what a reader most
needs to see.

| Claimed in Version 1 | Reality | Consequence |
|---|---|---|
| **Private mode**, logging a block without sending it to the Tower | Not built. Every completed unit transfers automatically | The only way to keep an activity off the shared display is not to record it, which is exactly the concealment Round 1's P01 described. Now tracked as open requirement **R7** |
| **Private goal setting** | No goal feature exists | Claim withdrawn. The absence of goals is still deliberate (see §5.3) |
| **Relabelling cube faces** | Not implemented | The three categories are fixed for this prototype |
| **Daily clear and move-out reset** | Never verified in firmware | Data persistence is currently **undefined**. Treated as an implementation check, not a feature |

None of these are restated as features anywhere below.

---

## 1. The situation

In our interviews, most people did not describe gaming itself as the problem. What they
described was a game taking priority over something else they had planned, at a moment when it
shouldn't have.

> "There are more important things in my life right now… it used to feel like an inseparable
> part of my life, but now I think it's fine." (Yuming Zhong 02)

Existing tools mostly respond by restricting play, through screen-time limits and app blockers.
That treats the player as the thing to be controlled. We also noticed that when people share a
space, how each person spends their day is invisible to the others, even though they live on the
same schedule and use the same rooms.

What we want to change is *when* the decision gets made. Real-life commitments should be visible
at the point where a game is competing with them, so people can weigh the two up themselves.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/decisions/ethical-disclaimer/worksheet-p1.jpg" width="820">

<sub>*Worksheet page 1: current situation, stakeholders, design intentions. Version 1, Week 9.*</sub>

---

## 2. Stakeholders

**Direct:** the people who use the Tokens, and the people who can see the shared Tower.

**Indirect**, and easier to overlook:

- someone who chooses not to take part, who is still visible because their column stays empty
- partners and guests who spend time in the shared space
- a head-tenant or landlord who might be the one to bring the device into the house
- future tenants who inherit the device
- the people who took part in our interviews and testing

The first shaped many later decisions. You cannot really opt out of a shared display. If you
don't use it, people notice.

**Round 2 added a structural version of this.** The Tower has exactly two columns. In a
three-person household the third person is not merely visible by absence. They have nowhere to
appear at all. A participant raised the two-column limit directly (`R2 P02-031`). Capacity is
not usually thought of as an ethical property, but here it decides who can participate.

---

## 3. Design intentions

Young adults who share a living space and play video games. The device lives in a shared room.
Each person has their own Tokens and there is one Tower both can see. Flipping a Token starts a
timed block, and the completed unit transfers to the Tower automatically.

The purpose is to help people notice how their day is going and compare a game against whatever
else they need to do, before they start. The social layer relies on people seeing each other's
records, intended as light mutual accountability. **No restriction, no ranking, no rewards.**

Writing these intentions out exposed five assumptions that do not hold:

| | Assumption | Problem with it |
|---|---|---|
| A1 | The problem is priority, not gaming | This still puts study and work above play |
| A2 | Seeing your time helps you decide better | It can also produce guilt, or logging for the numbers' sake |
| A3 | People sharing a space want mutual accountability | Many shared households are practical arrangements between people who aren't close |
| A4 | Taking part is voluntary | Opting out of a shared display is noticeable in itself |
| A5 | Three categories are enough | Cooking, cleaning and caring for someone don't fit anywhere |

### 3.1 The categories changed, and A1 got worse

In Version 1 the categories were Work/Study, Entertainment and Rest, and the concern was that
**Rest would be read as laziness**. That concern is obsolete, because Rest no longer exists. The
current categories are **Study, Exercise and Gaming**.

This is not a neutral substitution. The old set had one productive category, one leisure category
and one recovery category. The new set has **two that read as virtuous and one that reads as the
thing you should be doing less of.** Replacing Rest with Exercise removed the only category
representing doing nothing, and doing nothing is a legitimate way to spend an evening.

The moral coding in A1 is therefore sharper now, not milder. A column showing a lot of pink is
legible as a bad day in a way the old three-way split was not. We did not intend this and did not
notice it at the time of the change. It surfaced only on re-reading this document against the
build.

**What we do about it,** given the three Tokens are fixed for this prototype:

- The Tower shows no totals, no targets, and no ordering between categories
- Gaming uses pink instead of a warning colour, and is never rendered as time lost
- The demonstration and poster both state that the system visualises *recorded activity time,
  not productivity*

**What we have not fixed:** a person cannot add a category of their own, and there is no category
for rest, care work or chores.

---

## 4. Risks we identified

Fifteen situations brainstormed on the worksheet in Week 9, kept as written. Numbers are
referenced in sections 5 and 6.

| # | Risk | Where it sits now |
|---|---|---|
| 1 | One person's column is mostly Entertainment and becomes a running joke in the house | §5.1, ours |
| 2 | Rest read as laziness; five hours of rest looks like a visible failure | **Obsolete.** Rest is not a category. Replaced by the sharper problem in §3.1 |
| 3 | Someone with a chronic illness or depression is quietly compared against a "normal" day | §3.1, ours |
| 4 | Time starts to feel like money; rest becomes something you earn first | §5.3, ours |
| 5 | The Tower becomes a real-life daily quest; people log for it instead of for themselves | §5.3, ours |
| 6 | Someone already struggling sees their "wasted" time as a physical object others can look at | §5.4, ours |
| 7 | A head-tenant or landlord sets it up and expects sub-tenants to use it | §6, outside |
| 8 | One person opts out, and their empty column is what everyone notices | §5.5, ours |
| 9 | Someone brings up another person's record during an argument about chores or rent | §5.1 and §6 |
| 10 | An employer or school uses it to monitor productivity | §6, outside |
| 11 | A controlling partner or parent uses it to track someone's day | §6, outside |
| 12 | Someone wires it to a smart plug so the console cuts out when Study time is low | §6, outside |
| 13 | Someone flips another person's Token to corrupt their record | §6, outside |
| 14 | A guest reads the Tower and works out when the house is usually empty | §5.7, ours |
| 15 | A person moves out and their data is still on the device | §5.7, ours |

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/decisions/ethical-disclaimer/worksheet-p2.jpg" width="900">

<sub>*Worksheet page 2: the fifteen situations, grouped by the tool's prompts.*</sub>

---

## 5. What we take responsibility for

These follow directly from choices we make in the design.

### 5.1 Shame from comparison (1, 9)

The one we worry about most. Peer awareness is the entire social mechanism, so the risk is built
in instead of accidental. It would be easy to make the columns more competitive and get a
stronger effect in testing, and that is exactly the direction we don't want to go.

No leaderboard, no scores, no streaks. The columns sit side by side and nothing puts them in
order. The Tower sends no notifications. You only see it if you look.

**Round 2 showed the risk is real and not symmetrical.** In the staged housemate discussion, a
two-hour gaming record beside a ten-hour mixed record produced comparisons, advice about what the
other person should do, and self-evaluative remarks (`R2 P02-012`–`023`). Asked how they would
feel if the records were reversed, one voice described possible anxiety and another was unbothered
(`R2 P02-026`–`027`). Those remarks cannot be attributed to a named participant, so we report them
as staged-discussion material. They are still enough to establish that **comparison arrives on its
own, without any ranking feature, as soon as two records are visible together.**

### 5.2 How the categories judge time (2, 3)

Covered in §3.1. The short version: the Week 9 problem was about Rest, that category is gone, and
the current set carries a stronger judgement than the one it replaced. We mitigate in colour,
framing and the absence of totals, and we do not claim to have solved it.

### 5.3 Time as money, and the daily quest problem (4, 5)

The idea came from *In Time*, where people pass time by touch and store it like currency. In the
film that is the dystopia, so we took the gesture and the depositing and left out the money
language. There is no balance, no debt and no spending. The Tower only ever fills.

Frommel and Mandryk (2022) found that daily quests in games can work against the enjoyment they
are meant to create. Our device could do the same in real life, which would be ironic for a
project about gaming. So there is no default goal and no target.

### 5.4 Vulnerable users (6)

The device only shows information. It never blocks, never punishes and never reports to anyone.
We avoided red and other warning colours. When recruiting for testing we do not include people
currently getting help for their gaming.

### 5.5 Reading absence as guilt (8)

If someone doesn't record their time, their column shows empty space. The system does not guess
what they were doing.

With no private mode (see the gap table above), a person's only way to keep an activity off the
shared display is not to record it at all. That makes this risk larger in the current build than
Version 1 assumed.

### 5.6 Visual comfort and access to the display

*New in Version 2.* Round 2 participants described the LED brightness as uncomfortable to look at
for any length of time (`R2 P02-062`, `P02-064`). A shared display that is unpleasant to look at
is not a neutral inconvenience. It decides who actually reads the record, and it affects anyone in
the room whether or not they use the system. Reducing glare and checking line of sight in a normal
room are part of the design work.

### 5.7 Data (14, 15)

The shared layer shows the proportions of each colour, not what someone did or when. Data stays on
the device and is not uploaded anywhere. Persistence is currently undefined. See the gap table.

### 5.8 Our research participants

The interviews asked about gaming habits, procrastination and avoidance, which is more personal
than it sounds. Everyone consented before starting and knew they could stop at any point.
Participants are referred to by code, recordings are kept locally and will be deleted after the
course. Some participants are fellow students, so we made saying no easy.

Round 2 adds a reporting duty we now follow. Much of the staged discussion cannot be attributed to
a named speaker, so those remarks are reported as unattributed instead of being put in a
participant's mouth. Writing "P02 felt anxious" would be a small fabrication, and on a page about
ethics that is the wrong kind of mistake to make.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/decisions/ethical-disclaimer/worksheet-p3.jpg" width="900">

<sub>*Worksheet page 3: sorting the fifteen situations into within and outside our scope.*</sub>

---

## 6. What we don't take responsibility for

Outside our scope. For most of them there is still something small we do to avoid making them
worse.

| Risk | Whose responsibility | What we still do |
|---|---|---|
| Power imbalances already in the house (7) | Residents, landlords, tenancy law | No admin view; everyone sees the same thing |
| People pressuring each other (9) | The people involved | No rankings, no alerts. Partly mitigated in §5.1 |
| Monitoring employees, students or a partner (10, 11) | Whoever adopts it for that | No accounts, no export, no remote access |
| Wiring it to hardware that restricts play (12) | Whoever builds that | No API; restriction contradicts the concept |
| Treating problematic gaming (6) | Clinicians and support services | We never present it as treatment |
| Faking a record (13) | The users | The record is self-reported and we say so |
| Games designed to keep people playing | Game developers | We are responding to that, not causing it |

**What we are not claiming.** The device is not shown to reduce gaming time, it is not a clinical
tool, the record is self-selected instead of accurate, and three categories do not cover how
anyone actually spends a day. Round 2 states the same boundary from the evidence side: improved
productivity, reduced gaming, lasting change in time allocation, and reflection caused by the
hourly checkpoint are all explicitly **not measured outcomes**.

> Risk 13 sits here with the weakest reasoning of the seven. Flipping someone else's Token happens
> inside the device's ordinary use, unlike risks 10 to 12 where someone repurposes it for
> something we did not design. We leave it outside scope because the record is self-reported by
> definition, but that is a narrower defence than the others on this table.

---

## 7. Still open

**The shared side is still mostly untested.** Round 2 enacted sharing instead of describing it,
which is a real step. But the second column was a programmed simulation, not another person.
Test B, with two real users, is designed and has not been run. Until it is, every claim about
accountability or surveillance is a hypothesis.

**Privacy and legibility pull against each other, and we have to choose.** Round 2's P01 said they
would share their record *precisely because* the Tower does not show what time of day anything
happened (`R2 P01-042`). In the same round, another voice asked for exact clock times so a day
could be checked against a plan (`R2 P02-041`, `P02-043`). The second request would destroy the
first person's reason for consenting. The current build sides with privacy by omitting timestamps.
That is defensible, but at present it is an accident of what we built and not a stated position.
It should be written down as a decision.

**Attribution is physical but not legible.** Two columns exist, and Round 2 participants still
asked which column belonged to whom, proposing labels or optional identification (`R2 P02-036`,
`P02-038`, `P02-040`). Being able to tell records apart is a precondition for consenting to share
them, so this is an ethical gap and not only a usability one.

**Opting out, with two columns.** Still undecided whether a person not taking part should look the
same as someone who had an empty day. Sharper now, because with only two columns a non-participant
occupies half the display with nothing in it.

**Testing the person whose record looks "worse".** Still the hardest thing to evaluate without
making someone feel bad, and Round 2's staged comparison did not resolve it.

---

## References

Baumeister, R. F., & Leary, M. R. (1995). The need to belong: Desire for interpersonal attachments
as a fundamental human motivation. *Psychological Bulletin, 117*(3), 497–529.

Frommel, J., & Mandryk, R. L. (2022). Daily quests or daily pests? The benefits and pitfalls of
engagement rewards in games. *Proceedings of the ACM on Human-Computer Interaction, 6*(CHI PLAY),
Article 226. https://doi.org/10.1145/3549489

Gispen, J. (n.d.). *Ethical disclaimer*. Ethics for Designers.
https://www.ethicsfordesigners.com/ethical-disclaimer

Loke, L., & Matthews, B. (2020). Scaffolding of interaction design education towards ethical
design thinking. In G. Melles (Ed.), *Design thinking in higher education* (Design Science and
Innovation). Springer. https://doi.org/10.1007/978-981-15-5780-4_8

Niccol, A. (Director). (2011). *In Time* [Film]. 20th Century Fox.