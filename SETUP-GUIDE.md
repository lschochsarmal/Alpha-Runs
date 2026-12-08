# Alpha run dashboard: setup guide

**Live page:** https://lschochsarmal.github.io/Alpha-Runs/
**Demo with sample data:** https://lschochsarmal.github.io/Alpha-Runs/?demo

## How it works

- The page on GitHub contains **no data**. It's just the calendar.
- Each person opens the **run log Excel file from SharePoint**, using the copy OneDrive syncs to their computer. The page reads the file in their browser only. Nothing is uploaded anywhere.
- **SharePoint permissions decide everything.** People without access to the file have nothing to open. People with view-only access can look but not change anything. Editors make changes in Excel as usual.
- When the Excel file changes and syncs, open dashboards pick up the change within about 30 seconds.
- This works in **Chrome or Edge on a computer**. Those browsers remember the file, so later visits are one click. Firefox and Safari work too, but the file has to be picked each visit and doesn't update automatically.

---

## 1. Update the page on GitHub (once)

1. Go to **github.com/lschochsarmal/Alpha-Runs**.
2. Click **Add file → Upload files** and drag in the new **index.html**. It replaces the old one.
3. Click **Commit changes**. The live page updates in 1–2 minutes.

## 2. Set up the workbook (once)

### Run Log sheet
- Name the sheet **Run Log**. If it has another name, the page uses the first sheet that isn't "Settings".
- Row 1 holds the headers: Date, **Start Time**, Operator, Instrument, FCC ID, FCC Layout, the lot columns, Sample ID, Sample Description, Volume Loaded, QC Status, Instrument Run Version, Notes. Column order doesn't matter, but **Date** and **Instrument** are required.
- **One row is one cartridge**, and each cartridge is its own 2.5-hour run.
- **Start Time is optional.** When it's blank, the page assumes the day's cartridges ran back to back from 6:30 AM (6:30, 9:00, 11:30, 2:00) in row order, and shows those times with a "~".
- Type instrument names the same way every time, e.g. `Alpha 1`, `Alpha 2`.

### Settings sheet (optional, but recommended)
Add a sheet named **Settings**, laid out exactly like this:

|   | A | B | C | D | E |
|---|---|---|---|---|---|
| 1 | Setting | Value | | | |
| 2 | Run time per cartridge (hours) | 2.5 | | | |
| 3 | First cartridge usually starts | 6:30 AM | | | |
| 4 | | | | | |
| 5 | Instrument | Cartridges per day | In service from | Retired on | Colour |
| 6 | Alpha 1 | 4 | | *(date A1 leaves)* | |
| 7 | Alpha 2 | 4 | | | |
| 8 | Alpha 3 | 4 | *(date A3 arrives)* | | |

- **In service from** blank means it's in service already. Before that date, the dashboard shows "Arrives …".
- **Retired on:** from this date the instrument shows as retired, but its past runs stay on the calendar.
- **Colour** is optional: a hex colour such as `#2A62C9`.
- Without a Settings sheet, the page uses 2.5 h, 6:30 AM and 4 cartridges a day for every instrument it finds in the run log.

### Permissions (in SharePoint)
- **Admins:** Can edit on the file (or its folder).
- **Everyone else:** Can view.

## 3. Each person's first visit (about 2 minutes)

1. In SharePoint, open the folder that holds the run log and click **Sync**. OneDrive may ask to open. Click **Open**.
2. The folder appears in **File Explorer** under your company name. Right-click it and choose **Always keep on this device**, so updates arrive straight away.
3. Open https://lschochsarmal.github.io/Alpha-Runs/ in **Chrome or Edge** and click **Open run log**. Pick the Excel file from the synced folder.
4. Next time: open the page, and if the browser asks, click **Open [file name]**. That's it.

Send people the link plus steps 1–3. Bookmarking the page helps.

## Day-to-day

| Task | How |
|---|---|
| Schedule cartridges | Add rows to Run Log in Excel: date, instrument, sample ID, start time optional. |
| Retire Alpha 1 | In Settings, put the date in **Retired on**. |
| Add Alpha 3 | In Settings, put the date in **In service from**. |
| Change capacity or run time | Edit Settings. |
| See what ran when | Click any day, or search a sample ID, FCC ID or lot number. |

## Troubleshooting

| What you see | Fix |
|---|---|
| "needs Date and Instrument columns in row 1" | Check the header spelling in Run Log. |
| An instrument is missing or listed twice | Its name is typed differently in some rows, e.g. "Alpha1" vs "Alpha 1". |
| Dashboard isn't updating | Make sure the folder is set to **Always keep on this device** and OneDrive is running (cloud icon in the taskbar). |
| "Couldn't find [file] any more" | The file was moved or renamed. Click **Choose a different file**. |
| Page asks for the file every visit | You're using Firefox or Safari. Use Chrome or Edge. |

## Upgrading later: reading SharePoint directly (needs IT)

If IT creates the app registration (redirect URI `https://lschochsarmal.github.io/Alpha-Runs/`, SPA, delegated Graph `User.Read`, `Files.Read.All`, `Files.ReadWrite.All`, plus admin consent), put the client ID, the tenant ID and the workbook's share link into the `CONFIG` block at the top of index.html. The page then signs people in with Microsoft instead, works on phones, and gets an Admin panel for scheduling and settings. Nothing else changes.
