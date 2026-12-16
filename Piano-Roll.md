# Piano Roll

The Piano Roll provides note editing, per-note articulation, ghost channels, scale tools, and algorithmic score transformations.

[Home](Home) | [User Guide](User-Guide) | [Channel Rack](Channel-Rack) | [Automation Clips](Automation-Clips)

## Toolbar

The compact toolbar exposes:

- **Draw**, **Select**, and **Split**
- **Note**: Paint, Drum Paint, Mute, Scrub, Zoom, Slide, Portamento, and Color Groups
- **View**: Ghost Channels, Scale Lock, and per-note control lanes
- **Insert**: Step Entry and chord stamps
- **Score**: Selection actions, Algorithmic Tools, Add Instrument, Move Sequence, and MIDI Mappings
- Direct Snap, Zoom, and selection-count controls

## Note model

Notes can carry Slide, Portamento, and Muted flags plus:

- Color Group 0-15
- Release 0.0-1.0
- Mod X and Mod Y 0.0-1.0
- Fine Pitch -1.20 to +1.20 semitones

Optional JSON properties preserve backward compatibility with older projects.

## Editing tools

- **Draw**: create and move notes or resize from the right edge.
- **Paint**: fill consecutive snap-length notes.
- **Drum Paint**: step drum hits without duplicate coordinates.
- **Select**: drag a marquee or toggle individual notes with Shift.
- **Split**: split a note or slice multiple intersecting notes.
- **Mute**: toggle a note without scheduling it.
- **Scrub**: seek and audition notes under the pointer.
- **Zoom**: drag to change horizontal scale.

Chord stamps only affect empty grid cells. Existing notes remain available for normal move, resize, or split operations.

## Visual controls

- **Ghost Channels** show sibling pattern channels; `Ctrl+Alt+Click` switches the active channel.
- **Scale Lock** constrains drawn and moved pitches.
- Slide notes show a triangle and dashed Bézier trajectory.
- Portamento notes use a previous-pitch glide over a short onset window.
- Piano-key clicks audition notes. Hexion, VST3, and looping audition voices auto-release after 0.24 seconds.
- Double-click a note to edit Velocity, Pan, Release, Mod X, Mod Y, Fine Pitch, flags, and Color Group.

## Per-note control lanes

The control lane supports:

- Velocity
- Note Pan
- Release
- Mod X
- Mod Y
- Fine Pitch

Release, Mod X, and Mod Y use unipolar stems. Note Pan and Fine Pitch are bipolar.

## Algorithmic tools

The **Score -> Algorithmic Tools** menu includes live-preview parameter dialogs for:

- Quick Quantize
- Arpeggiator
- Strumizer
- Chopper
- Randomizer
- Flip Vertical or Horizontal
- Legato
- Limit to Scale

Reset reverts the preview, Cancel restores the pre-preview state, and Apply commits one undo step.

## Keyboard nudging

- `Ctrl+Up/Down`: ±1 octave
- `Shift+Up/Down`: ±1 semitone
- `Ctrl+Left/Right`: ±1 bar
- `Shift+Left/Right`: ± the current snap division
