<p align="center">
  <img src="assets/icon.png" width="120" alt="AS Design Tools icon">
</p>

<h1 align="center">AS Design Tools</h1>

<p align="center">
  Reinforced concrete design for <b>CSI ETABS</b>, <b>CSI SAFE</b> and <b>Revit</b>, by Ali Sabri.<br>
  Design codes: <b>ACI 318-19</b> · <b>Eurocode 2 (2004)</b> · <b>ECP 203-2025</b>
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a>
</p>

![AS Design Tools: the tool catalogue](assets/screens/catalog.png)

This page is the place to **download and update** AS Design Tools. It holds the program and the Revit add-in installer as [Releases](../../releases). It contains no source code.

## What it does

AS Design Tools reads your CSI ETABS or SAFE model (or takes manual input), designs and checks the reinforced concrete, shows every step of the calculation, and writes the reports. The results go back to your drawings through the Revit add-in.

- **Columns**: column check with N-M2-M3 interaction, slenderness, ties, cracking condition, spiral and composite columns, a 3D column window.
- **Walls**: pier check by level, ductile and ordinary piers (ECP 203-2025 6-8), end zones, shear, slender walls, drawn rebars and Copy RFT between piers.
- **Beams**: flexure, shear and torsion by station, labels and details, a calculation sheet for every span.
- **Slabs**: normal stresses design with extra rebars, shear stresses (punching and one-way shear) with drops and openings, deflection check, stairs.
- **Foundations**: isolated, combined and strap footings, pile caps, retaining walls, water tanks.
- **Manual tools** (no model needed): Section Designer, beam section design, bar anchorage and laps, deep beams, strut-and-tie, corbels, fire rating, wind and seismic loads, load combinations.
- **Model tools**: load combinations and model check, merge from E2K / F2K, fix errors and warnings, ETABS load upgrade, SAFE model from ETABS.
- **Reports and files**: calculation reports (PDF and Excel), save and open your work, light and dark look.

### A few screens

| Walls Design | Shear stresses (punching) |
|---|---|
| ![Walls Design](assets/screens/walls.png) | ![Shear Stresses Check](assets/screens/punching.png) |

| Beam Section Design | Footings |
|---|---|
| ![Beam Section Design](assets/screens/beam-section.png) | ![Footings](assets/screens/footings.png) |

| Deflection Check | Water Tanks |
|---|---|
| ![Deflection Check](assets/screens/deflection.png) | ![Water Tanks](assets/screens/water-tanks.png) |

_The pictures use the program's built-in demo models._

## Revit add-in

**AS Design Tools for Revit** brings the design into Revit (Revit 2022 to 2027):

- **Import**: reads the exchange file made by *Export to Revit...* and creates the reinforcement in the matching floors: slab extra bars as rebar sets, beam and column tags and tables, the wall schedule, sections and bar bending schedules.
- **Revit to ETABS**: converts the structural elements of a Revit project into an ETABS model (Revit 2024 and newer).
- **Columns & Walls**: grid dimensions for every column, align columns, select a whole stack, column check against the grid.

## Install

**The program**

1. Download `AS-Design-Tools-<version>.exe` from the [latest release](../../releases/latest).
2. Put it in a folder of your choice and run it. There is nothing else to install.
3. A licence is needed to use the program: see *About > License*, or contact the author below.

Windows may show a SmartScreen warning for a newly downloaded program: choose *More info*, then *Run anyway*.

**The Revit add-in**

1. Download `AS-Design-Tools-for-Revit-Setup-<version>.exe` from the same release.
2. Run it, tick the Revit versions you use and press Install. It is ready-made: no .NET SDK is needed.
3. Start Revit and open the **AS Design Tools** tab on the ribbon.

## Update

- **The program**: open *About* and press **Check for updates...**. It looks at this page, asks before it downloads, checks the file and starts the new version. Your old exe stays where it was.
- **The Revit add-in**: open the add-in's *About* (ribbon tab *AS Design Tools*) and press **Check for updates...**. It downloads the new installer and offers to run it. Revit can stay open; the tools update at once, and the installer tells you if Revit must start again.
- By hand: download the new files from the latest release and run them the same way.

`latest.json` in this repository is what the update buttons read: the newest version, the download links and the SHA-256 of each file.

## System requirements

- Windows 10 or 11, 64-bit.
- **CSI ETABS** or **CSI SAFE** for the model tools (the manual tools work without them).
- **Autodesk Revit 2022 to 2027** for the add-in.

## Licence and contact

AS Design Tools is a licensed program by Ali Sabri. All rights reserved. The files here are for users with a licence.

Contact: engr.ali.sabri@gmail.com
