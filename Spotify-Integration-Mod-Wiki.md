# Spotify Integration Mod

**Music in your Minecraft, with no login.**

Spotify Integration Mod puts a good-looking, animated music player into Minecraft. It shows what is playing in **Spotify** (or any Windows media player), plays **your own MP3, OGG, WAV and FLAC songs**, shows **synced lyrics**, and lets you search for songs. You never need to sign in to anything: no Spotify login, no key, nothing to connect.

| | |
|---|---|
| **Minecraft** | 1.21.11, 26.1.2, 26.2 and 26.3 |
| **Needs** | Fabric Loader and Fabric API |
| **Works on** | Windows 10 and 11 |
| **Side** | Client only. Nothing is needed on a server, and other players do not see it. |

## Contents

- [What you get](#what-you-get)
- [Install](#install)
- [Your first minute](#your-first-minute)
- [The player](#the-player)
- [Your own music](#your-own-music)
- [Lyrics](#lyrics)
- [Search](#search)
- [Settings](#settings)
- [Stats and achievements](#stats-and-achievements)
- [Keys and commands](#keys-and-commands)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Privacy and limits](#privacy-and-limits)
- [Versions](#versions)

---

## What you get

- **An on-screen player** with the cover, title and artist, a progress bar, and bars and lines that move with the beat. The colours come from the album.
- **A full player screen** (press **Right Alt**) with all the controls, and lyrics next to it.
- **Your own music**: drop songs in a folder and get a library, queue, playlists, equaliser and more.
- **Lyrics** that follow the song line by line.
- **Search**: find a song, artist or album and play it in your Spotify app.
- **Listening stats**, achievements and a yearly recap.
- **Lots of ways to make it yours**: nine one-click looks, fonts, shapes, colours and effects.

## Install

**You need:** Windows 10 or 11, Minecraft with the **Fabric** loader, and **Fabric API** for your Minecraft version. The Spotify desktop app is needed only if you want to show Spotify (your own songs work without it).

1. Download the mod file (a `.jar`) that matches your Minecraft version.
2. Put it in your mods folder. In the Modrinth app: your profile > Mods > Add > From file. Or copy it into `.minecraft\mods`.
3. If you have an older `zlorbies-spotify` jar there, delete it first.
4. Make sure Fabric API is installed too.
5. Start Spotify and play any song once, so Windows knows about it.
6. Start Minecraft and press **Right Alt**. The player opens.

There is nothing to log in to.

**Only have the source files?** Unzip them to a normal folder and double-click `build.bat` (not as administrator). It finds or installs the Java it needs and puts the finished mod in a `dist` folder. Use the jar from `dist`, never the one with `-sources` in its name.

**Updating:** replace the old jar with the new one. Your settings are kept.
**Removing:** delete the jar. To also delete your data, delete the folder `config/zlorbies-spotify`.

## Your first minute

1. Start Spotify and play a song.
2. In Minecraft, press **Right Alt**. The player screen opens. The first time, a short opening animation may play. Click or press a key to skip it.
3. Click **Lyrics** (or press **L**) to see the words.
4. Click **Search** to find a song, or **My music** for your own songs.
5. Click the **gear** to open the settings. The first time, a short tour shows the essentials.

If nothing shows, the player displays a short checklist (Spotify open? song played once?). Type `/music fix` to see the same list in chat.

## The player

### On-screen player
A small card on your game screen.

- **Six styles:** Card, Compact, Vinyl, Minimal, Tall and Sleek.
- **When it shows:** always, as a pop-up when the song changes, or only while playing. It can fade out when idle.
- **Move and resize it:** Settings > Player > **Move on screen**. Drag it, scroll to resize.
- **Mini bar:** a thin bar that appears when you press a music key and hides by itself.
- **Song-change toast:** a card with the cover and title that slides in when a new song starts.

### Player screen (Right Alt)
The full player: cover, a seek bar you can click or drag, shuffle, previous, play / pause, next, repeat, mute and volume.

- Hover the seek bar to see the time. The scroll wheel seeks.
- Click the **artist** to search them, or the **album** to see its songs.
- **Classic** is the standard look. **Sleek** takes the colours of the album. Choose in Settings > Player.

| Key in the player | Action |
|---|---|
| Space | Play / pause |
| Left / Right | Seek back / forward |
| Up / Down | Volume |
| M | Mute |
| S | Shuffle |
| R | Repeat |
| N / B | Next / previous |
| L | Lyrics |
| F | Like the song |
| / | Search |
| O | My music |
| Esc or Right Alt | Close |

### Beat display and the opening animation
Settings > Look > **Beat display** offers Mirror bars, Scope, Wave, Dot matrix, Bars, Spectrum, Ring or Off. The opening animation (about 5 seconds) can play every time, when you join a world, once per session, the first time only, or never. Type `/music intro` to replay it.

## Your own music

You do not need Spotify for this. Your songs play whether or not Spotify is open.

**Add songs**
1. Put **MP3, OGG, WAV or FLAC** files in `config/zlorbies-spotify/music/`. Subfolders are fine.
2. Open that folder with the **Open music folder** button (Settings > My music) or `/music folder`.
3. Open **My music** (button in the player, key `O`, or `/music library`).

**In My music**
- Instant search and sorting (title, artist, album, newest), with covers.
- A **Queue** you can reorder by dragging, with *Play next*.
- Your own **playlists** and **Favourites** (the heart).
- Smart lists: **Most played**, **Recently added**, **Not played yet**.

**Sound** (Settings > My music): a 10-band equaliser with presets (Flat, Bass boost, Vocal, Night, Treble, Rock, Electronic, Custom), gapless playback, crossfade, output device choice, and it remembers your last song, position and volume.

**While you play Minecraft:** the music can lower itself when chat arrives, when you take damage or when something loud happens, and you can quiet Minecraft's own music while yours plays. Each one has its own switch.

**Lyrics for your songs:** the mod reads `.lrc` files next to a song, or lyrics stored in the song's tags. `/music lyrics fetch` fetches lyrics for the whole folder. `/music fixtags` fills in missing artists and covers from the internet. It never changes your files.

### A song says "could not be read"?
Click the red line in My music, press **Fix my songs** (Settings > My music), or type `/music songs`. It checks your folder and tells you in plain words what is wrong with each file. The usual causes:

- The file is really an **M4A / AAC** file that was only renamed to `.mp3`. Convert it to a real MP3 (or use OGG, WAV or FLAC).
- The file is **Opus**, which is not supported yet.
- The file is empty or damaged.
- The folder has nothing in it.

## Lyrics

- Click **Lyrics** or press **L**. The current line is highlighted. **Click any line to jump to it.**
- Lyrics early or late? Use the **- / +** buttons at the bottom of the lyrics panel (0.1 second each).
- **Try again** looks the lyrics up again if none were found.
- Songs without timed lyrics show plain text, or a note when none exist.

**Where they come from:** for Spotify songs, from lrclib.net, a free community lyrics service. The song title, artist, album and length are sent to look them up, and found lyrics are saved on your PC. For your own songs, from `.lrc` files, song tags, or `/music lyrics fetch`. You can turn the online lookup off in Settings > Lyrics.

**Customize:** Settings > Lyrics has ready-made looks (Karaoke, Subtitles, Minimal, Neon), line effects (glow, sweep, pop, underline, type it out), position, size, colours, how many lines show above and below, and what happens to long lines (wrap, scroll, shrink, cut). You can also show the current line inside the player card. *Romanize* spells Cyrillic, Greek, Japanese kana and Korean in Latin letters. Move the lyrics with Settings > Player > **Move on screen** (press `L` there to switch between player and lyrics).

## Search

Type a song, artist or album and it plays in your Spotify app. You can also paste a Spotify link.

- Open it with the **Search** button, `/` inside the player, or `/music search`.
- `/music find <words>` plays the first match right away.
- The **Lists** tab holds your own named playlists. Press **+** on any song to add it.
- You can like songs, save albums and see your history.

**How it works:** the search looks in a public music catalogue (Deezer, with Apple Music as a backup), finds the matching Spotify song, and hands it to your own Spotify app, which plays it with your account and volume. The mod never sees your account.

**Good to know (this is the price of having no login):**
- It cannot show your real Spotify playlists, saved songs or queue. *Liked*, *Saved albums*, *History* and *Lists* are the mod's own lists, stored on your PC.
- Only songs that exist on Spotify are listed. Checking takes a moment, and results you saw before are instant. Turn off *Only songs that play directly* in Settings > Search to see everything.
- Songs that exist only on Spotify cannot be found by name. Paste their Spotify link instead.
- Search, web covers and lyrics need an internet connection. Each can be switched off.

## Settings

Open them with the **gear** in the player or `/music settings`. Use the **search box** to find any option. Every option has a short explanation under it. `Ctrl+1` to `Ctrl+7` jump between the groups.

| Group | What is in it |
|---|---|
| **Look** | Nine quick looks (Factory, Neon HUD, Clean, Glass, Retro, Vinyl, Mini, Stream, Cover), shapes, colours, cover options, the beat display and effects, mood themes, motion, fonts, menu theme, the opening animation, and sharing your look as a text code |
| **Player** | Position, size and *Move on screen*, the mini bar, the player screen, the Spotify connection (*Reconnect*, *Read from*), the song-change toast, the help card |
| **My music** | Your music folder and *Fix my songs*, sound, what the game does to the music, lyrics and tags, Spotify real-audio |
| **Lyrics** | What the lyrics show and how they look |
| **Search** | Online search, covers from the web, history |
| **Stats** | Your listening stats, achievements and recap |
| **Keys & setup** | Hotkeys, profiles, the quick tour, *Reset to safe look* |

**Helpful options**
- **Quick looks** change the whole style with one click. They never change your position, size, lyrics or keys.
- **Animations** (Look > Motion) is a master switch. Turn it off for no movement at all.
- **Follow the music**, **Reaction strength** and **Beat lock** (Look > Motion) control the bars, lines, glow and cover. **Beat lock** keeps them pulsing on the beat even when one hit is missed. Turn *Reaction strength* up for quiet songs.
- **Mood themes** make colours and speed follow the energy of the song.
- **Fonts:** nine fonts for the player, the lyrics and the menus. **Menu themes:** Midnight, Graphite, Ocean, Neon and Rose.
- **Share your look:** *Copy code* and *Paste code* (or `/music code`). A code holds only the look, never your positions, keys or switches.
- **Profiles** save your whole look, equaliser and hotkeys under a name (up to 20) so you can switch with one click.
- **Reset to safe look** puts the look back to something plain if anything seems broken. Your positions, music, keys and profiles stay.
- **Safe mode:** if a part of the mod ever fails while drawing, it switches itself off, shows a red strip with the reason, and keeps the game running.

**How the bars know the music:** for Spotify the mod reads the same level meter that the Windows volume mixer shows (nothing is recorded). For your own songs it analyses the sound itself. An optional **Spotify real-audio (experimental)** switch in Settings > My music listens to what your PC plays for a more exact display, and switches itself back to the level meter if anything goes wrong. The settings show which one is being used right now, and the tempo (BPM) it found.

## Stats and achievements

Open them with Settings > **Stats** > *Open listening stats* or `/music stats`.

- **Overview:** this game, all time, a 14-day chart, top songs and top artists.
- **Achievements:** 14 goals, such as your first song, 10 / 100 / 1000 plays, 1 / 10 / 100 hours, and streaks. A message tells you when you unlock one.
- **Recap:** the year in numbers, with a *Copy recap* button.

In Settings > Stats you can switch counting off or reset everything. Your stats are saved on your PC and never uploaded.

## Keys and commands

### Hotkeys
Change them in Settings > Keys & setup or in Options > Controls > Spotify Integration Mod.

| Action | Default |
|---|---|
| Open the player | **Right Alt** |
| Play / pause | Numpad 5 |
| Next / previous | Numpad 6 / Numpad 4 |
| Volume up / down | Numpad 8 / Numpad 2 |
| Mute | Numpad 0 |
| Like the song | Numpad + |
| Seek, shuffle, repeat, search, lyrics, My music, share, settings, hide the player | not set (you can set them) |

Windows **media keys** work too, even when Minecraft is in the background (Settings > My music > *Media keys*).

### Commands
Start with `/music` (or `/spotify`).

- **Player:** `open`, `settings`, `layout`, `hud`, `play`, `pause`, `toggle`, `next`, `prev`, `mute`, `shuffle`, `repeat`, `seek 1:23` / `seek +15` / `seek -15`, `forward`, `back`, `volume 40` / `volume +5`, `reconnect`
- **Songs and search:** `search [words]`, `find <words>`, `like`, `lyrics [on|off|toggle]`, `lyrics fetch`, `lyrics stop`, `share`, `share chat`
- **Your music:** `library`, `folder`, `rescan`, `source auto|spotify|local`, `queue`, `queue clear`, `playnext <words>`, `addqueue <words>`, `fixtags`, `fixtags stop`, `songs`
- **Other:** `status`, `help`, `fix`, `stats`, `lists`, `toast`, `intro`, `tutorial`, `code`, `code paste`

## Troubleshooting

Start with `/music fix` (a checklist) and `/music status` (what the mod reports).

| Problem | What to do |
|---|---|
| Says **"Waiting for Spotify"** | Start Spotify and press play, then Settings > Player > **Reconnect** (or `/music reconnect`). |
| Nothing shows | Run `/music fix`. Check that Spotify (or another media player) is open and that you played a song once. |
| You want other players too | Settings > Player > *Read from* > *Any player*. |
| **A song "could not be read"** | Click the red line in My music, or type `/music songs`. It explains the problem and the fix. |
| Bars and lines do not move | In Settings > Look > Motion, make sure *Animations* and *Follow the music* are on. Raise *Reaction strength* for quiet songs. |
| No cover art | Turn on *Cover from the web* in Settings > Search. The *Cover art* line in Settings > Player says why otherwise. |
| "No lyrics found" | The song may not be on lrclib.net yet. Press **Try again**. |
| Lyrics early or late | Use the **- / +** buttons in the lyrics panel. |
| Search finds nothing | Check your internet connection. Try Settings > Search > *Search in* (Deezer or Apple Music). |
| Search list is short | Only songs that exist on Spotify are shown. Turn off *Only songs that play directly* to see all. |
| Spotify opens a search page | No exact match was found. Click the song in Spotify. |
| Volume does nothing | Volume changes the Spotify app's volume in Windows. Spotify must have played sound at least once. |
| Seek, shuffle or repeat do nothing | They depend on the player. During ads Spotify blocks most controls. |
| A hotkey does nothing | Check Settings > Keys & setup for an unset key or a clash. |
| Something looks broken | Use **Reset to safe look** in Settings > Keys & setup. |

**Windows-only features** (media keys, real-audio, the level meter, sound output) were written without a Windows machine to test on. If one misbehaves, the status line in Settings says why, and the rest of the mod keeps working. If something is still wrong, report it on this project's Issues page.

**Files** are in `config/zlorbies-spotify/`. You can delete any of them and they are made again when needed: `config.json` (settings), `music/` (your songs), `lyrics/`, `library.json` (likes, saved albums, history), `playlists.json`, `stats.json`, `achievements.json`, `profiles.json`.

## FAQ

**Do I need a Spotify account or Premium?**
No login is needed anywhere in the mod. Music plays in your own Spotify app with whatever account you use there.

**Does it work without Spotify?**
Yes. Play your own MP3, OGG, WAV or FLAC files.

**Mac or Linux?**
Showing Spotify and other players works on Windows only. Search, lyrics and your own music do not depend on that.

**Does it work on servers? Do others see it?**
It is client-side only. Nothing is needed on the server and others do not see it.

**Can it show my Spotify playlists or liked songs?**
No. That needs a Spotify login, which this mod avoids on purpose. It keeps its own lists on your PC.

**Which formats can it play?**
MP3, OGG, WAV and FLAC. M4A / AAC and Opus are not supported yet.

**How do I change the key that opens the player?**
Settings > Keys & setup, or Options > Controls. The default is **Right Alt**.

**The opening animation is too long.**
Settings > Look > Opening animation > *Never*. You can also skip it with a click or a key.

**How do I make it lighter on my PC?**
Turn *Animations* down or off in Settings > Look > Motion, or pick the **Mini** quick look.

**How do I share my look?**
Settings > Look > **Copy code**. Others use **Paste code**.

**How do I undo my changes?**
Settings > Keys & setup > *Reset to safe look*.

## Privacy and limits

**Your data:** the mod never asks for your Spotify details. Stats, likes, lists and settings are stored on your PC and never uploaded. It reads what is playing from Windows (the same information as the media overlay you see when you press a volume key). No audio is recorded.

**What goes over the internet**, only when the feature is on and each can be switched off:

| Feature | Service | What is sent |
|---|---|---|
| Search | Deezer, Apple Music | The words you typed |
| Matching to Spotify | song.link | The song you picked |
| Lyrics | lrclib.net | Song title, artist, album and length |
| Web covers, fix tags | Public catalogues | Song title and artist |

**Limits**
- Windows 10 and 11 only for reading Spotify and other players.
- It cannot read your real Spotify library, playlists or queue.
- Volume changes the Spotify app's volume in the Windows mixer.
- During ads, Spotify blocks most controls.
- Search results depend on a free service that allows about 10 lookups a minute.
- Opus and M4A / AAC files are not supported yet.

**Licenses:** the mod is MIT licensed. To play MP3 and OGG without installing anything, it includes two LGPL decoders (JLayer and JOrbis). The bundled fonts have their own licenses. This is an independent fan-made mod, not made by or affiliated with Spotify or Mojang.

## Versions

| Minecraft | Fabric Loader | Fabric API |
|---|---|---|
| 1.21.11 | 0.19.5 | 0.141.6+1.21.11 |
| 26.1.2 | 0.19.5 | 0.146.1+26.1.2 |
| 26.2 | 0.19.5 | 0.161.0+26.2 |
| 26.3 | 0.19.5 | 0.164.0+26.3 |

All versions have the same features. On 26.3, keys you set in another version may need setting once more (Options > Controls).

### What's new in 1.4.0
- A new opening animation.
- **Your own music** with the My music screen, queue, playlists, equaliser, gapless and crossfade.
- The game can lower the music for chat, damage and loud events.
- **Beat lock**: bars, lines, cover and glow keep the rhythm of the song.
- **Song troubleshooter** that explains why a file cannot be read. OGG files that failed before now work.
- **Stats** in their own settings group, with 14 achievements and a yearly recap.
- Mood themes, numpad hotkeys, Windows media keys, a mini bar, lyrics for your own songs, sharing a song, profiles and safe mode.
- A new settings screen with seven groups, a search box, a live preview, an explanation under every option and a first-time tour.

### Earlier versions
- **1.3.2:** new name; song-change toast; fade when idle; the "Spotify not found" checklist; share your look as a code; more quick looks; Romanize; playlists in Search; listening stats.
- **1.3.1:** fonts fixed; you choose when the intro plays; quick looks; working Wave seek bar.
- **1.3.0:** a much more modern look; nine fonts; a shapeable panel; a better beat display; more animations.
- **1.2.x:** lyrics inside the player, wrapping long lines, customizable lyrics, search that only shows songs that play.
- **1.2.0:** synced lyrics, the Sleek player screen, search that plays in Spotify, albums, web covers.