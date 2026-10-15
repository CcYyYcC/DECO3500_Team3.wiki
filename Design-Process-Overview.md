# Design Process Overview

> **Team 3** · DECO3500 Social & Mobile Computing, Semester 2 2026
> ~1,000 words + images. References excluded.

## Links

- **Poster:** `TODO — link`
- **Promotional material:** `TODO — link`
- **Prototype:** [`/prototype/`](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/prototype)
- **Deploy and usage:** [repository README](https://github.com/CcYyYcC/DECO3500_Team3#prototype-deploy--usage).
  The prototype is physical hardware. There is no account, login or server of any kind;
  deployment means assembling the devices and flashing the two controllers.

---

## Summary

**The opportunity.** Our interviews did not support the assumption we started with. People
did not describe the amount they played as the problem. What they described was a game
taking priority over something that mattered more, at a moment when they could not see the
comparison clearly. Participants who had cut back had not done it through willpower or
blocking tools; they stopped when other things in their life became more present. Existing
responses restrict play, which is a response to the wrong variable.

**What we made.** *Time Tokens & Time Tower* — a tangible time-awareness system for
share-houses. Residents flip a physical cube to start a timed block (Work/Study,
Entertainment, Rest) and submit completed blocks to a shared Time Tower, which accumulates
as a vertical stack of coloured blocks, one block to an hour. Because the Tower stands in
the common area, each resident's time allocation becomes ambiently visible to the others.

**How it addresses the opportunity.** The Token asks for a choice at the moment of choosing,
in one gesture, with nothing to configure. The Tower puts the result of those choices in the
room rather than inside an app nobody opens. We use peer awareness rather than restriction
because our own research found that other people already regulate when play starts and stops
more reliably than self-control does.

<!-- IMG-01 — hero shot of the finished prototype in a shared kitchen. -->
![IMG-01 — final prototype](TODO-UPLOAD)
*Caption to write once uploaded: the Tokens and the Tower in the space they are meant for.*

---

## Process

<!-- IMG-02 — the process diagram (design opportunity → next steps). -->
![IMG-02 — process overview](TODO-UPLOAD)
*Caption: the route from design opportunity to the current prototype, and what is still open.*

### Research, and what it changed

Fourteen semi-structured interviews, run individually by all five of us with students and
recent graduates who play regularly or had recently cut back. Two sessions were recorded;
all were transcribed and translated. Protocol and full findings:
[User Research](https://github.com/CcYyYcC/DECO3500_Team3/wiki/User-Research).

> "Relying only on your own willpower can be quite difficult, and sometimes you may need
> some kind of external factor or outside support." — Zhaoguo Huang 02

The most consequential finding was that gaming itself was rarely described as the problem,
which moved our opportunity away from reducing play time and towards making competing
priorities visible. Three further patterns shaped the design: sessions overrun at a decision
point that repeats many times inside the session rather than at the start; other people set
session boundaries more reliably than self-control does; and the pull towards gaming is
strongest exactly when something important is pending.

<!-- IMG-03 — affinity mapping / research board. -->
![IMG-03 — research synthesis](TODO-UPLOAD)
*Caption: name the decision this led to, not what the photo shows.*

### From findings to requirements

Each finding became something we could test the prototype against. Because people recognise
priorities rather than obey limits, the system has to prompt a comparison instead of
restricting play (R1). Because other people are the effective regulator, one person's
allocation has to be visible to the others in the space (R2). Because the decision repeats
inside a session and every extra step is a reason to stop using the thing, starting and
stopping has to take a single physical gesture with no screen (R3). Full set with sources
and status: [Requirements](https://github.com/CcYyYcC/DECO3500_Team3/wiki/Requirements).

### Concept development

We ran a Design Sprint structure twice (Map → Lightning Demos → Crazy 8s → Solution Sketch →
Storyboard → Prototype → Scorecard).

Sprint 1 produced a gamified deadline visualisation: the user is a surfer, approaching
deadlines are sharks closing in, and progress pushes them back. It was the most popular idea
in the room and we spent real time on it. It failed because nothing in it answered how
progress on a real task would get into the system