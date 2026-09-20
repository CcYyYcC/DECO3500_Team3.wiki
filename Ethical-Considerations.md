# Ethical Considerations

> **Author:** Yucheng Chen · **Team 3** · DECO3500 Social & Mobile Computing, Semester 2 2026
> **Status:** Living document — updated after each round of user evaluation.

---

## 1. What we are assessing

**Time Tokens & Time Tower** is a tangible time-awareness system for shared living spaces.
Each resident has a set of physical cubes representing activity categories (Work/Study,
Entertainment, Rest). Flipping a cube starts a timed block. Docking the cube into a shared
"Time Tower" deposits that block, which the Tower visualises as coloured particles
accumulating over the day. The system is designed for a **share-house / co-living context**,
where the Tower is visible to all residents.

The design intent is to make the relative priority of real-life commitments *visible* at the
moment gaming (or any activity) competes for attention — and to use **peer awareness** as a
gentle accountability mechanism.

Because the system deliberately combines **self-tracking**, **moral categorisation of time**
and **visibility to co-habitants**, it carries ethical weight disproportionate to its small
physical footprint. This page documents the risks we identified, how they changed the design,
and what we explicitly do not claim.

### Framework used

<!-- TODO(Yucheng): replace this block with the actual structure of Loke & Matthews (2020)
     once the course reading is confirmed, and map each risk below onto its categories. -->

We structure this analysis using the **Ethical Disclaimer** canvas from
[ethicsfordesigners.com](https://www.ethicsfordesigners.com) (Gispen), which asks designers to
state their **assumptions**, the **values embedded** in the artefact, the **potential negative
consequences**, and the **limits of what the design guarantees**. We additionally cross-check
our analysis against **Loke & Matthews (2020)** *(see References)*.

We chose the Ethical Disclaimer because our concept is a persuasive, behaviour-shaping device:
the most important ethical work is not compliance but **declaring openly what the artefact
assumes about a "good day" and who it might harm**.

---

## 2. Assumptions embedded in the design

| # | Assumption | Why it is contestable |
|---|---|---|
| A1 | Gaming is not inherently the problem; misplaced *priority* is. | This reframing came from our interviews, but it still assumes a hierarchy in which study/work outranks play. |
| A2 | Making time visible leads to better decisions. | Quantified-self research shows awareness can also produce guilt, avoidance or gaming-the-metric. |
| A3 | Housemates want to be accountable to each other. | Share-house relationships are often pragmatic, not intimate. Accountability may be experienced as intrusion. |
| A4 | Participation is voluntary. | In a shared space, opting out is itself a visible act. Consent is socially conditioned. |
| A5 | Three categories describe a day adequately. | Unpaid care work, commuting, caring for others and ambiguous activities have no home in the taxonomy. |

---

## 3. Stakeholders

**Direct:** the resident using the cubes; co-residents who can see the Tower.

**Indirect:** partners/guests present in the shared space; the landlord or head-tenant who may
introduce the device; a resident who declines to participate; future tenants who inherit the
device and possibly its data.

The **indirect** group matters most here. A resident who never touches a cube is still
enrolled in the system, because their absence from the Tower is legible to everyone else.

---

## 4. Risk analysis and design response

### 4.1 Lateral surveillance in the home

Unlike workplace monitoring, this is **peer-to-peer surveillance among people who share a
kitchen**. It is harder to escape than institutional monitoring — you can leave a job more
easily than a lease. Visibility is also asymmetric in practice: existing power differences in
a share house (head-tenant vs sub-tenant, who pays more rent, gender, age, visa status) shape
who feels able to opt out or to comment on someone else's Tower.

**Design response**
- The shared layer displays **aggregate colour proportion only** — never activity names,
  timestamps, or session-level detail.
- A **private mode**: any block can be logged without being deposited to the Tower.
- Visibility is **symmetric by design** — there is no "admin" view and no way to see another
  resident's data that they cannot also see of yours.

### 4.2 Categorisation is a moral judgement

Dividing a day into Work/Study, Entertainment and Rest already encodes the position that
entertainment is the thing requiring restraint. Consequences:

- **Rest is stigmatised.** Rest is already culturally undervalued; the Tower risks making
  "5 hours of rest" a publicly legible failure.
- **Edge cases are erased.** Esports players, game developers and streamers work by playing.
- **Unpaid labour is invisible.** Cooking, cleaning and caring for others have no category —
  and the silences in a taxonomy are where its values live.
- **Health and neurodivergence.** Chronic illness, depression and ADHD produce legitimately
  different rhythms, which a side-by-side visualisation implicitly measures against a norm.

**Design response**
- Rest is rendered in a **positive, warm colour**, weighted equally in the visualisation —
  it is never shown as loss or deficit.
- Categories are **user-relabelled**, not fixed; the physical cube faces are blank-labelled so
  a user defines what each face means.
- We document the taxonomy's limits openly rather than claiming completeness.

### 4.3 The line between accountability and shame

This is the risk we take most seriously, because **peer pressure is our intended mechanism,
not a side effect**. Visibility is itself a disciplinary force. Shame works in the short term
— which is exactly why designers keep escalating it.

**Design response**
- **No leaderboard, no ranking, no streaks, no scores.** Towers are placed *side by side*,
  never ordered.
- No notifications to other residents; the Tower is **glanceable, not alerting**. It informs
  when looked at, it does not summon.
- No historical comparison between residents. Each Tower resets daily.

### 4.4 "Absence implies guilt" and metric gaming

A cube can be flipped while the user is elsewhere, and conversely any unlogged time is liable
to be read as time the user is hiding. In a shared display, that inference is made **by other
people**, not just by the self.

**Design response**
- Unlogged time renders as **empty space, not a category** — the Tower shows what was
  recorded, never what is presumed.
- We do not claim the data is accurate. It is a **self-reported artefact**, and the README and
  onboarding say so.

### 4.5 The "time as currency" metaphor

Our concept draws on *In Time* (2011), where the commodification of time is a **dystopian
premise and the object of critique**, not an aspiration. Uncritically importing a "time bank"
metaphor risks:

- amplifying scarcity anxiety;
- turning rest into something that must first be *earned*, i.e. encouraging self-exploitation;
- inviting an accounting-style guilt about one's own day.

**Design response**
- We keep the *tangibility* and *deposit* gesture but drop the vocabulary of balance, debt,
  spending and saving from the interface.
- Deposited time is shown as **accumulation, not expenditure** — the Tower fills, it never
  drains.
- We treat the speculative framing as a discussion prompt at the tradeshow rather than a
  product claim.

### 4.6 Who decides what a good day looks like

The daily goal shown on the Tower is a value statement. If we ship a default, we are defining
a good life for our users.

This connects directly to our own research base: Frommel & Mandryk (2022) show how externally
imposed structures such as daily quests can undermine the experience they are meant to
support. **Our device risks becoming a real-life daily quest** — which would reproduce exactly
the dynamic our concept set out to question.

**Design response**
- **No default goal.** A goal exists only if the user sets one, and can be removed.
- The goal is **private** by default; it is not part of the shared layer.
- Framing throughout is descriptive ("here is your day") rather than normative
  ("here is your day *vs* target").

### 4.7 Vulnerable users

For people with problematic gaming patterns, depression, or perfectionist self-standards, a
physical, publicly visible record of "wasted" time may intensify self-blame rather than
support change. Self-tracking has documented counterproductive effects for these groups.

**Design response**
- The device is positioned as **awareness, not intervention**. It never blocks, locks,
  penalises, or reports.
- No negative language, no red/alarm colour semantics anywhere in the visualisation.
- Recruitment for evaluation explicitly screens out participants currently seeking help for
  problematic gaming, and our materials signpost support services rather than implying the
  device is a remedy.

### 4.8 Physical and data risks

The cubes are portable objects in a shared space and can be moved, borrowed or inspected by
others, including guests. The Tower is a persistent physical record in a room the user does
not solely control.

**Design response**
- **Local storage only.** No cloud sync, no account, no export to third parties.
- Data is **ephemeral** — the Tower resets at end of day; no long-term history is retained.
- A physical reset/wipe is available, and handover on moving out is documented.

---

## 5. Research ethics (our process, not just our product)

Our interview protocol asks about gaming habits, procrastination and escapism — more personal
territory than it first appears.

- **Informed consent** obtained before each interview; purpose, recording, storage and
  withdrawal rights stated up front.
- **Anonymisation** — participants referred to as P1…Pn; no identifying detail in the repo.
- Recordings stored locally and access-limited to the team; deleted after the course.
- **Peer-pressure risk:** several participants are fellow students. We made declining
  explicitly low-cost and avoided recruiting people in a dependent relationship with the team.
- Evaluation sessions: participants may stop at any point, and are not asked to justify their
  own time use.

---

## 6. Ethical disclaimer — what we do *not* claim

- This device **does not reduce gaming time**, and is not designed or validated to.
- It is **not a clinical or therapeutic tool** and is not suitable as an intervention for
  problematic gaming or any behavioural addiction.
- It **cannot prevent social pressure between housemates**. It can only avoid manufacturing
  additional pressure through ranking or alerting.
- Its data is **self-reported and unverified**, and should not be treated as an accurate record
  of anyone's day.
- Its category system reflects our design assumptions and **does not represent a neutral or
  complete account** of how time is spent.

---

## 7. Open questions carried into the next iteration

1. Does the shared Tower produce felt accountability, or felt surveillance? Our next
   evaluation round should ask about this directly rather than inferring it from usage.
2. Should non-participation be visually indistinguishable from an empty day?
3. Is the deposit gesture rewarding enough to survive without any goal or score at all?
4. How does the device behave when one housemate is clearly "doing worse" than the others —
   and can we test that scenario safely?

---

## References

<!-- TODO(Yucheng): confirm the full Loke & Matthews (2020) citation from the course reading list. -->

- Gispen, J. *Ethics for Designers* — Ethical Disclaimer canvas.
  https://www.ethicsfordesigners.com
- Loke, L. & Matthews, B. (2020). *[full citation to be confirmed from course readings]*.
- Frommel, J. & Mandryk, R. L. (2022). Daily Quests or Daily Pests? The Benefits and Pitfalls
  of Engagement Rewards in Games. *Proc. ACM Hum.-Comput. Interact.* 6, CHI PLAY, Article 226.
  https://doi.org/10.1145/3549489
- Baumeister, R. F. & Leary, M. R. (1995). The Need to Belong: Desire for Interpersonal
  Attachments as a Fundamental Human Motivation. *Psychological Bulletin*, 117(3), 497–529.

---

*Related pages: [Design Process Overview](Design-Process-Overview) ·
[Team Meetings](Team-Meetings)*