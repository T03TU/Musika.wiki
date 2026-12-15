# Metronome and Tempo Tapper

Musika includes a resident metronome, recording precount, and a floating tempo tapper.

[Home](Home) | [User Guide](User-Guide) | [Audio Interface and Recording](Audio-Interface-and-Recording)

## Transport controls

| Control | Shortcut | Behavior |
| --- | --- | --- |
| Metronome | `Ctrl+M` | Toggle; right-click to configure sound, meter, gain, preview bus, or audition Beat 1 |
| Recording precount | `Ctrl+P` | Cycle Off, 1 bar, 2 bars |
| Tempo Tapper | `Ctrl+F5` | Open or focus the tapper; right-click BPM to open it |

All shortcuts can be rebound under **Settings -> Workspace -> Keyboard shortcuts**.

## Metronome

The resident click bank contains five presets: Hi-hat, Tick, Beep, Cowbell, and Pulse. Beat 1 is pitched +500 cents and accented.

Supported meters are 4/4, 3/4, 5/4, and 6/8.

Gain ranges from -12 dB to +12 dB. At gains above 0 dB, a normalized soft clipper prevents hard digital wrapping.

The metronome can preview through Master or an Insert bus. Soloing another Mixer track keeps metronome and tap audition on Master while unsoloed channels remain silent.

## Recording precount

Precount can cover 1 or 2 bars. The negative-bar countdown appears before beat 0. Metronome clicks remain audible during precount, while playback and live MIDI note capture remain suppressed until the first bar.

Configure whether precount runs only when recording or on every Play in the metronome right-click menu.

## Tempo Tapper

- Tap with the pad, `T`, or `Enter`.
- It uses up to 10 recent tap intervals.
- Inactivity for 2.5 seconds resets the group.
- **Apply** updates BPM after the second tap by default.
- **Preview** mode lets you manually apply detected BPM.
- **Mute** silences audition clicks.
- **Sync** re-anchors Beat 1 to each tap.
- **Round** snaps BPM to a whole integer.
- **Nudge** momentarily changes tempo by +/-2% while held.

The dialog shows tap count, latest interval, rolling average, interval jitter, and a 10-bar interval chart.
