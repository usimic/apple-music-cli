---
name: apple-music-cli
description: Manage Apple Music from the terminal via CLI. Create playlists, import songs, browse your library using AppleScript commands.
author: OpenClaw
version: 1.0.0
triggers:
  - "apple music"
  - "music playlist"
  - "am cli"
  - "create playlist"
  - "import music"
metadata:
  clawdbot:
    emoji: "🎵"
    requires:
      bins: ["osascript", "python3"]
    install:
      - id: osascript
        kind: binary
        bins: [osascript]
        label: "AppleScript support (built into macOS)"
      - id: python3
        kind: binary
        bins: [python3]
        label: "Python 3.x"
---

# Apple Music CLI

Manage Apple Music from the terminal. Works via AppleScript to control the native Music app.

## Features

- 🎵 **List playlists** - Show all your Apple Music playlists
- ➕ **Create playlists** - Make new playlists with one command
- 📥 **Import songs** - Bulk import from text files
- 🔍 **Add songs** - Search and add from your library
- 🗑️ **Delete playlists** - Clean up unused playlists
- 📋 **Show tracks** - List contents of any playlist

## Limitations

⚠️ **Local Library Only**: This tool searches your Apple Music library that you've downloaded/purchased. To search the full Apple Music catalog (95M songs), you need Apple Music API access (requires $99/yr Apple Developer account).

## Usage

### Command Line

```bash
# List all playlists
am list

# Create a new playlist
am create "My New Playlist"

# Show playlist contents
am show "My New Playlist"

# Add a song from your library
am add "My New Playlist" "Queen Bohemian Rhapsody"

# Import from a file (one song per line)
am import "My New Playlist" songs.txt

# Delete a playlist
am delete "Old Playlist"
```

### With OpenClaw

```bash
openclaw exec "am list"
openclaw exec "am create 'Workout Mix'"
openclaw exec "am import 'Workout Mix' ~/workout-songs.txt"
```

## File Format for Import

Create a text file with one song per line:

```
Queen - Bohemian Rhapsody
The Beatles - Hey Jude
Led Zeppelin - Stairway to Heaven
```

## Requirements

- macOS with Music app
- Apple Music subscription (for songs to be available)
- Python 3.x (pre-installed on macOS)

## Technical Details

Uses AppleScript to communicate with the Music app. Operations include:
- `tell app "Music" to activate`
- `search library playlist` - finds songs in your library
- `make new user playlist` - creates playlists
- `duplicate track to playlist` - adds songs

## Troubleshooting

**"Song not found in library"**
- The song must be in your Apple Music library (downloaded or purchased)
- Add it to your library in the Music app first, or use Apple Music streaming

**"AppleScript error"**
- Ensure Music app is installed and not running in restricted mode
- Try running `osascript -e 'tell app "Music" to activate'` manually

## Roadmap

- [ ] Catalog search via Apple Music API ($99/yr dev account required)
- [ ] Add songs from catalog to library
- [ ] Cross-platform sync (export to Spotify, etc.)
- [ ] Progress bars and better UX

## License

MIT - See skill directory for license file.
