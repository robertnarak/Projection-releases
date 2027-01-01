# New Projection

New Projection is offline worship presentation software for Windows, in the same family as EasyWorship, ProPresenter and FreeShow. One operator screen drives every output from the same live slide:

- **Audience** (the main output): the full-screen audience slides on the projector. Its switch is the last one at the right end of the toolbar.
- **Stage**: a confidence monitor with the current slide, the next slide, a clock, any countdown and a private stage message.
- **Stream**: a lower-third lyrics bar for OBS or a video mixer: on green for a chroma key, on black for a luma key, or as fill and key on two screens for a linear key (any colour, any opacity).
- **NDI®**: Main, Lower third and Stage sent over the network as NDI sources. The lower third has a real transparent background, so it needs no keying.
- **Phone remote**: run the service from an Android phone, iPhone or tablet on the same Wi‑Fi. Nothing to install on the phone.
- **Extra screens**: optional lobby, overflow or alternate-lyrics outputs. Add them in **Options › Extra screens** and turn each one on from the **Live** menu. The Stage, Stream, NDI and Audience switches stay as they are.

New installations show Stream and Audience on the toolbar. To show Stage, open **Options › Stage and alerts**. To show or hide Stream and NDI independently, open **Options › Stream and NDI**. These switches also control the choices beside the live preview. With NDI visible, each selected NDI output gets its own preview. Hiding a control leaves its output running. Use the **Output** menu to start or stop it.

## Download

**[⬇ Download New Projection for Windows](https://github.com/robertnarak/Projection-releases/releases/latest/download/ProjectionTeamSetup-1.17.0.exe)** · [Website](https://robertnarak.github.io/Projection-releases/)

| File | What it is |
| --- | --- |
| `ProjectionTeamSetup-1.17.0.exe` | The setup. Adds New Projection to Program Files, the Start menu and the desktop. |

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

1. Download `ProjectionTeamSetup-1.17.0.exe` and open it.
2. The setup is not code-signed yet, so Windows SmartScreen may say *"Windows protected your PC"*. Click **More info ▸ Run anyway**.
3. Click **Install**, then **Yes** when Windows asks for permission. **Options** picks another folder (the default is `C:\Program Files\New Projection`). When it finishes, **Open New Projection** starts it. After that, use the Start menu or the desktop shortcut.
4. If the PC has no NDI runtime yet, the setup also opens NDI's own runtime installer (free, for the NDI outputs). Accept its licence and click through it. If you cancel it, New Projection still installs and NDI stays off.

The setup installs a normal folder of files, and everything else the app needs comes with it (it brings its own .NET). Songs, themes and settings live in `C:\Users\Public\Documents\Projection Team`, not in the install folder.

### Updates

New Projection checks for a new version about 10 seconds after it starts, and **Help ▸ Check for updates…** checks on demand. When there is one, a window shows what's new. **Update now** downloads it, checks it against the checksum GitHub publishes, closes New Projection, installs it in the same folder and opens it again. Windows asks for permission to install. A portable `.exe` from an earlier release opens the release page instead: download the setup there. **Later** asks again at the next start, and **Skip this version** stops asking about that version. Automatic updates start with version 1.1.0, so install a newer version by hand once if you have 1.0.0.

The update window never interrupts a service: while any output (main, stage, stream or NDI) is on, it waits until they are all off. It appears without taking the keyboard, so a key meant for the slides cannot start an update.

Running a newer setup by hand also upgrades the old version in place. To remove it, use **Settings ▸ Apps ▸ New Projection ▸ Uninstall**. Your profiles in `C:\Users\Public\Documents\Projection Team` are kept.

## Optional extras

Some features use other software that is already on the PC, and switch themselves off when it isn't there:

| Feature | Needs |
| --- | --- |
| NDI output | The NDI runtime. The setup installs it when it is missing, or install NDI Tools or the free NDI runtime from [ndi.video](https://ndi.video/tools/). |
| Videos and sound | Windows' Media Feature Pack, which "N" editions of Windows leave out: **Settings ▸ System ▸ Optional features ▸ Media Feature Pack**. The status bar says so when it is missing. |
| PowerPoint slides | PowerPoint itself. Without PowerPoint, save the deck as PDF and add the PDF instead. |
| EasyWorship import, PDF slides | Nothing extra. They use `winsqlite3.dll` and `Windows.Data.Pdf`, which ship with Windows. |

## The screen

```
┌ Menu · toolbar: New▾ Open▾ Save | Remote▾ | Message▾ Options | Transition Logo Clear text Black | Stage Stream NDI Audience ┐
├──────────────┬────────────────────────────────┬────────────────────────┤
│ SCHEDULE     │ PREVIEW  title  (theme ▾) ⌄    │ LIVE  title            │
│ ♪ Song       │                                │ ┌────────────────────┐ │
│ 📖 Scripture │ slide cards, the main          │ │  live screen       │ │
│ 🖼 Media     │ work surface                   │ └────────────────────┘ │
│ ▭ Slides     │                                │ title, n of N      ‹ › │
│              │ QUEUED picture, n of N     ‹ › │ media controls         │
├──────────────┴────────────────────────────────┤ live slides            │
│ [Songs] [Scriptures] [Media] [Presentations] [Themes] │ (ON AIR marked)        │
└ status bar: outputs, NDI receivers, messages, clock ───────────────────┘
```

The middle of the window is the slide canvas: the item you are preparing, as cards big enough to read. The schedule sits at its left and the library under both, so you can browse while you prepare. The **on-air column** on the right runs the full height: the live screen at the top, as wide as the column, then the live slides. The slide on the screen has a red ring and an **ON AIR** tag, a selected preview slide has a purple ring, and keyboard focus is a separate dashed ring.

Drag the edge of the on-air column to make it wider or narrower, and the grip under the live screen to make the picture shorter; both are remembered. The ⌄ button at the top of each panel (or **View ▸ Show preview screen / Show live screen**) folds the queued strip or the live screen away.

**Shrink the schedule or the library** with the arrow at the end of its header, or with **View ▸ Show schedule** and **Show library**. The slides get the room, and the choice is remembered. The schedule becomes a strip at the side: click it to open it, or drop a song or file on it. The library becomes its row of tabs: click one, or press Ctrl+F, to open it for a moment. It shrinks again soon after you add something to the schedule or click elsewhere. It stays open while you work in it, and when you open it with the arrow. Esc closes a library that is open for a moment; only the next Esc clears the live screen.

**A−** and **A+** in the preview's header make its slide list smaller or larger, from 80% to 200%, in every view. The number between them goes back to 100%. Only this list changes, never the live list or a screen. In a narrow window, use **View ▸ Text size in preview**.

**Move the panels.** Choose **View ▸ Lock layout** to unlock them. Small handles appear, and a bar says what you can do. Drag a panel by its name, or the library by its tabs, and drop it where a place lights up: the schedule and the preview change sides, the library goes above or below them, and Live goes to the left or the right. What is on the screens never changes. Click **Done, lock layout** or press Esc when you are finished; only the next Esc clears the live screen. **View ▸ Reset layout** puts every panel back in its first place and size and opens the ones you shrank. The places are remembered, and the layout is locked again each time the program starts. Double-click a border between two panels to put it back, locked or not.

**Section labels.** In the Ledger, Summary and List views, a small coloured label names each slide's section: Verse 1, Chorus, Bridge. In Ledger it stands beside the first slide of the section, with a thin line between sections. In a narrow panel, or when the name is long, it stands above the words.

**Extra screens.** **Options › Extra screens**, or **Output › Extra screens…**, can add up to four more outputs, such as a lobby TV or an overflow projector. Each one has a name, a display, and what it shows: the same as Audience, the live slide in another song and scripture theme, or its own loop of announcement slides or a picture or video. A loop keeps playing when you press Logo, Clear text or Black. In a Theme box, type part of a name to shorten the list. Turn an extra screen on or off from **Live**. Right-click a theme and choose **Default for extra screen** to set that extra screen’s look: a screen that follows live uses the theme for songs and scripture, and a loop uses it for its slides. A screen that was the same as Audience switches to **Follow live, other look**. The submenu lists extra screens already added, and is hidden when none exist. Right-click a picture or video in **Media** and choose **Play on extra screen** to send that file to one of those screens: it becomes the screen’s own loop, and the output turns on if it was off. With none added, the operator window is unchanged.

**When a screen or a camera drops out.** A projector or TV that is unplugged or switched off closes its output, and a red note in the status bar names it. The output comes on again by itself when the same display is back. Click the note to leave it off. A camera that stops sending pictures is opened again until it answers, and the status bar shows its name for as long as it is gone.

**The computer stays awake.** While an output is on, Windows doesn't turn the displays off, start the screen saver, lock or go to sleep by itself, however long nobody touches the computer. This holds for Audience, Stage, Stream, the extra screens and their test windows, and for NDI while a receiver is connected. It ends with the last output. Closing the lid or choosing Sleep still works as usual. On battery, newer laptops may go to sleep all the same, so keep the charger plugged in. In an administrator's terminal, `powercfg /requests` lists New Projection under DISPLAY and SYSTEM meanwhile.

**The app goes first.** While an output is on, New Projection runs ahead of ordinary programs such as OBS or a browser. When the processor is fully busy, the screens and your key presses wait less. The Task Manager then shows its priority as **Above normal**, and a priority you chose there yourself stays. This cannot make up for a laptop that slows itself down under load. So keep the charger plugged in, set **Power mode** to **Best performance** in Windows (Settings › System › Power & battery), and put the laptop on a hard surface where air gets below it. On the laptop used for the tests, the processor then ran more than twice as fast under load, and a video that had stopped again and again was smooth. Also close what you don't need during a service. In OBS, tick **Use hardware decoding when available** for each video, and switch off the videos that nobody sees.

Use the screen button in the Live panel's header or the icons beside the picture to watch **Audience**, **Stream**, **NDI Main**, **NDI Lower third** (NDI LT), **NDI Stage**, **Stage** or an extra screen. Selecting a preview leaves the outputs unchanged. A tag beside LIVE identifies the selected output when you switch away from Audience.

Stream and NDI show their own cameras even when both are running. Without a camera, Stream shows its green or black key colour, or a checkerboard for fill and key. NDI Lower third shows its transparent areas over a checkerboard. You can preview a feed with its output off. Switch to **Thumbnails** in the screen menu to compare feeds side by side.

Every window, editor and dialog uses the same graphite palette in dark mode and the same light greys in light mode. The app is set in [Inter](https://rsms.me/inter/), a clean Swiss-style typeface in the Helvetica tradition. It is built into New Projection under the SIL Open Font License, so it needs no installing, and new themes, layers, countdowns and presentations start in it too. Themes you already have keep their own fonts. An editor bigger than the screen opens shrunk to fit it.

**New ▾** asks what to start: a new schedule (Ctrl+N), a new song, or a new presentation. **Open** opens a schedule straight away; the arrow beside it lists the last eight schedules and ends with **Browse from this computer…**.

The workflow matches other worship presentation software:

1. **Build the schedule.** Click a song, passage or media item in the library to see it in Preview. Double-click it, drag it onto the schedule, or click **Add to schedule** (the Songs Library toolbar, and the **+** button on Scriptures). Clicking a passage in the schedule also moves the Scriptures panel to that translation, chapter and verses (the tab you are on stays). You can also drag files straight from File Explorer onto the schedule: images, videos, song files, PDFs and PowerPoint decks.
2. **Preview, then go live.** Choose a slide in Preview and press F5 or Ctrl+Enter, or double-click the slide. The next schedule item loads into Preview automatically; to stay on the item that went live instead, right-click the schedule and untick **Queue Next Item After Going Live**.
3. **Run the service.** Click live thumbnails or use the arrow keys, Space and Page Up/Down. At the end of an item, **Next** continues with the next schedule item.
4. **Control the screen.**
   - **Logo**, **Clear text** (keeps the background) and **Black** sit in the toolbar. **Esc** (or **Live ▸ Clear all**) takes everything off the screen.
   - Logo, Clear text and Black stay on until you press them again. Whatever you send live in the meantime waits behind them, and the status bar says so. Double-click a slide in the Live panel to turn them all off and show it.
   - **Options › Song text › Song credits** turns song credits on or off for every song, and chooses the first slide or every slide.
   - The logo can be a picture or a video (a video plays silently on a loop). It fills the screen the way the file does when shown on its own, following its aspect and zoom settings. Right-click a picture or video in **Media** and choose **Set as logo**, or pick one in Options.
   - **Transition** opens a panel with text effects, whole-slide effects, and a duration field. Type a value from 0.08 to 2 seconds and press Enter or **Apply**, or use the ▲ ▼ arrows beside it (or the up and down keys) to change it by 0.1 s at a time; an arrow applies at once. A new setup starts with **Blend** at 0.5 seconds. The effect and duration apply to the next live change. **Blend** and **Dissolve** mix the old picture evenly into the new one over the whole time, as EasyWorship's Blend does. The other transitions start gently, move fastest in the middle and settle gently.
     - *Words:* **Cut**, **Fade**, **Dissolve**, **By line** or **By word** bring in the new words over the background. **Fade** shows one verse at a time: the old words fade out, then the next fade in. **Dissolve** cross-fades them: both are briefly on screen together, and letters that stay in place never dim.
     - **Step lines by hand** (under By line) times each line to the singers. A song slide goes live with its first line, and each Next (Space, the right arrow, Page Down or a clicker) fades in one more line. After the last line, Next goes to the next slide. Back takes the last line away. The counter under the live screen shows *line 2 of 4*, and the stage display still shows the whole slide.
     - *Whole slide:* **Blend** fades the whole picture into the next, **Cover** slides the next one in over it, **Push** pushes it off, **Reveal** slides it away to uncover the next, **Wipe** sweeps a soft edge across, and **Iris** opens the next one out in a circle.
     - Between slides that share a background, **Blend** and **Dissolve** look the same: only the words change, and a motion background keeps playing through the fade. Pressing Next again before a fade is over carries on from what is on screen. With **Fade**, a verse skipped that way never flashes up.
     - When the next slide has a different still background, Fade, Dissolve and Blend fade the background too. A change to or from a video background blends the whole picture from a still while the new video opens.
     - Logo, Black and Clear blend even with a words-only transition. Video items can blend from a still of the old picture.
     - Stepping back a slide runs Cover, Push, Reveal and Wipe the other way. The same choice is in **Options › Presentation › Service transition**.
   - **Message ▾** holds **Text slides…** (announcement slides for the schedule), **Countdown…**, **Alert…**, **Stage message…** and **Speaker name…**. The button turns red while an alert is up and green while a stage message or a speaker's name is; click the ticked item again to take it down.
   - **Alert** shows a banner to the audience, for example a nursery call.
   - **Stage msg** shows a note to the people on stage only.

## Songs

**Library.** The Songs Library tab is a sortable table (title, author, tags, CCLI number, last used) with one search box. The switch beside the box chooses what it looks in: **Title** or **Lyrics**. Ctrl+F goes to the box, Ctrl+Shift+F changes the switch, and what you typed is kept. **Add to schedule** puts the selected song on the schedule.

Under **Title**, the box always names the selected song. Type in it to jump to the first song whose title starts with (or else contains) the words. The list is not filtered, and Enter adds the song to the schedule. When songs have those words in their lyrics, the box says how many, such as *4 in lyrics*: click that to see them. When no title matches, Enter looks for the song in the public-domain hymns online instead (see **Find a hymn online** below). Clicking a song in the schedule finds it in the library the same way.

Under **Lyrics**, the list shows only the songs with the words in their **lyrics, author, CCLI number or tags**, each with the line that has them and its section. A search with several words matches only songs that contain all of them. Enter adds the selected song to the schedule, Down goes to the results, and Esc clears the words.

Select several songs to add, export or delete them together.

**Editor.** Title and author sit at the top. **Show details** opens the rest: alternate title, copyright, CCLI number, song number, key, tempo, tags and notes (when closed, a line under the title sums them up). The lyrics box has these tools:

- Section buttons insert a label.
- **Split slide** (Ctrl+Enter) breaks the slide at the cursor.
- **Tidy** cleans up pasted lyrics:
  - removes chords, chord-only lines and CCLI footers
  - understands `V1`, `C`, `[Chorus]` and `Verse 1:` labels
  - splits long sections to a maximum number of lines per slide.
- **Fix capitals** turns Title Case lines into sentence case. It keeps I, God, Lord, Jesus, You, Your, He and His capitalised, and keeps word formatting.
- **Format** colours, highlights, bolds, italicises, underlines or resizes the selected words (or the word at the cursor) **on the screen**, like the Text and Scripture slide editor: Ctrl+B / Ctrl+I / Ctrl+U, Ctrl+Shift+H repeats the last highlight, Ctrl+Space clears. The formatting is saved with the song. Tidy rewrites the lyrics, so it asks before removing formatting.

Section names show in their colour. A dashed line marks where each slide starts, and the margin shows its slide number(s) in the show: two numbers mean the arrangement repeats it, a dash means the arrangement leaves it out. Click a slide on the right to jump to its words; moving the cursor highlights its slide. Ctrl+F finds text and Ctrl+Z undoes, including formatting, Tidy and Fix capitals.

On the right, the slide the cursor is in is drawn big in the song's theme, exactly as large as it will be on the screen, with every slide below it. A slide whose words have to shrink a lot to fit (under 75% of the theme's size) gets a **!** beside its number and a note under the big preview: split it with Ctrl+Enter.

The **arrangement** row sets the order (for example `V1 C V2 C B C`). Click a section chip to add it to the order. Each step shows as a coloured chip: drag it to reorder, or press × to remove it. A code that matches no section shows in amber. The editor warns when another song has the same title.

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

**Find a hymn online.** When a title typed in the title box matches no song, Enter opens **Find a hymn online** with those words. You can also open it from **Manage ▾**, File ▸ Import songs, or the link under an empty song list. It searches about 340 public-domain hymns by title, first line, author or words from the song. **Add to library** brings a hymn in with its verses, chorus order and the copyright line *Public Domain*. **Add and put in schedule** also adds it to the end of the schedule. A hymn already in the library is marked, and adding it again only selects it.

- The hymns are built into the app, so search works offline.
- With **Options › General › Hymns online** on (the default), the window also checks once a week for a newer list.
- Most worship songs are copyrighted, and no open database may carry them. For those, the window links to **SongSelect**: download the lyrics there with your CCLI licence and drop the `.txt` file on the song list.

The hymn list is built by `tools\song-catalog\build.py` from open datasets of public-domain texts ([Bible & Hymns](https://github.com/emnextech/Bible-Hymns) and [Public Domain Lyrics Database](https://github.com/kennethyork/PubDomainOnly)). It writes `Assets\SongCatalog.json`. Publishing the same file as `catalog.json` in the `robertnarak/Projection-songs` repository updates installed copies without a new release.

**Export.** File ▸ Export all songs, or right-click songs ▸ Export, writes OpenLyrics files for backup or moving to other software.

**Usage.** Going live with a song records it, at most once an hour per song, in `song-usage.csv`. **File ▸ Song usage report** exports a date range for CCLI reporting.

## Themes

The theme designer works like a small graphics editor:

- **Layers.** Rectangles, rounded rectangles, pills (round ends), ellipses, lines, images and text, each one above or below the slide text. Layers can be hidden, locked, reordered, duplicated and deleted.
- **Canvas.** Drag to move, and use the handles to resize. Shift keeps the proportions and Alt turns snapping off. Layers snap to the centre, the edges, other layers and the safe area, and the arrow keys nudge by one unit.
- **Fills.** Solid or two-colour gradient at any angle, with stroke, rounded corners, opacity and rotation. **Round ends** keeps a shape's ends fully round however it is resized.
- **Videos.** **Edit…** beside a background, box or motion video opens the same editor as **Media › Edit**: clip start and end, speed, how it fits the screen, zoom and colour. The settings belong to the file, so they apply wherever it plays, and the file appears in Media. On the Themes tab, right-click a theme with a video background and choose **Edit background video…** to do the same without opening the designer.
- **Window.** The designer opens sized to fit the screen, can be resized or maximized, and reopens at the size it was left at.
- **Text layers.** These can show live values: `{title}`, `{caption}`, `{clock}`, `{date}`, `{slide}`, `{count}` and `{countdown}`. Clocks and countdowns tick on the outputs.
- **Slide text.**
  - The text box can be placed and sized anywhere.
  - Text options: italic, all caps and line spacing.
  - **Size** goes up to 300. A lyric line too wide for the box carries on onto the next row at full size, and the text only shrinks if it does not fit the box from top to bottom. **Shrink long lines to keep them on one row** brings back the older behaviour.
  - Shadow colour and offset, and outline colour and width.
  - A rounded backdrop panel behind the words: one box around all lines, or **Behind each line**, a bar per line that starts and ends with that line's words, so short lines get short bars. The box or bars are filled with a colour, a gradient (second colour and angle), or a looping motion video, as if seen through them (the main output, the stream output and the NDI lower third play it; previews show a still frame).
  - **Lyric style.** A second colour paints every other line. A gradient colour runs across each line (90° is top to bottom). Text in parentheses is drawn smaller, in the caption colour, which is the usual place for a translation.
  - **Active line.** Click a lyric in **Live** or use **Space** and the arrow keys to scroll through the song. The active lyric grows while surrounding lines stay dim on the audience screen. The song uses consistent active and dimmed sizes, with long lyrics wrapping when allowed. At section boundaries the new section scrolls in and the neighboring slot stays blank. The designer sets the active lyric size, the spacing above and below it, and up to nine visible lyric lines. Use **Typeface** to adjust the surrounding text size and **Background** to choose a looping video.
  - **Entrance.** Cut, Fade, Dissolve, By line or By word, or a whole-slide Blend, Cover, Iris, Push, Reveal or Wipe. It plays when the live lyric changes and is finished in a fraction of a second, so Next and Space still move to the next slide. Thumbnails, the preview and the lower third show the finished words. With no lower-third theme chosen, the lower third uses the slide theme's typeface and colours on its plate; when that theme's box is set to Behind each line, it draws those bars instead of the plate.
- **Undo and redo.** Ctrl+Z and Ctrl+Y. A sample picker shows short lyrics, long lyrics and scripture.

### Demo themes

**Active Line** is a built-in preset under **Themes → Song themes**, with the lyrics centered on the screen. These are the other demo themes. They come without folders; you find them under **Song themes**, **Scripture themes** and **Lower thirds**. Earlier versions put them in four folders. An update removes those folders, but keeps one you renamed, added a theme to or use for today's service. The themes themselves stay.

| Kind | Themes |
| --- | --- |
| Song screens | Aurora, Bold Worship, Line Bars, Sunset Glow, Minimal Light, Clean White, Neon Night, Framed, Camera Lyrics, Large Print, Aurora Motion, Sunset Glow Motion |
| Scripture screens | Parchment, Night Reading, Modern Verse, Verse Card, Large Print Verse, Camera Verse |
| Song lower thirds | Classic Band, Line Bars, Gradient Bars, Clean Shadow, Left Plate, Light Card |
| Scripture lower thirds | Verse Banner, Verse Bars, Left Verse Card, Minimal Verse |

The scripture demos draw the reference at the same size as the verse. The song demos keep the credits small. **Aurora Motion**, **Sunset Glow Motion**, and **Active Line** have built-in, silent 12-second video loops.

They are ordinary themes: edit, duplicate or delete them. They are added once, also to an existing library, and a demo you delete does not come back.

### Lower-third themes

A lower-third theme is drawn over the camera on the stream output and the NDI lower third. Its background is only a preview backdrop; the outputs show the key colour or transparency there. Everything else works like a normal theme, so the text box, fonts, bars or box behind the text, and layers such as bands or accent lines all show on the stream. A video layer or a video in the box behind the text plays on the stream output and the NDI lower third.

Everything for the stream and NDI is on one page: **Options › Stream and NDI**. It shows the song and scripture lower thirds as the outputs draw them (on green with chroma key, otherwise on a checkerboard for transparency), and holds the stream screen, its background and the NDI settings. The lower-third button in the Live panel's header has a **Lower third settings…** item that opens it.

- **Make one:** on that page press **New…** under songs or scripture. On the Themes tab, you can also open **Lower thirds** and click New theme, or tick **Lower third** next to the name in the theme designer.
- **Change one:** **Edit look…** opens the theme designer on the chosen lower third. A design is kept as soon as it is saved in the designer.
- Under **Lower third transition**, pick **Cut**, **Fade** (the default) or **Slide up**, then choose a duration or type a value from 80 to 2000 milliseconds. The effect moves the band over the existing key colour or transparency on Stream and NDI.
- **Use one:** choose the **Songs, text and countdowns** and **Scripture** looks on that page. To set a selected lower-third theme as a default, open **Apply theme** on the Themes tab and choose **Default for songs** or **Default for scripture**.
- **Same as the slide theme** keeps the standard plate, which uses the slide's own theme.

**Stream background.** One cable can carry the picture but not its transparency, so choose what suits your mixer:

- **Green, for a chroma key** (the default): any colour but green stays. A see-through box blends with the green, so keep boxes solid.
- **Black, for a luma key**: the mixer keys on brightness. Bright colours stay solid; dark colours and dark shadows turn see-through.
- **Fill and key on two screens, for a linear key**: only when your mixer has two inputs to spare. The stream screen sends the picture (fill) and a second **Key screen** sends a black-and-white mask of it (key): white is solid, black is clear, grey is see-through. Any colour and any opacity work, with moving backgrounds. Stream on the toolbar turns both screens on and off together. On an ATEM, plug both into inputs and set an upstream or downstream key to **Luma**, with **Fill Source** the fill input, **Key Source** the key input and **Pre Multiplied Key** on.

Lower-third themes are left out of the big-screen theme lists (Preview theme box, Song themes, Scripture themes).

### Camera with lower third

**Output › Camera with lower third** puts a camera or NDI source behind the lower third on any of these outputs: Audience, Stream, NDI Main, NDI Lower third and each extra screen that follows the live service. Each output has its own choice, which applies at once and is kept with the profile. **Off** brings back the output's normal picture.

- The lower thirds and their transition are the ones chosen in **Options › Stream and NDI**.
- The camera stays on between items. **Clear text** and **Clear all** (Esc) leave the camera on its own, and **Black** blacks it out.
- On Audience, NDI Main and extra screens, videos, pictures, presentations and **Logo** take over the full screen, and the camera comes back afterwards. Alerts still show at the top. A video layer inside a lower-third theme shows as a still on these outputs.
- On Stream and NDI Lower third, the camera takes the place of the key colour or transparency, and the key screen closes while it is on.

**Speaker name.** **Message ▾ › Speaker name…** opens a window for a speaker's name bar. Type the name and an optional title, pick a template and press **Show now**, or **Save** to keep it for later. It appears on every output that shows lower thirds, takes the place of the words there and stays up through Clear text. Click the item again to take it down. **Clear all** (Esc) and opening a new schedule also remove the name and stop its timer. The last name, title, picture, look and timing are offered again next time.

- **Templates:** twelve come with the app, from Broadcast and Gilded to Aurora and Frame. Their bars fit the length of the words. **Save as template…** keeps your look, and right-clicking one of yours renames or deletes it. **Reset** undoes your changes to a template.
- **Look:** colours and ready-made palettes, the font, size, weight and spacing of the name and the title, overall size, corners, shadow, side and height.
- **Animation:** Build, Wipe, Slide in, Rise, Fade, Zoom or Cut. **Play** shows it in the preview. The name leaves the way it came in.
- **Logo or photo…** adds a picture from the Media library, shown round, square or as a logo.
- **Hide after** takes the name down by itself after a number of seconds.
- **In the schedule.** **Add to schedule** in that window, or **Speaker…** in the schedule's add menu, keeps the speaker with this service. The row holds its own name, title, picture, look and timing, and **Edit this item…** changes them. Send it live to show the name over what is on screen, and again to take it down. **Next** stops at a speaker row, and the following **Next** takes the name down and moves on. Sending another item live also takes it down. The **Message** menu lists the speakers in the open schedule. If you show the next speaker from this menu at the end of an item, **Next** continues past that speaker. Showing a later speaker leaves intervening items in order.
- The preview shows the camera when an output has one. See-through looks and soft shadows suit a camera or NDI best; Broadcast and Momentum use solid colours for a green chroma key.

**Camera in a theme.** In the theme designer, set the background **Type** to **Camera** and choose a camera or NDI source. It fills the screen behind the words, and **Darken** applies to it. A background set on the item itself wins. Thumbnails, and the screen while the camera is starting or missing, show the theme's colour. **Camera Lyrics** and **Camera Verse** suit this, as their words sit low.

### Finding and arranging themes

- **Search:** the box at the top right of the Themes tab searches theme names and what they are used for (songs, scripture, lower third, default). It searches within the open category or folder. Esc clears it.
- **Views:** the button at the bottom right switches between Large, Medium and Small icons, List, Details and Tiles. Ctrl+mouse wheel over the themes does the same. The count of themes shows beside it.
- **Folder order:** right-click a folder and choose **Move up** or **Move down**, or press Alt+Up / Alt+Down.

Themes made before layers existed look the same as before. **Export** saves a theme with its pictures and videos as one `.ptheme` file. **Import** adds the file on another PC.

## Service items

- **Scripture.** Import a Bible with **Import Bible…** (a `.json` or `.vpc` package, or Zefania `.xml`). Extra Bibles are downloaded with **Bible Downloader**, installed beside New Projection and listed in the Start menu. It saves them into the chosen profile's `Bibles` folder, and New Projection picks them up, including while it is already open. A **Second version** box shows another translation under each verse, for example for a bilingual congregation. Right-click a Bible and choose **Change short name…** to show, say, **NIV** instead of the file's own **NIV2011**, in the list and after the reference on screen. With two versions on screen, **Options › Scripture › Duo version › Show the reference above each version** gives each translation its own reference on top of it, such as *John 3:16 (KJV)* and *John 3:16 (NIV)*, instead of one shared one. Pressing Down on the last verse of a chapter carries on to the next chapter, and after a book's last chapter to the next book; Up on the first verse goes back the same way. The switch beside the search box chooses **Reference** or **Words**, and Ctrl+Shift+F changes it. To find a verse by its words, choose **Words** and type them. Click a result (or press Enter to send it live) and the list opens that verse's chapter under Reference with the verse selected, so the next verse is one key away. Choose **Words** again to go back to the results. Clearing the words or pressing Esc also goes back to the chapter. A reference typed under Words, such as *John 3:16*, is offered in the box: press Enter or click it to open the passage in Preview. A verse in brackets, as some are in the ESV, is shown like any other verse, and a reference is never drawn larger than the verse it names.
- **Scripture fills the screen.** Like EasyWorship's auto-size, a short passage grows until it fills the screen, and a long one still shrinks to fit. **Options › Scripture › Scripture layout** turns it off, sets the **Largest size** (default 120) and the **Margin** around the edge (default 50; a theme with its own text box keeps that box). **Even out sizes** (on by default) lets a short verse grow only a little bigger than an average verse, so a one-line verse doesn't tower over the ones around it.
- **Changing a song for one service.** Edit a song from the schedule and the changes stay in that schedule only; the song in the library is left as it is. Tick **Also save changes to the song in the library** in the editor to update the library song too. **Check Schedule for changes** leaves songs changed this way alone.
- **Formatting scripture and text.** Right-click a scripture or text item in the schedule and choose **Edit…**. Select words and make them bold, italic or underlined, give them a colour, highlight them like a marker pen (both from a palette of colours, recent colours and a colour picker), or make them bigger or smaller. **Clear formatting** gives them the theme's look again. The preview shows the slide as it will look, and **Split at cursor**, **Merge with next** and **Delete slide** rearrange the slides. The formatting shows on Preview, Live, the stream lower third and NDI, and is saved with the schedule.
- **Background on a song.** Right-click a song, scripture, text or countdown item and choose **Set background**, or drop a picture or video onto that row. The words keep the theme. Dropping onto empty schedule space still adds a media item. A video background is decoded once: on the main output if it is open, otherwise on the NDI main feed, otherwise on the live monitor. The live monitor, NDI Main, the phone remote and extra screens following the same full-screen video share its picture while keeping their own words and alerts. Independent loops and video layers have separate playback.
- **Presentations.** Add PDF or PowerPoint files with **File ▸ Add presentation**, by dragging them onto the schedule, or from the **Presentations** tab (see below).
  - Each page becomes a picture slide, at the page's own shape (16:9, 4:3 or portrait), fitted inside 1920×1080.
  - PDFs work on every PC. PowerPoint files (`.pptx`, `.pptm`, `.ppt`, `.pps`, `.ppsx`, `.ppsm`, `.potx`, `.odp`) need Microsoft PowerPoint installed; without it, save the deck as PDF and add the PDF.
  - PowerPoint runs hidden and works on a copy of the file, so it does not matter if the deck is open in PowerPoint at the time. Hidden slides are skipped and slides keep their numbers from the deck. Animations, transitions, notes and embedded videos are not kept.
  - If PowerPoint does not answer within two minutes (usually a password or Protected View prompt nobody can see), the import stops with a message. Open the file in PowerPoint once, or save it as PDF.
  - Several files dropped at once are prepared one after another, in order.
  - Pictures are cached in the profile's `Presentations` folder, so opening the same file again is instant. Pictures not used for 60 days are removed at start. If a schedule's pictures are missing but the original file is still there, they are made again.
- **Countdown.** **Message ▾ › Countdown…** on the toolbar opens the countdown designer. Count down for a length of time (`5:00`) or until a time of day (`10:30`).
  - **Timer:** plain numbers, a box, a pill, a circle, a ring or a progress bar that empties, or minute and second tiles. Choose the number format (4:51, 04:51, 0:04:51, 4 min 51 s, whole minutes or seconds), font, colours, fill, border and size.
  - **Layout:** drag the timer and any piece on the big preview to move it, and pull a corner to resize it. Add text, pictures, videos, rectangles, circles and lines. Text can use `{countdown}`, `{clock}`, `{title}` and `{church}`.
  - **Background:** the theme, a colour, a gradient, or a picture or video from Media, with a darken slider.
  - **Last minutes and zero:** a warning colour (it can flash) for the last minutes. At zero it stays at zero, shows a message, hides the timer or moves to the next item.
  - **Styles:** six ready-made looks. **Save this look as a style…** keeps yours, and right-click a style to start new countdowns from it.
  - The slider under the preview shows the screen at any moment, and **Play** runs it. The countdown also shows on the stage display and the lower third.
- **The schedule.** Each item shows a small picture of its first slide. Click the arrow beside an item to show all its slides under it; click one to preview it, double-click to send it live. Dragging over an item opens it after a moment (turn this off in the right-click menu).
  - **Right-click menu:** Go live, Show next after going live, Add to schedule, Edit this item…, Rename…, Note… (a note shows under the title), Background, Timing…, Move up/down, Duplicate, Remove, and a Schedule submenu with Expand/Collapse all, Open items when dragging, **Check for library changes…** (updates songs and presentations that changed, and lists missing files) and **Redraw thumbnails**.
- **Auto-advance and loop.** Right-click a schedule item and choose how many seconds each slide stays up. Choose **Loop** to start again after the last slide, as an announcement loop does. Choosing a slide by hand restarts the timer.

## Presentations

The **Presentations** tab lists PowerPoint and PDF files you have imported and presentations made in New Projection. Double-click one, drag it onto the schedule or use **Add to schedule**; **Go live** shows it straight away. **Manage ▾** holds New presentation…, Generate presentation…, Import PowerPoint or PDF…, Edit, Export, Rename, Show in File Explorer and Delete. The button at the bottom right switches between Large, Medium and Small icons, List, Details and Tiles, the same views as the Themes tab. Ctrl+mouse wheel over the list does the same.

- **Imported files are kept in the profile.** A PowerPoint or PDF added with **File ▸ Add presentation**, dropped on the schedule or imported here is copied into the profile's `Media\Presentations` folder (unless **Options ▸ Copy imported media into the profile folder** is off), so it keeps working if the original is moved or deleted.
- **Edit in PowerPoint.** Right-click a PowerPoint item in the schedule and choose **Edit in PowerPoint** (or **Edit** in the Presentations tab). The file opens in PowerPoint; save there and the slides in the schedule, Preview, Live and the library update by themselves. A PDF opens in your PDF program the same way.
- **Demo presentations.** Four come with the app: an LED-wall proposal, a welcome to the church, a year in review with charts and a budget table, and a volunteer guide to running the slides. They show what the studio and the outline format can do; delete any you don't need (a deleted demo stays deleted).

### The presentation studio

**New ▾ › New presentation…** opens the studio on a blank presentation. **Generate presentation…** (in **New ▾**, **Manage ▾**, the Edit menu and the right-click menu) builds one first. **Edit…** opens an existing one; an old presentation opens and saves as it was.

- **Generate.** Give a topic, the audience, the purpose (persuade, inform, report, teach, celebrate), the tone (formal, confident, warm), a length of 4 to 20 slides and a theme. A brief is optional: sentences or an outline. The list on the right shows the slides it will make before you generate. It all works offline. It structures your own words and figures and makes nothing up: gaps become `[prompts]` to replace, and a chart it had to invent is labelled **Illustrative**. **Insert example** fills in an eight-slide executive brief. The outline format:

  ```
  # Title of the presentation
  ## A slide's headline: the point it makes
  - A supporting point
  Chart: title (column, bar, line, pie or doughnut), then lines like  2026: $12,400   (add "Illustrative" for example figures)
  Timeline:  then lines like  June: Wiring
  Table:  then rows like  | Cost | $68,000 | $41,000 |
  Option A:  and  Option B:  with points under each make a comparison
  Stat: 72% | what it means      Quote: words — who said them
  Image: a word or a file        Section: a divider slide
  Recommendation: or Next steps:  with  Decision: what you ask for
  ```

  The layouts are title, section, points (a list, two columns or cards), comparison, timeline, chart (with a takeaway panel or full width), table, key figure, image-led, quote, recommendation and closing. Text never drops below a readable size: a slide that would need smaller text gets a roomier layout or is split.
- **The window.** Slides run down the left: drag one to reorder, or use **New slide ▾**, duplicate and delete. The slide sits in the middle, with zoom (Ctrl+wheel, Ctrl+plus and minus, Ctrl+0 to fit). The panel on the right changes with the selection. The top bar shows whether everything is saved.
- **Insert** text, a picture (from Media, or dropped from File Explorer), a shape, a **table** or a **chart**. Double-click text to type on the slide; double-click a picture to replace it.
- **Arrange.** Shift- or Ctrl-click, or drag a box, to select several things. Move, resize and rotate them (Shift snaps the angle to 15°). They snap to the slide's edges, its centre and each other (Alt places freely) and are kept on the slide. **Arrange ▾** aligns, distributes, groups (Ctrl+G, Ctrl+Shift+G) and orders them (Ctrl+] and Ctrl+[, with Shift for front and back).
- **The panel** sets text (font, with the theme's heading and body fonts first; size, bold, italic, colour, alignment, bullets, shadow), shapes (fill, gradient, outline, rounding) and pictures (fill or fit). It edits a table's cells, rows and columns and a chart's type, data, labels, legend, source and **Illustrative** flag. With nothing selected it sets the slide's background and the **presentation theme**: eight theme presets, fonts and colours that restyle every slide at once.
- **Improve slide** shows other layouts for the slide, wording fixes (tighten the text, make the headline the takeaway, split a crowded slide in two) and fixes for problems. Each comes with a before and after preview; **Apply** changes the slide, and Ctrl+Z puts it back.
- **Check** lists text that overflows or is too small, things off the slide and slides without a headline. Each line jumps to the slide, and most have a **Fix**. Warnings also show on the slide itself.
- **Keys.** Ctrl+Z and Ctrl+Y undo and redo; Ctrl+C, Ctrl+X, Ctrl+V and Ctrl+D copy, cut, paste and duplicate; Ctrl+A selects all; Delete removes; the arrow keys nudge (Shift by 10); Ctrl+B, Ctrl+I, Ctrl+L, Ctrl+E and Ctrl+R format text; Ctrl+M adds a slide; Page Up and Page Down change slide; Ctrl+S saves.
- **Present ▾.** **From the beginning** (F5) or **From this slide** (Shift+F5) shows the presentation full screen on this computer, with the service transition. Use the arrow keys, Space or a click to move on, type a number and press Enter to jump, press B for black and Esc to stop. **Send to the live screens** saves and shows the current slide on the live outputs.
- **Export ▾** (also in the Presentations tab's **Manage ▾** and right-click menus): **PowerPoint presentation (.pptx)** with real, editable text boxes, shapes, pictures, tables and charts (**Edit Data** works in PowerPoint); **PDF**; or **Pictures of every slide** as PNG files. They look the same as the slides here.
- **Save** (Ctrl+S) keeps the studio open. Schedule items made from the presentation update when you save. The slides are saved with the schedule as well, so the schedule shows them on another computer.
- Designed slides are drawn by New Projection itself: sharp at any output size, with the whole-slide transitions between them. They do not hold videos; add a video as its own schedule item.
- **Limits.** Generating works offline and writes no new wording of its own. PDF pages are pictures, so their text can't be selected. A font missing on another computer is replaced there. Libraries with tables, charts or the demo presentations can't be opened by version 1.6.0 or earlier.

## Media

The Media tab holds **Videos**, **Images** and **Audio** (`.mp3`, `.wav`, `.wma`, `.m4a`, `.aac`, `.flac`, `.ogg`). The button at the bottom right switches between Large, Medium and Small icons, List, Details and Tiles, the same views as the Themes tab. Ctrl+mouse wheel over the list does the same. Live inputs (screens, windows, cameras and NDI) start as a list, so the names stay readable; the same button changes that view too. When OBS is installed, **OBS Virtual Camera** appears under **Cameras**.

Imported files are **copied into the open profile** (`Media\Videos`, `Media\Images`, `Media\Audio`), so the library keeps working if the original is moved or deleted. Large copies show a progress window with Cancel. To link files where they are instead, turn off **Options ▸ Copy imported media into the profile folder**.

- **Folders.** Each type has its own folders, shown under it. **New folder** makes one under the type that is open. Drag tiles onto a folder to move them (only files of that type go in), or onto Videos, Images or Audio to take them out of a folder. Files dropped from File Explorer onto a folder are imported into it. Folders from earlier versions, which could hold mixed files, are split into a folder per type on the first start.
- **Audio plays under the screen.** Going live with an audio file keeps the lyrics or video on screen and plays the sound behind them. A chip in the Live header shows the track and its time, with a stop button. **Next** starts an audio item in the schedule and moves on to the item after it.
- **Media controls.** A bar under the live screen has play/pause, ±10 seconds, a position bar, repeat, mute, volume (shown as a percentage) and speed, for the live video or the sound track. A live video's sound plays from the main output, or from the screen playing the video when the main output is closed. Ctrl+Space plays or pauses, and Ctrl+← / Ctrl+→ jump 10 seconds. The bar under Preview plays a video or audio item silently, so you can find a starting point; **Go live** then starts from there.
- **Right-click a picture, video or audio file:**
  - **Play on extra screen** on a picture or video lists the extra screens already added. Choosing one makes that file the screen’s own loop and turns the output on if it was off. Add extra screens first in **Options › Extra screens**.
  - **Edit…** on a video or audio file clips it (start and end), and sets repeat, mute, volume and speed. For videos and pictures it also sets the aspect (Fit, Fill or Stretch), a zoom of up to 300% and a colour filter: black and white, sepia, warm, cool, faded or vivid, with brightness, contrast, saturation and a tint.
  - **Repeat** and **Mute** appear for video and audio. **Aspect ratio and zoom** change those settings without opening the editor. Aspect ratio and zoom work for pictures as well as videos: **Fit** shows the whole picture, **Fill** covers the screen and trims the edges, **Stretch** fills it exactly, and **Zoom** (110% to 200%) crops in on the centre. They apply when the file is shown as an item; as a song or theme background it always covers the screen.
  - **Rename**, **File info…** (location, size, dates, length, picture size), **Show in File Explorer**, and **Replace file…** for a file that has moved. Replacing keeps the settings and updates the schedule.

  Settings belong to the file and apply wherever it plays. Badges on the tile show what is set. A video's sound plays from the main output only.
- **Right-click a screen, window, camera or NDI source:**
  - **Edit…** shows the live picture with a frame around the part that shows. Drag the frame or its edges, or turn the mouse wheel, to crop or zoom. Beside it you set the name, the aspect ratio, **Turn** and **Mirror** (for a camera that hangs upside down) and the same colours as for a video. A camera also has **Size and speed**. A screen or window has the mouse pointer and, on Windows 11, **Pictures a second**. **Apply** shows it on the outputs and leaves the window open.
  - **New view…** makes a part of the picture a source of its own, such as Wide, Pulpit and Choir from one camera. Views are listed under their camera, also for lower thirds and themes. The camera itself is opened only once.
  - **Freeze the picture** holds the last picture on the screens while you open or look for something on the computer. The Live panel shows **FROZEN** for that long and has a button that ends it. It also ends when the source leaves the screens.
  - **Aspect ratio**, **Mirror**, **Turn** and **Show the mouse pointer** change those settings without opening the editor. **Rename…** gives the source a name of your own, and **Reset to the original** undoes everything but the name. **Delete this view** removes a view; where it is used, the whole picture of its camera shows from then on.

  Settings belong to the source and apply wherever it is shown. Those of a window count for every window of that program, as titles change with what is open in it. A live item in the schedule has **Edit…** and **Freeze the picture** too.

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

**Checking playback.** Press **Ctrl+Shift+F9** in the operator window for playback statistics. For a camera, check the negotiated resolution and frame rate. Windows cameras request up to 1920×1080 and prefer 60 fps when the device offers it, unless you chose another **Size and speed** for the camera (right-click it in **Media** and choose **Edit…**). When another app controls the device, Windows may supply a different format. OBS Virtual Camera and NDI sources come with the size and rate at which they are sent. On Windows 11, captured windows and screens come up to 60 times a second, of which a small laptop shows some 50, and you can choose 30 or 60 for each (**Edit…**, **Pictures a second**). On Windows 10 it is up to 30.

- **Windows** means that Windows itself shows the video, the camera or any other live input (OBS Virtual Camera, an NDI source, a captured window or screen) right behind the Audience output and the extra screens, and the app only draws the words and the fades above it. That is the normal case there. Once something changes how the video looks, such as a colour filter, the app draws it for that long.
- **D3D11** means frames use a shared GPU surface. The displayed dimensions describe the surface. At normal zoom, a 16:9 video larger than 1080p is scaled once to 1920×1080 when all connected displays are HD or smaller at open time. Reopen the clip after connecting a higher-resolution output. The decoder itself may still run on the CPU. **CPU** means the pictures of a camera or another live input come through the computer's memory and the app draws them. **WPF** means the compatibility player is active and detailed frame counts are unavailable.
- **Received** counts incoming pictures or file frame notifications. **Submitted** counts updates handed to WPF, or to Windows where it shows them. **Replaced** counts pictures that gave way to newer ones. Some are replaced in the first seconds, until Windows has taken over, so look whether the number goes on rising. This keeps latency bounded when a display or computer cannot keep up. Camera timestamp gaps are estimates. The counters cannot detect every decoder, projector or network drop.
- **On screen after** tells how many milliseconds a picture takes to the screen: about 30 where Windows shows the video. Where the app draws it, about 100 with one screen and up to 200 with several and NDI. The sound waits as long. What a projector adds is not in it.
- **Sound** tells how many milliseconds the sound of a video is ahead of the picture (or behind, with a minus). Up to 40 goes unnoticed. The figure is missing while the video is silent or plays at another speed, and when Windows' own player has to play the sound.
- **Pushed on** counts how often a video stood still and the app got it going again. That happens now and then about a second after another video began or ended, and more often on an overloaded computer. The video goes on at the next key picture (keyframe) of its file, so a background video should have one every second. One with sound loses a quarter of a second of it. If the count goes up all the time, turn off an extra screen or NDI, or use smaller videos.
- Test with the actual displays, overlays, NDI receivers and capture devices in use. Choose a refresh rate matching the source, such as 59.94 or 60 Hz. A 30 Hz output cannot display 60 distinct frames per second. NDI Main has its own rate in **Options › Stream and NDI**; on a computer that is short of power, 30 leaves more for the screens than 60.
- To record an output with another program, use the **Stream** output, NDI or the whole display. The Audience window recorded by itself has only the words: its video is in a window behind it.
- **If videos or cameras stay black or flicker on a screen,** the graphics driver may have trouble with the way they are shown. Update the driver first. If that does not help, close New Projection, press **Windows+R**, type `setx PROJECTION_DIRECT_VIDEO 0`, press Enter and start New Projection again. The app then draws the videos itself, which takes more of the computer. If that does not help either, do the same with `setx PROJECTION_LEGACY_VIDEO 1`, which selects the older player. `setx PROJECTION_DIRECT_VIDEO 1` and `setx PROJECTION_LEGACY_VIDEO 0` put it back.

When a video cannot play, the status bar says so. If in doubt, convert it to MP4 (H.264), for example with HandBrake's "Fast 1080p30" preset, and test it on the service PC before the day.

## NDI

Turn NDI on with the **NDI** toolbar button or **Output ▸ NDI outputs**. The sources appear in OBS, vMix, Wirecast, TriCaster and NDI Studio Monitor under these names:

- `New Projection - Main`
- `New Projection - Lower third` (BGRA with real transparency)
- `New Projection - Stage` (off by default)

**Options › Stream and NDI** has the options:

- which outputs to send
- the source name
- 1080p or 720p
- 25, 29.97, 30, 50, 59.94 or 60 fps
- whether NDI starts with the app.

The status bar shows how many receivers are watching. Frames are drawn only when something changes, or while a video, clock or countdown is moving. Otherwise the last frame repeats once a second, so NDI costs very little when nothing changes. Audio is not sent.

## Phone remote

The phone remote lets you run the service from a phone or tablet on the same network. The computer serves a web page, so the phone needs no app. It works on Android, iPhone and tablets.

1. Click **Remote ▾** on the toolbar and tick **On**. The panel shows the PIN and the address to open. (Or open **Options › Phone remote** and tick **Turn on the phone remote**.)
2. On the phone, join the same Wi‑Fi as the computer. Scan the QR code on that page with the phone's camera. You can also type the address shown there into the phone's browser, for example `http://192.168.1.20:8088`.
3. On the phone, give it a name (for example "Sarah's phone") and enter the 6‑digit PIN shown in Options. The QR code fills the PIN in. Tap **Connect**. The phone then waits for approval.
4. On the computer, click **Approve** next to the phone in the **Remote ▾** panel (or under **Phones** in **Options › Phone remote**). The Remote button turns amber while a phone waits. The status bar also says when a phone is asking. The phone opens the remote straight away.
5. In the browser's menu choose **Add to Home screen**. The remote then opens full screen, like an app.

The phone has three tabs:

- **Themes**: the themes the box at the top right of Preview offers. These are the themes in today's service folder, or every theme when no folder is chosen. Pick one for the queued item or for the live item.
- **Service**: the schedule. Tap an item to queue it in Preview, then press **Go live**. The queued item's slides are listed: tap one to choose where **Go live** starts. **Go live** on a row sends that item straight to the screen. Either **Go live** then switches to the Live tab. **+ Add a song** searches the song library by title, number or a line of the words, and **Add** puts the song at the end of the schedule. **+ Add scripture** takes a reference such as `John 3:16-18` (and a Bible, if more than one is loaded) and puts that passage at the end. What's queued and live stays as it is.
- **Live**: the live item's slides as text. Tap a slide to put it on screen. Section chips jump to Verse, Chorus and the rest of a song. When lines are stepped by hand, the phone shows *line 2 of 4*. A live countdown shows the time left. If a video or a sound track is playing, Play, Pause and ±10 seconds appear. **Messages** sets or takes down an audience alert or a stage message. **Show screen** adds a small picture of what the audience sees now, pinned above the slides. It updates about once a second, so videos and motion backgrounds move too. **Hide screen** turns it off again. It is off until you turn it on, and each phone remembers its choice.

**Prev**, **Next**, **Black**, **Logo** and **Clear text** stay at the bottom of every tab. While a phone is signed in it asks to keep the screen awake. The remote follows the language chosen on the computer. On a tablet in landscape, Service and Live sit side by side. Everything the operator does on the computer shows on the phone straight away, and several phones can connect at once. The status bar shows how many phones are connected.

**Phones** in **Options › Phone remote** lists the phones waiting for approval and the approved ones. For each approved phone it shows whether it is connected now or when it was last seen. Click a name to rename the phone. **Remove** signs the phone out at once, and it must enter the PIN and be approved again to come back. Approve, Decline, Remove and renaming take effect straight away, without Save.

Each approved phone has its own sign-in, and only a fingerprint of it is kept on the computer. The PIN only lets a phone ask to connect, so **New PIN** doesn't sign approved phones out. Remove a phone to take its access away. After five wrong PINs, that device is locked out for a minute, and at most ten phones can wait for approval at once. Phones paired with an earlier version (4‑digit PIN) need to pair once more.

The installer lets the remote through Windows Firewall on private networks. If Windows still asks the first time the remote is turned on, allow **Private networks**. Guest Wi‑Fi often keeps devices apart, so use the church's own network. If another program uses port 8088, choose another port in Options.

## Keyboard

| Action | Key |
| --- | --- |
| Go live with preview | F5, Ctrl+Enter |
| Next / previous slide | → ↓ Space PgDn / ← ↑ PgUp |
| Jump to verse 1 to 9 | 1 – 9 |
| Jump to chorus, bridge, pre-chorus, tag, ending | C, B, P, T, E |
| Logo / Clear text / Black (press again to turn off) | Ctrl+L / Ctrl+C / Ctrl+B, or F6 / F7 / F12 |
| Copy the selected verses | Ctrl+Shift+C |
| Play / pause live video or audio | Ctrl+Space |
| Jump back / forward 10 seconds | Ctrl+← / Ctrl+→ |
| Clear everything | Esc |
| New / open / save schedule | Ctrl+N / Ctrl+O / Ctrl+S |
| Save schedule as | Ctrl+Shift+S |
| Search the library | Ctrl+F |
| Switch the search: Title or Lyrics, Reference or Words | Ctrl+Shift+F |
| Keyboard shortcuts | F1 |
| Edit song | F2 |
| Theme designer: undo / redo / duplicate / delete layer | Ctrl+Z / Ctrl+Y / Ctrl+D / Del |

When a library or schedule list has focus, the arrow keys move within that list. Click the live slides or any button (Black, Logo, an output toggle) to send the arrow keys and Space back to the live screen; Space never flips a toggle that has focus.

## Profiles and data

Like EasyWorship, everything belongs to a **profile**: a folder with its own songs, Bibles, themes, media, settings and autosaved schedule. Profiles live in `C:\Users\Public\Documents\Projection Team\Profiles` (the list is in `Profiles.json` beside it). The window title shows the open profile, and **Help ▸ Open data folder** opens its folder.

- **View ▸ Profiles** lists the profiles; pick one to switch. Switching saves and restarts New Projection, and is refused while an output is on.
- **View ▸ Profiles ▸ Profile manager…** opens, creates (optionally with the open profile's Bibles), renames, deletes (to the Recycle Bin, or only off the list) and **changes the location** of profiles. **Add existing…** adds a profile folder copied from another computer. A moved profile's file paths are updated the next time it opens. Moving the open profile happens while the app restarts.
- **Upgrading from 1.4 or earlier:** the first start copies `%APPDATA%\Projection` into a **Default** profile and copies every media file the library linked to into it. The old folder is left as it was, as a backup. Files that could not be found are listed.
- **Help ▸ Register…** uses the same church account as [the website](https://new-projection.vercel.app/). Create an account with your church name, email and password. If asked, confirm the email and sign in. Leave **Stay signed in** off on a shared Windows login. Open this dialog again to sign out. The library stays on the PC and services run without signing in.
- **Help ▸ About New Projection** shows the version, the End User Agreement and copyright.

Inside a profile:

| File or folder | Holds |
| --- | --- |
| `songs.json` | Songs |
| `library.json` | Themes, media and settings |
| `song-usage.csv` | Song usage |
| `Bibles\` | Imported and downloaded Bibles |
| `Media\` | Imported videos, pictures and audio (`Videos\`, `Images\`, `Audio\`), and media from imported themes |
| `Presentations\` | Cached presentation pages |
| `Thumbnails\` | Video still pictures for the media library |
| `profile.json` | The profile's name and where it was last opened, so a moved folder is recognised |
| `error-log.txt` | Unexpected errors, for troubleshooting. The app keeps running after them. |

Saving runs in the background and every file is written atomically. Schedules save as `.pschedule` files, and an autosave of the current schedule comes back on the next launch.

## Build from source

Install the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and run these commands from the project folder:

```powershell
dotnet build SecondEdition/ProjectionTeam2.csproj -c Release
dotnet run --project SecondEdition/ProjectionTeam2.csproj -c Release --no-build
```

The app targets `net10.0-windows10.0.19041.0` (Windows 10 2004 or later). The newer target gives it the PDF renderer built into Windows. It uses no NuGet packages.

To build the installer, run:

```powershell
powershell -ExecutionPolicy Bypass -File installer\build.ps1 -Version 1.17.0
```

It publishes the app as a self-contained folder (`bin\publish-app\`), then wraps it in `ProjectionTeam-<version>-x64.msi` with [WiX](https://wixtoolset.org/) (restored from NuGet on the first build). Keep the `UpgradeCode` in `installer\Package.wxs` unchanged so new versions upgrade old installs.

It also builds `installer\Setup\bin\x64\Release\ProjectionTeamSetup-<version>.exe`, a WiX bundle around the MSI with its own window (`installer\Setup\Theme.xml`, words in `Theme.wxl`, pictures from `Assets\make-setup-art.ps1`). The setup replaces the MSI's entry in Apps. Keep the `UpgradeCode` in `installer\Setup\Bundle.wxs` unchanged too.

To ship an update: raise `<Version>` in `SecondEdition/ProjectionTeam2.csproj`, run `installer\build.ps1` (it uses that version), then publish a release on `robertnarak/Projection-releases` tagged `v<version>`. Attach only `ProjectionTeamSetup-<version>.exe`: from 1.10.0 releases carry no `.msi` and no portable `ProjectionTeam.exe` (the MSI is still built, because the setup wraps it). Installed copies from 1.2.0 on update through the setup; portable copies and installs older than 1.2.0 find no file of theirs and open the current setup download. Installed copies find it through the GitHub *latest release* API (`Updater.cs`); development builds only check from the Help menu. Public pages link only to that setup download.

## Code map

| File | Purpose |
| --- | --- |
| `MainWindow.xaml(.cs)` | Operator console, split into partials by area: `Live`, `Schedule`, `Library`, `Songs`, `Outputs`, `Ndi`, `Items` |
| `Rendering.cs` | `SlideView` (slides, layers, one shared video player, lower thirds), `StageView`, and text fitting |
| `LyricLayout.cs` | Per-line lyric layout, alternate colours, parentheses and the reveal timing |
| `Models.cs` | Songs and lyrics parsing, themes, schedule items, settings and atomic JSON storage |
| `Import/` | SQLite reader (`winsqlite3`), RTF reader, the EasyWorship / OpenLyrics / ChordPro / ProPresenter / text importers, duplicate detection, and the OpenLyrics exporter |
| `Themes/` | Theme layers, the layer renderer (with tables and charts in `LayerRenderer.Data`) and `.ptheme` packages |
| `Ndi/` | NDI runtime bindings and the off-screen sender |
| `Remote/`, `MainWindow.Remote.cs` | The phone remote: a small web and WebSocket server (`RemoteServer`), the page it serves (`Remote/wwwroot`), and the commands and state it exchanges with the operator console |
| `Media/` | Media playback (`MediaClip`), the transport bar, the media editor and file info, and the colour filter shader |
| `Inputs/`, `MainWindow.LiveSources.cs` | Live sources: cameras, OBS Virtual Camera, NDI sources, captured screens and windows. Their settings, views, the Edit window and Freeze (`docs/Live-sources.md`) |
| `Items/` | PDF / PowerPoint conversion and the auto-advance dialog |
| `Presentations/` | Presentations in the library (`Deck`, `DeckTheme`), the offline generator (`DeckGenerator`, `DeckLayouts`, `DemoDecks`), the studio (`DeckDesignerWindow` and its `Canvas` and `Inspector` partials, `ImproveSlideWindow`, `GenerateDeckWindow`, `DeckCheck`), Present (`DeckShowWindow`) and export (`DeckExport`, `PptxWriter`) |
| `Countdown/` | The countdown designer, its built-in styles and the timer drawing |
| `Speaker/` | The speaker name window, its templates, drawing and animation |
| `Bible.cs` | Zefania XML loader, reference parser, two-version passages and sample passages |
| `BibleDownloader/` | Separate program that downloads Bibles into a profile. Installed as `BibleDownloader.exe` |
| `Profiles.cs` | Profile list, opening at start (first-run move from `%APPDATA%`), moving, and copying media into a profile |
| `SongEditorWindow`, `SongImportWindow`, `ThemeEditorWindow`, `SettingsWindow`, `TextPromptWindow`, `ProfileManagerWindow`, `AboutWindow`, `RegisterWindow`, `ProgressWindow` | Dialogs |
| `OutputWindow.cs` | Borderless full-screen output and test-window mode |
| `StayAwake.cs` | Keeps the displays and the computer on while an output is on |

## Next steps

| Milestone | Deliverable |
| --- | --- |
| Stage layouts | Custom stage display layouts built with the same layer designer. |
| Stream | NDI audio for videos. |
| Import | EasyWorship 2009 (Paradox) and ProPresenter 7 (protobuf). Schedule import from EasyWorship. |
| Release | Code-sign the installer. Test mixed DPI and display reconnects on the church's real projector. |

Before using the app in a service, rehearse on the actual PC and projector, especially with video and NDI.

---

NDI® is a registered trademark of Vizrt NDI AB. [ndi.video](https://ndi.video/)
