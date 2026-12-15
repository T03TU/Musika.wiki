# Musika Smoke Test Checklist

Use this checklist before publishing a Windows installer. It focuses on current behavior that can regress across builds.

[Home](Home) | [Building and Releasing](Building-and-Releasing) | [User Guide](User-Guide)

## Install and startup

- [ ] Installer starts on Windows 10 and Windows 11 x64
- [ ] Musika launches from the Start menu
- [ ] A second installer run updates an existing install
- [ ] Uninstall removes app files and Start-menu shortcut
- [ ] Projects, samples, and app settings remain after uninstall
- [ ] App runs offline without transmitting data or telemetry

## Browser

- [ ] All six tabs render
- [ ] Tree expansion, scroll state, thumbnails, and search persist
- [ ] Managed folders load from config
- [ ] `.nfo` and `.png` sidecars resolve
- [ ] Drag-and-drop works into Channel Rack, Playlist, and Mixer

## Channel Rack

- [ ] All, Instruments, Audio, and Automation filters work
- [ ] Channel rename, duplicate, delete, color, icon, and routing work
- [ ] Sampler steps default to C5
- [ ] Legacy project load preserves C4 for pre-v12 projects
- [ ] Automation and Mixer bus names remain synchronized

## Channel Sampler

- [ ] A cancellable cache rebuild completes and can be cancelled
- [ ] Trim, reverse, normalize, fades, and stretching remain correct
- [ ] The waveform shows 4096 peak bins and can navigate/zoom
- [ ] Loops and start offsets affect playback
- [ ] Playlist audio clip editing remains linked to the sampler
- [ ] Export matches playback sample settings

## Hexion

- [ ] Neuro FM Bass loads
- [ ] The keyboard, MIDI, typing piano, and Piano Roll trigger notes
- [ ] Operator matrix, curves, filters, and effects respond
- [ ] X/Y and arrow-key controls work
- [ ] Draft/Render quality remains separate
- [ ] Export tail continues past the final note
- [ ] Hexion control gestures undo/redo as expected

## Automation Clips

- [ ] Native controls create and link automation
- [ ] STEP and SLIDE editing work
- [ ] All curve types and tension handles render
- [ ] Make Unique creates an independent clip
- [ ] LFO, formula, and 1-to-N target links evaluate
- [ ] Note-gate notes trigger automation voices
- [ ] Deleting channels/clips leaves no ghost targets

## MIDI and transport

- [ ] USB MIDI devices enable and rescan
- [ ] Typing piano starts on C4/C5 as documented
- [ ] MIDI recording commits on Stop
- [ ] Metronome toggles and precount work
- [ ] `Ctrl+F5` Tempo Tapper detects, syncs, applies, and nudges BPM

## External audio and recording

- [ ] Output and input devices initialize
- [ ] Mono and stereo Mixer bindings work
- [ ] `EXT`, `MIX`, `FX`, `EQ`, and `LVL` record the intended stage
- [ ] Software monitoring modes work
- [ ] 32-bit float WAV files are placed on the Playlist
- [ ] Recording placement survives latency compensation
- [ ] Manual IDC positive/negative offsets behave correctly

## Playlist and Mixer

- [ ] Pattern, automation, and streamed audio clips arrange correctly
- [ ] Split, trim, slip, fade, duplicate, and relink work
- [ ] Mixer sends, EQ, effects, pan, mute, and meters work
- [ ] Master/export routing remains correct
- [ ] Undo/redo covers session edits

## Release and license

- [ ] Installer checksum is published
- [ ] NSIS package contains the expected app and licenses
- [ ] Unsigned release warning is accurate
- [ ] Signed release contains valid SignPath/Foundation signatures
- [ ] SmartScreen submission is complete for a new signed hash
- [ ] License and third-party notices are included
