If you want to install any additional audio client you can use [**Phausto**](https://github.com/lucretiomsp/phausto). Add Phausto to your Pharo image by copying and executing this script in your Pharo Playground

```Smalltalk
Metacello new
 baseline: 'CoypuIDE';
 repository: 'github://pharo-graphics/CoypuIDE/';
 onConflict: [ :ex | ex useIncoming ];
 onUpgrade: [ :ex | ex useIncoming ];
 load
```
Now you can clear your Playground and play a 16 bars performance

```Smalltalk
EcoPhausto start.
ep := EcoPhausto new.

#(1 0 0 0) asSeq to: #kick
#rumba asRhythm to: #conga.
'000F' hexBeat to: #ch.
16 randomTrigs to: #snare.
'42, -, 59, -, 67 , -, ' asDirtNotes to: #acid.


p playFor: 16 bars
```