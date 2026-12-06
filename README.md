# Projection Team

Projection Team is offline worship presentation software for Windows, in the same family as EasyWorship, ProPresenter and FreeShow. One operator screen drives every output from the same live slide:

- **Live** (the main output): the full-screen audience slides on the projector. Its button is the last one at the right end of the toolbar.
- **Stage**: a confidence monitor with the current slide, the next slide, a clock, any countdown and a private stage message.
- **Stream**: a lower-third lyrics bar on green for chroma key in OBS or a video mixer.
- **NDI**: Main, Lower third and Stage sent over the network as NDI sources. The lower third has a real transparent background, so it needs no keying.

## Download

**[⬇ Download Projection Team for Windows](https://github.com/robertnarak/Projection-releases/releases/latest/download/ProjectionTeamSetup-1.7.0.exe)** · [All releases](https://github.com/robertnarak/Projection-releases/releases) · [Website](https://robertnarak.github.io/Projection-releases/)

| File | What it is |
| --- | --- |
| `ProjectionTeamSetup-1.7.0.exe` | The setup. Adds Projection Team to Program Files, the Start menu and the desktop. |
| `ProjectionTeam-1.7.0-x64.msi` | The same app as a plain Windows Installer package, for IT deployment. Earlier versions also update themselves from it. |
| `ProjectionTeam.exe` | A portable copy. Runs from any folder or USB stick without installing. |

### Requirements

- Windows 10 version 2004 (May 2020 update) or later, or Windows 11, 64-bit.
- Nothing else. .NET is built into the download, so there is no runtime to install.
- A second screen or projector for the audience output (a test window works without one).
- No codecs to install for MP4 (H.264) and WMV videos, which Windows already plays. Some other formats need a Store extension: see [Video formats](#video-formats).
- On **Windows N editions** (for example "Windows 11 Pro N"), install the free **Media Feature Pack** (Settings ▸ Apps ▸ Optional features) first. Without it, videos and cameras do not play.

Suggested hardware. These are guidelines, not measured limits, so rehearse on the real PC:

| | Lyrics, scripture, pictures, one output | Video backgrounds, several outputs, NDI |
| --- | --- | --- |
| Processor | 64-bit (x64) dual-core, about 2 GHz | Quad-core (Intel Core i5 8th gen, AMD Ryzen 5 or newer) |
| Memory | 4 GB | 8 GB or more |
| Graphics | DirectX 11 integrated graphics | Recent integrated or dedicated graphics with H.264 hardware decoding |
| Disk | 250 MB free | An SSD, with room for your videos |
| Screen | Operator screen at least 1280×720 | Operator screen plus a 1920×1080 projector or TV |
| Network | Only for updates and Bible downloads | Wired gigabit for NDI |

NDI uses the most processor time, because every NDI source is drawn in software at the chosen frame rate. ARM PCs are not supported.

### Install

1. Download `ProjectionTeamSetup-1.7.0.exe` and open it.
2. The setup is not code-signed yet, so Windows SmartScreen may say *"Windows protected your PC"*. Click **More info ▸ Run anyway**.
3. Click **Install**, then **Yes** when Windows asks for permission. **Options** picks another folder (the default is `C:\Program Files\Projection Team`). When it finishes, **Open Projection Team** starts it. After that, use the Start menu or the desktop shortcut.

### Updates

Projection Team checks for a new version about 10 seconds after it starts, and **Help ▸ Check for updates…** checks on demand. When there is one, a window shows what's new. **Update now** downloads it, checks it against the checksum GitHub publishes, closes Projection Team, installs it in the same folder and opens it again. Windows asks for permission to install. The portable `.exe` replaces itself the same way. **Later** asks again at the next start, and **Skip this version** stops asking about that version. Automatic updates start with version 1.1.0, so install a newer version by hand once if you have 1.0.0.

The update window never interrupts a service: while any output (main, stage, stream or NDI) is on, it waits until they are all off. It appears without taking the keyboard, so a key meant for the slides cannot start an update.

Running a newer setup by hand also upgrades the old version in place. To remove it, use **Settings ▸ Apps ▸ Projection Team ▸ Uninstall**. Your songs, themes and settings in `%APPDATA%\Projection` are kept.

## Optional extras

Some features use other software that is already on the PC, and switch themselves off when it isn't there:

| Feature | Needs |
| --- | --- |
| NDI output | NDI Tools or the free NDI runtime from [ndi.video](https://ndi.video/tools/). |
| PowerPoint slides | PowerPoint itself. Without PowerPoint, save the deck as PDF and add the PDF instead. |
| EasyWorship import, PDF slides | Nothing extra. They use `winsqlite3.dll` and `Windows.Data.Pdf`, which ship with Windows. |

## The screen

```
┌ Menu · toolbar: New Open Save | Song Import Scripture Media Text Slides Countdown Themes | Alert Stage msg Options ─ Stage Stream NDI Live ┐
├──────────────┬────────────────────────────┬────────────────────────────┤
│ SCHEDULE     │ PREVIEW   (theme ▾)        │ LIVE                       │
│ ♪ Song       │ slide thumbnails           │ slide thumbnails           │
│ 📖 Scripture │                            │                            │
│ 🖼 Media     │ Preview Output             │ Live Output                │
│              │ picture, title, n of N ‹ › │ picture, title, n of N ‹ › │
│ ▭ Slides     │ ⌄  Add to schedule   Go ▶  │ media controls             │
├──────────────┴────────────────────────────┴────────────────────────────┤
│ [Songs] [Scriptures] [Media] [Themes]   library, search and details    │
└ status bar: outputs, NDI receivers, messages, clock ───────────────────┘
```

Panels sit flush, divided by thin lines, with compact 12-point text so lists show more at once. Under each slide list, the **Preview Output** and **Live Output** strip shows a small picture of that screen, the item's title, **Slide n of N** and ‹ › buttons, so the slides keep most of the height. Drag the top edge of a strip up or down to make its picture bigger or smaller; the size is remembered. The ⌄ button (or **View ▸ Show preview screen / Show live screen**) folds a strip away.

The workflow matches other worship presentation software:

1. **Build the schedule.** Click a song, passage or media item in the library to see it in Preview. Double-click it, drag it onto the schedule, or click **Add to schedule**. You can also drag files straight from File Explorer onto the schedule: images, videos, song files, PDFs and PowerPoint decks.
2. **Preview, then go live.** Choose a slide in Preview and press **Go live** (F5 or Ctrl+Enter). The next schedule item loads into Preview automatically.
3. **Run the service.** Click live thumbnails or use the arrow keys, Space and Page Up/Down. At the end of an item, **Next** continues with the next schedule item.
4. **Control the screen.**
   - **Logo**, **Clear text** (keeps the background), **Black** and **Clear** sit in the toolbar.
   - **Alert** shows a banner to the audience, for example a nursery call.
   - **Stage msg** shows a note to the people on stage only.

## Songs

**Library.** The Songs tab is a sortable table (title, author, tags, CCLI number, last used), with a tag filter and search. Search covers the title, alternate title, author, lyrics, tags, CCLI number and song number. A search with several words matches only songs that contain all of them. Select several songs to add, export or delete them together.

**Editor.** It holds the details: title, alternate title, author, copyright, CCLI number, song number, key, tempo, tags and notes. The lyrics box has these tools:

- Section buttons insert a label.
- **Split slide** (Ctrl+Enter) breaks the slide at the cursor.
- **Tidy** cleans up pasted lyrics:
  - removes chords, chord-only lines and CCLI footers
  - understands `V1`, `C`, `[Chorus]` and `Verse 1:` labels
  - splits long sections to a maximum number of lines per slide.

The **arrangement** row sets the order (for example `V1 C V2 C B C`). Click a section chip to add it to the order. The editor warns when another song has the same title.

**Import** (toolbar **Import**, or File ▸ Import songs) opens a wizard. Pick the source, read the songs and review the list. Each song shows as new, duplicate or error, and you can preview its slides before importing.

Wizard options:

- **Duplicates:** skip, replace or keep both.
- **Title case:** convert ALL-CAPS titles.
- **Author:** take it from titles written as `TITLE-Author`.
- **Lines per slide:** regroup the slides.

| Source | Notes |
| --- | --- |
| **EasyWorship 6 and 7** | The wizard finds profiles in `C:\Users\Public\Documents\Softouch\Easyworship` on its own, or you can pick any `Databases\Data` folder. It reads `Songs.db` and `SongWords.db` read-only and never changes them. It keeps section labels, slide breaks, tags, copyright and CCLI numbers. |
| **OpenLyrics** (`.xml`) | Used by OpenLP, Quelea, FreeShow and others. Brings verse order, authors and themes (as tags). |
| **CCLI SongSelect** (`.txt`, `.usr`) | |
| **ChordPro** (`.cho`, `.chopro`, `.chordpro`, `.pro`) | Chords are removed. |
| **ProPresenter 4, 5 and 6** (`.pro4`, `.pro5`, `.pro6`) | |
| **Plain text** | One song per file; the first line is the title. |
| **Folder** | Every supported file in the folder and its subfolders. |

These formats are not supported: EasyWorship 2009 (its `.DB` files are Paradox) and ProPresenter 7 (`.pro`, protobuf). Export those from the program first, as text or OpenLyrics.

**Export.** File ▸ Export all songs, or right-click songs ▸ Export, writes OpenLyrics files for backup or moving to other software.

**Usage.** Going live with a song records it, at most once an hour per song, in `song-usage.csv`. **File ▸ Song usage report** exports a date range for CCLI reporting.

## Themes

The theme designer works like a small graphics editor:

- **Layers.** Rectangles, ellipses, lines, images and text, each one above or below the slide text. Layers can be hidden, locked, reordered, duplicated and deleted.
- **Canvas.** Drag to move, and use the handles to resize. Shift keeps the proportions and Alt turns snapping off. Layers snap to the centre, the edges, other layers and the safe area, and the arrow keys nudge by one unit.
- **Fills.** Solid or two-colour gradient at any angle, with stroke, rounded corners, opacity and rotation.
- **Text layers.** These can show live values: `{title}`, `{caption}`, `{clock}`, `{date}`, `{slide}`, `{count}` and `{countdown}`. Clocks and countdowns tick on the outputs.
- **Slide text.**
  - The text box can be placed and sized anywhere.
  - Text options: italic, all caps and line spacing.
  - Shadow colour and offset, and outline colour and width.
  - A rounded backdrop panel behind the words: one box around all lines, or **Behind each line**, a bar per line that starts and ends with that line's words, so short lines get short bars. The box or bars are filled with a colour, a gradient (second colour and angle), or a looping motion video, as if seen through them (the main output plays it; previews and the lower third show a still frame).
  - **Lyric style.** A second colour paints every other line. A gradient colour runs across each line (90° is top to bottom). Text in parentheses is drawn smaller, in the caption colour, which is the usual place for a translation.
  - **Entrance.** Cut, Dissolve, By line or By word. It plays when the live lyric changes and is finished in a fraction of a second, so Next and Space still move to the next slide. Thumbnails, the preview and the lower third show the finished words. With no lower-third theme chosen, the lower third uses the slide theme's typeface and colours on its plate; when that theme's box is set to Behind each line, it draws those bars instead of the plate.
- **Undo and redo.** Ctrl+Z and Ctrl+Y. A sample picker shows short lyrics, long lyrics and scripture.

### Demo themes

The app comes with 26 ready-made themes, in four folders on the Themes tab:

| Folder | Themes |
| --- | --- |
| Demo · Song screens | Aurora, Bold Worship, Line Bars, Sunset Glow, Minimal Light, Clean White, Neon Night, Framed, Camera Lyrics, Large Print |
| Demo · Scripture screens | Parchment, Night Reading, Modern Verse, Verse Card, Large Print Verse, Camera Verse |
| Demo · Song lower thirds | Classic Band, Line Bars, Gradient Bars, Clean Shadow, Left Plate, Light Card |
| Demo · Scripture lower thirds | Verse Banner, Verse Bars, Left Verse Card, Minimal Verse |

They are ordinary themes: edit, duplicate or delete them. They are added once, also to an existing library, and a demo you delete does not come back.

### Lower-third themes

A lower-third theme is drawn over the camera on the stream output and the NDI lower third. Its background is only a preview backdrop; the outputs show the green key or transparency there. Everything else works like a normal theme, so the text box, fonts, bars or box behind the text, and layers such as bands or accent lines all show on the stream.

- **Make one:** on the Themes tab, open **Lower thirds** and click New theme, or tick **Lower third** next to the name in the theme designer.
- **Use one:** in Settings, choose the **Song lower third** and **Scripture lower third**. During a service, the camera button in the Live panel's header switches the lower third for what is live. **Default for songs / scripture** on the Themes tab does the same for a selected lower-third theme.
- **Same as the slide theme** keeps the standard plate, which uses the slide's own theme.

Lower-third themes are left out of the big-screen theme lists (Preview theme box, Song themes, Scripture themes).

Themes made before layers existed look the same as before. **Export** saves a theme with its pictures and videos as one `.ptheme` file. **Import** adds the file on another PC.

## Service items

- **Scripture.** A **Second version** box shows another translation under each verse, for example for a bilingual congregation.
- **Background on a song.** Right-click a song, scripture, text or countdown item and choose **Set background**, or drop a picture or video onto that row. The words keep the theme. Dropping onto empty schedule space still adds a media item. A video background is decoded once: on the main output if it is open, otherwise on the NDI main feed, otherwise on the live monitor. The other screens show the theme colour (or its picture) with a Motion badge, so a laptop is not decoding the same file four times. Theme videos follow the same rule.
- **Presentations.** Add PDF or PowerPoint files with **Slides** or by dragging them in.
  - Each page becomes a picture slide, at the page's own shape (16:9, 4:3 or portrait), fitted inside 1920×1080.
  - PDFs work on every PC. PowerPoint files (`.pptx`, `.pptm`, `.ppt`, `.pps`, `.ppsx`, `.ppsm`, `.potx`, `.odp`) need Microsoft PowerPoint installed; without it, save the deck as PDF and add the PDF.
  - PowerPoint runs hidden and opens the file read-only. Hidden slides are skipped and slides keep their numbers from the deck. Animations, transitions, notes and embedded videos are not kept.
  - If PowerPoint does not answer within two minutes (usually a password or Protected View prompt nobody can see), the import stops with a message. Open the file in PowerPoint once, or save it as PDF.
  - Several files dropped at once are prepared one after another, in order.
  - Pages are cached in `%APPDATA%\Projection\Presentations`, so opening the same file again is instant. Pictures not used for 60 days are removed at start. If a schedule's pictures are missing but the original file is still there, they are made again.
- **Countdown.** Count down for a length of time (`5:00`) or until a time of day (`10:30`). Put `{countdown}` anywhere in the slide text. The countdown also shows on the stage display. It can move to the next item at zero.
- **Auto-advance and loop.** Right-click a schedule item and choose how many seconds each slide stays up. Choose **Loop** to start again after the last slide, as an announcement loop does. Choosing a slide by hand restarts the timer.

## Media

The Media tab holds **Videos**, **Images** and **Audio** (`.mp3`, `.wav`, `.wma`, `.m4a`, `.aac`, `.flac`, `.ogg`).

- **Folders.** Each type has its own folders, shown under it. **New folder** makes one under the type that is open. Drag tiles onto a folder to move them (only files of that type go in), or onto Videos, Images or Audio to take them out of a folder. Files dropped from File Explorer onto a folder are imported into it. Folders from earlier versions, which could hold mixed files, are split into a folder per type on the first start.
- **Audio plays under the screen.** Going live with an audio file keeps the lyrics or video on screen and plays the sound behind them. A chip in the Live header shows the track and its time, with a stop button. **Next** starts an audio item in the schedule and moves on to the item after it.
- **Media controls.** A bar under the live screen has play/pause, ±10 seconds, a position bar, repeat, mute, volume and speed, for the live video or the sound track. Ctrl+Space plays or pauses, and Ctrl+← / Ctrl+→ jump 10 seconds. The bar under Preview plays a video or audio item silently, so you can find a starting point; **Go live** then starts from there.
- **Right-click a video or audio file:**
  - **Edit…** clips it (start and end), and sets repeat, mute, volume and speed. For videos it also sets the aspect (Fit, Fill or Stretch) and a colour filter: black and white, sepia, warm, cool, faded or vivid, with brightness, contrast, saturation and a tint.
  - **Repeat**, **Mute** and **Aspect ratio** change those settings without opening the editor.
  - **Rename**, **File info…** (location, size, dates, length, picture size), **Show in File Explorer**, and **Replace file…** for a file that has moved. Replacing keeps the settings and updates the schedule.

  Settings belong to the file and apply wherever it plays. Badges on the tile show what is set. A video's sound plays from the main output only.

## Video formats

Videos play through Windows' own media player, so what plays depends on the codecs Windows has. The app accepts `.mp4`, `.m4v`, `.mov`, `.wmv`, `.avi`, `.mkv` and `.webm`.

| Format | Plays? |
| --- | --- |
| MP4, M4V or MOV with H.264 video and AAC audio | Yes, built into Windows. The safest choice. |
| WMV | Yes, built into Windows. |
| HEVC (H.265), as many phones record | Only with the paid HEVC Video Extensions from the Microsoft Store. Some PCs come with them. |
| AV1 | Only with the free AV1 Video Extension from the Microsoft Store. |
| MKV | Usually, when the video inside is H.264. |
| AVI | Only when Windows has the codec inside it (DivX and Xvid often are not). |
| WebM (VP8, VP9) | Unreliable, even with the Web Media Extensions. |
| ProRes and other editing formats | No. |

When a video cannot play, the status bar says so. If in doubt, convert it to MP4 (H.264), for example with HandBrake's "Fast 1080p30" preset, and test it on the service PC before the day.

## NDI

Turn NDI on with the **NDI** toolbar button or **Output ▸ NDI outputs**. The sources appear in OBS, vMix, Wirecast, TriCaster and NDI Studio Monitor under these names:

- `Projection Team - Main`
- `Projection Team - Lower third` (BGRA with real transparency)
- `Projection Team - Stage` (off by default)

**Settings** has the options:

- which outputs to send
- the source name
- 1080p or 720p
- 25, 29.97, 30, 50, 59.94 or 60 fps
- whether NDI starts with the app.

The status bar shows how many receivers are watching. Frames are drawn only when something changes, or while a video, clock or countdown is moving. Otherwise the last frame repeats once a second, so NDI costs very little when nothing changes. Audio is not sent.

## Keyboard

| Action | Key |
| --- | --- |
| Go live with preview | F5, Ctrl+Enter |
| Next / previous slide | → ↓ Space PgDn / ← ↑ PgUp |
| Jump to verse 1 to 9 | 1 – 9 |
| Jump to chorus, bridge, pre-chorus, tag, ending | C, B, P, T, E |
| Logo / Clear text / Black | F6 / F7 / F12 |
| Play / pause live video or audio | Ctrl+Space |
| Jump back / forward 10 seconds | Ctrl+← / Ctrl+→ |
| Clear everything | Esc |
| New / open / save schedule | Ctrl+N / Ctrl+O / Ctrl+S |
| Save schedule as | Ctrl+Shift+S |
| Search the library | Ctrl+F |
| Keyboard shortcuts | F1 |
| Edit song | F2 |
| Theme designer: undo / redo / duplicate / delete layer | Ctrl+Z / Ctrl+Y / Ctrl+D / Del |

When a library or schedule list has focus, the arrow keys move within that list. Click the live slides or any button (Black, Logo, an output toggle) to send the arrow keys and Space back to the live screen; Space never flips a toggle that has focus.

## Data

Everything lives in `%APPDATA%\Projection` (`C:\Users\<you>\AppData\Roaming\Projection`). **Help ▸ Open data folder** opens it.

| File or folder | Holds |
| --- | --- |
| `songs.json` | Songs |
| `library.json` | Themes, media and settings |
| `song-usage.csv` | Song usage |
| `Bibles\` | Imported Bibles |
| `Media\` | Media from imported themes |
| `Presentations\` | Cached presentation pages |
| `Thumbnails\` | Video still pictures for the media library |
| `error-log.txt` | Unexpected errors, for troubleshooting. The app keeps running after them. |

Saving runs in the background and every file is written atomically. Schedules save as `.pschedule` files, and an autosave of the current schedule comes back on the next launch.

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/robertnarak/Projection-releases/issues).

Before using the app in a service, rehearse on the actual PC and projector, especially with video and NDI.
