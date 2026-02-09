#### Table of Contents

[Frequency Control](#frequency-control)<br>
[Note Control](#note-control)<br>
[Melody Control](#melody-control)

<br>

This document explains how to adjust the note and tempo using the buzzer of the RaccoonBot.  
It also provides instructions on using Sound IDs to activate pre-defined sounds.  
For further details, please refer to the section on sound activation using Sound IDs.

<br>


# Frequency Control

## tempo(bpm)

Sets the speed of playing or resting in `bpm` (beats per minute).

### Parameters

| Parameter | Description | Range | Dimension |
| --------- | ----------- | ----- | --------- |
| bpm       | Beats per minute | (Float [BPM], Initial value: 60) | BPM |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Set the playing speed to 60 BPM.
raccoon.tempo(60)
```

---

<br><br><br><br>

---
---

<br><br><br><br>


# Note Control

## note(pitch)

Uses the buzzer to produce sound with an accurate pitch, maintaining an error rate of less than 0.01%.

### Pitch Levels

You can set the pitch to produce specific sounds. Below are the descriptions for each note:

- "OFF": Turns off the sound.
- "C4": Middle C in the 4th octave.
- "C#4" or "Db4": C# (Do#) / Db (Re-flat) in the 4th octave.
- "D4": D (Re) in the 4th octave.
- "D#4" or "Eb4": D# (Re#) / Eb (Mi-flat) in the 4th octave.
- "E4": E (Mi) in the 4th octave.
- "F4": F (Fa) in the 4th octave.
- "F#4" or "Gb4": F# (Fa#) / Gb (Sol-flat) in the 4th octave.
- "G4": G (Sol) in the 4th octave.
- "G#4" or "Ab4": G# (Sol#) / Ab (La-flat) in the 4th octave.
- "A4": A (La) in the 4th octave.
- "A#4" or "Bb4": A# (La#) / Bb (Si-flat) in the 4th octave.
- "B4": B (Si) in the 4th octave.

### Parameters

| Parameter | Description | Example |
| --------- | ----------- | ------- |
| pitch     | Pitch level  | "C#5"   |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Play the C# note in the 5th octave for 1 second.
raccoon.note("C#5")
wait(1000)

# Turn off the sound.
raccoon.note("OFF")
```

---

<br><br>

## note(pitch, beats)

Uses the buzzer to produce an accurate pitch (error under 0.01%) for a specific duration of `beats`.

### Pitch Levels

Descriptions for each pitch level:

- "OFF": Turns off the sound.
- "C4": Middle C in the 4th octave.
- "C#4" or "Db4": C# (Do#) / Db (Re-flat) in the 4th octave.
- "D4": D (Re) in the 4th octave.
- "D#4" or "Eb4": D# (Re#) / Eb (Mi-flat) in the 4th octave.
- "E4": E (Mi) in the 4th octave.
- "F4": F (Fa) in the 4th octave.
- "F#4" or "Gb4": F# (Fa#) / Gb (Sol-flat) in the 4th octave.
- "G4": G (Sol) in the 4th octave.
- "G#4" or "Ab4": G# (Sol#) / Ab (La-flat) in the 4th octave.
- "A4": A (La) in the 4th octave.
- "A#4" or "Bb4": A# (La#) / Bb (Si-flat) in the 4th octave.
- "B4": B (Si) in the 4th octave.

### Parameters

| Parameter | Description | Example |
| --------- | ----------- | ------- |
| pitch     | Pitch level  | "C#5"   |
| beats     | Duration (beats) | 0.5     |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Play C# in the 5th octave for 0.5 beats.
raccoon.note("C#5", 0.5)

# Rest for 0.5 beats.
raccoon.note("OFF", 0.5)
```

---

<br><br><br><br>

---
---

<br><br><br><br>


# Melody Control

## sound(sound_id)

Plays the sound corresponding to the given `sound_id`.  
Unlike the `sound_until_done` method, this only sends the command to play and does not wait for the playback to finish.

To stop the sound, set `sound_id` to "OFF".

### Sound List

Descriptions for each `sound_id`:

- "OFF": Turns off the sound.
- "BEEP": Plays a beep sound.
- "RANDOM BEEP": Plays a beep with a random pitch.
- "NOISE": Plays static/noise.
- "SIREN": Plays a siren sound.
- "ENGINE": Plays an engine sound.
- "CHOP": Plays a munching/chopping sound.
- "ROBOT": Plays a robot sound.
- "DIBIDIBIDIP": Plays the "Dibidibidip" sound.
- "GOOD JOB": Plays a congratulatory sound.
- "HAPPY": Plays happy music.
- "ANGRY": Plays angry music.
- "SAD": Plays sad music.
- "SLEEP": Plays sleepy music.
- "MARCH": Plays march music.
- "BIRTHDAY": Plays the "Happy Birthday" song.

### Parameters

| Parameter | Description |
| --------- | ----------- |
| sound_id  | Sound to play (case-insensitive) |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Play the engine sound.
raccoon.sound("ENGINE")
wait(1000)
```

---

<br><br>

## sound(sound_id, repeat)

Plays the sound for the specified `sound_id`, repeating it `repeat` times.

To stop the sound, use "OFF" for the `sound_id`.  
If `repeat` is a negative value, the sound will loop infinitely.

### Parameters

| Parameter | Description |
| --------- | ----------- |
| sound_id  | Sound to play (case-insensitive) |
| repeat    | Number of repetitions (integer) |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Play the engine sound repeatedly forever.
raccoon.sound("ENGINE", -1)

wait(-1)
```

---

<br><br>

## sound_until_done(sound_id)

Plays the sound for the `sound_id` and waits until it finishes.  
`sound_until_done(sound_id)` is functionally equivalent to `sound_until_done(sound_id, 1)`.  
Unlike the `sound` method, this blocks the next command until the sound ends.

To turn off the sound, use "OFF".

### Parameters

| Parameter | Description |
| --------- | ----------- |
| sound_id  | Sound to play (case-insensitive) |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Play the engine sound and wait for it to finish.
raccoon.sound_until_done("ENGINE")
```

---

<br><br>

## sound_until_done(sound_id, repeat)

Plays the sound for the `sound_id`, repeats it `repeat` times, and waits until the entire playback is finished.  
Unlike the `sound` method, this blocks the next command until the sound ends.

To turn off the sound, use "OFF".  
If `repeat` is negative, it will loop infinitely.

### Parameters

| Parameter | Description |
| --------- | ----------- |
| sound_id  | Sound to play (case-insensitive) |
| repeat    | Number of repetitions (integer) |

### Code

```python
from roboid import *

raccoon = Raccoon()

# Repeat the engine sound infinitely and wait.
raccoon.sound_until_done("ENGINE", -1)
```

---

<br><br>

## beep()

Plays a beep sound and waits until the playback is complete.  
This is equivalent to calling `sound_until_done('beep')`.

### Code

```python
from roboid import *

raccoon = Raccoon()

# Play a beep sound.
raccoon.beep()
```
---

<br><br>
