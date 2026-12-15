# Automation Clips

Automation Clips provide pattern-independent modulation for channel, Mixer, instrument, effect, audio clip, and tempo parameters.

[Home](Home) | [User Guide](User-Guide) | [Channel Rack](Channel-Rack) | [Hexion Synthesizer](Hexion-Synthesizer)

## Target domains

Automation can target:

- Channel gain, pan, and mute
- Sampler pitch, start offset, filters, stretch, and timing
- Hexion global controls, filters, chorus, delay, and reverb
- Mixer bus volume, pan, stereo separation, mute, and sends
- Mixer and VST3 effect parameters
- VST3 instruments
- Audio clip volume, pan, and mute
- Project BPM

Automation evaluates in 32-sample sub-blocks for both playback and WAV export.

## Create and link

- Right-click a native control and choose **Create automation clip** or **Link to existing automation clip**.
- Right-click the BPM control to automate tempo.
- Use **Tools -> Last tweaked** for a VST3 parameter.
- Drag or open parameter nodes in the Browser.
- Enable **Auto-initialize controls** in Workspace settings to create baseline control locks.

## Playlist editing

In Clip Focus mode, switch hit priority between Audio, Automation, and Pattern clips.

Use STEP or SLIDE mode to draw points. Hold Shift for steps, Ctrl for vertical or horizontal constraint variants, and Alt to bypass snapping.

| Curve | Purpose |
| --- | --- |
| Single/Double/Alt | Smooth or asymmetric curves |
| Hold | Flat node holds |
| Stairs/Smooth Stairs/Pulse/Wave/Half Sine/Smooth | Common rhythmic and transition shapes |

Drag segment midpoint handles to adjust tension. Clip menus can duplicate, split, make unique, open Channel Settings, or delete clips.

## Automation Clip editor

The floating editor provides:

- Name and ON/OFF state
- 11-color clip color
- Root note
- Minimum/maximum scaling
- Time scaling
- A built-in tempo-synced LFO
- Live RAW, LFO, combined, and scaled meters
- Copy/paste, vertical flip, level scaling, normalization, decimation, smoothing, and sequence generation

The LFO supports Multiply or Add mode with speed, tension, attack shape, pulse width, and level.

## Formula target links

Each clip can link to up to 128 targets. Formula bytecode supports RPN arithmetic and functions such as `sin`, `cos`, `abs`, `sqrt`, `log`, `clamp`, and `if`.

Target links support:

- Live transfer plotting
- Per-link smoothing/de-zippering
- Locate/animate feedback
- Convert to events
- Selection in the Playlist

## Note-gate playback

Automation channels can be triggered by Piano Roll notes or live MIDI. Up to 64 automation voices can run in parallel.

The clip root note controls playback speed: C5 is 1.0x, C4 is 0.5x, and C6 is 2.0x. Loop start/end ranges sustain and wrap held voices while the transport continues.

## Cleanup and persistence

Deleting a channel or clip removes its orphaned targets and telemetry. Automation projects save as schema v11; projects without automation continue to use earlier compatible schemas.
