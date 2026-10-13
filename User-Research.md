# User Research

## Methods

| Method | Participants | Status |
|---|---|---|
| Semi-structured interviews | 14 interviews, conducted by 5 team members | Complete (first round) |
| Literature review | — | Ongoing |
| Survey / observation / probes | — | Not conducted — the first round relied on interviews |

Interviews were run individually by each team member and transcribed to English. Two
sessions (Yucheng Chen's) also have original audio. Transcripts are in the repository under
[`/research/interviews/`](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/research/interviews),
named `<interviewer>_<number>`.

Participants were students and recent graduates who play regularly or had played heavily in
the recent past. Several had already reduced their play, which turned out to be useful: they
could describe what made them stop without being asked to justify current behaviour.

## Interview protocol

**Framing given to participants:** we are exploring people's real experiences of playing
video games and the relationship between gaming and everyday life. There are no right or
wrong answers; we are interested in concrete personal examples.

1. Do you play video games regularly? Which ones? What have you played most recently?
2. What part of that game do you enjoy most, and why does it matter to you?
3. Walk me through your most recent session — from deciding to start, to stopping.
4. Can you think of a recent time when you planned to stop but played much longer than
   intended? What happened?
5. Think of a time you planned to stop in order to do something else, but did not follow
   through. What happened at the time?
6. Do you usually play alone, with others, or interact with other players around the game?
   How does that affect the experience?
7. Do other people influence when you start, continue, or stop playing? Can you give a
   specific example?
8. Can you describe a time when gaming affected something else you had planned — sleep,
   study, work, exercise, or time with other people?
9. Have you ever tried to control or change how much you play? What did you try, and did
   it work?
10. Have you ever deliberately cut back or stopped playing a game for a period? What
    prompted that decision, and what happened afterwards?

**Closing:** is there anything important about your gaming experience that we didn't ask about?

## Key findings

> **F1 — Gaming itself is not necessarily the problem.**
> The issue participants described was not total play time but *when* play took priority
> over something else. Several had already drifted away from gaming without any
> intervention, simply because other things filled the space — study abroad, portfolio
> work, climbing and running, friends becoming unavailable. None described quitting
> through willpower.
>
> *Supporting quote:* "There are more important things in my life right now… it used to
> feel like an inseparable part of my life, but now I think it's fine." (Yuming Zhong, 02)
>
> Bo Wang 01 said gaming ranks lower on his list once other ways of handling pressure
> exist, and Zhaoguo Huang 02 described play falling away as real-life responsibilities
> grew. Four of fourteen interviews.

> **F2 — Sessions overrun at a repeated decision point, not at the start.**
> Nobody described sitting down intending to lose a night. The overrun came from a loop:
> an unsatisfying result produces one more attempt, which produces another. The decision to
> continue is made many times, each time cheaply, and each time out of sight.
>
> *Supporting quote:* "We kept thinking that we would just play one more game… We started
> at around midnight and eventually kept playing until four or five in the morning. We only
> stopped because we were both too tired to continue." (Zhaoguo Huang, 02)
>
> Yuming Zhong 02 told himself he would win one more and then sleep, lost repeatedly, and
> kept going. Yiyang Qin 02 described an unsatisfying match prompting the next one.
> Five of fourteen interviews.

> **F3 — Other people regulate starting and stopping more reliably than self-control does.**
> Participants repeatedly described their session boundaries being set by whoever else was
> online. The same social pull works in both directions: it starts sessions that would not
> otherwise begin, and it ends sessions that willpower alone would not.
>
> *Supporting quote:* "Relying only on your own willpower can be quite difficult, and
> sometimes you may need some kind of external factor or outside support."
> (Zhaoguo Huang, 02)
>
> Zhaoguo Huang 01 stops when his friends stop, because playing alone is not enjoyable.
> Yuming Zhong 01 rarely starts a session on his own at all. Yiyang Qin 01 drifts away from
> a game once his friends move on from it. Seven of fourteen interviews.

> **F4 — Play rises exactly when something important is pending.**
> Pressure increased the pull towards gaming rather than reducing it. Participants named
> exam periods, portfolio deadlines and job preparation as the moments they most wanted to
> play — gaming as a way out of a task that is both known and unwelcome.
>
> *Supporting quote:* "Normally, I do not have a very strong urge to play games, but when I
> am under more pressure, such as during exams, I actually feel more like playing."
> (Zhaoguo Huang, 02)
>
> Two days before finals, Yuming Zhong 01 turned procrastination into an all-day session
> and described it himself as a form of anxiety. Yiyang Qin 04 played the night before an
> IELTS test, forgot the required ID the next morning, and lost the sitting.
> Four of fourteen interviews.

### What this ruled out

Three directions were closed off by the findings rather than by preference.

Blocking and time limits were the first to go. Participants who had tried self-imposed
limits described them lasting a few days at most. What actually worked for them was
environmental: uninstalling the game, or living somewhere with Wi-Fi too poor to play on.

Targeting total hours went next, since F1 says the number of hours is not what people are
troubled by. And intervening at the start of a session would miss the point of F2, which
puts the decision inside the session, repeated many times over.

## Reframing the design opportunity

The problem is not that players *play too much*, but that a game can occupy a higher
priority than real-world responsibilities **at the wrong moment**. Our design goal is
therefore to help players make one active comparison — between the game's immediate reward
and the delayed value of a real-life task — before or during play.

**How Might We:** help players make real-life priorities visible when gaming competes for
their attention, so they can autonomously decide where to focus?

F3 is what pushed this towards a *social* answer rather than a personal one: if other people
are already the most effective regulator of when play starts and stops, then making time use
visible to the people you live with works with that mechanism instead of against it.

## Literature

- **Frommel, J. & Mandryk, R. L. (2022).** Daily Quests or Daily Pests? The Benefits and
  Pitfalls of Engagement Rewards in Games. *Proc. ACM Hum.-Comput. Interact.* 6, CHI PLAY,
  Article 226. https://doi.org/10.1145/3549489
  → Externally imposed reward structures can undermine the experience they aim to support.
  Directly relevant to how we frame goals in our own system.

- **Baumeister, R. F. & Leary, M. R. (1995).** The Need to Belong: Desire for Interpersonal
  Attachments as a Fundamental Human Motivation. *Psychological Bulletin*, 117(3), 497–529.
  → Grounds our social layer: belonging drives both game engagement and accountability
  between housemates. F3 is this showing up in our own data.

- **Hallnäs, L. & Redström, J. (2001).** Slow Technology — Designing for Reflection.
  *Personal and Ubiquitous Computing*, 5(3), 201–212. https://doi.org/10.1007/PL00000019
  → Argues for designs that use time and gradual change to create room for reflection. This
  is why the Tower accumulates quietly instead of alerting, and why we did not design a
  prompt that demands an immediate response.

- **Ishii, H. & Ullmer, B. (1997).** Tangible Bits: Towards Seamless Interfaces between
  People, Bits and Atoms. *Proc. SIGCHI*, 234–241. https://doi.org/10.1145/258549.258715
  → The basis for moving the interaction off the screen: location, shape and colour of a
  physical object can carry meaning that an interface element cannot.

- **Dunne, A. & Raby, F. (2013).** *Speculative Everything: Design, Fiction, and Social
  Dreaming.* MIT Press.
  → Method behind our "Responsibility Score" exercise, which we built in order to find the
  boundary we did not want to cross. See
  [Design Iterations](Design-Iterations#decisions-and-what-changed).

## Research ethics

See [Ethical Considerations](Ethical-Considerations#5-research-ethics-our-process-not-just-our-product).