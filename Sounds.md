Turning a knob shows a faint mark where the value stood before you touched it (on the knob's ring, a card's gauge, the
mixer's fader), until you let go for a moment. PRESETS over a sound you changed still refuses the first turn (it shakes);
the second turn lets the changes go, but HOME held + REC brings them back once.

The synth pages are Sound (the SEL button; the FM-1's screen says SYNTH), EDIT, ENV 1 / ENV 2 and LFO.

- **ALGORITHM** on a synth page picks the engine. Each engine keeps its own values per track, so turning back brings the sound
  back.
- **PRESETS** steps through the factory sounds and your own. When a sound has changed since its preset, the name shows a `*`.
- **To keep a sound**: on a synth page press SAVE, then SAVE again in the dialog (HOME keeps the preset as it was). This overwrites the user preset in hand. A new
  user preset is made from the SAVE page.

<img src="images/fm1_preset_dirty.png" width="320" alt="A changed sound: the name with a *" title="A changed sound: the name with a *"> <img src="images/fm1_save_ask.png" width="320" alt="SAVE on a synth page: overwrite the preset?" title="SAVE on a synth page: overwrite the preset?">

| Engine | Sound |
| --- | --- |
| Retro | two oscillators, a sub and noise into a filter |
| Phase | phase distortion: two lines, each with its own DCO, DCW and DCA envelope |
| Trio | three chip-style oscillators and a filter |
| Lofi | a pulse with motion (sweep, vibrato, arpeggio) and noise |
| Organ | nine drawbars, rotary, percussion and click; it plays as a gate (no envelope pages) |
| Digital | two FM operators |
| Formant | a sung vowel (three formants, a glide from one vowel to another), with a moving vocal tract on its page; on every device, the FM-1 too |
| FM6 | six FM operators and 32 algorithms. OP picks the operator; RATIO, LEVL, ATK and REL are that operator's. A track plays at most three voices |
| Drum | eight lanes of synthesised pieces (and three samples) |
| EPNO | an electric piano: two-operator tines, bark and tremolo (built in on the FM-1 and in the web app) |
| Acid | a mono bass line with accent and slide (the same) |
| Ensemble | divide-down strings with a three-tap chorus (the same) |
| Vector | four wavetables at the corners of a square, mixed by X and Y (the same) |
| Sampler | a WAV file across the keys or in slices, and recording (on a computer and the Cardputer Zero, not the FM-1) |
| Granular | the Sampler's files as a cloud of grains (the same devices) |
| SoundFont | a preset of an `.sf2` file (the same devices) |

There are 85 factory presets: 12 each for Retro, Trio, Lofi and Digital, 11 for Phase, 8 each for Formant and FM6, 4 for Organ, and 6 drum kits. There
are 24 user preset slots. EPNO, Acid, Ensemble and Vector bring presets of their own. They are plugins that come inside the FM-1's
firmware and the web app; elsewhere they are installed like any plugin. Macro, a bigger one, is in the web app; on an FM-1 install it.

<img src="images/fm1_synth.png" width="320" alt="Retro" title="Retro"> <img src="images/fm1_phase_sel.png" width="320" alt="Phase" title="Phase"> <img src="images/fm1_trio_sel.png" width="320" alt="Trio" title="Trio"> <img src="images/fm1_lofi_sel.png" width="320" alt="Lofi" title="Lofi">
<img src="images/fm1_organ_sel.png" width="320" alt="Organ" title="Organ"> <img src="images/fm1_fm2_sel.png" width="320" alt="Digital" title="Digital"> <img src="images/fm1_formant_sel.png" width="320" alt="Formant" title="Formant"> <img src="images/fm1_drum_edit.png" width="320" alt="Drum" title="Drum">
<img src="images/fm1_env_1.png" width="320" alt="ENV 1" title="ENV 1"> <img src="images/fm1_lfo.png" width="320" alt="LFO" title="LFO">

**ARP** opens the arpeggiator: Mode, Rate, Oct, Gate and, SELECT past Gate, **Hold**: on, the keys you let go keep the arp
going; keys played after all were let go start a new set; turning Hold or the arp off, or stopping, lets them go. ARP again opens **SCL**, the scale: ROOT, SCL (the scale), QNT and TRN (semitones, moving
the keys and MIDI in). SCL again opens **CHORD**: CHRD Off, or a chord on each key (the scale's triad or seventh, or a fixed shape), and VOIC how it is stacked. A voice that is not Poly plays the root alone.

**LFO** again opens **LFO 2** (Rate, Wave, Sync, Fade, and where it goes) and again **MOD**, four slots of a source, a destination and an amount. **EDIT** again opens **VOICE**: Poly, Mono, Legato or Unison, and Glide. QNT says how the scale plays:

| QNT | The keys and MIDI in | The steps |
| --- | --- | --- |
| Off | as they are | as written |
| Snap | the nearest note of the scale | as written |
| White | the white keys walk the scale from C4, the root; the black keys are silent | as written |
| Seq | as Snap | snapped to the scale as they play |
| Seq+T | as Snap | moved by TRN, then snapped |

With QNT on, the FM-1's keys show the scale: its notes dim, the root brighter.

<img src="images/fm1_arp.png" width="320" alt="ARP" title="ARP"> <img src="images/fm1_scl.png" width="320" alt="SCL, the scale" title="SCL, the scale">

---
← [Scenes and the song](Scenes-and-the-song) · [Effects](Effects) →
