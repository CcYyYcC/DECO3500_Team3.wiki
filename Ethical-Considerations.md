# Ethical Considerations

Author: Yucheng Chen, Team 3
Version 1, Week 9. We will update this page after each round of user evaluation.

The completed worksheet is in the repo:
[Ethical_Disclaimer_Team3.pdf](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/documentation/decisions/Ethical_Disclaimer_Team3.pdf)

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
changing.

<!-- TODO(Yucheng): add a short cross-check against Loke & Matthews (2020) -->

The sections below follow the same order as the worksheet.

![Ethical Disclaimer worksheet, sections 1–3](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/documentation/decisions/ethical-disclaimer-p1.png?raw=true)
*Worksheet page 1: current situation, stakeholders and design intentions.*

## 1. The current situation

In our interviews, most people did not describe gaming itself as the problem. What they
described was a game taking priority over something else they had planned, at a moment when
it shouldn't have.

<!-- TODO: add one participant quote here, e.g. > "..." (P3) -->

The tools that already exist mostly deal with this by restricting play: screen-time limits,
app blockers and so on. That treats the player as the thing to be controlled. We also noticed
that in a share house, how each person spends their day is invisible to everyone else, even
though they live on the same schedule and use the same rooms.

What we want to change is when people make the decision. We want real-life commitments to be
visible at the point where a game is competing with them, so people can weigh the two up
themselves.

## 2. Stakeholders

Direct stakeholders are the residents who use the cubes and the housemates who can see the
shared Tower.

Indirect stakeholders are easier to overlook:

- a resident who chooses not to take part, who is still visible because their Tower stays empty
- partners and guests who spend time in the shared space
- a head-tenant or landlord who might be the one to bring the device into the house
- future tenants who inherit the device
- the people who took part in our interviews and testing

The first one on that list shaped a lot of our later decisions. You can't really opt out of a
shared display. If you don't use it, people notice.

## 3. Design intentions

Our intended users are young adults in share houses who play video games. The device lives in
a shared room like the kitchen or lounge. Each resident has their own set of cubes, and there
is one Tower everyone can see.

The purpose is to help people notice how their day is going and to compare a game against
whatever else they need to do before they start playing. They do this by flipping a cube to
start a timed block (Work/Study, Entertainment or Rest) and docking it into the Tower
afterwards.

The social part relies on housemates seeing each other's Towers. We intended this as a light
kind of mutual accountability. We did not want to restrict anyone, rank anyone or reward
anyone.

Writing these intentions out made us realise we were assuming a few things that don't hold up
very well:

| | Assumption | Problem with it |
|---|---|---|
| A1 | The problem is priority, not gaming. | This still puts study and work above play. |
| A2 | Seeing your time helps you decide better. | It can also make people feel guilty, or start logging for the sake of the numbers. |
| A3 | Housemates want to keep each other accountable. | A lot of share houses are practical arrangements between people who aren't close. |
| A4 | Taking part is voluntary. | Opting out of a shared display is noticeable in itself. |
| A5 | Three categories are enough. | Cooking, cleaning and looking after someone don't fit anywhere. |

## 4. Unethical situations with our design

We brainstormed these on post-its using the prompts on the worksheet. The numbers are used
again in sections 5 and 6.

![Unethical situations post-its](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/documentation/decisions/ethical-disclaimer-p2.png?raw=true)
*Worksheet page 2: fifteen situations sorted by the tool's prompts.*

What would be really wrong?
1. One person's Tower is mostly Entertainment and it turns into a running joke in the house.
2. Rest gets read as laziness. Five hours of rest ends up looking like a failure everyone can see.
3. Someone with a chronic illness or depression gets quietly compared with everyone else's "normal" day.

What happens over a longer period?
4. Time starts to feel like money, and rest feels like something you have to earn first.
5. The Tower turns into a real-life daily quest. People log things for the Tower rather than for themselves.
6. Someone who already struggles with how much they play sees their "wasted" time as a physical object other people can look at, and feels worse about it.

What if the wrong people use it, or it's shared?
7. A head-tenant or landlord sets it up and expects the sub-tenants to use it.
8. One resident decides not to use it, and their empty Tower is the thing everyone notices.
9. Someone brings up another person's Tower during an argument about chores or rent.

What if it's used somewhere else, or with other technology?
10. An employer or school uses it to monitor productivity.
11. A controlling partner or parent uses it to keep track of someone's day.
12. Someone connects it to a smart plug so the console switches off when Work time is too low.

Who can get at it?
13. Someone flips another person's cube to mess up their record.
14. A guest looks at the Towers and works out when the house is usually empty.
15. A resident moves out and their data is still on the device.

## 5. What we take responsibility for

We decided these are ours because they come directly from choices we make in the design.

### Shame from comparison (1, 9)

This is the one we worry about most. Peer awareness is the whole social mechanism of the
device, so the risk is built in rather than accidental. It would be easy to make the Towers
more competitive and get a stronger effect in testing, and that is exactly the direction we
don't want to go in.

So there is no leaderboard, no scores and no streaks. The Towers stand next to each other but
nothing puts them in order. The Tower doesn't send notifications to anyone; you only see it if
you look at it. Everything resets at the end of the day, which also means there's no history
for someone to dig up later.

### How the categories judge time (2, 3)

As soon as a day is split into Work/Study, Entertainment and Rest, it suggests that
Entertainment is the category to keep small. It also leaves out people whose job involves
playing games, and anything like caring for someone or doing housework.

Rest uses a warm, positive colour in the Tower and is never shown as time lost. The cube faces
can be relabelled, so each person decides what their categories mean.

### Time as money, and the daily quest problem (4, 5)

The idea came from the film *In Time*, where people pass time to each other by touch and store
it like money. In the film that's the dystopia, so we took the touching and depositing gesture
but left out the money language. There's no balance, no debt and no spending. The Tower only
ever fills up.

Frommel and Mandryk (2022), which we used in our research, found that daily quests in games can
end up working against the enjoyment they're meant to create. We realised our device could do
the same thing in real life, which would be ironic for a project about gaming. So there's no
default goal. If someone wants a goal they can set one, and it stays private.

### Vulnerable users (6)

The device only shows information. It never blocks anything, never punishes anyone and never
reports to anyone. We avoided red and other warning colours. When recruiting for testing, we
don't include people who are currently getting help for their gaming.

### Reading absence as guilt (8)

If someone doesn't log their time, the Tower just shows empty space. It doesn't guess what
they were doing. There's also a private mode for logging a block without it going onto the
shared Tower.

### Data (13–15)

The shared Tower only shows the proportions of each colour, not what someone did or when. Data
stays on the device and isn't uploaded anywhere. It clears every day, and there is a reset
for when someone moves out.

### Our research participants

The interviews asked about gaming habits, procrastination and avoiding things, which is more
personal than it sounds. Everyone gave consent before starting and knew they could stop at any
point. We refer to participants as P1, P2 and so on, and recordings are kept locally and will
be deleted after the course. Some participants are other students, so we made sure saying no
was easy.

## 6. What we don't take responsibility for

These are outside our scope, but for most of them there is still something small we do to
avoid making them worse.

| Situation | Whose responsibility | Our reasoning |
|---|---|---|
| Power imbalances already in the house (7) | Residents, landlords, tenancy law | We can't fix these. We can avoid adding to them, so there's no admin view and everyone sees the same thing. |
| Housemates pressuring each other in general (9) | The residents | We can avoid adding pressure through rankings or alerts. We can't control how people treat each other. |
| Using it to monitor employees, students or a partner (10, 11) | Whoever adopts it for that | It isn't what we designed it for. Having no accounts, no export and no remote access makes this harder. |
| Connecting it to hardware that restricts play (12) | Whoever builds that | We don't provide an API, and restriction goes against the whole idea. |
| Treating problematic gaming (6) | Clinicians and support services | The device isn't a treatment and we don't present it as one. |
| People faking their own records (13) | The users | It's self-reported and we say so. |
| Games designed to keep people playing | Game developers | We're responding to that, not causing it. |

To be clear about what we're not claiming: the device isn't shown to reduce gaming time, it
isn't a clinical tool, the data isn't accurate, and the three categories don't cover how
everyone spends their time.

![Responsibility sorting](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/documentation/decisions/ethical-disclaimer-p3.png?raw=true)
*Worksheet page 3: sorting situations into within and outside our scope.*

## 7. Still open

Our first round of testing only looked at one person using the device, so it couldn't tell us
anything about the shared side. For the next round we want to put several people in front of
one Tower and ask them directly whether it feels supportive or more like being watched.

We also haven't decided whether someone who isn't taking part should look the same as someone
who had an empty day, or whether depositing a cube feels satisfying enough without any goal or
score. The hardest thing to test will be what it's like for the person whose Tower looks
"worse" than everyone else's, and we still need to work out how to test that without making
someone feel bad.

## References

Baumeister, R. F., & Leary, M. R. (1995). The need to belong: Desire for interpersonal
attachments as a fundamental human motivation. *Psychological Bulletin, 117*(3), 497–529.

Frommel, J., & Mandryk, R. L. (2022). Daily quests or daily pests? The benefits and pitfalls
of engagement rewards in games. *Proceedings of the ACM on Human-Computer Interaction,
6*(CHI PLAY), Article 226. https://doi.org/10.1145/3549489

Gispen, J. (n.d.). *Ethical disclaimer*. Ethics for Designers.
https://www.ethicsfordesigners.com/ethical-disclaimer

Loke, L., & Matthews, B. (2020). TODO

Niccol, A. (Director). (2011). *In Time* [Film]. 20th Century Fox.