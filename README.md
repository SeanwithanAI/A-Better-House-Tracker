<div align="center">

# A Better House Tracker

**Floor Plans & In-Wall Map: know where every cable, wire, pipe and stud is before you drill**

![Version](https://img.shields.io/badge/version-2026--12--26%20mk3-0E7490)
![Single file](https://img.shields.io/badge/single%20file-HTML-155E75)
![No account needed](https://img.shields.io/badge/no%20sign--up-required-334155)
![PageVault ready](https://img.shields.io/badge/PageVault-ready-2563eb)

**[▶ Open it online](https://seanwithanai.github.io/A-Better-House-Tracker/)** · nothing to install · your data stays on your device

*by SeanwithanAI*

</div>

![Plan: a floor plan with walls, studs, network gear, outlets and cable runs, with a run's details on the right](docs/screenshots/plan.png)

---

## Overview

A Better House Tracker is a map of what's behind your drywall. Draw or trace your floor plan, add the network gear, outlets, switches, pipes and fixtures, and draw every cable, wire and pipe run at its real height. Then look at it from above, in 3D, or one wall at a time with its studs, and check a spot before you drill. Use it for the house you're in, and as the blueprint for the next one so the network is easy to upgrade. It's all in one HTML file, with nothing to install and no sign-up.

## Features

- **Floor plans.** Draw walls with snapping and straight lines, or add a picture of your floor plan (PNG, JPG or SVG), set its scale from one known wall, and trace over it. Add room names and notes. Measure anything.
- **Change the layout.** The **Rooms** tool works out the rooms from your walls and labels. Drag one room onto another to swap them, or drag a wall or type a size to resize one. The outside walls never move, rooms can be locked, and every change can be undone.
- **Ask for a change.** Type “swap the office and bedroom” or “make the office 2 ft wider”. For bigger questions, copy the request to any AI and paste its reply back, or connect your own AI server such as Ollama. You see the result on the plan before anything is saved. Only that floor's room names, sizes and positions go with your request, and only if you use one of those AI options.
- **Doors and windows.** Put doors, windows, patio (sliding) doors, barn doors, bifold closet doors, garage doors and open doorways on any wall. The plan shows each door's swing, the 3D view cuts real openings with glass, the wall view and drill check know where they are, and the Cost tab counts them.
- **Outside mock-up.** The **Outside** tab builds a 3D picture of the outside from your walls, doors and windows, with a simple roof. Pick colors for the siding, roof, trim, front door and garage doors from swatches (or any color), set the roof pitch and overhang, turn it around, and save a picture. Gutters run along every eave, with downspouts where you put **Downspout** items on the plan (or at the corners); a downspout with a drain run shows a boot into the ground, and **Pop-up drain emitters** show in the yard.
- **Every floor.** Basement, main floor, upstairs: each with its own level and ceiling height. Show the floor below faintly while you draw.
- **Studs.** Each wall has its studs at 16" or 24" on center, or none for masonry. Set where the first stud is so the rest line up with what your stud finder found, or mark verified studs.
- **Equipment and fixtures.** Outlets (regular, GFCI, 240 V, outdoor and floor), gateway, switches, PoE switches, access points, cameras, patch panels, jacks, ONT, NAS, UPS, racks, outlets, switches, lights, panels, junction boxes, smoke alarms, thermostats, valves, water heater, drains, gas, HVAC and more. Each one has its own symbol (an outlet looks like an outlet, a supply register shows air coming in, a return shows air going back, an exhaust fan shows a fan). Wall items snap into the wall; each has a height, model and notes.
- **Appliances and fixtures at real size.** Refrigerator, range, hood, microwave, dishwasher, washer, dryer, kitchen island, kitchen sink, toilet, vanity, tub, shower, laundry sink, bench + hooks and stairs are drawn at their real size, like a builder's plan, and as boxes in 3D. Set the width, depth and which way the front faces.
- **Cabinets, counters and closets.** Base cabinets with countertops, wall (upper) cabinets, tall pantry cabinets, bar tops and closet shelf + rod, drawn the way a builder's plan shows them and as real cabinets in 3D. They have their own layer, so you can turn them off.
- **Furniture.** Sofas and sectional pieces, tables, beds, desks and TVs at real size, on their own **Furniture** layer, so you can check that a room really fits. Give an island or a table a number of **seats** and the chairs or stools are drawn around it.
- **Locked until you edit.** The plan opens locked so nothing moves by accident; **✎ Edit** unlocks it.
- **Options in the cost.** Put lines in an option such as “Finish the basement” and see the total with and without it.
- **Views.** One tap shows what you want to see: **Everything**, **Design** (rooms, doors, windows, cabinets, counters, appliances and furniture, no runs), **Electrical**, **Network & data**, **Low voltage**, **Plumbing**, **Air ducts & HVAC** or **Framing**. Turn layers on or off under **Customize layers** and **Save as my view** to keep your own mix. Views work on the plan and in 3D.
- **Runs at real heights.** Click from one item to another along the path. Pick a height (ceiling, under the floor, outlet height…) and change it mid-run to add a drop inside a wall. Switch floors mid-run to add a riser. Lengths follow every point, up and down.
- **Cable, wire and pipe types.** Cat6, Cat6A, outdoor Cat6, fiber, coax, ENT and PVC conduit, NM-B 14/2 to 10/2, thermostat and speaker wire, PEX, copper, drains, vents, gas, ducts, each with a color and outside size. Edit them or add your own in the Library.
- **Wall view and drill check.** Pick a wall to see it from the front: studs, plates, runs inside it and runs passing through. Tap where you want to drill or screw to see what's within 6", how far the nearest studs are, and a clear go or don't-drill answer. The plan has a drill check too.
- **3D.** See every floor, wall, stud, run and item at its real height. Make walls see-through, spread the floors apart, hide floors or layers, and tap a run or item for its details.
- **Your own 3D models.** Add a GLB, glTF, OBJ or STL model of the house or a room (from SketchUp, Blender or a phone scanning app) and line it up with the plan.
- **Upkeep: history and reminders.** Every item and run keeps a history: installed, inspected, tested, cleaned, serviced, repaired, replaced, problems found, with notes and cost. Add reminders to inspect, test, clean, service or replace something every so many days, weeks, months or years; common ones are suggested for each type (test smoke alarms monthly, replace the furnace filter every 3 months, flush the water heater yearly…). The **Upkeep** tab shows what's overdue and coming up, with one tap to mark it done, plus the full history with totals, a CSV and print. Logging a replacement or inspection resets the matching reminder.
- **Works with A Better Life Tracker.** Your reminders show up there as chores on the day they're due. In PageVault it's automatic, and ticking one off there logs it here; as plain files, download the file from the Upkeep tab and import it in the Life Tracker. Or add them to any calendar app with an .ics file.
- **Cost estimate.** The **Cost** tab lists every material and the labor to install it: quantity × material price, plus quantity × labor price, grouped by trade, with a total and the cost per square foot. **Update from the plan** prices the cable, wire, pipe and duct you've drawn (by the foot, times how many are in each run) and the items on the plan (by count). **Add a starter list** adds the usual parts of a house build (foundation, framing, roofing, drywall, flooring, cabinets…) for you to fill in. Tick **I do it** on any line to drop its labor and see what you save. Add a builder or GC fee, a contingency and sales tax on what you buy. Got a contractor's bid? Type it into **Your quote** for that trade and it replaces the estimate. Every price can be edited, and the totals are clearly marked as estimates. Download as CSV or print. **Building later?** shows what the same house would cost in 1, 3 and 5 years (or the year you pick), with yearly material and labor increases you can set, plus Slow, Expected and Fast presets.
- A run can hold several cables or pipes (for example 2 × Cat6A to one jack), so lengths and costs count them all.
- **Lists.** Materials to buy for each type (plus 10% slack), every run with its ends, floors and conduit, all equipment (filter by type, such as all outlets), and how many network runs are easy to upgrade (in conduit or with a pull string). Print it or download a CSV.
- **Layers** for network, conduit, electrical, low voltage, water, drain and vent, gas, HVAC, structure, appliances & fixtures, cabinets & counters, and furniture.
- **Ask AI about your data.** Tap **Ask AI**, pick an example question or write your own (like "What maintenance should I do next, and what matters most?"), and copy it with a short summary to paste into any AI chat. The address, floor plan, room names, brands and notes stay out, and so do cameras, locks and other security gear. You see the exact text first, and the app never sends it anywhere. Paste the answer back to see your real names again.
- **Several houses.** Keep your current house and plan the next one. Duplicate a house to plan a remodel. **Add houses from a file** brings in a house someone shared with you (or one from a backup) without touching the ones you have.
- **Undo and redo** for every change.
- **Works on phones,** with a bottom tab bar, touch drawing and pinch to zoom. Wide plans turn on their side to fill the screen.
- **Day, Dark or Auto** appearance from the **⋯** menu.
- **Backup and restore,** including floor plan images and 3D models, with undo if you restore the wrong file.
- **Download app + data.** One click downloads a .zip with this version of the app, a backup of your data, and a short note on how to restore it.

## Screenshots

| 3D | Wall view |
|---|---|
| ![3D: two floors spread apart with see-through walls, studs and runs](docs/screenshots/3d.png) | ![Wall view: a wall with its studs, a jack and an outlet, and a drill check saying don't drill here](docs/screenshots/wall.png) |

| Upkeep | Cost |
|---|---|
| ![Upkeep: overdue and upcoming reminders with Done buttons, and the history log](docs/screenshots/upkeep.png) | ![Cost: estimated total, materials, hired labor and DIY savings, and a summary by trade with your quotes](docs/screenshots/cost.png) |

| Design view | Outside |
|---|---|
| ![Design view: the floor plan with cabinets, counters and appliances and no runs, with the row of view buttons above it](docs/screenshots/design.png) | ![Outside: a 3D mock-up of the house with siding, roof, trim, door and garage door color swatches](docs/screenshots/outside.png) |

| Lists |
|---|
| ![Lists: runs, total length, upgrade readiness and materials to buy](docs/screenshots/lists.png) |

<sub>Screenshots use made-up example data.</sub>

## Getting started

1. Open `A-Better-House-Tracker-<date>-<mk>.html` in any modern browser, or open it from **PageVault**.
2. Click **Start my house**, or **Explore an example** to look around first.
3. On the **Plan** tab, add a floor plan image and set its scale, or draw the walls. Use **＋ Floor** for the basement and upstairs.
4. Place equipment with the **Item** tool and draw cables and pipes with the **Run** tool.
5. Before you drill, open **Wall view** and tap the spot.

Everything works offline. **How to use it** in the **⋯** menu has the full walkthrough and keyboard shortcuts.

> The app only knows what you've mapped, and studs are estimated from their spacing. Always check with a stud finder or wire detector before drilling.

## Opening the file on your devices

**Easiest: the web link.** Open **[seanwithanai.github.io/A-Better-House-Tracker](https://seanwithanai.github.io/A-Better-House-Tracker/)** on any phone, tablet or computer. It's this same app, served by GitHub, and it always has the newest version. Nothing is sent anywhere unless you connect an AI server yourself: your data is saved in that browser on that device, just like the downloaded file. On iPhone or iPad, open it in Safari, tap **Share** (on iOS 26 and later, tap **•••** first), then **Add to Home Screen** to keep it like an app. On Android, use Chrome's **⋮ → Add to Home screen**.

Prefer to keep your own copy of the file? The steps below cover that.

The app is one self-contained `.html` file: no install, no account, nothing else to download. Download `A-Better-House-Tracker-<date>.html`: open it in the file list above, then use the **Download raw file** button (↓) at the top right of the file view.

**Desktop (Windows, macOS, Linux)**
1. Download the file and move it somewhere permanent, like Documents.
2. Double-click it. It opens in your default browser (Chrome, Edge, Firefox, Safari and Brave all work).
3. Bookmark it, and always open it the same way: same file, same place, same browser. Your data is saved in that browser for that file, so a copy in another folder or another browser starts empty.

**iPhone and iPad**
**Because of iOS, an HTML file saved on your iPhone or iPad can't be opened in Safari.** Use one of these instead:
- **The web link (recommended).** See above.
- **PageVault.** Open the app's PageVault link in **Safari**, then tap **Share** (on iOS 26, tap **•••** first, then **Share**) and **Add to Home Screen**. It then opens like a regular app, and your data is saved on your server and syncs with your other devices.

**Android**
1. Download the file in Chrome.
2. Open it from Chrome: **⋮ → Downloads** and tap the file (or from the Files app, **Open with → Chrome**).
3. Open it from Chrome's Downloads each time, and keep backups (the app reminds you after 7 days), or use **PageVault** so your data lives on your server instead.

**Moving to another device:** download a backup in the app, open the same version on the new device, and restore the backup there. With PageVault there's nothing to move.

## Where your data is stored

| Opened from… | Saved to | Badge shown at the top |
|---|---|---|
| **PageVault** | Your own server only, separately for each signed-in person, including floor plan images and 3D models. Nothing is kept in the browser. | *Saved to your server* |
| **A local file** | This browser only. Saved in the browser's large storage (IndexedDB), so floor plan images and 3D models fit; the app asks the browser to keep it rather than clear it to free up space. Use **Back up & restore** to keep a copy. | *Saved on this device only* |

## Versioning

Only the newest release is kept in the repo: `A-Better-House-Tracker-2026-12-26-mk3.html`. Each new release replaces it, and `docs/index.html` (what the web link opens) is updated to match. Your data isn't stored in the file, so moving to a new release keeps it (download a backup first to be safe).

Releases are named with their date. The first release of a day is just the date; later releases that same day add `mk1`, `mk2`, `mk3`… (the count starts over each day). The version is also shown inside the app.

### Changelog

| Version | Notes |
|---|---|
| **2026-12-26 mk3** | **Ask AI about your data.** A new **Ask AI** button turns a question and a short summary of your data into text for any AI chat, with example questions to start from. The address, floor plan, room names, brands and notes stay out, and so do cameras, locks and other security gear. You choose what to share and see the exact text before you copy it. |
| **2026-12-26 mk2** | **Move and resize rooms.** New **Rooms** tool on the Plan tab (tap **✎ Edit** first): drag a room onto another to swap their names, furniture, appliances and cabinets, or drag a wall or type a size to resize. Outlets, jacks and cable ends in a wall move with it. Outside walls, doors, windows and stairs block changes that won't work. **Ask for a change** in plain words, with a preview before anything is saved; harder requests can go to any AI by copy and paste, or to your own AI server. **Bigger plan on phones:** wide plans turn on their side, and the rows of buttons above the plan take much less space. |
| **2026-12-26 mk1** | **Walk-out basements on the Outside tab.** A lower level with an outside door is now drawn with its siding, door and windows on ground that slopes down to it, instead of being hidden as foundation. New **Site** setting (flat lot, or slope with a walk-out lower level), optional **lake** on the low side, and a **deck** at doors high above the ground. The view buttons read **Walk-out side** and **Uphill side** on a sloped lot. Also: the gap in the siding between stacked floors is closed, and wide windows and patio doors show their panels. |
| **2026-12-19** | **Gutters and drains.** The Outside tab draws K-style gutters along every eave and downspouts (turn them off with **Gutters + downspouts**). New **Downspout** and **Pop-up drain emitter** items: put downspouts on the plan to choose where they go, and draw a drain run from a downspout to an emitter to pipe the water away underground (the Outside tab then shows a boot into the ground instead of a splash block). Both are priced on the Cost tab and come with upkeep reminders. |
| **2026-12-16** | **Building later?** A new card on the Cost tab shows what the house would cost if you build in 1, 3 or 5 years, or a year you choose. Set how fast material and labor prices rise each year, or pick Slow (3%/3%), Expected (5%/4%) or Fast (8%/6%). Quotes grow at the average of the two. The projections are also in the CSV. |
| **2026-12-15 mk14** | New **Recessed soffit light** item for can lights set into the soffit or a porch ceiling. It shows under the eaves on the Outside tab and is priced as its own line on the Cost tab. |
| **2026-12-15 mk13** | **Locked plan and cost options.** The plan opens locked, so a tap or drag only looks around; tap **✎ Edit** to draw, move and change things, and **✓ Done editing** to lock it again. Cost lines can belong to an **option** (for example “Finish the basement”), and the Cost tab shows the total with and without each option. New types: well head, water softener, water filter / treatment, attic access, outdoor wall light and eave outlet for holiday lights. The Outside view draws outdoor lights, porches with a lean-to roof (posts, beam, steps) and a **Holiday lights** switch that strings lights along the eaves. Double-wide garage doors are priced as one door. Fixed: changes to the Cost tab's percentages, square feet and date didn't always stick; door and window trim no longer pokes through the roof. |
| **2026-12-15 mk12** | Stairs can have a **landing** at the top of a flight and start partway down (for L-shaped and U-shaped stairs), and the part of a flight that runs under the floor above is drawn dashed past a break line. |
| **2026-12-15 mk10** | **Stairs and half walls.** New **Stairs** item drawn at real size with a line for every tread and a DN or UP arrow, and as real steps down to the floor below in 3D. Walls lower than the ceiling (half walls) are drawn lighter on the plan. |
| **2026-12-15 mk9** | Fixed: cabinets, counters and closet shelves didn't show in the 3D view. A kitchen sink now sits in the countertop in 3D. |
| **2026-12-15 mk8** | An island with seats for fewer people than one long side holds now puts them all on one side (the other side stays free for a sink or dishwasher), with the overhang on that side only. Cabinets can be taller or shorter than standard, such as 42" uppers to the ceiling, and show that way in 3D. |
| **2026-12-15 mk7** | **Furniture and seating.** New furniture types (sofa / sectional piece, table, bed, desk, TV) on a **Furniture** layer, shown in the Design view and in 3D. Islands and tables have a **Seats** setting that draws the stools or chairs around them; an island with seats on both sides shows the overhang on both sides. |
| **2026-12-15 mk6** | **Views and cabinets.** A row of views replaces the wall of checkboxes: Everything, Design (no runs, just the layout with cabinets and appliances), Electrical, Network & data, Low voltage, Plumbing, Air ducts & HVAC and Framing, plus **Save as my view** for your own. The layer checkboxes are still there under **Customize layers**. New cabinet types: base cabinet + countertop, wall cabinet, tall pantry cabinet, countertop and closet shelf + rod, on their own **Cabinets & counters** layer, drawn on the plan and in 3D. |
| **2026-12-15 mk5** | **Symbols and real-size appliances.** Every item type has its own symbol instead of a letter badge: supply registers (air in), returns (air back) and exhaust fans (air out) are easy to tell apart. Appliances and fixtures (refrigerator, range, hood, microwave, dishwasher, washer, dryer, island, sinks, toilet, vanity, tub, shower, bench + hooks) are drawn at real size on the plan and in 3D, with width, depth and facing. New **Appliances & fixtures** layer and an **EV charger** type. The Outside view adds a patio slab outside patio doors and a landing outside other outside doors. |
| **2026-12-15 mk4** | **Doors, windows and the outside.** New **Door / window** tool for doors, windows, patio doors, barn doors, bifold and garage doors, with swings on the plan, openings and glass in 3D and the wall view, and counts on the Cost tab. New **Outside** tab with a 3D mock-up of the house and color swatches for the siding, roof, trim, front door and garage doors. |
| **2026-12-15 mk3** | **Cost estimate.** A new **Cost** tab estimates what it would cost to build (or redo) the house today: materials and labor line by line, with quantities from the plan, a starter list of the usual parts of a build, “I do it” to drop labor, a GC fee, contingency and sales tax, and **Your quote** per trade to replace an estimate with a real bid. Every price is editable and the totals are marked as estimates. Also new: an **Appliance** item type, and **Cables / pipes in this run** so a run with 2 cables counts twice in lengths, materials and cost. |
| **2026-12-15 mk2** | **Add houses from a file.** In **Back up & restore**, a new **Add houses from a file** button adds the houses from a backup or a shared plan next to the ones you already have, with undo, instead of replacing everything like **Restore** does. |
| **2026-12-15 mk1** | **Upkeep.** Each item and run now has a history (installed, inspected, repaired, replaced…, with notes and cost) and reminders to inspect, test, clean, service or replace it, with suggestions for each type. A new **Upkeep** tab lists what's overdue and coming up, with a count on the tab, and the full history with CSV and print. Reminders can go to **A Better Life Tracker** as chores (automatic in PageVault, where ticking one off there logs it here; or as a file) or to any calendar (.ics). **More outlet types:** GFCI, 240 V, outdoor and floor outlets, and Lists can show all outlets at once. Continuing a run keeps its details and history. |
| **2026-12-15** | First release. Floor plans with images, scale and tracing; multiple floors; studs; equipment and fixtures; cable, wire and pipe runs with drops and risers; wall view with drill check; 3D view with see-through walls and GLB, glTF, OBJ and STL models; lists, materials and upgrade readiness; a library of types; several houses; undo; backup, restore and download app + data. |
