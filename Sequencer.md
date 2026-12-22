A synth track holds 64 notes over its four patterns. When 8 or fewer are left, ROLL and STEP show a note and the count in
the picture's corner; a note that does not fit is refused with a shaking balloon (a note and 0).

<img src="images/fm1_roll.png" width="320" alt="ROLL" title="ROLL"> <img src="images/fm1_step.png" width="320" alt="STEP" title="STEP"> <img src="images/fm1_drum.png" width="320" alt="DRUM" title="DRUM"> <img src="images/fm1_tracker.png" width="320" alt="The tracker view" title="The tracker view">

SEQ opens ROLL. Each further press moves on: ROLL, then STEP, then MOTION, then the tracker view, then ROLL again. On a drum track the
turn is DRUM, then MOTION, then the tracker view.

- **ROLL** is a piano roll. SELECT moves through the steps and the notes of a chord. K1–K4 set the note's time, pitch, length and
  velocity. Time moves the note in twelfths of a step, a twelfth a detent (a fast turn crosses several); the card shows the step and the twelfths off it
  (*5*, *5+3*, *5-2*), and past +6 or -5 the note goes on into the next or the previous step, so one knob takes it anywhere. The
  chord's other notes and the length stay; HOME held + REC takes the turn back. A note's length stops at the next note.
- **STEP** shows the steps of the track.
- **DRUM** (on a drum track) has eight lanes. The black keys pick a lane, the white keys set its steps.
- **Patterns**: ALGORITHM picks pattern A, B, C or D of the track. While the music plays the change waits for the next bar (the balloon shows a ring counting down the beats left, 4 3 2 1, and *A→B*; ALGORITHM again goes on from the one that waits, turning back to the one playing lets the wish go); stopped, it changes at once. Playing the chain, it leaves the chain; a track resting in a scene sounds again.
- **Condition** (the Prob card): the fourth card on STEP and DRUM, for the step in hand. A step can play 100, 75, 50 or 25 % of
  the time (drawn faint), or on some passes of its pattern: *1:2* and *2:2* every other pass, *1:4* .. *4:4* one pass in four,
  *1st* only the first pass, *!1st* every pass but the first. Passes count from when the pattern starts playing or is switched
  to. A step with a condition has a short line over it.
- **Holding a step** (STEP and DRUM): hold a step's white key and the knobs work on that step alone; let go and they are back.
  - K1–K4 *lock* the value on the card under them for this step only: the step plays it, the track keeps its own. The cards
    show the last SOUND or EDIT row you looked at (or the mixer's Level and Pan, after you turned them there). A locked value
    is white, the others faint, with a mark where the track's own value stands. A step with locks has a dot in its corner.
  - HOME + K1–K4 takes that lock off.
  - SELECT moves the step earlier or later, in twelfths of a step (5 early to 6 late): its line moves left or right.
  - ALGORITHM strikes it 1, 2, 3 or 4 times within the step (a ratchet): 2 to 4 lines.
  - Another step's key copies the step there: its notes, locks, timing, strength and condition.
  - Let go without turning anything: the step switches on or off, as a press always did. Once you turned something it stays
    as it is.
  - On a drum track K1 is the hit's strength (Soft, Mid, Hard; drawn darker or brighter), K2–K4 lock the lane's values.
    With the setting Velocity on Keys, a hard hit while recording goes in as Hard.
  - A song holds 128 locks and 32 drum hits off their time or struck again. When 8 or fewer are left, a lock and the count
    show in the picture's corner (red at 0); a full pool refuses a new one and keeps every one it has.
- **MOTION** lists the track's motion events and locks of the pattern in hand. An event (AU) sets a value at its step and holds it until the next event of that value. A lock (LK) lasts its step only. The pattern starts again from the sound's own value. SELECT picks a row. The cards are STEP, PARM, VAL and PLAY: K1 moves the step, K2 the value's name, K3 the number, K4 turns Play off or on for the track. A lock row takes K3 and OK only. OK deletes the row, or adds an event on the last row. ALGORITHM clears the pattern's motion events and leaves the locks. Arm REC and turn a knob while the pattern plays: the move is written at the step playing, and the sound's own value comes back when recording or playback stops. A song holds 64 events. A save that no longer fits the FM-1 slot is refused.
- **The tracker view** shows the same notes as a table: a row per step, a column per track.
  - SELECT moves through the rows (steps), as on ROLL. K1 moves between columns (tracks), on the same row.
  - The keys write a note into the row.
  - On a drum column the white keys are the lanes' pads.

<img src="images/fm1_step_held.png" width="320" alt="A step held: its cards" title="A step held: its cards"> <img src="images/fm1_step_locks.png" width="320" alt="Steps with locks" title="Steps with locks"> <img src="images/fm1_drum_chance.png" width="320" alt="A drum step's condition" title="A drum step's condition">

<img src="images/fm1_drum_pattern_wait.png" width="320" alt="A pattern waiting for the next bar: A→B and the beats left" title="A pattern waiting for the next bar: A→B and the beats left">

---
← [Playing and recording](Playing-and-recording) · [Scenes and the song](Scenes-and-the-song) →
