# Ethical Considerations

Author: Yucheng Chen, Team 3  
**Version 2, Week 12.** Revised after the second round of user evaluation.

## Framework and design context

Time Tokens makes selected activities visible in a shared home. That visibility is intended to
help people reflect on their time and support each other, but it also gives housemates material
for comparison and judgement. Our ethical analysis focuses on how the design shapes this tension.

We used the [Ethical Disclaimer tool](https://www.ethicsfordesigners.com/ethical-disclaimer)
(Gispen) to describe the situation, identify stakeholders, state our intentions, explore possible
harms and consider our responsibilities. We chose it because the device enters people's homes
and aims to influence their behaviour. Revisiting the worksheet at design milestones helped us
connect these concerns to changes in the prototype and findings from evaluation.

The [completed worksheet](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/process/decisions/Ethical_Disclaimer_Team3.pdf)
records the Week 9 design, before the three-token build existed. Its categories were Work/Study,
Entertainment and Rest. The Week 12 prototype uses Study, Exercise and Gaming, with automatic
transfer to a two-column Tower in place of docking. The worksheet images retain the Week 9
record; the analysis below considers the current build and evidence from both evaluation rounds,
including [Round 2](User-Evaluation#round-2).

## 1. The situation

In our interviews, most people described a game taking priority over something else they had
planned. Their concern was how gaming fitted around other commitments.

> "There are more important things in my life right now… it used to feel like an inseparable
> part of my life, but now I think it's fine." (Yuming Zhong 02)

Screen-time limits and app blockers respond by restricting play. We wanted to support the
decision before a game begins, when people are weighing it against other things they need or
want to do. We also noticed that people sharing rooms and daily routines often have little
visibility of how each person spends their time. A shared record could support awareness,
while exposing activities to other people's expectations.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/decisions/ethical-disclaimer/worksheet-p1.jpg" width="820">

<sub>*Worksheet page 1: current situation, stakeholders, design intentions. Version 1, Week 9.*</sub>

## 2. Stakeholders

The direct stakeholders are the people using the Tokens and those who can see the shared Tower.
Other affected people include:

- residents who choose not to take part, whose empty column may still attract attention;
- partners and guests who spend time in the shared space;
- a head-tenant or landlord who introduces the device;
- future tenants who inherit it;
- participants in our interviews and evaluations.

Participation affects people beyond those who actively log time. An empty column can make
opting out visible, and everyone in the room shares the physical display. These effects make
voluntary participation a design concern as well as a matter of individual agreement.

Capacity also determines who can participate. The Tower has two columns, so a three-person
household has no place to display the third person's record. A Round 2 participant raised this
limit directly (`R2 P02-031`). The current layout supports two people and leaves participation in
larger households unresolved.

## 3. Design intentions and assumptions

The intended users are young adults who share a living space and play video games. Each person
uses their own Tokens, and both can see the Tower in a shared room. Flipping a Token starts a
timed block; each completed unit transfers automatically to the Tower.

The design aims to help people notice their recorded activities and consider other commitments
before starting a game. Mutual awareness is intended to support light accountability. People
retain control over what they do; the device provides no restrictions, rankings or rewards.

The ethical worksheet helped us examine the assumptions behind this approach.

| | Design assumption | Ethical concern |
|---|---|---|
| A1 | Helping people prioritise addresses the problem described in interviews | The categories can still imply that study and work matter more than play |
| A2 | Seeing recorded time supports better decisions | Visibility can also produce guilt or encourage logging for its own sake |
| A3 | People sharing a home want mutual accountability | A shared household may be a practical arrangement between people who are not close |
| A4 | Participation is voluntary | Opting out remains visible on a shared display |
| A5 | Three categories provide a useful account of the day | Cooking, cleaning and care work have no place in the record |

## 4. Risks identified in the worksheet

The fifteen Week 9 scenarios are retained below with their original numbers and wording. The
final column connects them to the current analysis. Risk numbers refer to these scenarios;
**R7** in §5.5 is the separate identifier for the open private-mode requirement.

| # | Risk | Current analysis |
|---|---|---|
| 1 | One person's column is mostly Entertainment and becomes a running joke in the house | Comparison and shame, §5.1 |
| 2 | Rest read as laziness; five hours of rest looks like a visible failure | Rest is no longer a category; the related concern about judging time continues in §5.2 |
| 3 | Someone with a chronic illness or depression is quietly compared against a "normal" day | Category choices and vulnerability, §§5.2 and 5.4 |
| 4 | Time starts to feel like money; rest becomes something you earn first | Goals and rewards, §5.3 |
| 5 | The Tower becomes a real-life daily quest; people log for it instead of for themselves | Goals and rewards, §5.3 |
| 6 | Someone already struggling sees their "wasted" time as a physical object others can look at | Vulnerable users, §5.4 |
| 7 | A head-tenant or landlord sets it up and expects sub-tenants to use it | Household power and consent, §6 |
| 8 | One person opts out, and their empty column is what everyone notices | Privacy and non-participation, §5.5 |
| 9 | Someone brings up another person's record during an argument about chores or rent | Comparison and household pressure, §§5.1 and 6 |
| 10 | An employer or school uses it to monitor productivity | Monitoring and misuse, §6 |
| 11 | A controlling partner or parent uses it to track someone's day | Monitoring and misuse, §6 |
| 12 | Someone wires it to a smart plug so the console cuts out when Study time is low | Restrictive modifications, §6 |
| 13 | Someone flips another person's Token to corrupt their record | Interference with records, §6 |
| 14 | A guest reads the Tower and works out when the house is usually empty | Data visibility, §5.7 |
| 15 | A person moves out and their data is still on the device | Data retention, §5.7 |

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/decisions/ethical-disclaimer/worksheet-p2.jpg" width="900">

<sub>*Worksheet page 2: the fifteen situations, grouped by the tool's prompts.*</sub>

## 5. Ethical tensions and design responses

### 5.1 Shared awareness and comparison (1, 9)

The same visibility that supports mutual awareness can create pressure to account for one's
day. The columns sit side by side without a leaderboard, scores, streaks or notifications.
These choices avoid explicit competition, while the layout still makes comparison possible.

Round 2 explored this through a staged housemate discussion using a programmed second column.
A two-hour gaming record beside a ten-hour mixed record prompted comparisons, advice about what
the other person should do, and self-evaluative remarks (`R2 P02-012`–`023`). When asked how they
would feel with the records reversed, one voice described possible anxiety and another was
unbothered (`R2 P02-026`–`027`). These comments are unattributed discussion evidence. They show
that comparison arose in this staged exchange without a ranking feature, and that people could
respond differently to the same display.

The design therefore needs to consider both the person reading another record and the person
whose record is being judged. Removing competitive features addresses only part of this risk.

### 5.2 How categories judge time (2, 3)

The move from Work/Study, Entertainment and Rest to Study, Exercise and Gaming changed what the
device could recognise. The Week 9 concern was that Rest might be read as laziness. The current
set removes recovery from the record altogether and places two activities associated with
self-improvement alongside gaming. This sharpens the concern in A1: a day with more gaming
could be read as a worse day, regardless of the person's needs or circumstances.

We recognised this implication when reviewing the current build against the worksheet. Rest,
care work and chores remain absent, and the three categories are fixed: users cannot relabel
the Token faces or add their own category. This matters for anyone whose day does not fit the
prototype's categories, including people managing illness or depression.

The Tower shows no totals, targets or ordering between categories. Gaming uses pink rather than
a warning colour and is never represented as time lost. The demonstration and poster describe
the display as a record of activity time, not productivity. These choices address how the
categories are presented; the missing activities remain a limitation of the category set.

### 5.3 Time as currency and the daily quest problem (4, 5)

*In Time* inspired the gestures of passing and depositing time. Its treatment of time as
currency also highlights a risk for this design: people could begin to treat rest or gaming as
something they must earn. We kept the transfer gesture while leaving out balances, debt and
spending. The Tower fills with recorded activity.

Frommel and Mandryk (2022) found that daily quests in games can work against the enjoyment they
are intended to support. A similar pressure could arise if filling the Tower became a task in
itself. The prototype has no goal-setting feature, including private goals, and no default
target. Leaving targets out is a deliberate design choice, although people may still set their
own expectations for how much the Tower should contain.

### 5.4 Vulnerable users (6)

A visible record can make someone feel worse about a day they already find difficult. The
prototype provides information without blocking play or imposing penalties, and its colours
avoid red and other warnings. These choices matter because the intended reflection can also
become self-judgement.

The device is intended for everyday reflection. Treatment for problematic gaming belongs with
clinicians and support services. Our testing recruitment excludes people currently receiving
help for their gaming.

### 5.5 Privacy, non-participation and an empty column (8)

The current build automatically transfers every completed unit to the Tower. It has no private
mode, so keeping an activity off the shared display requires leaving it unrecorded. This
connects directly to the concealment described by P01 in Round 1 and remains an open requirement,
**R7**.

An empty column therefore has several possible meanings, including choosing not to participate
or choosing not to record an activity. The system does not infer what happened during that
time. Housemates may still interpret the absence, especially when an unused column occupies
half of a two-person display. How to make non-participation clear without drawing unwanted
attention to it remains unresolved.

### 5.6 Visual comfort and access

Round 2 participants described the LED brightness as uncomfortable to look at for any length of
time (`R2 P02-062`, `P02-064`). Glare affects people sharing the room as well as those using the
Tokens, and discomfort can limit who reads the record. Reducing glare and checking the line of
sight in a normal room remain design tasks.

### 5.7 Data visibility and retention (14, 15)

The Tower shows colour proportions for the recorded categories, without detailed activity
descriptions or clock times. Data stays on the device and is not uploaded. The display still
exposes information to anyone who can see it, including guests, so local storage addresses only
part of the privacy risk.

Round 2 made the tension between privacy and detail concrete. P01 was willing to share because
the Tower omitted times of day (`R2 P01-042`). Another voice requested exact clock times to
compare the day with a plan (`R2 P02-041`, `P02-043`). Adding that detail would remove a feature
P01 valued when deciding to share. The current build omits timestamps; preserving that choice
as an explicit privacy decision is a priority for the next iteration.

Data retention also needs to be established. Daily clearing and a reset when someone moves out
have not been verified in the firmware, so it is currently unclear how long records persist.
Checking this behaviour is necessary to address the risk of a departing resident's data remaining
on the device.

### 5.8 Research participants and reporting

The interviews covered gaming habits, procrastination and avoidance. Participants consented
before starting and knew they could stop at any point. Some were fellow students, so we made
declining participation easy. Evaluation participants are referred to by code; recordings are
kept locally and will be deleted after the course.

Round 2 also required care with attribution. Where a speaker's identity cannot be established,
their remarks are reported as unattributed discussion material. Identifiable responses retain
their participant codes. This preserves the distinction between an individual's response and
the staged discussion.

<img src="https://raw.githubusercontent.com/CcYyYcC/DECO3500_Team3/main/process/decisions/ethical-disclaimer/worksheet-p3.jpg" width="900">

<sub>*Worksheet page 3: the Week 9 grouping of the fifteen situations by responsibility and scope.*</sub>

## 6. Household power, misuse and shared responsibilities

The device enters relationships that may already involve unequal power. Residents, landlords
and other people introducing it influence whether participation is voluntary. Our design
responsibility is to consider how the device could reinforce that pressure and which choices
could reduce it.

| Situation | Responsibilities and current design response |
|---|---|
| A head-tenant or landlord expects participation (7) | Residents and landlords are responsible for consent and tenancy obligations. The prototype has no admin view, and everyone sees the same display; these features do not settle whether someone feels able to refuse. |
| Records are used in arguments or to pressure someone (9) | Residents are responsible for how they treat each other. The design avoids rankings and alerts, while the side-by-side comparison remains a concern in §5.1. |
| An employer, school, partner or parent uses the device for monitoring (10, 11) | Those introducing the device are responsible for its use. The prototype provides no accounts, export or remote access. Monitoring through the shared physical display remains a foreseeable risk. |
| Someone connects the device to hardware that restricts play (12) | The person making the modification is responsible for that intervention. The prototype provides no API, and restricting access to games conflicts with its intended support for voluntary decisions. |
| Someone changes another person's record (13) | Users are responsible for deliberate interference. Because flipping a Token is an ordinary interaction, protecting records from interference also needs design consideration. Self-reporting alone does not address it. |
| Games encourage people to keep playing | Game developers shape those engagement mechanisms. Time Tokens responds by supporting awareness of other commitments, while its own display must also be examined for pressure to keep logging. |

The records contain activities people choose to log. An empty space cannot establish inactivity,
and a filled column cannot establish a complete or accurate account of someone's day. This is
particularly relevant when a record is used to question another person's behaviour.

## 7. Priorities for the next iteration

Round 2 brought the shared display into a staged discussion and identified concerns about
comparison, privacy, column ownership and visual comfort. The second column was a programmed
simulation. **Test B**, designed for two real users, has not yet been run. It is the next step
for examining how mutual accountability and surveillance concerns develop between people using
the system together. The evaluation so far did not measure productivity gains, reduced gaming,
lasting changes in time allocation or reflection caused by the hourly checkpoint.

The next iteration needs to carry the privacy choices in §§5.5 and 5.7 into explicit decisions
about private logging, timestamps and data retention. Keeping those decisions connected to the
evaluation evidence will help clarify what people are agreeing to share.

Column ownership also needs to be legible. Round 2 participants asked which column belonged to
whom and suggested labels or optional identification (`R2 P02-036`, `P02-038`, `P02-040`). People
need to understand whose record they are viewing, and how their own record will appear, when
deciding to share. Labels and identification remain proposals.

Evaluation with two real users also needs to address the person whose record appears less
favourable. Round 2's staged comparison raised this concern without resolving how to study it
without causing distress. This remains a priority alongside making voluntary non-participation
understandable on the display.

## References

Baumeister, R. F., & Leary, M. R. (1995). The need to belong: Desire for interpersonal attachments
as a fundamental human motivation. *Psychological Bulletin, 117*(3), 497–529.

Frommel, J., & Mandryk, R. L. (2022). Daily quests or daily pests? The benefits and pitfalls of
engagement rewards in games. *Proceedings of the ACM on Human-Computer Interaction, 6*(CHI PLAY),
Article 226. https://doi.org/10.1145/3549489

Gispen, J. (n.d.). *Ethical disclaimer*. Ethics for Designers.
https://www.ethicsfordesigners.com/ethical-disclaimer

Niccol, A. (Director). (2011). *In Time* [Film]. 20th Century Fox.