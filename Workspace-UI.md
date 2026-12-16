# Workspace UI

Musika 0.8.0 includes a custom title bar, modular two-row ribbon, lock-free global audio monitor, and persistent themes.

[Home](Home) | [User Guide](User-Guide) | [File Settings](File-Settings)

## Title bar

The main window uses a theme-matched 32 px title bar with a 2 px accent strip, project title, and vector minimize, maximize/restore, and close controls.

The title-bar ribbon button opens the ribbon display mode, icon density, and Workspace settings. Floating tools keep their native OS title bars.

## Modular ribbon

The ribbon contains ten sections across a top and bottom row:

| Section | Contents |
| --- | --- |
| Project | File menu and project title |
| Pattern | Pattern picker, New, Duplicate, Rename, and Bars |
| Transport | Play, Stop, Record audio, output volume, Pattern/Song mode |
| Metronome | Metronome and precount |
| Tempo | BPM, tap tempo, and position |
| Input | Typing piano, Piano input, and Record notes |
| Settings | Audio and Settings |
| Editors | Playlist, Channel Rack, Piano Roll, and Mixer |
| Monitor | Global Audio Monitor |
| Workspace | Workspace menu, Channel/Library toggles, and Maximize |

Drag a section card to reorder it or move it between rows. A right-click menu can rename or hide it, move it, toggle section headers, or reset the ribbon layout.

## Ribbon display and density

Choose one of four display modes:

- **Always visible**: reserves ribbon height.
- **Auto-hide**: collapses behind a slim 10 px strip and expands on hover.
- **Floating**: overlays the workspace.
- **Hidden**: removes the ribbon until re-enabled.

Icon density offers Compact (82%), Default (100%), and Comfortable (122%) presets.

## Global Audio Monitor

The lock-free monitor reads a fixed 8192-sample stereo ring at 30 Hz.

- **Combined**: oscilloscope plus vertical L/R meters.
- **Oscilloscope**: full-width waveform.
- **Stereo Meter**: horizontal L/R meters with dBFS scale and clip indication.

Left-click cycles modes. Right-click opens the mode menu or clears the clip indicator.

## Themes

Nine presets are available:

Slate, Midnight, Warm Studio, FL Carbon, Obsidian, Nordic Frost, Emerald Lab, Crimson Dark, and Daylight Studio.

Use **Settings -> Workspace** to override Accent, Background, Panel, and Audio/Visualizer colors, surface contrast (0.50-1.50), and corner roundness (0-14 px).

## Persistence

Theme and ribbon customization persist in `workspace.xml`. Invalid theme, contrast, radius, or ribbon values are sanitized, and legacy top-level accent values remain supported.
