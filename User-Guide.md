# Musika User Guide

This guide covers a typical first project in Musika. For implementation-level behavior, follow the linked feature pages.

[Home](Home) | [Browser](Browser) | [Channel Rack](Channel-Rack) | [Channel Sampler](Channel-Sampler) | [Automation Clips](Automation-Clips) | [Hexion Synthesizer](Hexion-Synthesizer) | [Metronome and Tempo Tapper](Metronome-and-Tempo-Tapper) | [Audio Interface and Recording](Audio-Interface-and-Recording)

Musika uses a custom title bar and a modular ribbon. For ribbon, monitor, and theme controls, see [Workspace UI](Workspace-UI).

## Customize the workspace

- Open **Settings -> Workspace** or the title-bar ribbon button to choose a ribbon display mode and icon density.
- Drag ribbon section cards to reorder or move them. Right-click a section to rename, hide, move, show headers, or reset the layout.
- Choose from nine themes and override accent, background, panel, and audio colours.
- Use the Global Audio Monitor in Combined, Oscilloscope, or Stereo Meter mode.

## Set up sound

1. Install Musika and open it from the Start menu.
2. Open **Settings -> Audio**.
3. Select an output device and, if needed, an input device.
4. Click a Browser sound to preview it. Browser sample preview stops cleanly and supports the five recording pickup points described in [Audio Interface and Recording](Audio-Interface-and-Recording).

## Load samples and instruments

- Drag an audio file from **Browser -> SOUNDS** into the Channel Rack to create a sampler channel.
- Drag a preset or instrument from **Browser -> PLUGINS** into the rack.
- Built-in generators include **Basic Synth** and [Hexion](Hexion-Synthesizer).
- VST3 instruments can be loaded into generator slots after plugin scanning.
- Drag project patterns or automation clips onto Playlist lanes.

## Write patterns

Add a channel and use the 16th-note step grid in the Channel Rack. Select a row and open its Piano Roll to enter longer notes and chords.

### Piano Roll basics

- `Ctrl+E` or **Insert -> Arm Step Entry** enters the step-entry tool.
- `Numpad *` adds a rest or extends a held note.
- `Numpad /` moves backward.
- Use one-step entry or overdub MIDI recording from the active pattern.
- Use **View -> Ghost Channels**, **Scale Lock**, and the **Control Lane** selector for advanced editing.
- Use **Note -> Slide/Portamento**, Color Groups, and **Note Properties** for per-note articulation.
- Use **Score -> Algorithmic Tools** to preview and apply Quick Quantize, Arpeggiator, Strumizer, Chopper, Randomizer, Flip, Legato, or Limit to Scale.

See [Piano Roll](Piano-Roll).

### Play from MIDI or the typing piano

1. Open **Settings -> MIDI** or press `F10`.
2. Enable the controller and verify note input.
3. Use `Rescan` after reconnecting hardware.
4. Press `Ctrl+T` to open the typing piano.
5. `Z` starts at C4 and `Q` at C5.

Piano input supports octave, velocity, scale, chord, and pad layouts. MIDI mappings can be opened with `Ctrl+J`.

### Record a MIDI take

Switch to Pattern mode, click **Record notes**, and press Play. Musika can add notes to the active pattern after the optional recording precount. Press Stop to commit the take.

## Shape samples

Open **Sampler** from a sampler channel for SMP, INS, and MISC controls.

- SMP tools include trimming, reverse, polarity, fades, normalization, and offline stretching.
- INS controls include DAHDSR envelopes, LFOs, SVF filtering, and voice articulation.
- MISC controls include cut groups, polyphony, root mapping, panning, portamento, and Mixer routing.
- The 4096-bin waveform can set the start offset and loop points.

See [Channel Sampler](Channel-Sampler).

## Automate controls

Automation Clips can target channel, sampler, Hexion, Mixer, effect, VST3, audio clip, and transport BPM parameters.

- Right-click a native control and choose **Create automation clip** or **Link to existing automation clip**.
- Use **Tools -> Last tweaked** for a VST3 parameter.
- Open the clip in the Playlist and draw its spline.
- Use the Automation Clip editor for an LFO, formulas, 1-to-N target links, and smoothing.

See [Automation Clips](Automation-Clips).

## Arrange and mix

- Put pattern clips on independent Playlist lanes.
- Place overlapping patterns, audio clips, and automation clips in the arrangement.
- Move, trim, split, slip, fade, duplicate, or relink clips.
- Route channels to Mixer tracks.
- Add built-in or VST3 effects to insert slots.
- Use gain, pan, sends, EQ, track meters, and the Master bus.

## Record external audio

1. Open **Settings -> Audio** and enable your input channels.
2. In the Mixer Inspector, select a Mono input or Stereo Pair.
3. Choose a pickup: `EXT`, `MIX`, `FX`, `EQ`, or `LVL`.
4. Choose a software monitor mode.
5. Arm the strip and enable **Record audio**.
6. Press Play, then Stop to place the latency-compensated WAV clip on the Playlist.

The result is written to 32-bit float WAV. See [Audio Interface and Recording](Audio-Interface-and-Recording) for latency and pickup details.

## Metronome and tempo

- Press `Ctrl+M` to toggle the metronome.
- Right-click Metronome to select the click, gain, meter, or preview bus.
- Press `Ctrl+P` to cycle recording precount.
- Right-click BPM or press `Ctrl+F5` for the Tempo Tapper.
- Shortcuts can be rebound in **Settings -> Workspace -> Keyboard shortcuts**.

See [Metronome and Tempo Tapper](Metronome-and-Tempo-Tapper).

## Save, relink, and export

- Save projects in `.musika` format.
- Project data retains media references, MIDI assignments, input bindings, sampler settings, automation, channel customization, and bus names.
- **Settings -> File** provides timed or event-aware autosave, ring-buffer backup retention, backup recovery, a user-data folder, up to 30 Browser search folders, external tools, and cache/settings reset controls.
- Use **File -> Revert to last backup** or **Browser -> Current project -> Backups** to reopen an earlier snapshot.
- Musika opens older project formats and moves legacy settings to supported defaults.
- Use Undo and Redo for project edits.
- Export a song to stereo 24-bit WAV. Musika applies automation and sampler settings sample-accurately.
- Leave extra arrangement time after the final note to capture release tails or effect tails.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No sound | Device selection, output channel, channel mute, Mixer routing, and Master gain |
| MIDI controller missing | Controller enablement, F10 rescan, and cable/device reconnect |
| Recording starts late or early | Playback-tracking mode and manual input delay compensation |
| Plugin editor missing | VST3 plugin scan and instrument/effect slot selection |
| High Hexion CPU | Lower Draft quality, disable HQ Draft envelopes, or reduce unison |
| Export differs from playback | Confirm Hexion Render quality and leave time for release/effect tails |
| Earlier project state is needed | Use **File -> Revert to last backup** or open a snapshot under **Browser -> Current project -> Backups** |
| Missing samples or stale thumbnails | Check extra search folders and use **Settings -> File -> Troubleshooting -> Reset browser cache** |

Run the Windows release [Smoke Test Checklist](Smoke-Test-Checklist) after packaging changes.
