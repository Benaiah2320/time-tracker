# User guide

Time Tracker keeps the hours you worked on a calendar, and turns them into a weekly timesheet to paste into your ERP system.
Everything stays on your computer. Press `?` anywhere for the shortcuts, and open **Guide** in the side bar for all of this in pictures.

## First start

A short guide asks for your targets, working hours and the fields your ERP needs, in the order of its columns. All of it can be
changed later in Settings. To look around first, choose **Restore a backup** and pick the sample backup from the release.

The **Guide** has four short tours: a project and a charge, leave, time on the calendar, and the week to your ERP. A tour points at
what to press while you enter your own data, and says so if something has to come first. The one for leave can be skipped.

The small **i** beside a title says what a page is for and what it shows now, and **Show me** points at a button or field. The icons
are turned off and on in **Settings**, Keyboard & help.

Then make a project and its charges in **Projects & Charges**, or bring them from a spreadsheet with **Import**. A charge is one
line of your timesheet. Its ERP values come from the project unless you type others.

## Recording time

| To | Do |
|---|---|
| Add an entry | Drag on the calendar, or `Alt N` |
| Add one by its length | `Alt D`, type the length, then place it with the arrow keys |
| Time something | `Alt T` starts, `Alt T` again stops, `Alt Shift T` switches to another charge |
| Move or resize | Drag it, or drag its edge. Two entries that touch share the edge; hold `Shift` to move one alone |
| Change it | Click it. The panel at the side has everything about it |
| Change several | `Ctrl` click each one |
| Take something back | `Ctrl Z` |

In the charge field, just type: it replaces what is there. `Tab` goes through what was found, `Enter` picks, and `Ctrl 1` to
`Ctrl 9` pick by position. An entry in *italics* on the calendar has a change that is not saved yet.

You never need to know the charge first. Type a name for the work and give it a charge later: the entry waits under **Review**.

**Review** lists what needs a decision: entries without a charge, overlaps and gaps. `Alt Shift R` steps through them. For an
overlap, either charge both in full or divide the time. For a gap, stretch an entry over it, add one, or keep it.

### The timer in the system tray

While Time Tracker runs, its icon is in the system tray, by the clock of your computer. It turns to a coloured clock with an orange
dot while the timer runs. Its menu has the running charge and its hours, **Stop timer**, and **Switch to** with your pinned and latest
charges. When nothing runs it offers the charge you used last, and **Start another**. **Choose another…** opens the window on the
search for a charge. A timer left from an earlier day is asked about in the window.

- **Windows:** a click on the icon starts the charge you used last, or stops the timer. A right click opens the menu. Windows puts new
  icons behind the **^** arrow; drag it out to keep it in view.
- **Linux:** a click opens the menu. Ubuntu shows the hours beside the icon. Plain GNOME has no tray without the AppIndicator
  extension.

**Settings**, Tray has **Keep running in the tray when the window is closed**. With it on, closing the window leaves the icon and the
timer as they are. Open the window again from the menu, or by starting Time Tracker again. **Quit** in the menu ends it. Where the
desktop has no tray, closing the window always ends Time Tracker.

## The weekly timesheet

**ERP Output** works out the week. If you worked more than your target, it reduces hours by fixed rules until the week fits, and
shows each change with its reason. Your calendar never changes.

1. Fix the rows marked as blocked. Each says what is missing.
2. Copy the rows, one at a time or all together, and paste them into the ERP.
3. When the ERP has accepted them, choose **Confirm submitted**. This is the only thing that records a submission.

A week below its target is marked as short. You can still copy and confirm it.

For a month end in the middle of a week, confirm what you have. To send only some of the days, click the dates at the top and
choose a shorter window first. When you add more time later, choose how to send it:

- **Append rows** copies only the new hours, as extra rows.
- **Override** copies full rows to paste over the ones already in the ERP, and lists any row to delete there.

If you change a submitted week later, the screen shows what to correct in the ERP and records the new version when you confirm it.

## Planning and reports

**Planning** holds leave, the allowance it comes from, and what is left. **Add allowance** makes another type of leave, and the
pencil on an allowance changes it. **New charge** under its charge field makes one without leaving the page. **Add leave** takes one day, or a series with an **End date**. Dragging over days on the calendar fills in both. **Reports** shows submitted hours, budgets, how much work
is still ahead, past timesheets, and the share of your time spent on projects. Each report exports to CSV.

## Your logo

**Settings**, Appearance: **Choose a picture** takes a PNG, JPG or SVG of up to 5 MB. It is fitted whole into a square, and
transparent parts stay transparent. Once saved it takes the place of the clock in the side bar, in the title bar and on the
taskbar button. **Remove** brings the clock back.

- **Windows:** the Start menu entry, the desktop shortcut and a pinned taskbar button keep the clock, because Windows takes
  those from the program file. The button of a pinned Time Tracker may keep it while the program runs too.
- **Linux:** the desktop decides. Under X11 most show the logo. Under Wayland a window cannot bring an icon of its own, so the
  clock stays outside the window.

## Imports

**Settings**, Imports has every import in one place: past hours, projects and charges, charges into one project, and leave. The last three
are also in **Projects & Charges** and in **Bulk add leave** in Planning. Each takes an Excel file (`.xlsx`), a CSV or text file, or rows
you paste. Files are read on this computer.

If your records are in another shape, choose **Agent prompt**. It shows a text that tells an AI agent which columns to make, with
your ERP fields. Copy it, give it to the agent with your file, and paste the table it answers with. The text has none of your data.
The switch adds the names of your projects, charges or allowances, which the agent then sees.

### Past hours

**Import history** brings in work done before you used Time Tracker, so that budgets and reports include it. The table needs these
column headings, and a column for each ERP field if you have them:

| Column | |
|---|---|
| Date | Required, as `2025-03-04` |
| Project number, Project | At least one of them, except for time without a project |
| Charge | Required: the name of the charge |
| Your ERP fields | Optional. They tell combinations apart and fill in new charges. |
| Start | Optional, as `08:30` |
| End or Hours | One of them. Hours are the hours worked, as `1.5` or `1:30`. |
| Description | Optional |

1. Load the file or paste the rows. If a heading has another name, choose the column.
2. **Match** each combination: **Map to** a charge you have, **Add as** a new one, or **Ignore** it. Vacation, holidays and sick leave
   map to the charges of your allowances. A new project needs only a name: its number and expected finish can wait. The **Issues**
   tab at the side lists what is left by project, and a click goes there. **Issues only** hides the projects that are done.
3. **Check** the totals, and what could not be read or was imported before.
4. **Import**. A backup is made first, in the `preserved` folder beside your data.

Imported entries have a file mark in the week. A week with only imported time counts as submitted, and ERP Output never asks for it.
If the week has entries of your own too, it is like any other week, and its imported time goes to the ERP with the rest. The check
lists those weeks before you import.

Settings, Imports lists each import. **Edit** changes the choices or leaves out dates, without the file. **Remove** takes it all
out. `Ctrl Z` takes back an import, an edit or a removal in one step.

## Backups

**Settings**, Data: **Back up** writes one `.ttbak` file. **Restore** replaces everything with a backup, after saving what was
there. Make one before moving to another computer, and now and then anyway: the data is only on this machine.

The data is in `%APPDATA%\com.timetracker.app` on Windows and `~/.config/com.timetracker.app` on Linux.

## Reporting a problem

Press `Alt Shift P` when something goes wrong, over an open dialog too, or choose **Report a problem** at the foot of the rail, in
the menu of a narrow window, in search or in Settings. The dialog shows the whole text. Say what happened, choose **Copy report**
and paste it into an issue. The application sends nothing itself.

The report has the version, the window, your targets and ERP field order, what the page shows, and what was done last. Projects and
charges are called Project A and Charge A2; codes, notes, descriptions and names of your own are left out or given as a length. The
dates and hours on the page are the real ones, leave included. What you type under **What happened** is copied as it is.

For a picture, choose **Hide names for a picture** in the same dialog. Every name, code and note on every page becomes an invented
one of the same length, and a logo gives way to the clock. Go to the page you want, open what you want to show, and choose **Copy a picture** in the yellow strip, or use
your system's own screenshot key. Dates, hours and colours stay real. Nothing can be changed until you choose **Show names**. A
running timer goes on, and starting the application again always shows the real names.

## Other people's work

Time Tracker is built with software and fonts by others. `THIRD-PARTY-NOTICES.txt` lists them with their licenses. It is in the folder
Time Tracker is installed in, and beside the installers of each release.
