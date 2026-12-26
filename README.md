# PlayFolder v1.3 for OBS Studio

**PlayFolder** is a free Lua script for OBS Studio that automatically plays video files from a selected folder in sequence.

Developed by **Pokoto**, it is particularly useful for sports broadcasts, instant replays, highlights and other workflows where new video files are continuously added to a folder.

## Features

- Automatically plays videos from a selected folder.
- Supports MP4, MOV and MKV files.
- Plays files in alphabetical order.
- Automatically advances to the next video when playback ends.
- Refreshes the playlist when OBS saves a new Replay Buffer recording.
- Restarts the playlist from the first file whenever the selected Media Source becomes active.
- Automatically loops back to the first video after the last file.
- Works with the standard OBS Media Source.
- No external applications required.

## Requirements

- OBS Studio with Lua scripting support.
- Windows operating system.
- A standard OBS Media Source.

PlayFolder uses LuaJIT FFI and Windows API functions to read the selected folder.

It is not currently compatible with macOS or Linux.

## Installation

1. Download `playfolder13.lua` from this repository.
2. Open OBS Studio.
3. Go to **Tools → Scripts**.
4. Click the **+** button.
5. Select `playfolder13.lua`.

The PlayFolder configuration panel will appear.

## Configuration

### 1. Create a Media Source

In OBS Studio:

1. Add a new **Media Source**.
2. Give it a recognizable name.
3. Configure the source as follows:

| Setting | Value |
|---|---|
| Loop | Disabled |
| Restart playback when source becomes active | Disabled |
| Close file when inactive | Disabled |

Use the standard OBS Media Source, not VLC Video Source.

### 2. Configure PlayFolder

In **Tools → Scripts → PlayFolder**:

1. Select the Media Source you created.
2. Choose the folder containing your video files.
3. If necessary, click **Refresh Media Source List**.

PlayFolder will automatically manage playback through the selected Media Source.

## How It Works

When the selected Media Source becomes active:

1. PlayFolder scans the configured folder.
2. Supported video files are sorted alphabetically.
3. Playback starts from the first file.
4. When a video ends, the next file starts automatically.
5. After the final video, playback returns to the first file.

When the Media Source becomes inactive, PlayFolder stops advancing the playlist.

The next activation starts the sequence again from the first file.

## OBS Replay Buffer Integration

PlayFolder listens for OBS Replay Buffer saved events.

When OBS saves a new replay, the script refreshes its playlist.

This makes it useful for sports highlights, where replay files are created throughout a match.

For chronological playback, use filenames that sort correctly by date and time.

Example:

- Replay_2026-12-19_18-30-00.mp4
- Replay_2026-12-19_18-32-15.mp4
- Replay_2026-12-19_18-35-40.mp4

## Important Notes

- PlayFolder does not delete, rename or modify your video files.
- Files are played in alphabetical filename order.
- The selected folder is not monitored continuously; the playlist refreshes on supported OBS events.
- The script requires Windows.
- The Media Source may retain a file handle depending on OBS source settings and activation state.
- PlayFolder does not provide slow motion or frame-by-frame navigation.

For advanced replay playback and slow motion, see the separate project:

[OBS Sport Replay Player](https://github.com/pokoto-byte/OBS-Sport-Replay-Player)

## Other Pokoto OBS Projects

### OBS Sport Replay Player

Native OBS plugin for sports replay playback, slow motion, dynamic speed changes and frame-by-frame navigation.

[GitHub Repository](https://github.com/pokoto-byte/OBS-Sport-Replay-Player)

### OBS Control Deck

Customizable Windows control surface for OBS Studio.

[GitHub Repository](https://github.com/pokoto-byte/pokoto-obs-control-deck)

## Author

Developed by **Pokoto**.

Development and refinement assisted by Microsoft Copilot and GitHub Copilot.

This is an independent community project and is not affiliated with or endorsed by OBS Studio.

## License

No open-source license has been assigned yet.

The source code is publicly available for viewing. Reuse and redistribution permissions have not yet been specified.
