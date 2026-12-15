# Channel Rack

The Channel Rack combines instrument, sampler, audio, and automation channels with reusable pattern steps.

[Home](Home) | [User Guide](User-Guide) | [Channel Sampler](Channel-Sampler) | [Automation Clips](Automation-Clips)

## Filter views

- **All** - all channel types
- **Instruments** - synth and VST3 generators
- **Audio** - samplers and linked Playlist audio sources
- **Automation** - automation channels

Standard views show a 16th-note step grid. Each channel can also show miniature Piano Roll notes or Automation Clip spline previews.

## Channel actions

Right-click a channel or use its `...` button.

### Sampler and instrument channels

- Open Piano Roll or Sampler/Instrument
- Rename, recolor, and choose an icon
- Replace with Sampler, Basic Synth, Hexion, or a scanned VST3
- Duplicate or delete
- Fill every 2, 4, or 8 steps
- Rotate steps left or right

### Automation channels

- Open Channel Settings
- Rename and customize
- Open the note-gate Piano Roll
- Place in the Playlist
- Duplicate or delete

Drag a channel row into the Playlist to create a linked clip.

## Customize channels

Channel names may contain up to 80 characters and synchronize across patterns. Choose one of 18 preset colors or an automatic color, and choose from 20 vector icons.

Renaming or routing a channel can also update its destination Mixer bus name. Mixer strips can use custom names, or return to automatic naming.

## Sampler pitching

Audio samplers default to root note C5 (`MIDI 72`). This matches the default Rack step pitch, so C5 steps and Piano Roll notes play at unity pitch.

Older projects below schema v12 retain C4 (`MIDI 60`) for compatibility.

## Mixer routing

Channels can target Insert tracks 1 through 125. Routing changes update the Browser and channel routing menus through resolved bus names.

Project persistence includes channel color, icon, and bus name/custom-name state in schema v12.
