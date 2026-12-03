<p align="center"><img src="icon.png" width="96" alt="Tunedeck icon"></p>

# Tunedeck

A desktop music player for Windows that puts your own music files, your CDs and YouTube Music in one place.

## Download

**[⬇ Latest release](https://github.com/Ozmao/tunedeck-releases/releases/latest)**

Download `Tunedeck-<version>-windows.zip`.

- Unzip it anywhere, for example to `%LocalAppData%\Programs\Tunedeck`, and run `Tunedeck.exe`. Nothing to install. It needs 64-bit Windows 10 or 11.
- Keep `yt-dlp.exe` next to `Tunedeck.exe`. Tunedeck uses it to play YouTube Music tracks.
- The exe isn't code-signed yet, so Windows SmartScreen may warn the first time. Click **More info → Run anyway**.
- Your library, playlists and settings are kept in `%APPDATA%\Tunedeck`. CD rips go to `Music\Tunedeck` unless you pick another folder.
- Tunedeck doesn't update itself yet. To update, download the new zip and replace the old files.

## What it does

- **Your music files:** add your music folders and Tunedeck reads them into a library of songs, albums and artists. **Rescan folders** picks up new files.
- **YouTube Music:** search it, play tracks next to your own files, and start a radio from what's playing. Sign in (optional) to see your liked songs, history, playlists and albums. A YouTube Music playlist can be saved as a Tunedeck playlist.
- **Rip CDs:** put in an audio CD and Tunedeck looks it up on MusicBrainz (title, artist, year, track names and cover). Fix anything by hand, then rip it to tagged FLAC files that go straight into your library.
- **Playlists and likes** for all of it, local and YouTube tracks mixed.
- **A queue** with play next, shuffle and repeat.
- **Themes** to pick from in Settings.

## Signing in to YouTube Music

Tunedeck signs in with your browser's YouTube Music cookie. **Settings → YouTube Music account** walks you through copying it, or you can import a `cookies.txt` file. The cookie stays on your PC.

## If YouTube tracks stop playing

YouTube changes often. Go to **Settings → YouTube playback** and press **Update yt-dlp**. That usually fixes it.

## Source code

Tunedeck is free software under the [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html) license. Every release has the full source code attached as `Tunedeck-<version>-source.zip`. Build it with `cargo build --release`.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Ozmao/tunedeck-releases/issues).
