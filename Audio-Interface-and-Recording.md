# Audio Interface and Recording

Musika supports full-duplex input, per-Mixer-track binding, software monitoring, latency compensation, and streamed disk recording.

[Home](Home) | [User Guide](User-Guide) | [Metronome and Tempo Tapper](Metronome-and-Tempo-Tapper) | [Channel Rack](Channel-Rack)

## Audio devices

Open **Settings -> Audio** to select the Windows device and input/output channels.

- WASAPI is enabled by default.
- ASIO is available through an opt-in local build that uses the Steinberg ASIO SDK.
- CoreAudio is used on macOS builds.
- Musika can activate up to 64 physical input channels.

Physical input state is tracked with a 64-bit mask, so disabling an earlier input does not shift the physical channel mapping of later inputs.

## Playback tracking

| Mode | Behavior |
| --- | --- |
| Driver | Uses the driver's reported input and output latency |
| Hybrid | Uses reported latency when available; otherwise assumes 2x block size |
| Mixer | Uses 2x block size strictly |

Hybrid is the default. Use manual IDC when Hybrid or Driver latency still differs from the measured round-trip latency.

## Mixer input binding

Each insert bus can bind Mono or Stereo Pair input.

The Master bus does not accept external input.

### Recording pickups

| Pickup | Capture point |
| --- | --- |
| `EXT` | Raw hardware input, before Mixer sums and effects |
| `MIX` | External plus internal/sends, before effects |
| `FX` | After the track effect rack |
| `EQ` | After Track EQ |
| `LVL` | After width, pan, and fader |

### Software monitoring

| Mode | Behavior |
| --- | --- |
| Off | No software monitoring |
| When Armed | Audible only while record is armed |
| On | Audible even while stopped |

**Always meter external input** merges hardware input peaks into the Mixer meter even when monitoring is off or transport is stopped.

## Latency compensation

Manual IDC offsets the recording timeline from -48,000 to +48,000 samples.

- Positive IDC discards initial frames.
- Negative IDC inserts silence.

Positive playback tracking may also discard the initial recorded section so Playlist placement matches the recorded performance.

## Disk recording

1. Arm a Mixer bus.
2. Enable **Record audio**.
3. Press Play.
4. Stop recording.

Musika writes 32-bit IEEE float WAV files from a lock-free ring buffer.

- Mono input writes one channel.
- Stereo input writes two channels.
- Saved projects write under `<ProjectDir>/Audio/Recorded/`.
- Unsaved projects write under `Documents/Musika/Audio/Recorded/`.

Stopping creates a Playlist audio clip routed according to the selected pickup, and the operation becomes one Undo/Redo step.
