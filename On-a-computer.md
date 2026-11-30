`Fune.app` (macOS) and `kreisel` (Linux) have eight tracks. Every value can be dragged with the mouse or turned with the
wheel. The keyboard works as well.

| Action | Mouse | Keyboard |
| --- | --- | --- |
| A value | drag it, or the wheel (Shift: finely); a double click: its default | + / - |
| Focus, accept, back | click | arrows, Return, Escape |
| Page menu | the page name in the header | Tab |
| Track | click a track; a double click: its Sound | Page Up / Page Down |
| Tools | TOOLS in the header | T |
| Copy, paste, clear | right click | Cmd+C, Cmd+V, Delete |
| Undo / redo | | Cmd+Z (a step back each time), Cmd+Shift+Z (forward) |
| Save | | Cmd+S |
| Play / stop | the header's play | Space |
| A scene, a mute, a solo | the squares under SONG; a SONG column launches its scene | ` held + q w e r t y u i / a s d f g h j k (scenes 1–16), z x c v (mutes), b n m , (solos) |
| A step held (STEP, DRUM) | drag a card while Return is held | Return held on the step: up / down a card, + / - its lock, Escape the lock off, , . earlier / later, ; ' the ratchet, arrows along and let go: a copy |

A `.fune` file can be opened by dropping it on the window.

### Sampler

The Sampler plays one WAV file across the keys. Its files are in the samples folder: `~/Library/Application Support/Kreisel/samples`
on macOS, `~/.local/share/kreisel/samples` on Linux and the Zero.

| Action | Does |
| --- | --- |
| REC on its page | records from the input; again: stops, keeps it as `rec-DATE-TIME.wav` and plays it |
| TOOLS, or a click on the file's name | the files: the one under the cursor plays at once, OK keeps it, Back puts the old one back |
| OK on a folder in the files | into it (`..` goes back up) |
| REC in the files, twice | the file in hand moves to the samples folder's `.trash` |
| PRESETS | the next or the previous file in its folder |
| A WAV dropped on the window | copied into the folder and played |

Its values: Start, End, Loop (Off, Fwd, Ping) and Loop st on the first row; Start fine, End fine, Mode and Slices on the second;
Root (the key that plays the file at its own pitch, or the first slice), Tune, Dir and Key; Cutoff, Res, Type and Env; Level
and Vel. A song and a user preset keep the file's name, not the sound.

Mode: *Keys* plays the file across the keys. *Slice* cuts Start .. End into Slices equal parts, *Auto* at its strongest hits
(at most Slices); the keys from Root up play one slice each, once, at its own pitch, and start again after the last.

### Granular

The Granular plays the same files as the Sampler (the same page, REC, files and PRESETS), as a cloud of short grains.
Position, Size, Density and Spray on the first row; Speed (0: it holds still; 100%: it moves through the file at its own pace;
negative: backwards), Jitter, Root and Tune on the second. On the second page: Start and End (the part it plays from), Key,
Reverse (the chance a grain plays backwards), Cutoff, Res, Type, Env, Level and Vel.

### SoundFont

The SoundFont plays a preset of an `.sf2` file in the samples folder. TOOLS (or a click on the file's name) lists the `.sf2`
files; Preset, or PRESETS, picks one of the file's presets (shown as bank:program, its name above the keys). Tune, Cutoff,
Res, Type, Env, Level and Vel. The file's envelopes and modulators are not read: the track's ENV 1 and LFO shape the sound.

### Formant

The Formant sings a vowel. Vowel (A to U), Shift, Res and Breath on the first row; Tone, Vibrato, Vib rate and Level on the
second; Vowel 2, Move, Vel and Fade on the second page (Move above 0: each note glides from Vowel to Vowel 2). Fade sets the
voice's own envelope: 0 comes on and lets go quickly, up it comes up slowly and rings out; the Formant has no ENV 1 page (the
ENV key opens ENV 2). Its LFO page has the Formant's own targets: Rate, Wave, Phase and Fade on the first row, then a depth
(either way) for Vowel, Shift, Res and Breath, then Tone, Pitch and Level; all seven work at once, SELECT moves between the
rows. Its page shows the vocal tract from the side, moving with the sound; on the FM-1 the picture
sits in a black screen over the row in hand (SELECT moves between the two rows) and its EDIT page draws the glide.

---
← [Ableton Link](Ableton-Link) · [Web app](Web-app) →
