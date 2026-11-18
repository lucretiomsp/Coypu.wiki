# Generative melodies in Coypu (`Coypu-Generative`)

Coypu can write melodies that sound *composed* rather than random: chord tones on strong beats,
steps rather than leaps, leap recovery, a bass that lands on chord roots, voices that listen to each
other, loops that close smoothly. It works in any scale of SuperCollider's library, including
quarter-tone maqamat and Harry Partch's just intonation.

There are two ways in:

| You want…                                                  | Use                 |
|------------------------------------------------------------|---------------------|
| a nice line from a set of notes you already have           | `GenPitchPool`      |
| a whole small piece: harmony + bass + mid + lead           | `GenComposer`       |

> **Status.** The engine (package `Coypu`, tags `Generative` and `Tests`) is complete and tested.
> Still open: wiring it into the classic live-coding selectors (`randomNotesFrom:` / `melodyFrom:`)
> and a one-liner that turns a generated piece into sequencers on the Performance.
> Sections marked *(planned)* describe that part.

---

## 1. First usage

### 1.1 Set the global scale of the Performance

The Performance keeps one scale for the whole session, on the class side, so you can set it
before the performance even starts. A Coypu scale is just an Array of MIDI note numbers:

```smalltalk
Performance scale: (Scale minor: 62).        "D minor from D4"
Performance scale.                           "→ #(62 64 65 67 69 70 72)"

"same thing through the instance"
p := Performance uniqueInstance.
p scale: (Scale dorian: 57).
```

Until you set one, it is `Scale chromatic: 60`.

Tip: a scale from `Scale` spans a single octave. For a melody with more room, join two:

```smalltalk
Performance scale: (Scale minor: 50) , (Scale minor: 62).
```

### 1.2 A melody from the global scale: `GenPitchPool`

`GenPitchPool` turns any collection of notes into a melody. It takes the **lowest note as the
tonic**, finds the pool notes that sound most like a third and a fifth above it (the tonic chord)
and then applies the melody rules.

```smalltalk
pool := GenPitchPool withAll: Performance scale.

"16 notes, one per step"
pool generate: 16 random: Random new.

"one note per gate of a rhythm: the notes know where they fall in the bar"
seq := 16 claveSon.
seq notes: (pool notesForGates: seq gates random: Random new).
seq > #bass.
p playFor: 256.
```

Same seed, same melody:

```smalltalk
pool generate: 32 random: (Random seed: 42).
```

*(planned)* `16 melodyFrom: Performance scale`, `aSequencer melodyFrom: aScale` and
`16 quavers fillWithRandomNotesFromScale` will use `GenPitchPool` directly.
`randomNotesFrom:` may stay truly random; that decision is still open.

### 1.3 A whole piece: `GenComposer`

```smalltalk
piece := GenComposer new compose.             "random scale, random root, 4 bars of 16 steps"
piece printString.                            "e.g. 'D Dorian, degrees 1 - 4 - 5 - 1'"

piece := GenComposer new
	seed: 42;                                 "reproducible"
	scale: #minor root: 2;                    "D minor (root is a pitch class, 0 = C)"
	bars: 8;
	worldRhythmAmount: 0.7;                   "0 = random rhythms, 1 = clave, tresillo, bembe…"
	length: 13 for: #lead;                    "odd lane lengths drift against the harmony"
	compose.
```

`GenComposer` uses the scale names of `GenScaleLibrary` (the 108 SuperCollider scales) plus a root
pitch class. It does not read `Performance scale` on its own; to match the global scale above
(`Scale minor: 62`) say `scale: #minor root: 2`.

What you get back:

```smalltalk
piece bass midiNotes.      "one MIDI number per onset"
piece lead gates.          "1/0 per step, ready for a Sequencer"
piece mid stepArray.       "one MIDI number or nil per step"
piece lead durations.      "length of every note in steps"
piece progression.         "the chords, one per bar"
piece bass printString.    "'bass: D2 D2 A2 …'"
```

#### Playing it

Until the integration helper exists, build the sequencers by hand:

```smalltalk
piece lanes do: [ :lane |
	(lane gates asSeq notes: lane midiNotes; yourself) > lane role ].
p playFor: 512.
```

*(planned)* `piece playOn: Performance uniqueInstance` and `GenLane >> asSequencer`, including
durations, which are not mapped to Coypu yet.

> Quarter-tone and Partch scales give **fractional** MIDI numbers (for example `63.5`). SuperDirt
> plays them through `n`; plain MIDI out cannot, so round them (`collect: [:n | n rounded]`).

### 1.4 Turning the knobs

```smalltalk
GenComposer new
	sharpness: 4;              "higher = safer, lower = wilder (default 2)"
	gate: 0.5;                 "staccato: half of every note sounds"
	stepsPerBar: 12;           "compound meter: levels 12 6 3 1"
	rhythm: (GenRhythmLibrary default at: #fourOnTheFloor) for: #bass;
	compose.
```

Tweak a single rule of a voice:

```smalltalk
lead := GenVoice lead.
(lead scorer factorOfClass: GenMelodicMotionFactor) repeatWeight: 0.1.   "almost never repeat"
GenComposer new voices: { GenVoice bass. GenVoice mid. lead }; compose.
```

Scales and rhythms available:

```smalltalk
GenScaleLibrary default keys.       "#minorPentatonic … #major #dorian … #rast #partch_o1 …"
GenRhythmLibrary default names.     "#tresillo #habanera #sonClave #bembe #fourOnTheFloor …"
```

---

## 2. Implementation

### 2.1 The pipeline

`GenComposer >> compose` follows the order a musician would:

1. **Scale and root** → `GenScaleContext` (random or fixed).
2. **Harmony** → `GenProgressionGenerator`: one chord per bar, starting on the tonic.
3. **Rhythm** for every lane → a `GenRhythmSource`. Rhythm comes before pitch.
4. **Pitches, lane by lane, from the bass up** → `GenMelodyGenerator`; each voice is scored
   against the lanes already generated.
5. **Durations** → `GenDurationPolicy`.

The result is a `GenPiece` (context, meter, progression, lanes). All random choices come from
**one** generator, so `seed:` makes the whole piece reproducible.

### 2.2 The melody brain

For every onset of a lane, `GenMelodyGenerator`:

1. builds a `GenNoteContext` (a Parameter Object): step, beat strength, the chord(s) heard there,
   what the lower lanes play there, the notes chosen so far, whether it is the last note;
2. scores **every candidate pitch** of the voice's register with the voice's rules;
3. sharpens the scores (raises them to the power `sharpness`) and draws one pitch
   (`GenWeightedChooser`; weight 0 never wins).

A rule is a `GenWeightFactor` (Strategy): `weightOf: aPitch in: aContext` answers 1 for neutral,
more for better, 0 to forbid. A voice's rule set is a `GenCompositeFactor` (Composite) that
**multiplies** its factors, so a pitch has to satisfy all of them.

| Factor                         | Rule                                                                                   |
|--------------------------------|----------------------------------------------------------------------------------------|
| `GenChordConsonanceFactor`     | consonance with the chord tones, chord tones get a bonus; counts more on strong beats |
| `GenVoiceInteractionFactor`    | consonance with the lower lanes; optional "don't double" (lead vs mid)                 |
| `GenMelodicMotionFactor`       | steps > leaps, repeats penalised, after a leap step back the other way                 |
| `GenBassMotionFactor`          | bass likes repeats, octaves, fifths, fourths                                           |
| `GenRootLandingFactor`         | bass lands on the chord root at bar starts (85%)                                       |
| `GenDirectionalFormFactor`     | ascending/descending forms (melodic minor, sikah…) used only in their direction        |
| `GenRegisterFactor`            | bell curve around the voice's center                                                   |
| `GenLoopClosureFactor`         | last note leads smoothly back to the first                                             |

The presets `GenVoice bass`, `GenVoice mid` and `GenVoice lead` are Factory Methods that combine
these rules with a register (bass around E2, mid around B3, lead around C#5).

Random decisions that must be the same for every candidate (for example "does the bass land on the
root in this bar?") are taken once per note with `GenNoteContext >> flip:probability:`.

### 2.3 Consonance in any tuning

`GenConsonance` is a curve with a peak on every pure interval (1/1, 3/2, 5/4, 6/5, 5/3, … 16/15).
An interval scores by how close it is to the nearest peak (a bell 20 cents wide). So:

- 12-TET thirds score slightly under pure thirds,
- quarter-tone neutral thirds fall in between,
- Partch's ratios sit right on the peaks.

Intervals fold into the octave, and the direction matters: a fifth up (0.95) is more stable than a
fourth up (0.55). Results are cached per cent.

### 2.4 Scales, tunings, pitches

- `GenTuning`: how the octave is divided (`et12`, `et24`, `partch` from 43 ratios).
- `GenScale`: degrees as steps of a tuning, plus an optional descending form.
  `GenScaleLibrary` holds the 108 SuperCollider scales.
- `GenScaleContext`: a scale on a root. It knows the chord on every degree, the tonic, and
  `pitchesFrom:to:`. In just intonation the tonic is the most consonant degree, which is not always
  degree 1 (Partch utonalities).
- `GenPitch`: a MIDI number (possibly fractional) plus its absolute **scale step**, so "step vs leap"
  is measured in scale steps (a minor third in a pentatonic scale is a step).

### 2.5 Harmony

- `GenChordBuilder forScale:` (Factory Method). Seven-note scales stack thirds
  (`GenTertianChordBuilder`); other scales take the notes most like a third and a fifth
  (`GenClosestIntervalChordBuilder`).
- Every `GenChord` has a **strength** (how third-like its third is × how fifth-like its fifth is), so
  diminished or whole-tone triads come up less often.
- `GenProgressionGenerator` weights root movements (up a fourth or a fifth first, then bVII, bVI, vi,
  bIII…) × chord strength, interpolating for microtonal roots. A 4-bar phrase repeats, and half of
  the time the last bar becomes a turnaround.

### 2.6 Rhythm, meter, durations

- `GenRhythm`: a loop of steps (`'x..x..x.'`); `fittedTo:` tiles or cuts it to a lane length.
- Sources (Strategy): `GenWorldRhythmSource` (library), `GenRandomRhythmSource` (density),
  `GenFixedRhythmSource`, `GenBlendedRhythmSource` (the world/random slider).
- `GenMeter`: beat strength per step from metric levels (16 → 16 8 4 2 1; 12 → 12 6 3 1).
- `GenDurationPolicy`: notes are held until the next onset, up to the voice's `maxHold`, sometimes
  longer on strong beats; `gate` sets how much sounds.

**Lanes of different lengths:** a step of a 13-step lead is heard over many bars of a 64-step
harmony. The generator collects every chord and lower-lane note the step will meet over their
common cycle (LCM) and keeps the geometric mean of the fits, so one bad clash pulls the score down.

### 2.7 `GenPitchPool`

`GenPitchPool` is the bridge to plain Coypu note arrays. It ranks the pool notes as steps, builds
the tonic chord from the lowest note, and runs a `GenMelodyGenerator` with a single-chord
progression and a melodic voice (chord consonance, melodic motion, register, loop closure) spread
over the pool. It plays only pool notes, in their own octaves.

### 2.8 Tests

All tests are in tag `Coypu-Tests` (`Gen*Test`). `GenScriptedRandom` replaces `Random` with scripted
values, so stochastic code is tested deterministically. Run them with:

```smalltalk
(TestCase allSubclasses select: [ :c | c name beginsWith: 'Gen' ])
	do: [ :c | c suite run ].
```

### 2.9 Design patterns at a glance

Facade/Builder (`GenComposer`), Strategy (factors, chord builders, rhythm sources), Composite
(`GenCompositeFactor`), Parameter Object (`GenNoteContext`), Template Method
(`GenMelodyGenerator >> laneFor:`), Factory Method (`GenVoice` presets, `GenChordBuilder forScale:`),
Registry/Singleton (`GenScaleLibrary`, `GenRhythmLibrary`), Value Objects (`GenPitch`, `GenChord`,
`GenScale`, `GenRhythm`, …), Memoization (`GenConsonance` cache).
