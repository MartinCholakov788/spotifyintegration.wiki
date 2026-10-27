<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Spotify Integration Mod</h1>
<p><strong>Music in your Minecraft, with no login.</strong></p>
<p>Spotify Integration Mod is a client-side Fabric mod that puts a good-looking, animated music player into Minecraft. It shows what is playing in <strong>Spotify</strong> (or any Windows media player), plays <strong>your own MP3, OGG, WAV and FLAC songs</strong>, shows <strong>synced lyrics</strong>, and lets you search for songs, all without a Spotify account, API key or developer app. Nothing to connect, nothing to sign in to.</p>

  |  
-- | --
Minecraft | 1.21.11, 26.1.2, 26.2 and 26.3 (one download per version, see Supported versions)
Loader | Fabric Loader 0.19.5 + Fabric API
Side | Client only (not needed on servers)
System | Windows 10 / 11 for reading Spotify and other players
License | MIT (bundled decoders are LGPL, see Privacy and limits)


<p>Use the Fabric API that matches your Minecraft version. <code>build.bat</code> finds the right Java and can install it.</p>
<h3>Notes for 26.x</h3>
<p>Minecraft 26.1 and newer have no obfuscation and draw their menus with a new system, so the 26.x downloads have their drawing code adapted. Nothing you see or set changes.</p>
<p><strong>26.3</strong> also reports keys as physical positions and mouse buttons as new numbers, so its key and click code was adapted. Keys you bound in the other versions may need rebinding once (Options &gt; Controls, or Settings &gt; Keys &amp; setup).</p>
<h3>Honest note</h3>
<p>These builds were checked against stand-ins for the game's code, not against the real game for every version. If a build fails, copy the lines with <code>error:</code> or <code>What went wrong:</code> and report them.</p>
<hr>
<h2>Changelog</h2>
<h3>1.4.0</h3>
<ul>
<li><strong>A new intro</strong> (about 5 seconds, drawn by the mod itself): a flight through asteroids into a star, a pen of light writing the signature of ZLORBIE788, then the mod name and a scan that reveals the player. Click or press a key to skip. <code>/music intro</code> replays it.</li>
<li><strong>Light on your computer:</strong> effects are made from small pictures drawn once on a background thread, then just placed and tinted. Nothing ever waits for them.</li>
<li><strong>Your own music, no Spotify needed:</strong> MP3, OGG, WAV and FLAC with the <strong>My music</strong> screen, queue, playlists, favourites and smart lists.</li>
<li><strong>Sound:</strong> 10-band equaliser with presets, gapless playback, crossfade, output device, resume.</li>
<li><strong>The game reacts to the music:</strong> ducking while chat arrives, on damage or loud events, and quieting Minecraft's own music.</li>
<li><strong>Experimental real-audio analysis for Spotify</strong>, with automatic fallback to the loudness meter and then to calm bars.</li>
<li><strong>Beat lock:</strong> the bars, lines, cover and glow keep the rhythm of the song. The cover pops a little harder on each beat.</li>
<li><strong>Song troubleshooter</strong> (<code>/music songs</code>, <em>Fix my songs</em>) explains why a file cannot be read. The mod now looks inside a file, not at its name. OGG files that used to fail are readable now.</li>
<li><strong>Stats have their own category</strong> in the settings, with achievements (14 goals) and a yearly recap.</li>
<li><strong>Mood themes</strong>, <strong>hotkeys that work in the game</strong> (numpad defaults), Windows <strong>media keys</strong>, a <strong>mini bar</strong>, <strong>lyrics for your own songs</strong>, <strong>share a song</strong>, <strong>profiles</strong>, <strong>safe mode</strong>.</li>
<li><strong>A new settings screen:</strong> seven groups, a search box, a live preview, an explanation under every option and a first-time tour.</li>
<li><strong>Nothing overlaps:</strong> headers measure the real width of their words and switch to shorter ones when space is tight.</li>
</ul>
<h3>1.3.2</h3>
<ul>
<li>New name: <strong>Spotify Integration Mod</strong>.</li>
<li>A brand new intro, the <strong>song-change toast</strong>, fade out when idle, the "Spotify not found" checklist, <strong>share your look as a text code</strong>, four more quick looks (nine in all), lyrics Romanize and Word timing, <strong>My playlists</strong>, and <strong>listening stats</strong>.</li>
</ul>
<h3>1.3.1</h3>
<ul>
<li>Fonts fixed (plain TrueType files, and a check that hides any font that does not load), the intro plays when you choose, five quick looks, a working Wave seek bar, and many small polish items.</li>
</ul>
<h3>1.3.0</h3>
<ul>
<li>A much more modern look (smooth rounded corners, soft shadows, five menu themes), nine fonts, a shapeable player panel, a better beat display, the cover trimmed into its box, many more animations, and the first intro.</li>
</ul>
<h3>1.2.3</h3>
<ul>
<li>Long lyric lines wrap instead of being cut with "...", lyrics inside the main player, and the cover always matches its frame.</li>
</ul>
<h3>1.2.2</h3>
<ul>
<li>Long lyric lines wrap onto a second row inside the card.</li>
</ul>
<h3>1.2.1</h3>
<ul>
<li>Lyrics inside the player card, the Classic look is the standard again, much more customizable lyrics, and a search that only shows songs that play directly.</li>
</ul>
<h3>1.2.0</h3>
<ul>
<li>Time-synced lyrics, the Sleek player screen, search that plays in your Spotify app, albums, and a cover fallback from the web.</li>
</ul>
<hr>
<p><em>Spotify Integration Mod is an independent fan-made mod. It is not made by, affiliated with or endorsed by Spotify or Mojang.</em></p></body></html><!--EndFragment-->
</body>
</html># Spotify Integration Mod

**Music in your Minecraft, with no login.**

Spotify Integration Mod is a client-side Fabric mod that puts a good-looking, animated music player into Minecraft. It shows what is playing in **Spotify** (or any Windows media player), plays **your own MP3, OGG, WAV and FLAC songs**, shows **synced lyrics**, and lets you search for songs, all without a Spotify account, API key or developer app. Nothing to connect, nothing to sign in to.

| | |
|---|---|
| **Minecraft** | 1.21.11, 26.1.2, 26.2 and 26.3 (one download per version, see [[Supported versions](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#supported-versions)](#supported-versions)) |
| **Loader** | Fabric Loader 0.19.5 + Fabric API |
| **Side** | Client only (not needed on servers) |
| **System** | Windows 10 / 11 for reading Spotify and other players |
| **License** | MIT (bundled decoders are LGPL, see [[Privacy and limits](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#privacy-and-limits)](#privacy-and-limits)) |

---

## Contents

- [[Installation](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#installation)](#installation)
- [[Getting started](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#getting-started)](#getting-started)
- [[The player](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#the-player)](#the-player)
- [[Your own music](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#your-own-music)](#your-own-music)
- [[Lyrics](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#lyrics)](#lyrics)
- [[Search](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#search)](#search)
- [[Settings guide](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#settings-guide)](#settings-guide)
- [[Stats and achievements](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#stats-and-achievements)](#stats-and-achievements)
- [[Hotkeys and commands](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#hotkeys-and-commands)](#hotkeys-and-commands)
- [[Troubleshooting](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#troubleshooting)](#troubleshooting)
- [[FAQ](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#faq)](#faq)
- [[Privacy and limits](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#privacy-and-limits)](#privacy-and-limits)
- [[Supported versions](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#supported-versions)](#supported-versions)
- [[Changelog](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#changelog)](#changelog)

---

## Installation

### What you need

- **Windows 10 or 11** (the mod reads what your music player is playing through Windows).
- **Minecraft** with the **Fabric** loader and **Fabric API** for your version.
- The **Spotify desktop app** (not needed if you only play your own songs).
- **Java** to build the mod once: Java 21 for Minecraft 1.21.11, **Java 25** for 26.1.2 / 26.2 / 26.3. `build.bat` finds Java for you and can install it.

Pick the download that matches your Minecraft version. See [[Supported versions](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#supported-versions)](#supported-versions).

### Step by step

1. **Extract the zip** to a normal folder, for example `C:\mods\zlorbies-spotify`, so that `build.bat` sits next to `gradlew.bat`.
2. **Double-click `build.bat`** (do not run it as administrator). It finds Java (and offers to install it if it is missing) and uses `C:\gradle-home` for its files.
   - It says **BUILD SUCCESSFUL** and opens the `dist` folder when the jar really exists.
   - It says **BUILD FAILED** otherwise. Copy the lines containing `error:` or `What went wrong:` when you ask for help.
3. **Take the jar from `dist`.** Never use the one with `-sources` in its name.
4. **Delete any older `zlorbies-spotify-*.jar`** from your mods folder, then put the new jar in:
   - Modrinth app: your profile > Mods > Add > From file, or
   - the folder `.minecraft\mods`.
5. Make sure **Fabric API** is installed for the same Minecraft version.
6. **Start Spotify** and press play on any song once, so Windows knows about it.
7. **Start Minecraft** (Fabric) and press **Right Alt**. The player opens.

There is nothing to log in to.

### Updating

Build the new version, delete the old `zlorbies-spotify-*.jar`, and drop in the new one. Your settings are kept and upgraded automatically.

### Uninstalling

Remove the jar from the mods folder. To also remove its data, delete the folder `config/zlorbies-spotify/`.

### If the build fails

- Make sure the folder path has no strange characters and that you extracted the whole zip.
- Make sure you are not running `build.bat` as administrator.
- Copy the lines with `error:` or `What went wrong:` and ask for help.

See also [[Troubleshooting](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#troubleshooting)](#troubleshooting).

---

## Getting started

### Your first minute

1. Start Spotify and play a song once.
2. Start Minecraft and press **Right Alt**. The player screen opens (the first time it may play a short opening animation; click or press a key to skip it).
3. Click **Lyrics** (or press **L**) to see the words next to the player.
4. Click **Search** to find a song, or **My music** to play your own songs.
5. Click the **gear** to open the settings. The first time you open them, a short tour shows the essentials. It never appears over the player.

### What each part is

| Part | What it is |
|---|---|
| **On-screen player** | The small card that stays on your game screen while you play. |
| **Player screen** | The big screen you open with Right Alt, with all the controls. |
| **Settings** | The gear in the player, or `/music settings`. Seven groups, a search box, and a short explanation under every option. |
| **My music** | Your own songs. See [[Your own music](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#your-own-music)](#your-own-music). |
| **Search** | Finds songs online and plays them in Spotify. See [[Search](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#search)](#search). |

### Nothing is showing?

When no song is found, the player shows a short checklist: is Windows supported, is the helper running, is Spotify open, did you play a song once. The first problem on the list tells you what to do. `/music fix` prints the same list in chat.

### Quick ways to change how it looks

- Settings > Look > **Quick looks**: nine one-click styles (Factory, Neon HUD, Clean, Glass, Retro, Vinyl, Mini, Stream and Cover).
- Settings > Player > **Move on screen**: drag the player where you want it, scroll to resize it.
- Settings > Look > **Motion**: turn the animations down or off.

Read on: [[The player](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#the-player)](#the-player), [[Settings guide](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#settings-guide)](#settings-guide).

---

## The player

### The on-screen player

A small card on your game screen showing the cover, title and artist, a progress line, and bars or lines that move with the beat.

- **Six styles:** Card, Compact, Vinyl, Minimal, Tall and Sleek.
- **When it shows:** always, as a pop-up when the song changes, or only while playing. It can fade out when idle and come back when the song changes or you point at it.
- **Look:** colours from the album art, your own colour, or rainbow; solid, glass, tinted, fade or no background; round or square corners; glow; spinning round cover; text shadow; a **high contrast** mode.
- **Animations:** a master switch for reduced motion, plus separate switches for the breathing glow, border comet, shine, aurora, light specks, corner brackets and parallax.
- **Mini bar:** a thin bar with the song and a progress line that appears when you press a hotkey and hides by itself.
- **Song-change toast:** a card with the cover, title and artist that slides in when a new song starts. You choose when it shows, the corner, how long it stays and its size.

Move and resize it with Settings > Player > **Move on screen** (drag; scroll = size; Shift+scroll = opacity; arrow keys nudge; `L` switches between the player and the lyrics).

### The player screen (Right Alt)

Opens the full player with the cover, a seek bar you can click or drag, shuffle, previous, play / pause, next, repeat, mute and a volume slider.

- **Classic** is the standard. **Sleek** takes the colours of the album, with a big cover, a wide seek bar and round controls. Choose in Settings > Player > Player screen.
- Hover the seek bar to see the time; the scroll wheel seeks.
- Click the **artist** to search them, click the **album** to see its songs.
- Lyrics can sit beside the player or under the song details (Settings > Player > Lyrics in the player: *Off*, *Remember* or *Always*).

#### Keys inside the player screen

| Key | Action |
|---|---|
| Space | Play / pause |
| Left / Right | Seek back / forward |
| Up / Down | Volume |
| M | Mute |
| S | Shuffle |
| R | Repeat |
| N | Next |
| B | Previous |
| L | Lyrics on / off |
| F | Like the song |
| / | Search |
| O | My music |
| Esc or Right Alt | Close |

### The beat display

Settings > Look > Beat and effects > **Beat display**: Mirror bars, Scope (a live line that scrolls), Wave, Dot matrix, Bars, Spectrum, Ring or Off. The bars, lines, glow and cover pulse with the music. See [[Settings guide](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#settings-guide)](#settings-guide) for *Follow the music*, *Reaction strength* and *Beat lock*.

### The opening animation

A short intro plays when you open the player (about 5 seconds). Settings > Look > Opening animation decides when: every time you open it, every time you join a world, once per Minecraft session, the first time ever, or never. Click or press a key to skip. `/music intro` replays it. With animations switched off it does not play.

---

## Your own music

You do not need Spotify to use the mod. It has its own decoders and sound engine, so your songs play whether or not Spotify is open.

### Add songs

1. Put **MP3, OGG, WAV or FLAC** files in `config/zlorbies-spotify/music/`. Subfolders are fine.
2. Open the folder quickly with the **Open music folder** button (Settings > My music) or `/music folder`.
3. Open **My music** (button in the player, key `O`, or `/music library`). New songs appear on their own; `/music rescan` looks again.

### The My music screen

- Instant **search** and **sort** (title, artist, album, newest), with covers.
- A **Queue** you can reorder by dragging, with *Play next* (`/music queue`, `/music playnext <words>`, `/music addqueue <words>`).
- Your own **playlists** and **Favourites** (the heart).
- Smart lists: **Most played**, **Recently added**, **Not played yet**.

### Which player is used

Settings > My music > **Your music folder**: *Automatic* (whatever is playing), *Spotify* or *My music*. `/music source auto|spotify|local` does the same. With nothing playing, the player shows a friendly "drop songs here" card.

### Sound

Settings > My music > Sound:

- A 10-band **equaliser** with presets: Flat, Bass boost, Vocal, Night, Treble, Rock, Electronic and Custom.
- **Gapless** playback and **crossfade**.
- An **output device** choice.
- **Resume**: it remembers the last song, position and volume.

### The game and your music

Settings > My music > While you play Minecraft: the music can lower ("duck") while chat arrives, when you take damage, or when something loud happens, and you can quiet Minecraft's own music while yours plays. Each one has its own switch and a level.

### Lyrics and tags for your songs

- The mod reads `.lrc` files next to a song, or lyrics stored in the song's tags.
- `/music lyrics fetch` fetches lyrics for the whole folder in the background (`/music lyrics stop` stops it).
- **Fix tags** (`/music fixtags`) fills in missing artists and covers from the internet. It never writes into your files.

### A song "could not be read"?

Use the **song troubleshooter**: click the red line in My music, press **Fix my songs** (Settings > My music), or type `/music songs`. It checks your folder and says in plain words what is wrong with each file and what to do. Typical causes:

- An **M4A / AAC** file that was only renamed to `.mp3`. Convert it to a real MP3 (or use OGG, WAV or FLAC). The mod looks at what is *inside* a file, not at its name.
- An **Opus** file (not supported yet).
- An empty or damaged file.
- A folder with nothing in it.

More in [[Troubleshooting](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#troubleshooting)](#troubleshooting).

---

## Lyrics

Time-synced lyrics follow the song line by line, on the game screen and inside the player screen.

### Using lyrics

- Click **Lyrics** in the player or press **L**. On the game screen: Settings > Lyrics > *Show lyrics on screen*, or `/music lyrics toggle`.
- The current line is highlighted. **Click any line to jump** to it.
- If the lyrics are early or late, use the **- / +** chips at the bottom of the lyrics panel (0.1 s each), or Settings > Lyrics > Timing.
- **Try again** looks the lyrics up again if none were found.

### Where lyrics come from

- **Spotify songs:** lrclib.net, a free, community-made lyrics service. The song title, artist, album and length are sent to look them up. Found lyrics are saved on your PC so each song is only looked up once. You can turn the online lookup off in Settings > Lyrics.
- **Your own songs:** `.lrc` files next to the song, or lyrics in the song's tags, or `/music lyrics fetch`.
- Songs without timed lyrics show plain text, or a note when none exist.

### Customizing

Settings > Lyrics has tabs for the basics, the lines and box, text, and colours.

- **Ready-made looks:** Karaoke, Subtitles, Minimal, Neon.
- **Line effects:** glow, sweep, pop, underline sweep, type it out.
- **Position and size:** where the lyrics sit, width, how many lines above and below (up to 6), colours, fade, motion and box style.
- **Inside the player card:** show the current line on the album line, on the artist + album rows, or on the top line (instead of NOW PLAYING).
- **Long lines:** wrap onto more rows, scroll, shrink or cut (your choice).
- **Romanize:** a second line that spells Cyrillic, Greek, Japanese kana and Korean in Latin letters. There is no true translation, and kanji and Chinese characters stay as they are.
- **Word timing:** highlights word by word when the lyrics carry word timing (rare on lrclib.net).

### Moving the lyrics

Settings > Player > **Move on screen**, then press `L` to switch between the player and the lyrics. Or `/music layout`.

---

## Search

Type a song, artist or album and the song plays in your Spotify app. No Spotify login is needed anywhere.

### Using it

- Press the **Search** button in the player, `/` inside the player, or type `/music search [words]`.
- Press Enter or click a result. You can also paste a **Spotify link**.
- `/music find <words>` plays the first match straight away.
- The **Lists** tab holds your own named playlists. Press **+** on any song to add it, then open a list to Play, Shuffle, Rename or Delete it. `/music lists` opens them.
- Click an album name in the player to see that album's songs. You can **like** songs, **save** albums and see your **history**.

### How it works

1. The search looks your words up in a **public music catalogue**: Deezer, with Apple Music's public search as the backup. Both are open to everyone and need no key.
2. When you pick a song, the mod asks the public **song.link** service which Spotify song matches it. The answer is saved on your PC so it is only asked once per song.
3. The mod hands that Spotify link to **your own Spotify app** (the same as clicking a Spotify link in a browser), waits until the song shows up in Windows, and presses play for you (Settings > Search > *Press play for me*).

So the music always plays in Spotify, with your account, your Premium and your volume. The mod never sees your account.

### Limits (the price of having no login)

- It **cannot read your real Spotify library**. Your Spotify playlists, saved songs and albums are not shown. *Liked*, *Saved* albums, *History* and *Lists* are the mod's own lists, stored on your PC.
- It cannot add songs to the Spotify queue or to Spotify playlists.
- Only songs that exist on Spotify are listed. The checking is done by song.link, which allows about 10 lookups a minute. The first results show at once, later ones can take a moment, and songs you looked up before are instant. A countdown means song.link asked for a break.
- Songs that exist only on Spotify (not on Deezer or Apple Music) cannot be found by name. Paste their Spotify link instead.
- If the Spotify app opens a song but does not start it, the mod presses play for you up to 3 times, then tells you.
- Searching, covers from the web and lyrics need an internet connection. Each can be switched off in Settings.

### Settings (Settings > Search)

- **Search in:** Deezer or Apple Music.
- **Only songs that play directly:** turn it off to see every result at once (a song that cannot be matched then opens a Spotify search page instead).
- **Cover from the web:** finds the album picture online when Windows gives none.
- **Press play for me:** starts the song for you.

---

## Settings guide

Open the settings with the **gear** in the player or `/music settings`. There is a **search box** that finds any option, sections you can fold, a live preview, and **a short explanation under every option**. `Ctrl+1` to `Ctrl+7` jump between the groups.

The first time you open the settings, a short **tour** shows the essentials. Settings > Keys & setup > *Quick tour* (or `/music tutorial`) starts it again.

### The seven groups

#### Look
How the player looks and moves.
- **Quick looks:** nine one-click styles: Factory, Neon HUD, Clean, Glass, Retro, Vinyl, Mini, Stream (clean for overlays) and Cover (the whole interface takes its colours from the album). They change only how it looks, never position, size, lyrics or keys.
- **Style and colour, What the player shows, Cover:** shapes, colours, fonts, which details are shown, and the cover (trim, zoom, round, circle, spin).
- **Beat and effects:** *Beat display* (Mirror bars, Scope, Wave, Dot matrix, Bars, Spectrum, Ring, Off), *Progress style*, beat pulse, breathing glow, border comet, shine, aurora, light specks, corner brackets, parallax.
- **Mood:** mood themes make colours and speed follow the energy of the song (calm songs soft and slow, loud ones bright and quick). It works for your own songs and for Spotify.
- **Motion:** the *Animations* master switch, *Animation speed*, *Follow the music*, *Reaction strength*, **Beat lock**, scrolling text and the song-change effect.
- **Fonts:** nine fonts (Inter, Poppins, Adventor, Narrow, Mono, Terminal, Serif, Script, Humanist) for the player, the lyrics and the menus, plus a *Vertical shift* slider.
- **Menu theme:** five interface themes (Midnight, Graphite, Ocean, Neon, Rose), the highlight colour and how round the controls are.
- **Opening animation:** when it plays, how fast, and *Replay*.
- **Share your look:** *Copy code* / *Paste code* (or `/music code`, `/music code paste`). A code starts with `SIM1:` and holds only the look, never your positions, keys or switches.

#### Player
Where it is, what it does, how it connects.
- **On screen:** position, size, *Move on screen*, when it shows, fade out when idle.
- **Mini bar**, **Player screen** (Classic or Sleek, lyrics in the player), **Controls** (seek and volume steps).
- **Spotify connection:** *Read from* (Spotify only or any player), *Reconnect*, and the helper status.
- **Song-change toast** and the **Help card**.

#### My music
Your own songs, sound and the game. See [[Your own music](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#your-own-music)](#your-own-music).
- Your music folder and *Fix my songs*, Sound (equaliser, gapless, crossfade, output device), media keys, what the game does to the music (ducking), lyrics and tags.
- **Spotify real-audio (experimental):** see below.

#### Lyrics
What the lyrics show and how they look. See [[Lyrics](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#lyrics)](#lyrics).

#### Search
Online search, covers from the web, history. See [[Search](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#search)](#search).

#### Stats
The numbers right now, achievements, your yearly recap, and where it is saved. See [[Stats and achievements](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#stats-and-achievements)](#stats-and-achievements).

#### Keys & setup
- **Keys:** every hotkey, with a *Clear* button. They also appear in Options > Controls > Spotify Integration Mod.
- **Profiles:** save your whole look, equaliser and hotkeys under a name and switch with one click (up to 20).
- **Tour and safe look:** *Quick tour*, and *Reset to safe look*, which puts the look back to something plain and reliable. Your positions, music, keys and profiles stay.

### How the bars follow the music

The bars, lines, glow and cover react to the loudness and beat of the song.

- **Spotify:** the helper reads the same live level meter that the Windows volume mixer shows for Spotify, many times a second. Nothing is recorded.
- **Your own songs:** the mod analyses the sound itself.
- **Beat lock** (Settings > Look > Motion): works out the tempo and keeps pulsing on the beat even when one hit is missed or late. It stays quiet for music without a steady beat.
- **Spotify real-audio (experimental)** (Settings > My music): listens to what your PC plays (Windows loopback) for a true spectrum. If it fails, or only hears silence, the mod falls back to the loudness meter by itself, and to calm animated bars if that hears nothing either. Switch it off and it is gone.
- The settings helper card says what is being followed right now (real audio, loudness meter or calm stand-in motion) and the tempo (BPM) it found.
- Turn *Reaction strength* up for quiet songs.

### Safe mode

If a part of the mod ever fails while drawing, it switches itself off, shows a red strip with the reason, and keeps the game running. *Reset to safe look* in Keys & setup puts the look back to something plain.

---

## Stats and achievements

Open them with Settings > **Stats** > *Open listening stats*, or `/music stats`. Stats count your own songs and Spotify songs.

### The stats screen

- **Overview:** this game, all time since you first installed it, a 14-day chart, top songs and top artists.
- **Achievements:** 14 goals, such as your first song, 10 / 100 / 1000 plays, 1 / 10 / 100 hours of listening, and streaks. A message tells you when you unlock one.
- **Recap:** the year in numbers, with a *Copy recap* button to share it.

### Settings > Stats

- **Counting:** switch counting off if you do not want your listening counted.
- **Achievements and recap:** open the pages above.
- **Your data:** stats are saved in the mod's config folder on your own PC (`config/zlorbies-spotify/stats.json` and `achievements.json`). They are never uploaded. You can reset them here.

---

## Hotkeys and commands

### Hotkeys

Change them in Settings > Keys & setup, or in Options > Controls > Spotify Integration Mod.

| Key | Default |
|---|---|
| Open the player | **Right Alt** |
| Play / pause | Numpad 5 |
| Next | Numpad 6 |
| Previous | Numpad 4 |
| Volume up / down | Numpad 8 / Numpad 2 |
| Mute | Numpad 0 |
| Like the song | Numpad + |
| Settings, hide / show the player, seek forward / back, shuffle, repeat, search, lyrics, My music, share | not set by default |

Windows **media keys** work too, also when Minecraft is in the background (Settings > My music > *Media keys*, with a status line and a *Try again* button). When you press a hotkey, the mini bar (if on) or the text above the hotbar shows what happened.

### Commands

Start with `/music` or `/spotify`.

#### Player
`open`, `settings`, `layout`, `hud`, `play`, `pause`, `toggle`, `next`, `prev`, `mute`, `shuffle`, `repeat`, `seek 1:23` / `seek +15` / `seek -15`, `forward`, `back`, `volume 40` / `volume +5`, `reconnect`

#### Songs and search
`search [words]`, `find <words>` (plays the first match), `like`, `lyrics [on|off|toggle]`, `lyrics fetch`, `lyrics stop`, `share` (copies "Artist - Title"), `share chat` (also puts it in the chat box)

#### Your music
`library`, `folder`, `rescan`, `source auto|spotify|local`, `queue`, `queue clear`, `playnext <words>`, `addqueue <words>`, `fixtags`, `fixtags stop`, `songs` (the song troubleshooter)

#### Other
`status` (what the helper reports), `help`, `fix` (the checklist), `stats`, `lists`, `toast` (test the toast), `intro` (replay the opening animation), `tutorial`, `code`, `code paste`

---

## Troubleshooting

Start with `/music fix` (a checklist) and `/music status` (what the helper reports). Settings > Player also shows the helper state.

| Problem | What to do |
|---|---|
| **"Waiting for Spotify"** | Start Spotify and press play. Then Settings > Player > **Reconnect**, or `/music reconnect`. |
| Nothing shows at all | Run `/music fix`. Check that you are on Windows 10 / 11, that Spotify (or another media player) is open, and that you played a song once. |
| Only Spotify is read | Settings > Player > *Read from*: set it to *Any player* to read others too. |
| **A song in My music "could not be read"** | Click the red line, or use *Fix my songs* / `/music songs`. It names the problem and the fix. See [[Your own music](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#your-own-music)](#your-own-music). |
| The bars or lines do not move with the music | Settings > Look > Motion: *Follow the music* must be on and *Animations* too. The settings helper card shows what is being followed. Turn *Reaction strength* up for quiet songs. |
| No cover art | With *Cover from the web* on (Settings > Search) the mod finds it online. The *Cover art* line in Settings > Player (or `/music status`) gives the reason otherwise. |
| Lyrics say "No lyrics found" | The song may not be on lrclib.net yet. **Try again** looks again. |
| Lyrics are early or late | Use the **- / +** chips in the lyrics panel, or Settings > Lyrics > Timing. |
| Search finds nothing / "Could not reach the music catalogues" | Check your internet connection. Try Settings > Search > *Search in* (Deezer or Apple Music). |
| The search list is short or empty | Only songs that exist on Spotify are shown, and checking takes a moment. A countdown means song.link asked for a break. Turn off *Only songs that play directly* to see every result. |
| Spotify opens a search page instead of the song | There was no exact match (only with that option off, or when song.link cannot be reached). Click the song in Spotify. |
| Volume does nothing | Volume changes the Spotify app's volume in the Windows mixer. Spotify must have played audio at least once. |
| Seek, shuffle or repeat do nothing | They depend on the player. During ads Spotify blocks most controls. |
| Something looks broken | The mod switches a failing part off by itself and shows a red strip with the reason. Settings > Keys & setup > *Reset to safe look* puts the look back to something plain. |
| A hotkey does nothing | Check Settings > Keys & setup for a clash or an unset key. Options > Controls also lists them. |
| The build fails | Copy the lines with `error:` or `What went wrong:`. See [[Installation](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#installation)](#installation). |

### Windows-only parts

The media keys, the real-audio capture, the loudness meter and the sound card were written without a Windows machine to test on. If one of them misbehaves, the status line in Settings says why and the rest of the mod keeps working.

### Files

All in `config/zlorbies-spotify/`. You can delete any of them; they are re-made when needed.

| File | What it holds |
|---|---|
| `config.json` | your settings (a `.bak` is kept) |
| `music/` | your own songs |
| `lyrics/` | saved lyrics |
| `library.json` | likes, saved albums, history |
| `playlists.json` | your lists |
| `stats.json`, `achievements.json` | listening stats and achievements |
| `profiles.json` | saved profiles |
| `spotify-links.json` | remembered song matches |
| `thumbs/`, `webcovers/` | pictures |

---

## FAQ

#### Do I need a Spotify account or Premium?
No login is needed anywhere in the mod. The music plays in your own Spotify app, with whatever account and plan you use there. The mod never sees your account.

#### Does it work without Spotify?
Yes. Play your own MP3, OGG, WAV or FLAC files. See [[Your own music](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#your-own-music)](#your-own-music).

#### Does it work on Mac or Linux?
Reading Spotify and other players is Windows only. The search, lyrics and your-own-music parts would work elsewhere, but the player reading would not.

#### Does it work on servers? Do others see it?
It is a client-side mod. Nothing is needed on the server, and other players do not see it.

#### Can it show my Spotify playlists or liked songs?
No. That needs a Spotify login, which this mod avoids on purpose. *Liked*, *Saved albums*, *History* and *Lists* are the mod's own lists, stored on your PC. See [[Search](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#search)](#search).

#### Can it add songs to my Spotify queue or playlists?
No, for the same reason.

#### Why does search only show some songs?
By default only songs that exist on Spotify are shown, so a click always plays. Turn off *Only songs that play directly* in Settings > Search to see everything.

#### Is anything recorded or uploaded?
No audio is recorded. Online services are used only for search (Deezer, Apple Music, song.link), lyrics (lrclib.net) and covers. Each can be switched off. See [[Privacy and limits](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#privacy-and-limits)](#privacy-and-limits).

#### Which formats can it play?
MP3, OGG (Vorbis), WAV and FLAC. M4A / AAC and Opus are not supported yet. A file that is really M4A but named `.mp3` is detected and explained by the song troubleshooter (`/music songs`).

#### How do I change the key that opens the player?
Settings > Keys & setup, or Options > Controls > Spotify Integration Mod. The default is **Right Alt**.

#### The intro is too long. Can I turn it off?
Yes. Settings > Look > Opening animation: choose *Never* (or when it should play). You can also skip it by clicking or pressing a key.

#### How do I make it lighter on my computer?
Turn *Animations* off or down in Settings > Look > Motion, or pick the Mini quick look. The mod draws its effects from small pictures made once at start-up, and never waits for them.

#### How do I share my look?
Settings > Look > **Copy code**. Others can use **Paste code**. A code holds only the look.

#### I broke my settings. How do I go back?
Settings > Keys & setup > *Reset to safe look*, or *Reset all*. Your positions, music, keys and profiles stay when you reset the look.

#### Which Minecraft versions are supported?
1.21.11, 26.1.2, 26.2 and 26.3. See [[Supported versions](https://claude.ai/chat/b6ebf171-baab-4426-8da0-e0724e6942cb#supported-versions)](#supported-versions).

---

## Privacy and limits

### What the mod does with your data

- **No login, no account, no key.** The mod never asks for your Spotify details and never sees them.
- **Reading what is playing:** a small hidden Windows PowerShell helper (`bridge.ps1`, bundled inside the jar) reads the Windows media session, the same information as the Windows media overlay, and sends your commands back. Nothing is installed.
- **Music level:** the helper reads the live level meter Windows shows in the volume mixer. Nothing is recorded. The optional real-audio mode listens to what your PC plays to analyse it; it is a switch and it is off unless you turn it on.
- **Stats, likes, lists and settings** are stored on your PC in `config/zlorbies-spotify/` and are never uploaded.

### What goes over the internet

Only when the matching feature is on, and each can be switched off in Settings:

| Feature | Service | What is sent |
|---|---|---|
| Search | Deezer, Apple Music (public search) | the words you typed |
| Matching a song to Spotify | song.link | the catalogue song you picked |
| Lyrics | lrclib.net | song title, artist, album and length |
| Covers from the web, fix tags | public catalogues | song title and artist |

Answers are saved on your PC so each song is only looked up once.

### Limits

- Windows 10 / 11 only for reading Spotify and other players.
- Cannot read your real Spotify library, playlists or queue (that needs a login).
- Volume changes the Spotify app's volume in the Windows mixer, so Spotify must have played audio at least once.
- Seeking, shuffle and repeat depend on the player; during ads Spotify blocks most controls.
- Search results depend on song.link, which allows about 10 lookups a minute.
- Opus and M4A / AAC files are not supported yet.

### Honest notes

The Windows-only parts (media keys, real-audio capture, sound card output, the loudness meter) were written without a Windows machine to test on.

### Licenses

- The mod: MIT (see `LICENSE`).
- To play MP3 and OGG without installing anything, the mod includes the source of two LGPL decoders, **JLayer** (MP3) and **JOrbis** (OGG). See `THIRD_PARTY_LIBRARIES.txt`.
- Bundled fonts: see `THIRD_PARTY_FONTS.txt`.

---

## Supported versions

There is one download per Minecraft version. All have the same features (version 1.4.0).

| Minecraft | Fabric Loader | Fabric API | Java to build |
|---|---|---|---|
| 1.21.11 | 0.19.5 | 0.141.6+1.21.11 | 21 |
| 26.1.2 | 0.19.5 | 0.146.1+26.1.2 | 25 |
| 26.2 | 0.19.5 | 0.161.0+26.2 | 25 |
| 26.3 | 0.19.5 | 0.164.0+26.3 | 25 |

Use the Fabric API that matches your Minecraft version. `build.bat` finds the right Java and can install it.

### Notes for 26.x

Minecraft 26.1 and newer have no obfuscation and draw their menus with a new system, so the 26.x downloads have their drawing code adapted. Nothing you see or set changes.

**26.3** also reports keys as physical positions and mouse buttons as new numbers, so its key and click code was adapted. Keys you bound in the other versions may need rebinding once (Options > Controls, or Settings > Keys & setup).

### Honest note

These builds were checked against stand-ins for the game's code, not against the real game for every version. If a build fails, copy the lines with `error:` or `What went wrong:` and report them.

---

## Changelog

### 1.4.0

- **A new intro** (about 5 seconds, drawn by the mod itself): a flight through asteroids into a star, a pen of light writing the signature of ZLORBIE788, then the mod name and a scan that reveals the player. Click or press a key to skip. `/music intro` replays it.
- **Light on your computer:** effects are made from small pictures drawn once on a background thread, then just placed and tinted. Nothing ever waits for them.
- **Your own music, no Spotify needed:** MP3, OGG, WAV and FLAC with the **My music** screen, queue, playlists, favourites and smart lists.
- **Sound:** 10-band equaliser with presets, gapless playback, crossfade, output device, resume.
- **The game reacts to the music:** ducking while chat arrives, on damage or loud events, and quieting Minecraft's own music.
- **Experimental real-audio analysis for Spotify**, with automatic fallback to the loudness meter and then to calm bars.
- **Beat lock:** the bars, lines, cover and glow keep the rhythm of the song. The cover pops a little harder on each beat.
- **Song troubleshooter** (`/music songs`, *Fix my songs*) explains why a file cannot be read. The mod now looks inside a file, not at its name. OGG files that used to fail are readable now.
- **Stats have their own category** in the settings, with achievements (14 goals) and a yearly recap.
- **Mood themes**, **hotkeys that work in the game** (numpad defaults), Windows **media keys**, a **mini bar**, **lyrics for your own songs**, **share a song**, **profiles**, **safe mode**.
- **A new settings screen:** seven groups, a search box, a live preview, an explanation under every option and a first-time tour.
- **Nothing overlaps:** headers measure the real width of their words and switch to shorter ones when space is tight.

### 1.3.2

- New name: **Spotify Integration Mod**.
- A brand new intro, the **song-change toast**, fade out when idle, the "Spotify not found" checklist, **share your look as a text code**, four more quick looks (nine in all), lyrics Romanize and Word timing, **My playlists**, and **listening stats**.

### 1.3.1

- Fonts fixed (plain TrueType files, and a check that hides any font that does not load), the intro plays when you choose, five quick looks, a working Wave seek bar, and many small polish items.

### 1.3.0

- A much more modern look (smooth rounded corners, soft shadows, five menu themes), nine fonts, a shapeable player panel, a better beat display, the cover trimmed into its box, many more animations, and the first intro.

### 1.2.3

- Long lyric lines wrap instead of being cut with "...", lyrics inside the main player, and the cover always matches its frame.

### 1.2.2

- Long lyric lines wrap onto a second row inside the card.

### 1.2.1

- Lyrics inside the player card, the Classic look is the standard again, much more customizable lyrics, and a search that only shows songs that play directly.

### 1.2.0

- Time-synced lyrics, the Sleek player screen, search that plays in your Spotify app, albums, and a cover fallback from the web.


---

*Spotify Integration Mod is an independent fan-made mod. It is not made by, affiliated with or endorsed by Spotify or Mojang.*