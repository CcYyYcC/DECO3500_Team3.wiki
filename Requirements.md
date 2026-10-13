# Experience Requirements

Derived from [User Research](User-Research). Revisited after each evaluation round.

| ID | Requirement | Source | Status |
|---|---|---|---|
| R1 | The system must prompt an active comparison between the current activity and competing real-life tasks, rather than restricting play. | F1 | Met in prototype |
| R2 | The system must make one person's time allocation visible to others in the shared space. | Social concept, F3 | Partially met — the Tower displays accumulated time, but not who contributed it |
| R3 | Starting and stopping a time block must take a single physical gesture, with no screen or app. | F2, F3 | Met in design, not reliably in the build — see [Evaluation E1](User-Evaluation) |
| R4 | The system must not rank, score or penalise users. | [Ethics 4.3](Ethical-Considerations) | Met — no leaderboard |
| R5 | The shared display must communicate at a glance, without demanding attention. | Hallnäs & Redström (2001); F4 | Not met — [Evaluation E2](User-Evaluation) found the unit was not legible without explanation |
| R6 | A recorded session must be able to run longer than one hour without the user returning to the Token. | [Evaluation E5](User-Evaluation) | Not met — open design question |
| R7 | A person must be able to tell which records are theirs, and choose what to submit. | [Evaluation E4](User-Evaluation) | Not met — added after Round 1 |

R1 and R4 came out of the research and have held since. R2, R3 and R5 were written as
satisfied and then demoted by evaluation, which is the point of revisiting them: R3 works as
a gesture but not as a mechanism, and R5 turned out to assume a legibility the Tower does not
yet have. R6 and R7 did not exist before Round 1. Both come from things participants told us
that we had not anticipated.

## Social / mobile framing

We use the **location framework** to position the concept:

- **Awareness** — the Tower gives passive, ambient awareness of housemates' time allocation
  without direct communication.
- **Co-location** — the system is designed for people who share a physical space; its social
  effect depends on co-presence.
- **Asynchronous interaction** — residents do not interact in real time; they encounter each
  other's traces on the shared display.
- **Coordination** — the current design supports observing rather than coordinating.
  Residents can see what has accumulated, but nothing in the system helps them act on it
  together: there is no way to plan around another person's record, flag a shared deadline,
  or respond to what the Tower shows except by talking to each other. We are treating that
  conversation as the intended outcome rather than a gap, but it is a claim we have not
  tested.

The mobile dimension is contextual rather than geographic. Recording happens wherever the
activity does — a desk, a sofa — while reading the record happens in shared space. The two do
not have to coincide in place or time. The Token does not detect what a person is doing; the
person expresses it by choosing a Token, which is a deliberate limit rather than a
simplification we intend to remove.

## Out of scope

- Not an intervention or blocking tool
- No account system, login or cloud sync
- No clinical claim (see [Ethical Considerations](Ethical-Considerations))
- No automatic activity detection — the category is always something the person states