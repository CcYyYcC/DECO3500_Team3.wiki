# Design Process Overview

> **Team 3** · DECO3500 Social & Mobile Computing, Semester 2 2026
> ~1,000 words + images. References excluded.

## Links

- Poster: TODO
- Promotional material: TODO
- Prototype: [`/prototype/`](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/prototype)
- Deploy and usage instructions:
  [repository README](https://github.com/CcYyYcC/DECO3500_Team3#prototype-deploy--usage).
  The prototype is physical hardware. There is no account, login or server of any kind;
  deployment means assembling the devices and flashing the two controllers.

---

## Summary

**The opportunity.** Our interviews did not support the assumption we started with. People
did not describe the amount they played as the problem. What they described was a game
taking priority over something that mattered more, at a moment when they could not see the
comparison clearly. Participants who had cut back had not done it through willpower or
blocking tools; they stopped when other things in their life became more present. Existing
responses to this problem restrict play, which is a response to the wrong variable.

**What we made.** *Time Tokens & Time Tower* — a tangible time-awareness system for
share-houses. Residents flip a physical cube to start a timed block (Work/Study,
Entertainment, Rest) and submit completed blocks to a shared Time Tower, which accumulates
as a vertical stack of coloured blocks, one block to an hour. Because the Tower stands in
the common area, each resident's time allocation becomes ambiently visible to the others,
turning individual self-tracking into shared awareness.

**How it addresses the opportunity.** The Token asks for a choice at the moment of choosing,
in one gesture, with nothing to configure. The Tower makes the result of those choices sit
in the room rather than inside an app nobody opens. We use peer awareness rather than
restriction because our own research found that other people already regulate when play
starts and stops more reliably than self-control does; designing with that mechanism seemed
more honest than designing against it.

![Hero image of the final prototype](TODO)
*The Time Tokens and the Time Tower in a shared kitchen.*

---

## Process

### Research

Fourteen semi-structured interviews, run individually by all five team members with students
and recent graduates who play regularly or had recently cut back. Two sessions were recorded;
all were transcribed and translated. Protocol and full findings:
[User Research](User-Research).

> "Relying only on your own willpower can be quite difficult, and sometimes you may need
> some kind of external factor or outside support." — Zhaoguo Huang 02

The most consequential finding was that gaming itself was rarely described as the problem.
This reframed our design opportunity away from reducing play time and towards making
competing priorities visible. Three further patterns shaped the design: sessions overrun at
a decision point that repeats many times inside the session rather than at the start; other
people set session boundaries more reliably than self-control does; and the pull towards
gaming is strongest exactly when something important is pending.

![Affinity mapping / research board](TODO)
*Caption: TODO — say what decision this led to, not what the photo shows.*

### From research to requirements

Each finding was turned into a requirement we could test the prototype against. Because
people recognise priorities rather than obey limits, the system has to prompt a comparison
instead of restricting play (R1). Because other people are the effective regulator, one
person's allocation has to be visible to the others in the space (R2). Because the decision
repeats inside a session and every extra step is a reason to stop using the thing, starting
and stopping has to take a single physical gesture with no screen (R3). Full set, with
sources and current status: [Requirements](Requirements).

### Ideation and concept development

We ran two rounds of a Design Sprint structure (Map → Lightning Demos → Crazy 8s → Solution
Sketch → Storyboard → Prototype → Scorecard).

The first round produced a gamified deadline visualisation: the user is a surfer, approaching
deadlines are sharks closing in behind them, and making progress pushes the sharks back. It
was the most popular idea in the room and we spent real time on it. It failed on three
counts. Nothing in it answered how progress on a real task would get into the system without
the user reporting it by hand, which is precisely the maintenance burden that makes tracking
apps get abandoned. A pursuing threat is a pressure device, and our research said people
reach for games when pressure rises, so the design would have been pushing hardest in the
wrong direction. And its social layer amounted to watching someone else's deadlines close
in, which is not shared awareness so much as shared anxiety.

What survived was the commitment underneath it: make the competing claim on your time
visible, and leave the decision to the person.

The second round converged on a tangible, shared object. The concept draws on *In Time*
(2011), where time is transferred by touch and stored like currency. We took the gesture and
the physical container from that reference but deliberately rejected its economic framing:
the Tower accumulates rather than depletes, and the interface avoids the vocabulary of
balance, debt and spending (see [Ethical Considerations](Ethical-Considerations)). A second
reference, *Daily Stack* (2010, CIID), showed us that a stack is legible on its own — height,
colour mix and shape read across a room without a screen or a number. Daily Stack kept the
record on one person's desk; moving it into shared space is where our project departs from
it.

![Sprint outputs / sketches](TODO)
*Caption: TODO*

### Building the prototype

Working, and tested with users: orientation sensing, the eight-by-eight LED display on the
Token, the timing cycle, and the Tower's structure, rails and display panel. These are the
parts a person actually touches, which is where we put the effort.

Simulated: the one-hour unit is compressed to eight seconds so a tester can complete two
"hours" in a short session, and the Token-to-Tower transfer is not yet integrated. The ESP32
hardware and the space for it are in place, but the communication path has not been verified
end to end, so the two devices have been developed and tested separately. Haptic feedback at
the end of a block is specified and does not function; the module does not respond to the
GPIO signal.

Deliberately skipped: accounts and login, which are not core to the concept. Also batteries.
The Token runs on external USB power in this version, which means it is not yet portable in
the way the concept assumes.

Only the Work/Study token has been built. Entertainment and Rest exist as designed lid
variants. Build record and photographs:
[`/prototype/README.md`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/prototype/README.md).

### Evaluation and what changed

Round 1 was scenario-based testing with three participants, two study sessions each, using
the blue Work/Study Token and the Tower. Full write-up: [User Evaluation](User-Evaluation).

Participants recognised the relationship between Token and Tower, but three problems
surfaced. A valid flip did not reliably register, so a wrong gesture and an unresponsive
device were indistinguishable. The stack did not explain its own unit; two of three could
state the elapsed total, and one only understood that a block meant an hour after being told.
And a shared display changed what people were willing to record — one participant said they
would show study and conceal gaming.

The change we consider most significant was not a change to the hardware. Participants
understood the flip perfectly well and still said they would not come back to repeat it every
hour. That moved the one-hour unit from a settled parameter to the central open question of
the project: understanding an action is not the same as wanting to repeat it. We also stopped
describing the social layer as a benefit. Until records are visibly attributable and a person
can choose what to share, the honest claim is a design intention, not a demonstrated effect.

![Testing session](TODO)
*Caption: TODO*

---

## Limitations

The transfer between Token and Tower is not integrated, so the full loop has never run end to
end in front of a user. Multi-user operation has not been demonstrated at all, and three
activity tokens is not three users. Testing covered three people, one token, and two
compressed sessions, which can show what happens when a session ends but not what an hourly
prompt feels like during real work. Everything we know about the social layer comes from
participants responding to a scenario we described to them.

## Who did what

| Member | Contribution |
|---|---|
| Yucheng Chen | Ethical considerations analysis (Ethical Disclaimer framework); wiki structure and documentation; repository organisation |
| Yiyang Qin | TODO |
| Bo Wang | TODO |
| Zhaoguo Huang | TODO |
| Yuming Zhong | TODO |

<!-- TODO: each member writes their own line. Name the artefact, not the activity:
     "built the Token enclosure through four iterations" rather than "worked on hardware". -->