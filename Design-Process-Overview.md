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
progress on a real task would get into the system without the user reporting it by hand, and
because a pursuing threat adds pressure at the exact moment our research said people reach
for games. What survived was the commitment underneath: make the competing claim on your
time visible, and leave the decision to the person.

A second concept, Time Bank, sat between the sprints — time as a resource you budget and
spend. Right idea, wrong form: it still asked people to maintain their time in an interface.
The design-concepts exercise on Miro (8 September) is what moved it off the screen. Working
through Slow Technology, Tangible Interaction and Speculative Design produced *Tangible Task
Blocks*, the direct ancestor of the Token; Slow Technology is where our commitment to
gradual, ambient feedback over immediate correction came from. Two references shaped the
form: *In Time* (2011) for the gesture and the tangible container, with its economic framing
deliberately rejected, and *Daily Stack* (2010, CIID), which showed that a stack is legible
on its own. Daily Stack kept the record on one desk; moving it into shared space is where we
depart from it.

<!-- IMG-04 — sprint outputs / Crazy 8s / solution sketch. -->
![IMG-04 — sprint outputs](TODO-UPLOAD)
*Caption: TODO*

### Prototype

The early builds were about whether the idea held physically at all: an enclosure around the
purchased components, then four rounds of revision, each triggered by a constraint found in
the one before — shell reduced to 60 mm, cable clearance added, LED kit replaced, front
retention redesigned. Build record: [`/prototype/README.md`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/prototype/README.md).

What currently works, and was tested with users: orientation sensing, the Token's 8×8 LED
display, the timing cycle, and the Tower's structure, rails and display panel. These are the
parts a person actually touches. Simulated or incomplete: the one-hour unit is compressed to
eight seconds for testing; the Token-to-Tower transfer is designed but not integrated, so
the two devices have been developed and tested separately; haptic feedback is specified and
does not function. Accounts and login were skipped deliberately. The Token runs on external
USB power, so it is not yet portable in the way the concept assumes, and only the Work/Study
token has been built.

<!-- IMG-05 — current functional prototype, Token + Tower. -->
![IMG-05 — current prototype](TODO-UPLOAD)
*Caption: TODO*

### Evaluation, and what changed

Round 1 was scenario-based testing with three participants, two study sessions each, using
the Work/Study Token and the Tower. Full write-up:
[User Evaluation](https://github.com/CcYyYcC/DECO3500_Team3/wiki/User-Evaluation).

Participants recognised the relationship between Token and Tower, but five things came out
of it and each changed something. A valid flip did not reliably register, so a wrong gesture
and an unresponsive device were indistinguishable; reliability went to the top of the
hardware backlog, ahead of any new feature (E1). The stack did not explain its own unit, so
the unit has to be legible on the device rather than explained verbally (E2). One progress
line was doing three jobs, so waiting, timing and complete are now three distinct states
(E3). A shared display changed what people were willing to record — one participant would
show study and conceal gaming — so per-user separation and a private/shared distinction went
into the backlog before any claim about social benefit, and we stopped writing the social
layer up as a benefit (E4).

The change we consider most significant was not to the hardware. Participants understood the
flip perfectly well and still said they would not come back to repeat it every hour (E5).
That moved the one-hour unit from a settled parameter to the central open question of the
project: understanding an action is not the same as wanting to repeat it.

<!-- IMG-06 — testing session. -->
![IMG-06 — Round 1 testing](TODO-UPLOAD)
*Caption: TODO*

---

## Limitations

The transfer between Token and Tower is not integrated, so the full loop has never run end to
end in front of a user. Multi-user operation has not been demonstrated at all, and three
activity tokens is not three users. Testing covered three people, one token and two
compressed sessions, which can show what happens when a session ends but not what an hourly
prompt feels like during real work. Everything we know about the social layer comes from
participants responding to a scenario we described to them.

## Next steps before Week 12

Integrate the Token-to-Tower transfer and verify the communication path end to end; make
flip detection reliable with an immediate acknowledgement; replace the single progress line
with the three display states; add the Tower legend so the one-block-one-hour unit reads
without explanation. Round 2 of evaluation targets the social layer specifically: two to
three pairs who already share a space, in that space rather than at a facilitator's desk,
observing whether people look at the Tower, point at it or ignore it before any prompt to
discuss it. Haptic feedback, battery power and the remaining two tokens are the stretch
items.

## Who did what

| Member | Contribution |
| --- | --- |
| Yucheng Chen | Ethical considerations analysis (Ethical Disclaimer framework); wiki structure and documentation; repository organisation |
| Yiyang Qin | `TODO` |
| Bo Wang | `TODO` |
| Zhaoguo Huang | `TODO` |
| Yuming Zhong | `TODO` |