# Week 9 Stand-up

**Date:** TODO · **Attending:** TODO

## Where the project stands

Time Tokens & Time Tower — a tangible, shared time-awareness system for share-houses.
Concept confirmed after two design sprint rounds; prototype built and first round of user
testing complete.

## 1. User research findings

Fourteen interviews across the team. Full write-up: [User Research](User-Research).

- Gaming is not the problem; misplaced priority is. This reframed the design opportunity
  away from reducing play time.
- Sessions overrun at a decision point that repeats inside the session, not at the start.
  Nobody sits down intending to lose a night; they agree to one more match, several times.
- Other people regulate starting and stopping more reliably than self-control does. Seven of
  fourteen interviews described session boundaries being set by whoever else was online,
  and participants who had tried self-imposed limits described them lasting days.

## 2. Experience requirements

R1–R5 defined, see [Requirements](Requirements). Two more (R6, R7) were added after
evaluation: a session must be able to run longer than an hour, and a person must be able to
tell which records are theirs.

## 3. Early prototype

The Work/Study Token and the Time Tower, both built. The Token is a 60 mm printed cube
holding an ESP32-S3-Zero, an accelerometer for orientation, and an eight-by-eight LED
matrix. The Tower is roughly 400 mm, with an eight-by-thirty-two LED panel in printed rails
and a separate controller. Four enclosure iterations, each driven by a problem found in the
one before. Build record and photographs:
[`/prototype/README.md`](https://github.com/CcYyYcC/DECO3500_Team3/blob/main/prototype/README.md).

## 4. Evaluation findings

Three participants, two study sessions each, one hour compressed to eight seconds, Work/Study
Token only. Full write-up: [User Evaluation](User-Evaluation).

- A valid flip did not always register, so a wrong gesture and an unresponsive device looked
  the same to participants.
- The stack did not explain its own unit. Two of three could state the elapsed total; one
  only understood that a block meant an hour after being told.
- A shared display changes what people will record. One participant said they would show
  study and conceal gaming if a housemate could see the Tower.
- The hourly gesture competes with the activity it records. Participants understood the flip
  and still said returning every hour would be impractical.

What changed: reliability moved ahead of new features; the Tower needs a legend on the device
rather than a person explaining it; and we stopped describing the social layer as a benefit
until records are attributable and submission is a choice.

## 5. Functional prototype progress

Working and tested: orientation sensing, LED display, the timing cycle, Tower structure and
display panel.

Not yet integrated: the Token-to-Tower transfer. The ESP32 hardware is in place and the space
is reserved, but the communication path has not been verified end to end, so the two devices
have been developed separately.

Not working: haptic feedback. The vibration module does not respond to the GPIO signal.

Not built: Entertainment and Rest tokens exist as designed lid variants. The Token runs on
external USB power, so it is not yet portable.

## Issues / changes to flag

- The full loop has never run in front of a user. Until the transfer is integrated, the
  demonstration shows a completed Token animation and a Tower, not one feeding the other.
- Demonstrating a multi-user system with one working token. Three activity tokens is not
  three users, and the social claim is the part of the concept we have the least evidence
  for.
- The one-hour unit is now an open design question rather than a parameter, and it affects
  the poster, the demonstration and the next round of testing.
- Whether the Tower should separate records per person before the tradeshow, or whether that
  stays a stated limitation.

## Next steps

| Member | Done | Next |
|---|---|---|
| Yucheng Chen | Ethical considerations analysis (Ethical Disclaimer framework); set up wiki structure and documentation; repository reorganisation | Design Process Overview and Ethical Considerations ready for PDF export; poster copy |
| TODO | | |
| TODO | | |
| TODO | | |