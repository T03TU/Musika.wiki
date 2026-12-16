# Musika Browser

The Library Browser is a retained-mode interface that combines physical folders with live Musika project state.

[Home](Home) | [User Guide](User-Guide) | [Channel Rack](Channel-Rack) | [Automation Clips](Automation-Clips)

## Layout

The Browser has six saved view tabs:

| Tab | Purpose |
| --- | --- |
| `ALL` | Combined project, plugin, preset, sound, and favorite views |
| `PROJECT` | Live project patterns, controls, effects, generators, samples, and remote control |
| `PLUGINS` | Built-in generators/effects and scanned VST3 plugins |
| `PRESETS` | Folder-backed and sidecar-backed presets |
| `SOUNDS` | Managed sample folders |
| `STARRED` | Starred library entries |

Each tab keeps expanded folders, scroll position, tags, and thumbnail visibility independently. Right-click a tab to change thumbnails or reset the view.

## Live project state

The `Current project` section updates after project edits, undo/redo, and plugin scans.

- **History**: restore revisions from the live history stack.
- **Patterns**: select a pattern or drag it into the Playlist.
- **Initialized controls**: delete one baseline lock or clear all.
- **Effects**: open loaded effects and create or link automation for their parameters.
- **Generators**: open samplers, instruments, automation channels, or automatable parameter trees.
- **Remote control**: inspect project automation links and global MIDI routes.
- **Samples**: find files used by samplers or streamed audio clips.
- **Backups**: open timestamped autosave and overwrite snapshots for the active project.

`Recent files` retains up to 24 recent samples, plugins, and projects.
Musika also supports up to 30 custom search folders across Samples, Presets, and Projects, with custom Browser aliases. Configure them in the Browser or **Settings -> File**. Browser and Playlist audio menus can open files through configured external tools.

## Preset sidecars

Preset files can use FL Studio-compatible `.nfo` and `.png` files:

```ini
Tip=Classic 3-oscillator synth
Bitmap=3x Osc.png
Tags=Synth, Generator, Classic
ColIndex=4
```

Musika resolves `Bitmap=` relative to the `.nfo` directory and also checks an `Artwork` subfolder. If no bitmap is declared, it checks for a matching `.png`.

## Drag-and-drop

| Payload | Source | Drop target |
| --- | --- | --- |
| `musika-file:` | Audio sample | Channel Rack or Playlist |
| `musika-instrument:` | Hexion or VST3 instrument | Channel Rack |
| `musika-effect:` | Built-in or VST3 effect | Mixer |
| `musika-pattern:` | Project pattern | Playlist |
| `musika-automation:` | Automation channel | Playlist |
| `musika-preset:` | `.fst` or `.musikapreset` | Channel Rack |
| `musika-project:` | `.musika` project | Open project |

## Metadata and search

Audio selections show title, date, size, path, rate, bit depth, duration, and a previewable waveform. Case-insensitive substring search opens matching ancestors and prunes unrelated branches.

## Persistence

- Managed directories: `%APPDATA%\Musika\config.json`
- Browser state, stars, and recent files: `%APPDATA%\Musika\browser_state.json`; clear the browser cache and thumbnails under **Settings -> File -> Troubleshooting**
- Library width and collapse state: `%APPDATA%\Musika\workspace.xml`
