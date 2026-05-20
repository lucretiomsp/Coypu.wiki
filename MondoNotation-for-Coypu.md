Coypu Performance can also be played in a cyclical fashion a là [UZU](https://uzu.lurk.org/t/uzu-language-directory/) language.
Sequencer can be created with a simplified variant of MondoNotation.
"While asDirtNotes is linear (1 step = 16th note); asMondoNotes is cyclic (whole string = 1 bar)" 

```Smalltalk
EcoPhausto start.
p := EcoPhausto new.
p  playCyclicFor: 96 bars.

'<c6 ~ d3 a2>*64' asMondoNotes to: #acid.

'60*4 ~ 72*2' asMondoNotes to: #kick; index: '3 '.

'<80 70 76 77>*8' asMondoNotes to: #clap; index: '3 7 8'.

"but traditional Coypu method can be used also in the cyclic playback, sequencer length will be trimmed to 16 steps"
16 upbeats to: #ride.
p solo: #acid.
#downbeats asRhythm to: #kick.
#(3 16) euclidean to: #rim.
16 randomTrigs to: #blip; index: '1 2 3 '; notes: '40 51'.
p mute: #blip.

p stop.
