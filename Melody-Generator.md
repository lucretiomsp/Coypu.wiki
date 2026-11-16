# CoyMelodist: how `randomNotesFrom:` picks notes

`randomNotesFrom:` used to roll a die for each note. Now it hands the job to `CoyMelodist`, a single class in the `Coypu` package (tag `Generative`). It picks notes the way a musician would: chord tones on strong beats, steps rather than leaps, a step back after a leap, a steady register, and a loop that closes. Code that calls `randomNotesFrom:` in Coypu doesn't change.

## Using it

```smalltalk
"16 notes, one per step"
16 randomNotesFrom: (Scale minor: 60).

"one note per trig"
16 claveSon randomNotesFrom: (Scale minor: -12); to: #superfm.

"repeatable"
(CoyMelodist on: (Scale minor: 60)) random: (Random seed: 42); pick: 16.