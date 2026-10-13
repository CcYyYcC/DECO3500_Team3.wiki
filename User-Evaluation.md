# User Evaluation

## Round 1

**Method:** scenario-based usability testing + short post-test interviews.

**Participants:** 3 (P01, P02, P03) — students who study in shared or semi-shared spaces,
recruited from the team's own networks. A convenience sample: small, and not a share-house
group, which is why nothing here can speak to the social layer (see Round 2).

**Setup:** the working physical prototype — the blue **Work/Study** Token and the Time
Tower. One hour was compressed to **eight seconds** so a participant could complete two
"hours" inside a short session. The other two activity tokens were not built at the time of
testing, so only study time could be recorded.

**Tasks / scenarios:**

1. Start a study session using the Token, with no instruction on how to operate it.
2. Complete the session; then begin a second one.
3. Read the Tower: say what it is showing, and how much time it represents.
4. Post-test interview: what each display state meant, whether they would use it in a shared
   space, and what they would and would not want visible to others.

Observation sheets recorded per-participant outcomes; the interviews were transcribed and
revised afterwards. Both are in the repository under
[`/research/user-testing/`](https://github.com/CcYyYcC/DECO3500_Team3/tree/main/research/user-testing).

### Findings

| # | Finding | Evidence | Action taken |
|---|---|---|---|
| E1 | A valid flip did not reliably register, so participants could not tell a wrong gesture from an unresponsive device. | P02's first 180° flip produced no progress display; P03 had a failed attempt; P01 described the Token as unresponsive. | Reliable flip detection and an immediate acknowledgement moved to the top of the hardware backlog — ahead of any new feature. |
| E2 | The stack did not explain its own unit. Participants understood that blocks accumulate, but not what one block was worth. | 2 of 3 answered the one-hour / two-hour check correctly on the observation sheet; P03 only understood "one block = one hour" after the facilitator explained it, and could not initially explain the stacking. | Tower legend added as a required exhibition artefact (poster IMG-09), and the unit must be legible on the device itself rather than explained verbally. |
| E3 | Start, timing and completion were not distinguishable at a glance. | P03 read the initial icon as a waiting/hourglass state and found the single-line progress display hard to interpret, suggesting a filling area or rotation instead; P02 wanted explicit duration; P01 wanted clearer physical response. | Display states separated into three visually distinct patterns; the single-line progress bar is being replaced. |
| E4 | A shared display changes what people are willing to record. | P01 said they might record study but conceal gaming, or pretend to study, if a roommate could see the Tower. P02 anticipated comparison pressure and asked for separate columns per user. P03 raised privacy concerns and said comparison would only matter among people in a similar situation. | Per-user separation and a private/shared distinction added to the design backlog **before** any claim about social benefit. Recorded in [Ethical Considerations §4](Ethical-Considerations). |
| E5 | The hourly gesture competes with the activity it records. | P03 said returning to flip the Token every hour would be impractical; P02 questioned how the system would represent tasks of different lengths. | Opened the central open question of the project: a start/end interaction that can hold a session longer than one hour. Not yet resolved — see [Design Iterations](Design-Iterations). |

<!-- The marks are in the right-hand column. A finding with no resulting change is a
     finding you noticed; a finding that changed the design is a design process. -->

### What we changed as a result

E1 reordered the hardware work. Consistent flip detection and immediate acknowledgement now
come before anything new gets built, because an interaction that only works sometimes
undermines everything downstream of it.

E2 moved the unit onto the device. The Tower has to communicate that one block is one hour
without somebody standing beside it explaining, so a legend became a required exhibition
artefact rather than a nice-to-have.

E3 split the display into three states: waiting, timing, complete. Previously one progress
line was doing all three jobs and participants could not tell them apart.

E4 stopped us writing the social layer up as a benefit. Until records are visibly
attributable and a user can choose what to share, the honest framing is a design intention,
not a demonstrated effect.

E5 turned the hourly unit from a settled parameter into an open design question. This is the
finding we consider most consequential, because participants understood the gesture
perfectly well and still did not want to repeat it every hour. Understanding an action is
not the same as wanting to repeat it.

### Limits of this round

Three participants, one activity token, two compressed sessions, no longitudinal use. The
eight-second unit can show what happens when a session *ends*, but it cannot tell us what a
real hourly prompt feels like during actual work. The questions about sharing concerned an
imagined shared Tower — the prototype did not demonstrate multi-user operation. No
standardised usability score was collected, deliberately: it would not answer whether the
social concept works.

## Round 2 (planned, before Week 12)

**Focus:** the social layer specifically — does the shared Tower produce felt accountability
or felt surveillance? Round 1 could not answer this because each participant was tested
alone, with a single token, and the shared scenario was described to them rather than
experienced.

**Method:** pairs rather than individuals — 2–3 pairs who already share a study or living
space, each session around 45–60 minutes in a real shared space rather than at a desk in
front of the facilitator. Participants do their own short, non-sensitive task, take a break,
and return; the Tower sits in the common area where both can reach and see it.

Two further points follow from Round 1:

Three activity tokens is not three users. If only one working token exists, the pair can
contribute records in turn, but the session has to be reported as not having tested
concurrent multi-user recording.

We also need to observe before prompting. Whether people look at the Tower, point at it,
explain it to each other, or ignore it entirely is itself the finding. A task that instructs
them to discuss the display manufactures the behaviour we are trying to observe, so any such
prompt belongs in a clearly marked later stage.

**Questions to answer:**
1. Does seeing housemates' time allocation change behaviour, and how does it feel?
2. Is the deposit gesture rewarding enough without any goal or score?
3. How does a resident who is "doing worse" experience the display?
4. Which activities do people choose *not* to submit, and what reason do they give?
5. What does the shared record make people do next — nothing, a comment, a question, or an
   adjustment?

**What we will record:** who acted first and how the other responded; whether both read the
same record the same way; moments of avoidance or non-participation; and anything the
facilitator prompted, logged separately from what happened unprompted.