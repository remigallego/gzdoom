# MIDI-DOOM

A mode of DOOM that plays itself in time with a drum track: a MIDI drum performance is turned into a level and a fixed timeline of in-game events, played back over the matching audio.

## Input

**Drum Track**:
The MIDI file of a drum performance that drives everything else.
_Avoid_: song, MIDI, beat

**Backing Audio**:
The WAV recording of the same performance as the **Drum Track**, heard during playback.
_Avoid_: music, soundtrack, WAV

**Tempo**:
The single constant BPM used to place **Hits** in time; the one given by the user wins over any tempo stored in the **Drum Track**.
_Avoid_: speed, BPM map

**Audio Offset**:
A manual nudge, in milliseconds, that shifts the **Backing Audio** against the **Drum Track**, whose time zero otherwise matches the first sample of the audio.
_Avoid_: latency, delay, calibration

**Hit**:
One drum strike in the **Drum Track**: a **Drum Voice**, a velocity, and a moment in time.
_Avoid_: note, event, trigger

**Drum Voice**:
Which drum a **Hit** strikes, named by the General MIDI drum map (kick, snare, crash...), with raw note numbers as an escape hatch.
_Avoid_: instrument, pad, note number

## Mapping

**Mapping**:
A rule saying which **Hits** cause which **Action**.
_Avoid_: binding, trigger rule

**Mapping File**:
The human-edited text file holding all **Mappings** for a **Run**.
_Avoid_: config, settings, menu

**Mapping Editor**:
The page where the user edits the **Mapping File** and launches a **Run**; it is never the source of truth, only a view of the file.
_Avoid_: menu, config UI, settings screen

**Action**:
A named, user-defined combination of **Primitives** with their parameters, declared in the **Mapping File** and caused by a **Hit** or **Cue**.
_Avoid_: effect, event, reaction

**Primitive**:
One of the fixed building blocks the game itself knows how to perform (fire, kill, spawn, light, tint...), each taking parameters; **Actions** are made from them.
_Avoid_: command, opcode, built-in action

## Playback

**Run**:
One playback of a **Choreography** over its **Backing Audio**, from the first tic to the moment the game quits after the audio ends.
_Avoid_: session, game, play-through

**Choreography**:
The complete timeline of **Actions** computed ahead of playback from the **Drum Track** and **Mapping File**; playback only executes it, never improvises.
_Avoid_: script, demo, sequence

**Stage**:
The level generated for a **Run**, built so the player travels through it along the **Rail**.
_Avoid_: map, level, arena

**Stage Segment**:
One piece of the **Stage**, spanning a fixed number of bars and laid down along the **Rail**'s path; in v1 every segment is straight.
_Avoid_: room, section, chunk

**Victim**:
An enemy placed automatically so that a kill **Primitive** has someone to kill at its scheduled moment.
_Avoid_: target, monster, enemy

**Visible Cause**:
The optional shot that accompanies a kill **Primitive** so the **Victim**'s death looks caused; without one, the **Victim** simply drops on its **Hit**.
_Avoid_: killing shot, trigger shot

**Lead Time**:
How many beats a **Victim** is on screen before it dies.
_Avoid_: pre-roll, warning time

**Rail**:
The constant forward movement, measured per beat, that carries the player through the **Stage** for the whole **Run**, independent of **Hits**; movement **Primitives** play on top of it, never replace it.
_Avoid_: auto-run, path, track

**Sync Test**:
A built-in **Drum Track** and **Mapping File** that flash and click on every beat, used to check the **Audio Offset** and the sync by eye and ear.
_Avoid_: calibration, metronome mode

**Forced Outcome**:
The rule that every **Action** happens exactly at its scheduled moment, regardless of what the game's own simulation would have done.
_Avoid_: cheat, override
