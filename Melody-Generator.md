<html><head></head><body><h1>CoyMelodist: how <code>randomNotesFrom:</code> picks notes</h1>
<p><code>randomNotesFrom:</code> used to roll a die for each note. Now it hands the job to <code>CoyMelodist</code>, a single class in the <code>Coypu</code> package (tag <code>Generative</code>). It picks notes the way a musician would: chord tones on strong beats, steps rather than leaps, a step back after a leap, a steady register, and a loop that closes. Code that calls <code>randomNotesFrom:</code> in Coypu doesn't change.</p>
<h2>Using it</h2>
<pre><code class="language-smalltalk">"16 notes, one per step"
16 randomNotesFrom: (Scale minor: 60).

"one note per trig"
16 claveSon randomNotesFrom: (Scale minor: -12); to: #superfm.

"repeatable"
(CoyMelodist on: (Scale minor: 60)) random: (Random seed: 42); pick: 16.
</code></pre>
<h2>Where it plugs into Coypu</h2>
<pre><code class="language-smalltalk">Integer &gt;&gt; randomNotesFrom: anArray
	&lt;onTheFlyEssentials&gt;
	^ (CoyMelodist on: anArray) pick: self

Sequencer &gt;&gt; randomNotesFrom: anArray
	&lt;onTheFlyEssentials&gt;
	^ self notes: ((CoyMelodist on: anArray) pickForGates: self gates)
</code></pre>
<p>The Integer version plays a note on every step. The Sequencer version picks a note only for each trig, and each note knows which step of the bar its trig falls on, so a trig on a downbeat is treated as a downbeat.</p>
<h2>The class</h2>
<pre><code class="language-smalltalk">Object &lt;&lt; #CoyMelodist
	slots: { #notes . #chordTones . #random };
	tag: 'Generative';
	package: 'Coypu'
</code></pre>

Slot | Content
-- | --
notes | the pool, sorted, duplicates removed
chordTones | root, third and fifth as pitch classes
random | the dice: Random new unless injected with random:


<p>So a downbeat almost always gets a chord tone (99.7%), weak steps leave room for other notes, and from the second note on the motion rules take over.</p>
<h2>Changing the style</h2>
<p>Every rule is a small method with its numbers written inside it. To change the behaviour, write a subclass that overrides one rule (the Template Method pattern). For example, a bass flavour:</p>
<pre><code class="language-smalltalk">CoyMelodist &lt;&lt; #CoyBassMelodist
	tag: 'Generative';
	package: 'Coypu'

CoyBassMelodist &gt;&gt; motionWeightFrom: aNote to: anotherNote
	"Bass players like repeats, fourths, fifths and octaves."
	(#( 0 5 7 12 ) includes: (anotherNote - aNote) abs) ifTrue: [ ^ 1 ].
	^ super motionWeightFrom: aNote to: anotherNote
</code></pre>
<h2>Why one class</h2>
<p>The first version followed the architecture doc literally and grew to about 40 classes: tunings, a scale library, chord builders, progressions, rhythm sources, one class per rule, voices and a composer. Most of that either duplicated Coypu (a Sequencer already plays the role of a lane, and Coypu has <code>Scale</code> and its rhythm methods) or served features <code>randomNotesFrom:</code> never uses. In Smalltalk the method is the natural place to put a variation: each rule is a method, and variants are subclasses. A new class should only be split out when a second real use needs it.</p>
<h2>What it deliberately doesn't do (yet)</h2>
<ul>
<li>It uses one chord, the tonic triad, for the whole melody. Following a progression would mean computing <code>chordTones</code> per bar, for example in a <code>randomNotesFrom:over:</code> that takes scale degrees.</li>
<li>It doesn't listen to other sequencers (the "against the other lanes" rule from the doc). That would be one more rule method, taking the other sequencer's notes.</li>
<li>The tonic is always the lowest note of the pool, so pass the scale starting from its root.</li>
<li>Microtonal pools work by interpolating the consonance table. There is no proper just-intonation support.</li>
</ul>
<h2>Tests</h2>
<p><code>CoyMelodistTest</code> (tag <code>Tests</code>) covers:</p>
<ul>
<li>picking only from the pool, and one note per gate</li>
<li>chord tones taken from the lowest note</li>
<li>the consonance table and its interpolation</li>
<li>beat strengths, and strong beats favouring chord tones</li>
<li>steps over leaps and repeats, leap recovery and loop closure</li>
<li>the same seed giving the same melody</li>
<li>the empty-pool error</li>
<li>both <code>randomNotesFrom:</code> hooks</li>
</ul>
<p>The statistical tests use margins wide enough that they should not fail by chance. The code was written without a Pharo image to run it in, so run the tests first.</p></body></html>