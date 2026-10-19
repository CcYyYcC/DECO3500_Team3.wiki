# Ethical Considerations

Author: Yucheng Chen, Team 3
**Version 2, Week 12.** Updated after the second round of user evaluation.
Version 1 was written in Week 9, before the three-token build existed.

Completed worksheet:
[`Ethical_Disclaimer_Team3.pdf`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/process/Ethical_Disclaimer_Team3.pdf)

## Framework

We used the Ethical Disclaimer tool from
[Ethics for Designers](https://www.ethicsfordesigners.com/ethical-disclaimer) (Gispen).
It works through five steps: describe the current situation, list the stakeholders, write
down the design intentions, imagine unethical situations the design could lead to, and then
sort those situations into ones the team takes responsibility for and ones that fall outside
the project's scope.

We picked this tool because our device sits in people's homes and is meant to change how
they behave. Before building further, we wanted to write down what could go wrong and be
clear about which of those problems were ours to deal with. The tool also treats the
disclaimer as something to revisit at milestones, which suits a project that is still
changing — and it turned out to matter, because the design changed underneath this document.

> **What changed between Version 1 and Version 2.** The worksheet below was completed in
> Week 9, when the three activity categories were Work/Study, Entertainment and Rest and the
> intended setting was a share house. The build now has **Study, Exercise and Gaming**, a
> two-column Tower for two people, and automatic transfer rather than docking. Section 3
> reopens the category question because of that change; sections 5 and 7 are updated with
> evidence from [Round 2](User-Evaluation#round-2--can-a-shared-trace-be-read-and-what-does-it-provoke).
> The worksheet images are left as the dated Week 9 artefact rather than re-rendered.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/ethical-disclaimer/worksheet-p1.jpg" width="820">

<sub>*Worksheet page 1 — current situation, stakeholders, design intentions. Version 1, Week 9.*</sub>

## 1. The current situation

In our interviews, most people did not describe gaming itself as the problem. What they
described was a game taking priority over something else they had planned, at a moment when
it shouldn't have.

> "There are more important things in my life right now… it used to feel like an inseparable
> part of my life, but now I think it's fine." — Yuming Zhong 02

The tools that already exist mostly deal with this by restricting play: screen-time limits,
app blockers and so on. That treats the player as the thing to be controlled. We also noticed
that when people share a space, how each person spends their day is invisible to the others,
even though they live on the same schedule and use the same rooms.

What we want to change is when people make the decision. We want real-life commitments to be
visible at the point where a game is competing with them, so people can weigh the two up
themselves.

## 2. Stakeholders

Direct stakeholders are the people who use the Tokens and the people who can see the shared
Tower.

Indirect stakeholders are easier to overlook:

- someone who chooses not to take part, who is still visible because their column stays empty
- partners and guests who spend time in the shared space
- a head-tenant or landlord who might be the one to bring the device into the house
- future tenants who inherit the device
- the people who took part in our interviews and testing

The first one shaped a lot of our later decisions. You can't really opt out of a shared
display. If you don't use it, people notice.

**Round 2 added a structural version of this problem.** The Tower has exactly two columns. In
a three-person household, the third person is not merely visible by absence — they have
nowhere to appear at all. A participant in the staged discussion raised the two-column limit
directly (`R2 P02-031`). Capacity is not usually thought of as an ethical property, but here
it decides who can participate.

## 3. Design intentions

Our intended users are young adults who share a living space and play video games. The device
lives in a shared room. Each person has their own set of Tokens, and there is one Tower both
can see.

The purpose is to help people notice how their day is going and to compare a game against
whatever else they need to do before they start playing. They do this by flipping a Token to
start a timed block; the completed unit transfers to the Tower automatically.

The social part relies on people seeing each other's records. We intended this as a light kind
of mutual accountability. We did not want to restrict anyone, rank anyone or reward anyone.

Writing these intentions out made us realise we were assuming things that don't hold up:

| | Assumption | Problem with it |
|---|---|---|
| A1 | The problem is priority, not gaming. | This still puts study and work above play. |
| A2 | Seeing your time helps you decide better. | It can also make people feel guilty, or start logging for the sake of the numbers. |
| A3 | People sharing a space want to keep each other accountable. | Many shared households are practical arrangements between people who aren't close. |
| A4 | Taking part is voluntary. | Opting out of a shared display is noticeable in itself. |
| A5 | Three categories are enough. | Cooking, cleaning and caring for someone don't fit anywhere. |

### 3.1 The categories changed, and A1 got worse

In Version 1 the categories were Work/Study, Entertainment and Rest, and our concern was that
**Rest would be read as laziness**. That concern is now obsolete, because Rest no longer
exists. The current categories are **Study, Exercise and Gaming**.

This is not a neutral substitution. The old set had one productive category, one leisure
category and one recovery category. The new set has **two categories that read as virtuous and
one that reads as the thing you should be doing less of**. Replacing Rest with Exercise
removed the only category that represented doing nothing, and doing nothing is a legitimate
way to spend an evening.

So the moral coding we identified in A1 is sharper now, not milder. A column showing a lot of
pink is legible as a bad day in a way that the old three-way split was not. We did not intend
this and did not notice it at the time of the change; it came out of re-reading this document
against the current build.

What we do about it, given that the three built Tokens are fixed for this prototype:

- The Tower shows no totals, no targets and no ordering between the three categories.
- Gaming uses pink rather than a warning colour, and is never rendered as time lost.
- We state in the demonstration and on the poster that the system visualises *recorded
  activity time, not productivity*.

What we have **not** fixed: a person cannot add a category of their own, and there is no
category for rest, care work or chores. Version 1 claimed cube faces could be relabelled. That
was an intention and is not implemented, so the claim is withdrawn here.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/ethical-disclaimer/worksheet-p2.jpg" width="900">

<sub>*Worksheet page 2 — fifteen unethical situations, grouped by the tool's prompts. Numbers are used again in sections 5 and 6.*</sub>

## 4. Unethical situations with our design

Brainstormed on post-its using the worksheet prompts. The numbers are reused in sections 5
and 6. These were written in Week 9 and are kept as written; where the current build changes
one, section 5 says so.

**What would be really wrong?**
1. One person's column is mostly Entertainment and it turns into a running joke in the house.
2. Rest gets read as laziness. Five hours of rest ends up looking like a failure everyone can see.
3. Someone with a chronic illness or depression gets quietly compared with everyone else's "normal" day.

**What happens over a longer period?**
4. Time starts to feel like money, and rest feels like something you have to earn first.
5. The Tower turns into a real-life daily quest. People log things for the Tower rather than for themselves.
6. Someone who already struggles with how much they play sees their "wasted" time as a physical object other people can look at, and feels worse about it.

**What if the wrong people use it, or it's shared?**
7. A head-tenant or landlord sets it up and expects the sub-tenants to use it.
8. One person decides not to use it, and their empty column is the thing everyone notices.
9. Someone brings up another person's record during an argument about chores or rent.

**What if it's used somewhere else, or with other technology?**
10. An employer or school uses it to monitor productivity.
11. A controlling partner or parent uses it to keep track of someone's day.
12. Someone connects it to a smart plug so the console switches off when Study time is too low.

**Who can get at it?**
13. Someone flips another person's Token to mess up their record.
14. A guest looks at the Tower and works out when the house is usually empty.
15. A person moves out and their data is still on the device.

> **Situation 2 no longer applies as written** — Rest is not a category any more. Its
> replacement is covered in §3.1: the risk moved from *rest read as laziness* to *gaming read
> as failure*, which is a larger problem because gaming is the activity the project set out
> not to judge.

## 5. What we take responsibility for

These come directly from choices we make in the design.

### Shame from comparison (1, 9)

The one we worry about most. Peer awareness is the whole social mechanism, so the risk is
built in rather than accidental. It would be easy to make the columns more competitive and get
a stronger effect in testing, and that is exactly the direction we don't want to go in.

No leaderboard, no scores, no streaks. The columns sit side by side and nothing puts them in
order. The Tower sends no notifications; you only see it if you look at it.

**Round 2 showed this risk is real and not symmetrical.** In the staged housemate discussion,
a two-hour gaming record next to a ten-hour mixed record produced comparisons, advice about
what the other person should do, and self-evaluative remarks (`R2 P02-012`–`023`). Asked how
they would feel if the records were reversed, one voice described possible anxiety and another
was unbothered (`R2 P02-026`–`027`). Those remarks cannot be attributed to a named
participant, so we report them as staged-discussion material — but they are enough to say that
comparison arrives on its own, without any ranking feature, as soon as two records are visible
together.

### How the categories judge time (2, 3)

Superseded by §3.1. The short version: the problem we wrote down in Week 9 was about Rest, the
category no longer exists, and the current three-category set carries a stronger judgement
than the one it replaced. We mitigate it in colour, framing and the absence of totals, and we
do not claim to have solved it.

### Time as money, and the daily quest problem (4, 5)

The idea came from *In Time*, where people pass time to each other by touch and store it like
currency. In the film that's the dystopia, so we took the gesture and the depositing and left
out the money language. There is no balance, no debt and no spending. The Tower only ever
fills up.

Frommel and Mandryk (2022) found that daily quests in games can work against the enjoyment
they're meant to create. Our device could do the same thing in real life, which would be ironic
for a project about gaming. So there is no default goal and no target.

*Not implemented:* Version 1 said a person could set a private goal. There is no goal-setting
feature. The claim is withdrawn rather than restated.

### Vulnerable users (6)

The device only shows information. It never blocks anything, never punishes anyone and never
reports to anyone. We avoided red and other warning colours. When recruiting for testing, we
do not include people who are currently getting help for their gaming.

### Reading absence as guilt (8)

If someone doesn't record their time, their column simply shows empty space. The system does
not guess what they were doing.

*Not implemented:* Version 1 described a private mode that would log a block without sending it
to the shared Tower. **There is no private mode.** In the current build every completed unit
transfers to the Tower automatically, so a person's only way to keep an activity off the shared
display is to not record it at all — which is exactly the concealment behaviour Round 1's P01
described ("I'd definitely only flip the study token"). This is now the largest gap between
what this document originally promised and what the device does, and it is recorded as an open
requirement (**R7**) rather than a solved problem.

### Visual comfort and access to the display (new in Version 2)

Round 2 participants described the LED brightness as uncomfortable to look at for any length of
time (`R2 P02-062`, `P02-064`). A shared display that is unpleasant to look at is not a neutral
inconvenience: it decides who actually reads the record, and it affects anyone in the room
whether or not they use the system. Reducing glare and checking line of sight in a normal room
are now part of the design work rather than polish.

### Data (13–15)

The shared layer shows the proportions of each colour, not what someone did or when. Data stays
on the device and is not uploaded anywhere.

*Unverified:* Version 1 stated that the record clears daily and that there is a reset for
move-out. Neither has been verified in the current firmware. Until it is, the honest statement
is that data persistence is undefined. Treated as an implementation check, not a feature.

### Our research participants

The interviews asked about gaming habits, procrastination and avoiding things, which is more
personal than it sounds. Everyone gave consent before starting and knew they could stop at any
point. Participants are referred to by code, recordings are kept locally and will be deleted
after the course. Some participants are other students, so we made sure saying no was easy.

Round 2's analysis adds a reporting duty we now follow: much of the staged discussion cannot be
attributed to a named speaker, so those remarks are reported as unattributed rather than put in
a participant's mouth. Writing "P02 felt anxious" would be a small fabrication, and on a page
about ethics it would be the wrong kind of mistake to make.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/ethical-disclaimer/worksheet-p3.jpg" width="900">

<sub>*Worksheet page 3 — sorting the fifteen situations into within and outside our scope.*</sub>

## 6. What we don't take responsibility for

Outside our scope, but for most of them there is still something small we do to avoid making
them worse.

| Situation | Whose responsibility | Our reasoning |
|---|---|---|
| Power imbalances already in the house (7) | Residents, landlords, tenancy law | We can't fix these. We can avoid adding to them, so there's no admin view and everyone sees the same thing. |
| People pressuring each other in general (9) | The people involved | We can avoid adding pressure through rankings or alerts. We can't control how people treat each other. |
| Using it to monitor employees, students or a partner (10, 11) | Whoever adopts it for that | It isn't what we designed it for. No accounts, no export and no remote access makes this harder. |
| Connecting it to hardware that restricts play (12) | Whoever builds that | We don't provide an API, and restriction goes against the whole idea. |
| Treating problematic gaming (6) | Clinicians and support services | The device isn't a treatment and we don't present it as one. |
| People faking their own records (13) | The users | It's self-reported and we say so. |
| Games designed to keep people playing | Game developers | We're responding to that, not causing it. |

**What we are not claiming:** the device is not shown to reduce gaming time, it is not a
clinical tool, the record is self-selected rather than accurate, and three categories do not
cover how anyone actually spends a day. Round 2 states the same boundary from the evidence
side — improved productivity, reduced gaming, lasting change in time allocation and reflection
caused by the hourly checkpoint are all explicitly **not measured outcomes**.

## 7. Still open

**The shared side is still mostly untested.** Round 2 enacted sharing rather than describing
it, which is a real step — but the second column was a programmed simulation, not another
person. Test B, with two real users, is designed and has not been run. Until it is, every claim
about accountability or surveillance is a hypothesis.

**Privacy and legibility pull against each other, and we have to choose.** Round 2's P01 said
they would be willing to share their record *precisely because* the Tower does not show what
time of day anything happened (`R2 P01-042`). In the same round, another voice asked for exact
clock times so a day could be checked against a plan (`R2 P02-041`, `P02-043`). The second
request would destroy the first person's reason for consenting. The current build sides with
privacy by omitting timestamps. That is a defensible choice but it is currently an accident of
what we built rather than a stated position, and it should be written down as a decision.

**Attribution is physical but not legible.** Two columns exist, and Round 2 participants still
asked which column belonged to whom and proposed labels or optional identification
(`R2 P02-036`, `P02-038`, `P02-040`). Being able to tell records apart is a precondition for
consenting to share them, so this is an ethical gap and not only a usability one.

**Opting out, with two columns.** Still undecided whether a person who isn't taking part
should look the same as someone who had an empty day — and now sharper, because with only two
columns a non-participant occupies half the display with nothing in it.

**Testing the person whose record looks "worse".** Still the hardest thing to evaluate without
making someone feel bad, and Round 2's staged comparison did not resolve it.

## References

Baumeister, R. F., & Leary, M. R. (1995). The need to belong: Desire for interpersonal
attachments as a fundamental human motivation. *Psychological Bulletin, 117*(3), 497–529.

Frommel, J., & Mandryk, R. L. (2022). Daily quests or daily pests? The benefits and pitfalls
of engagement rewards in games. *Proceedings of the ACM on Human-Computer Interaction,
6*(CHI PLAY), Article 226. https://doi.org/10.1145/3549489

Gispen, J. (n.d.). *Ethical disclaimer*. Ethics for Designers.
https://www.ethicsfordesigners.com/ethical-disclaimer

Niccol, A. (Director). (2011). *In Time* [Film]. 20th Century Fox.