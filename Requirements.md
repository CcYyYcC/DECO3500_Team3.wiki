# Experience Requirements

Derived from [User Research](User-Research). Revisited after each evaluation round.

| ID | Requirement | Source | Status |
|---|---|---|---|
| R1 | The system must prompt an active comparison between the current activity and competing real-life tasks, rather than restricting play. | F1 | **Met** in the build |
| R2 | The system must make one person's time allocation visible to others in the shared space. | Social concept, F3 | **Supported, not demonstrated** — the Tower now runs two columns so records are separable, but two people sharing a space have not used it together |
| R3 | Starting and stopping a time block must take a single physical gesture, with no screen or app. | F2, F3 | **Partially met** — the gesture works; local feedback is still weak enough that users flip repeatedly when the Tower is out of sight |
| R4 | The system must not rank, score or penalise users. | [Ethics 4.3](Ethical-Considerations) | **Met** — no leaderboard, no score |
| R5 | The shared display must communicate at a glance, without demanding attention. | Hallnäs & Redström (2001); F4 | **Not met** — symbols and user identity were still unclear in testing |
| R6 | A recorded session must be able to run longer than one hour without the user returning to the Token. | [Evaluation E5](User-Evaluation) | **Not met** — open design question |
| R7 | A person must be able to tell which records are theirs, and choose what to submit. | [Evaluation E4](User-Evaluation) | **Partially met** — two columns make records attributable; choosing what to share is not yet possible |
| R8 | The system must let a person place an intended allocation beside what actually accumulated. | Physical Landscape concept; 2.7 *Awareness* | **Met** — hook-and-loop planning strips down the side of the Tower |
| R9 | A session shorter than one unit must still leave a record. | F2; [Evaluation](User-Evaluation) | **Not met** — only whole hours can be recorded |

**How this table has moved.** R1 and R4 came out of the research and have held since. R2, R3
and R5 were written as satisfied and then demoted by evaluation — R3 works as a gesture but
not yet as a reliable mechanism, and R5 assumed a legibility the Tower does not have. R6 and
R7 did not exist before Round 1.

R2 and R7 were both answered in hardware by the two-column Tower, but only partly: separable
is not the same as legible, and attributable is not the same as consented. **R8 and R9 are
new.** R8 records a capability the build gained — the planning strips bring back the
planned-versus-actual comparison that the Physical Landscape concept had and the reduced
system had lost. R9 records a gap we had not written down: participants described partial,
interrupted sessions more often than clean hours, and the system currently cannot represent
one at all.

## Social / mobile framing

We use the **location framework** to position the concept:

- **Awareness** — the Tower gives passive, ambient awareness of another person's time
  allocation without direct communication.
- **Co-location** — the system is designed for people who share a physical space; its social
  effect depends on co-presence.
- **Asynchronous interaction** — users do not interact in real time; they encounter each
  other's traces on the shared display.
- **Coordination** — the current design supports observing rather than coordinating. People
  can see what has accumulated, but nothing in the system helps them act on it together:
  there is no way to plan around another person's record, flag a shared deadline, or respond
  to what the Tower shows except by talking to each other. We are treating that conversation
  as the intended outcome rather than a gap, but it is a claim we have not tested.

The planning strips sit slightly outside this frame. They are the one part of the Tower that
holds an *intention* rather than a record, and because they are physically adjacent to
another person's column they are also the one part that could be read as a commitment made
in public. We have not tested how that feels.

The mobile dimension is contextual rather than geographic. Recording happens wherever the
activity does — a desk, a sofa, and for the Exercise token potentially outside the room —
while reading the record happens in shared space. The two do not have to coincide in place or
time. The Token does not detect what a person is doing; the person expresses it by choosing a
Token, which is a deliberate limit rather than a simplification we intend to remove.

## Out of scope

- Not an intervention or blocking tool
- No account system, login or cloud sync
- No clinical claim (see [Ethical Considerations](Ethical-Considerations))
- No automatic activity detection — the category is always something the person states