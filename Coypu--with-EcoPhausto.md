If you want to install any additional audio client you can use [**Phausto**](https://github.com/lucretiomsp/phausto). Add Phausto to your Pharo image by copying and executing this script in your Pharo Playground. To evaluate Pharo code, just press **CMD+D** on MacOSX or **CTRL+D** on Windows and Linux

```Smalltalk
Metacello new
 baseline: 'CoypuIDE';
 repository: 'github://pharo-graphics/CoypuIDE/';
 onConflict: [ :ex | ex useIncoming ];
 onUpgrade: [ :ex | ex useIncoming ];
 load
```
Now you can clear your Playground and perform a 16-bar sequence. To clear the Playground, simply use backspace to remove any existing code. Once it’s cleared, you can start your performance. Evaluate these lines of code one by one

If Pharo’s syntax fits on a postcard, Coypu’s fits on a business card.
```Smalltalk
"Start EcoPhausto, you should hear all its sound playing together".
EcoPhausto start.

"create a new instance of EcoPhausto"
ep := EcoPhausto new.

"play the Performance"
ep playFor: 64 bars. 
"it is empty now but we will add isequencers to it in the following lines"
"Sequencers can be created by sending the asSeq message to an array of 1 and 0"
 #(1 0 0 1 0 0 0 0) asSeq to: #kick.
"or by sending the asRhythm message to a valid rhythm preceeded by an hash (that's a Pharo symbol btw)"
#rumba asRhythm to: #conga.
"or sending the hexBeat message to a string containing only hexadecimal characters"
'0202' hexBeat to: #snare.
"you can creater randomTrigs - and then cascade a string to change the level of the sound"
16 randomTrigs to: #ch; level: '0.8 0.4 0.3'.
"or you can create Seqeuncers by sending the asDirtNotes message to a string"
'-/8 , 38 , 56*2 , -/4 , 41 , 66' asDirtNotes to: #acid; envMod: '0.8 0.2 0.3'.
"or sending asDirtIndex if you want to play a different sample in the folder (if more than one available)"
"sending the notes: message to a Sequence with a string of MIDI notes as an argument changes the notes of the Sequencer, which by default are all 60 (C3)."
'1 , -/16 . 7 , -/9 , 12 , -/12, 18' asDirtIndex notes: '38 45 78 62  81' to: #speakspell.
"Euclidean rhythms can be created by sending the euclidean message to an array, where the first element is the number of steps and the second is the number of pulses."
"sending the index: message to a Sequence with a string of integers as an argument changes the samples indexex(if playing a TpSampler), which by default are all 1s" 
#(5 16) euclidean index: ' 1 3 5 2'; to:  #bongo.
"Trigs inside a Sequencer can be offset forward"
#(5 16) euclidean offset: 1; to: #cowbell.
"or backwards"
"we can arpeggiate the notes of a Sequencer"
#cumbiaClave asRhythm arpeggiate: '12-sus4 0-min'; to: #psg; level: '0.4'.


"change the bpm"
ep bpm: 96.
"stop the performance"
ep stop.

```