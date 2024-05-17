## Project Goals
* Automate the pedal swing in the 'Dancing with the moonlit knight' solo at 2:47
* Automate the background guitar track in 'The Battle of Epping Forest' at 4:12
* Automate the patch switching while performing a song.
* Twelve strings guitar emulation

# Use Cases
## The Battle of Epping Forest
### The initial guitar fade
* A midi track containing a fade out starts playing, triggered by the Pedal
* The track play the fade out which lasts 4 measures of 7/4
* Just before the end the fifth measure's end it switch to the next patch

### The additional muted track at 4:16
* A midi/sample track containing the background mute track starts playing triggered by the TriplePlay.
* The track contains four 7/4 measures of silence and then contains events needed to play the samples.

class diagram
https://excalidraw.com/#room=5ab0fcb6ab64c1e598a0,vxeksEGe51i3nOPNwY-Uuw

## Milestones
* Record a track
* Receive a midi note and play a sound
* An engine that plays a midi track
* The 'timebase' of the engine is kept in sync by the input midi flow
* The PlaybackEngine should be able to play audio samples


## Playback Engine
* Implements a callback function that is called by Juce a fixed amount of time per second (depending on the resoltion required)
* Has a property named bpm (Beats per minute) that determines how fast (or slow) the playback is.
* The events in a track must be defined in a way that is not bpm dependent.

## Resources
[High Resolution Timers in Juce](https://docs.juce.com/master/classTime.html#af33d7295da41f2d645d8a5e93f1cfe45)

### Midi files exported from Cubase
Midi files exported from Cubase are type 1, with 480 ticks per quarter-note. 