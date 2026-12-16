# File Settings

**Settings -> File** manages crash recovery, backups, portable user data, Browser folders, external tools, and troubleshooting.

[Home](Home) | [User Guide](User-Guide) | [Browser](Browser)

## Autosave

Choose one of five modes:

| Mode | Interval |
| --- | --- |
| Never | Status reminder every 10 minutes |
| Rarely | 15 minutes |
| Occasionally | 10 minutes, default |
| Regularly | 5 minutes |
| Frequently | 5 minutes plus risky-operation snapshots |

Timed modes defer writes while playback is active and flush on transport stop. Frequently mode may snapshot before VST3 loading or scanning.

Clean projects do not create redundant snapshots when there has been no project edit since the previous backup.

## Backup location and retention

- Default location: save beside the project when a project folder is available.
- Alternative: always use the global User Data backup folder.
- Default project name: `Untitled`.
- Maximum backup count: 1-999, default 100.

Autosave files use names like:

`ProjectName (autosaved at HH-MM-SS).musika`

Manual overwrite snapshots use:

`ProjectName (overwritten at HH-MM-SS).musika`

Writes serialize to memory, write a `.tmp` file, and atomically move the completed backup into place. FIFO pruning deletes only matching Musika backup files and never unrelated projects or directories.

## Recovery

Use **File -> Revert to last backup** or open **Browser -> Current project -> Backups**. Snapshots are timestamped and listed newest first.

## User data folder

The default User Data folder is `Documents/Musika`. It provisions:

- `Audio/Recorded`
- `Audio/Rendered`
- `Projects/Backup`
- `Projects/Templates`
- `Presets`

Musika warns when the selected location is cloud-synchronized or is outside the local project layout.

## Browser extra search folders

Add up to 30 folders for Samples, Presets, or Projects. Each folder supports:

- `Folder` location
- `Browser name`, which falls back to the directory leaf name
- `Type`

Folders can be removed through the row button, Delete key, or right-click menu.

## External tools

Register up to ten detached external programs. Each entry provides:

- Executable path
- Display name
- Launch with path, launch with file, or launch at startup
- Default editor status

Set one Default editor to enable **Open in audio editor** or **Open with** actions in Browser, Playlist audio clips, and Channel Sampler. Command lines are safely quoted without invoking a shell.

## Troubleshooting

- **Reset browser cache** clears `browser_state.json` and in-memory thumbnail/waveform caches.
- **Reset settings** restores File, Workspace, and shortcut preferences after confirmation.
