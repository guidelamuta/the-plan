# The Plan

**Production scheduling for film and TV: breakdown sheets, stripboard, calendar, Day Out of Days and reports, in the `.msd` format.**

*macOS 14 (Sonoma) or later · Mac with Apple silicon*

The Plan does the scheduling work end to end: breakdown sheets with each scene's elements, the
stripboard with shooting days and banners, the calendar, the Day Out of Days, red flags, reports and
strip design. It opens and saves plans in the `.msd` format and imports
scripts (`.fdx`) and breakdown exports (`.sex`).

A `.msd` saved by The Plan stays in the standard format, and everything new in The Plan lives in a
folder beside it.

Everything runs on your Mac: no file is sent anywhere.

---

## Install

1. Open the `.dmg` and drag **The Plan** to the **Applications** folder. If a version is
   already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature:
   go to **System Settings → Privacy & Security** and click **Open Anyway**.
   After that it opens normally.

   Or, in one go, from Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/The Plan.app"
   ```

The app's name follows the chosen language: **The Plan** (English), **O Plano** (Portuguese),
**El Plan** (Spanish); the app renames itself when it quits.

## Updates

The app checks for a new version once a day. When it finds one, it shows what changed and asks
whether to install; it updates itself and reopens. To check right away: **The Plan → Check
for Updates…**. To turn automatic checking on or off: **The Plan → Settings…** (⌘,).

---

## How to use

1. **Start a plan:** **File → New Plan**, open a `.msd` (**File → Open…**),
   or import the script (**File → Import → Import Script (.fdx)…** or **Import Breakdown
   (.sex)…**). Each scene becomes a breakdown sheet, with
   the elements tagged in the script.
2. **Breakdown Sheets:** check each scene — set, int/ext, day/night, pages, synopsis — and tag the
   elements by category (cast, props, wardrobe, vehicles…).
3. **Stripboard:** drag strips into shooting order, add **day breaks** (or **Auto Breaks** by pages
   or time) and **banners**. What follows the last day break, and the **Boneyard**, isn't scheduled
   yet.
4. **Calendar:** start date, weekly days off, holidays and travel days. Shooting days fall on work
   days.
5. **Day Out of Days:** for each category, who works on which day (S start, W work, F finish,
   H hold…), with the totals.
6. **Conflicts:** the project check (see below).
7. **Reports:** the built-in reports and the layouts that came with the `.msd`; **Print / Save PDF…**.
8. **Save** (⌘S) creates the project folder (see below).

**Tips:** the ⓘ beside a field or title explains what it is for. To hide them:
**The Plan → Settings… → General → Show tips (ⓘ) beside fields**.

**Appearance:** light, dark or matching the system, in **The Plan → Settings… → General → Appearance**.
Strips, the header board and print previews keep their paper colours.

**Light or dark PDF:** in a report's print preview, **Light (print)** for paper or **Dark (screen)**
for reading on a computer. The choice is kept in each plan, per report.

**Sunrise and sunset:** in **Calendar → Sunrise and sunset**, paste the place's coordinates (from any
map) and pick its time zone; every day shows the times, worked out on the Mac with no internet.

**Columns:** drag a column title to move it, in the tables and on the stripboard; right-click the
titles to hide or show columns. On the stripboard, drag a column's right edge to change its width; printing follows.

**Rules for your country:** **Conflicts → Rules…** picks labour rules (Brazil, Spain, the UK or SAG-AFTRA, or
your own saved under a name) and checks the rest between workdays and the longest workday, estimated from the strips'
times; it also points out cast named in a synopsis but missing from the sheet and locations without an address
(**Conflicts → Locations and Maps…**).

**What changed:** **File → What Changed…** compares the open plan with its last saved version, a backup or
another file: strips that changed day, sheets added, removed or edited, elements and calendar dates, in colour.

**Side by side:** in What Changed, **Side by Side** shows the older stripboard next to the open one, the changed
strips marked in colour; Next Change walks through them.

**Publish:** **File → Publish…** writes the chosen printouts as PDFs into a folder: `Current` holds the latest
version, `Archive` keeps every version with what changed, and `Publications.txt` lists them with their notes. Only
the files The Plan wrote are replaced.

**Script PDFs, scanned ones too:** **File → Import → Import Script (PDF)…** turns a script PDF into breakdown sheets: each scene heading gives Int/Ext, set and Day/Night, speaking characters become cast, the first action line becomes the synopsis and each scene's share of the page gives its length in eighths. Pages that are pictures (a scanned script) are read by the Mac's own text recognition, on your computer, without the internet. Scenes marked OMITTED are counted and left out; running headers, revision marks and watermarks are ignored. Check the sheets against the script afterwards; one Undo takes the whole import back.

**Weather:** in the calendar's side panel, **Weather → Show the forecast on the calendar** (off until you turn it on) puts each day's sky, high and low and rain on the calendar. Automatic picks a free source for the place: the US National Weather Service in the United States, AEMET in Spain when you have its key, MET Norway everywhere else; Open-Meteo, the Met Office and Windy work with your own key (**Sources and Keys…** has a button to each site's sign-up page; keys stay in the Mac's Keychain). Forecast days sit in a solid outline; days beyond the forecast show the average of the last ten years from NASA POWER, in a dashed outline with ≈. Only the place's coordinates are sent, and only when you update. The Conflicts check points out rain forecast on a day with exterior scenes.

**Locations and Maps:** **Conflicts → Locations and Maps…** holds each location's address. Turn on **Use maps (Apple Maps)** (off until you do) and type the base the unit leaves from: **Find All on the Map** finds each location, the drive from the base and the three nearest hospitals or emergency rooms by drive (pick another from the list if you prefer), on a map picture with both routes. **Directions from the Base** and **Directions to the Hospital** open them in Maps. Addresses go to Apple only when you look them up; what was found is kept with the plan. Check the hospital before the shoot: maps can be out of date.

**Script review and dictionaries:** after a script is read (**Import Script (.fdx)…** or **(PDF)…**), a review window lists the elements found in each scene's text — props, vehicles, animals, effects, wardrobe, makeup, extras — each with how sure The Plan is (Sure, Likely, Doubt), the doubts first. Tick what goes in, fix a name or pick another category, then **Import** makes the sheets. Speaking characters are sure; a word only spoken, or written in capitals, comes as a doubt. Your choices teach the dictionary: **Settings → Dictionary** shows your words by category (English, Portuguese and Spanish words go to the same category), exports them, shares them (**Share…**: Mail, Messages, AirDrop) and imports someone else's without overwriting anything. Words the dictionaries disagree about (chosen two ways about as often, or filed by someone else under another category) are listed under **Conflicts to review**, with a button for each category, and come as doubts in the next review. Words that really are two things (a mask: wardrobe or a prop) come as doubts showing both categories. The built-in dictionary has over four thousand words in the three languages, gathered from reading screenplays. Words marked with the lock (names, the production's own terms) stay in the project and are never exported. The script never leaves your Mac.

**Script revisions:** when a new draft of the script arrives, **File → Import → Import Script Revision…** reads it (.fdx or PDF) and compares it with the breakdown sheets, scene by scene, by scene number: new scenes, scenes no longer in the script, a changed heading (inside or outside, set, day or night), length and script page, characters who now speak or no longer do, elements tagged or newly mentioned, and the text itself, with removed words struck through in red and new words in green. Each change has its own tick and nothing reaches the plan until **Apply**; **Edit → Undo** takes it all back. A scene no longer in the script is never deleted: its strip goes to the boneyard, marked as omitted.

**Several windows:** any screen opens in its own window (**Window → Open in New Window**, or right-click it in the sidebar), all showing the same plan: an edit in one shows at once in the others, **Undo** takes back the last change whichever window made it, and the selected strip or sheet is the same everywhere. Asking for a screen that has its own window brings that window forward. **Arrange Side by Side** shares the display (side by side on a wide display, one above the other on a smaller one); **Arrange for Two Displays** fills one display with the main window and the other with the screen windows. The windows left open come back where they were at the next launch. **Open Another Plan Beside…** opens another project, .msd or backup next to this one as a copy for reference: nothing done there is saved.

**Call sheet:** **Plan → Call Sheet…** makes each shooting day's call sheet from the plan, in blocks you can show, hide and move, plus free blocks of your own: header, contacts, notes, sunrise and sunset (and the weather, when it is on), the day's times, locations with their address (and the drive from the base and the nearest hospital, when maps are on), scenes hour by hour with lunch in its place, cast calls worked out from each character's first scene, background actors, what each department needs, the next day and the changes since the last version. A time typed by hand stays and is marked; when the plan suggests another one, it says so and offers it. **Issue Version** keeps what the call sheet said, so the next version marks what changed. **Contacts…** lists crew, cast (each beside their character), locations, the base and the hospital, kept with the project and never in the .msd. **Preview and PDF…** prints or saves it, light for paper or dark for a screen.

**Call sheet templates and layout:** the menu at the top of the call sheet editor offers six ready templates: Open Page (the one that comes first), Mosaic (every field of a full production call sheet in boxes), Tripod (three columns at the top: places, the day's times large, hospital and weather), Spotlight (the crew call large in the middle), Agenda (the day as appointments, for meetings and tests) and Pocket (one compact page). Using one asks first and undoes in one step; blocks you made yourself stay at the end. **Save as Template…** keeps your own (Documents/The Plan/Call Sheets/). Click a block, in the list or on the page, to set its title, its place (own row, beside the one before, or under it), its width, the colour of its title band and its style (times side by side, as a list or large; scenes as a timeline from crew call to wrap; wide contacts; locations on one line or the hospitals line). Tables (scenes, cast, background, departments, crew calls) take the program's fields as columns, in any order, name and width, plus columns of your own filled by hand, for every day or just one; free tables keep rows of your own. In **Every call sheet**, choose the open look or the grid (each block boxed) and add logos, which go beside the header as image blocks. A table is never cut in the middle of a row when printed: the block moves to the next page.

**Building a call sheet like bricks:** the page is a grid of twelve columns. Drag a block onto another: at its sides it goes beside (up to four in a row), at its top or bottom it goes above or under; while dragging, the columns show and a bar marks where it will land. The handle at the side of a selected block changes its width in twelfths (so do the ← and → keys), and a row always adds up to twelve. The first or last block of a row can go down several rows (**Height** in the inspector): the rows under it sit beside it. Each block's height is automatic and grows with what it holds. The **Image** block (the + of the list) shows a file, an image of the project, the day's location picture, the location map (when maps are on) or a logo, whole or filling the frame, with a height and a caption; a day can have its own picture. Any ready template is a starting point, and **Save as Template…** keeps your own layout.

**Plan fields on the call sheet:** the **Plan Fields** block (the + in the blocks list) shows any of the program's fields: the production's (title, episode, production number, company, director, producer, 1st AD, UPM, script dated, prepared by), the day's (day N of M, date, version, pages, scenes, sets, locations, sunrise and sunset), every time of the day and any element category, with the day's elements and their scenes. Fields of your own keep a value for every day that a day can change. Show them two to a line, side by side (each with its width) or one under the other.

**Cast, background and text size:** the cast and background tables find their categories by name (Cast, Supporting Cast, Background and the like, in any language); choose which ones count under **Every call sheet**, where **Text Size** (100 to 70 %) also fits a full day on fewer pages. Each Departments block can show only the categories you choose. An element in every scene of the day shows "All scenes", and when no scene is marked to have lunch before it, the lunch band comes after the last scene. The PDF keeps every text and every table rule.

**What's coming:** **Help → Roadmap** shows The Plan's next stages and where each one stands.

## The project folder

Saving creates a folder named after the project:

```
Name/
  Name.msd          the plan in `.msd` format
  ThePlan_files/
    project.json    everything The Plan keeps
    images/         the pictures
```

- `Name.msd` is a plain `.msd` plan. Send just that file to people using another program.
- If someone edits the `.msd` in another program, The Plan takes those changes when it opens the
  project and keeps what only it stores (it tells you when this happens).
- Opening a loose `.msd` doesn't change it: the first **Save** asks where to create the folder.
- The open project's name sits at the top of the window, and The Plan reopens the last saved
  project when it starts (**Settings → General** turns that off). With no project to reopen, or when
  the last session ended on a plan never saved, the **welcome screen** shows the ways to start
  and the **Sample Production** to explore (**The Plan → Welcome Screen** shows it again).

## The program's folder

Besides each project, The Plan keeps one folder of its own, **Documents/The Plan**:

```
Documents/The Plan/
  Settings.plist    your preferences (language, look, saving, backups…)
  Dictionary/       the script-breakdown dictionary
  Templates/        plan templates
  Layouts/          strip and report layouts
  Call Sheets/      call sheet templates
  Backups/          backup copies of plans
```

Copy this folder to another Mac to take your dictionary, templates, layouts and preferences along.
What only concerns one Mac (window places, zoom, recent files) stays in that Mac's preferences.

## Saving and backups

- **Auto-Save** is on: the plan saves itself every 15 minutes (**Settings → Auto-Save** changes
  the time, asks first instead, or turns it off).
- **Backups** are kept in **Documents/The Plan/Backups**, in three layers, all on:
  - on every save, the previous version (the last 10 per plan);
  - every hour while there are changes (the last 24);
  - one version per day, the day's last (30 days; 7, 14, 30 or 90 to choose from).
- **File → Restore From Backup…** lists them by day and time; the one you pick opens as a new,
  untitled plan, and the backup itself doesn't change.

## Strips and terms

- The **Strip Designer** starts with ready-made presets (The Plan's two-line strip, the default,
  one line, Classic and Classic Vertical) and lets you draw your own under **Custom Layouts**.
- **Settings → Terms and Translations** changes how the default names (categories and others) show
  on screen and on paper; the plan file keeps the default names.
- Fields in braces (in the day break text, the Day Out of Days header and reports) show in the
  interface language, such as `{Shooting Day}` and `{Today's Date}`; the file keeps them by the names
  other programs know.

## Conflicts

The **Conflicts** tab looks at the active stripboard and points out what needs attention, at three
levels: **Error**, **Warning** and **Note**.

- An element booked on the day of one of its red flags (an actor who is unavailable, for example).
- A strip on the board twice, a repeated sheet number, a scene on more than one sheet.
- An empty shooting day, a day over the page or time limit, or with too many locations.
- An actor working at night and by day the next day (check the rest time).
- A minor in a night scene.
- A long wait for an actor between shooting days.
- A scheduled sheet without set, pages or cast; a sheet on no shooting day; an element on no sheet.
- Shooting after the calendar's end date.

**Show** goes to the sheet, day or element. **Ignore** takes a finding out of the count.
In **Limits…** you set the limits (pages and time per day, locations, waiting days), which day/night
names count as night and which categories are minors. Limits and ignored findings are saved with
the project, in the `ThePlan_files/` folder (the `.msd` doesn't change).

## Help, problems and support

- **Help → Report a Problem…** opens a new report on the project's GitHub page in your browser, with
  the app's version, the macOS version and the language filled in. Nothing is sent without you
  seeing it, and no file goes with it: don't attach plans or scripts, they hold a production's
  private data.
- **Help → The Plan on GitHub** opens the project page (versions, what's new and reports).
- **Help → Support with a coffee (Buy Me a Coffee)**: The Plan is and stays free, with nothing
  locked; support is optional.

## Privacy

The Plan keeps everything on your Mac and sends nothing to its maker. Only three things go over the
internet, and only when you use them:

- **Maps** (off until you turn them on): the addresses you look up go to Apple Maps.
- **Weather** (off until you turn it on): the place's coordinates go to the weather source you chose;
  the forecast on the call sheet carries that source's credit, as it asks.
- **Updates:** The Plan asks its update feed whether there is a new version (no data about you or
  your plans); you can turn this off in **The Plan → Settings…**.

## File format

- Reads and writes plans (`.msd`) and templates (`.mst`); a `.msd` protected with a password in another program doesn't open (remove the password there first).
- Saved plans keep their boards, banners, colours, strip layouts, calendars, categories and
  pictures.
- The Plan is an independent program, not affiliated with or endorsed by the makers of any other
  program whose file formats it reads.

## Licence

The Plan © 2026 Guilherme Delamuta is free software under the GNU Affero General Public License,
version 3 (the `LICENSE` file): you may use, copy, change and share it, and whoever shares a changed
version, or offers it to others over a network, must share its source code under the same licence. It comes with no warranty.
Automatic updates use Sparkle (MIT licence; its notice is in **About The Plan**).

## Requirements

- macOS 14 (Sonoma) or later.
- Mac with Apple silicon.
