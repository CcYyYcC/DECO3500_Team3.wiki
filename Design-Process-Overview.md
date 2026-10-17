# Design Process Overview

> **Team 3** · DECO3500 Social & Mobile Computing, Semester 2 2026
> ~1,000 words + images. References excluded.

| | |
| --- | --- |
| **Poster** | `TODO — link` |
| **Promotional material** | `TODO — link` |
| **Prototype** | [`/prototype/`](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/prototype) |
| **Deploy & usage** | [repository README](https://github.com/CcYyYcC/DECO3500_Team3#prototype-deploy--usage) — physical hardware, no account, login or server. Deployment means assembling the devices and flashing the two controllers. |

---

# Summary

**The opportunity.**
Our interviews did not support the assumption we started with. People did not describe the
amount they played as the problem. What they described was a game taking priority over
something that mattered more, at a moment when they could not see the comparison clearly.
Participants who had cut back had not done it through willpower or blocking tools; they
stopped when other things in their life became more present. Existing responses restrict
play, which is a response to the wrong variable.

**What we made.**
*Time Tokens & Time Tower* — a tangible time-awareness system for share-houses. Residents
flip a physical cube to start a timed block (Work/Study, Entertainment, Rest) and submit
completed blocks to a shared Time Tower, which accumulates as a vertical stack of coloured
blocks, one block to an hour. The Tower stands in the common area, so each resident's time
allocation is ambiently visible to the others.

**How it addresses the opportunity.**
The Token asks for a choice at the moment of choosing, in one gesture, with nothing to
configure. The Tower puts the result of those choices in the room rather than inside an app
nobody opens. We use peer awareness rather than restriction because our own research found
that other people already regulate when play starts and stops more reliably than
self-control does.

<!-- IMG-01 — hero shot of the finished prototype in a shared kitchen -->
![IMG-01](TODO-UPLOAD)
<sub>*The Tokens and the Tower in the space they are meant for.*</sub>

---

# Process

<!-- IMG-02 — the process diagram, design opportunity → next steps -->
![IMG-02](TODO-UPLOAD)
<sub>*The route from design opportunity to the current prototype, and what is still open.*</sub>

## 1 · User research

Fourteen semi-structured interviews, run individually by all five of us with students and
recent graduates who play regularly or had recently cut back. Two sessions were recorded;
all were transcribed and translated.
→ [User Research](https://github.com/CcYyYcC/DECO3500_Team3/wiki/User-Research)

> "Relying only on your own willpower can be quite difficult, and sometimes you may need
> some kind of external factor or outside support."
> <sub>— Zhaoguo Huang 02</sub>

<!-- IMG-03 — affinity mapping / research board -->
![IMG-03](TODO-UPLOAD)
<sub>*Caption: name the decision this led to, not what the photo shows.*</sub>

## 2 · Key findings

**Gaming itself was rarely described as the problem.** This was the consequential one. It
moved our opportunity away from reducing play time and towards making competing priorities
visible. Three further patterns shaped the design:

- Sessions overrun at a decision point that repeats *inside* the session, not at the start.
- Other people set session boundaries more reliably than self-control does.
- The pull towards gaming is strongest exactly when something important is pending.

## 3 · Experience requirements

| | Requirement | Because |
| --- | --- | --- |
| **R1** | Prompt a comparison, do not restrict play | People recognise priorities rather than obey limits |
| **R2** | One person's allocation is visible to others in the space | Other people are the effective regulator |
| **R3** | Start and stop in a single physical gesture, no screen | The decision repeats, and every extra step is a reason to stop using it |

→ Full set with sources and status: [Requirements](https://github.com/CcYyYcC/DECO3500_Team3/wiki/Requirements)

## 4 · Design concept

We ran a Design Sprint structure twice (Map → Lightning Demos → Crazy 8s → Solution Sketch →
Storyboard → Prototype → Scorecard).

**Sprint 1 — abandoned.** A gamified deadline visualisation: the user is a surfer,
approaching deadlines are sharks closing in, progress pushes them back. It was the most
popular idea in the room and we spent real time on it. It failed because nothing in it
answered how progress on a real task would get into the system without the user reporting it
by hand, and because a pursuing threat adds pressure at the exact moment our research said
people reach for games.

**What survived.** Make the competing claim on your time visible, and leave the decision to
the person.

**Time Bank — the step in between.** Time as a resource you budget and spend. Right idea,
wrong form: it still asked people to maintain their time in an interface.

**Sprint 2 — current direction.** The design-concepts exercise on Miro (8 September) is what
moved the idea off the screen. Working through Slow Technology, Tangible Interaction and
Speculative Design produced *Tangible Task Blocks*, the direct ancestor of the Token; Slow
Technology is where our commitment to gradual, ambient feedback over immediate correction
came from. Two references shaped the form: *In Time* (2011) for the gesture and the tangible
container, with its economic framing deliberately rejected, and *Daily Stack* (2010, CIID),
which showed that a stack is legible on its own. Daily Stack kept the record on one desk;
moving it into shared space is where we depart from it.

<!-- IMG-04 — sprint outputs / Crazy 8s / solution sketch -->
![IMG-04](TODO-UPLOAD)
<sub>*Caption: TODO*</sub>

## 5 · Prototype

**Early builds** tested whether the idea held physically at all: an enclosure around the purchased components, then four rounds of revision, each triggered by a constraint found in the one before — shell reduced to 60 mm, cable clearance added, LED kit replaced, front retention redesigned.

→ [`/prototype/README.md`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/prototype/README.md)

<p>
<img src="https://github.com/user-attachments/assets/5a3d7c60-432d-44de-93e3-812a90b2badf" alt="Initial Token enclosure and component layout" width="700">
</p>

<p>
<img src="https://github.com/user-attachments/assets/44ac25b7-3ea6-41aa-a27a-6e2ebf0253fc" alt="Revised 60 mm Token enclosure" width="700">
</p>

<p><em>Token enclosure development: the initial component layout and the revised 60 mm design.</em></p>

<p>
<img src="https://github.com/user-attachments/assets/1813c9f6-82c4-4000-92e9-6f136fa7b2cf" alt="Token LED and controller layout" width="700">
</p>

<p>
<img src="https://github.com/user-attachments/assets/cfccb93b-9162-44b0-8b63-7975ca3d0296" alt="Token internal supports and LED retention" width="700">
</p>

<p><em>Token CAD revisions showing the updated LED and controller layout, internal supports and LED retention.</em></p>

**What currently works** — and was tested with users: orientation sensing, the Token's 8×8 LED display, the timing cycle, and the Tower's structure, rails and display panel. These are the parts a person actually touches.

<p>
<img src="https://github.com/user-attachments/assets/e1ef2cab-b7f7-4596-b788-e874aeb43806" alt="Time Tower enclosure and internal layout" width="700">
</p>

<p><em>Time Tower CAD model showing the enclosure sections, display-panel insertion and internal layout. LED patterns are illustrative.</em></p>

**Simulated or incomplete:**

- One hour is compressed to eight seconds for testing.
- Token-to-Tower transfer is designed but not integrated; the two devices were developed and
  tested separately.
- Haptic feedback is specified and does not function.
- The Token runs on external USB power, so it is not yet portable.
- Only the Work/Study token has been built. Accounts and login were skipped deliberately.

<!-- IMG-05 — current functional prototype, Token + Tower -->
![IMG-05](TODO-UPLOAD)
<sub>*Caption: TODO*</sub>

## 6 · User evaluation

Scenario-based testing, three participants, two study sessions each, using the Work/Study
Token and the Tower.
→ [User Evaluation](https://github.com/CcYyYcC/DECO3500_Team3/wiki/User-Evaluation)

Participants recognised the relationship between Token and Tower. Five things came out of it.

<!-- IMG-06 — testing session -->
![IMG-06](TODO-UPLOAD)
<sub>*Caption: TODO*</sub>

## 7 · Design iteration

| | What users did | What we changed |
| --- | --- | --- |
| **E1** | A valid flip did not reliably register — a wrong gesture and a dead device looked the same | Reliability went to the top of the hardware backlog, ahead of any new feature |
| **E2** | The stack did not explain its own unit | The unit has to be legible on the device, not explained verbally |
| **E3** | One progress line was doing three jobs | Waiting, timing and complete became three distinct states |
| **E4** | A shared display changed what people would record — one would show study and conceal gaming | Per-user separation and a private/shared distinction added before any claim about social benefit; we stopped writing the social layer up as a benefit |
| **E5** | Understood the flip, still would not repeat it every hour | The one-hour unit moved from settled parameter to the project's central open question |

**E5 is the significant one, and it is not a hardware change.** Understanding an action is
not the same as wanting to repeat it.

## 8 · Limitations

The transfer between Token and Tower is not integrated, so the full loop has never run end to
end in front of a user. Multi-user operation has not been demonstrated at all, and three
activity tokens is not three users. Testing covered three people, one token and two
compressed sessions — enough to show what happens when a session ends, not what an hourly
prompt feels like during real work. Everything we know about the social layer comes from
participants responding to a scenario we described to them.

## 9 · Next steps before Week 12

**Build.** Integrate the Token-to-Tower transfer and verify the path end to end; make flip
detection reliable with an immediate acknowledgement; replace the progress line with the
three display states; add the Tower legend.

**Evaluate.** Round 2 targets the social layer: two to three pairs who already share a
space, tested in that space rather than at a facilitator's desk, observing whether people
look at the Tower, point at it or ignore it before any prompt to discuss it.

**Stretch.** Haptic feedback, battery power, the remaining two tokens.

---

# Who did what

| Member | Contribution |
| --- | --- |
| **Yucheng Chen** | Ethical considerations analysis (Ethical Disclaimer framework); wiki structure and documentation; repository organisation |
| **Yiyang Qin** | `TODO` |
| **Bo Wang** | `TODO` |
| **Zhaoguo Huang** | `TODO` |
| **Yuming Zhong** | `TODO` |