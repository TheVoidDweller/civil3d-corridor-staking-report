# Corridor Staking Report for Civil 3D

**From corridor model to construction staking table, including points that belong to another baseline.**

A Dynamo tool for Autodesk Civil 3D that reads a corridor and writes the Brazilian *Nota de Serviço* (construction staking report) as a formatted Excel workbook. Developed by **Filipe Berbert**, a civil engineer working on road design and engineering automation.

[Connect on LinkedIn](https://www.linkedin.com/in/filipe-b-6b13359a/) · [See my road design toolkit](https://github.com/TheVoidDweller/road-geometric-design-tool)

![Main window: report settings, corridor section viewer at station 0+100 and the table that maps point codes to report columns](assets/window.png)

The interface and the report headings are in **Portuguese**. Column names are free text, so this demonstration uses English ones. All data shown here is fictional.

This repository presents the project, its method and a worked verification example. The source code and the Dynamo graph are not included.

## Why I built this

A staking report lists, station by station, the offset and elevation of every point the crew has to set out: lane edges, shoulder edges, slope limits. Assembling it by hand in a spreadsheet is repetitive, and the work starts again whenever the corridor changes.

The harder part is ramps. Where a ramp runs beside the main road, the points on one cross section belong to different baselines, sometimes to different corridors. The report still needs all of them measured from the main axis.

This tool reads everything from the model, lets the designer choose the points on the section itself, and writes the finished table.

## For readers outside Brazil

| In the report | Meaning |
| --- | --- |
| Nota de Serviço | Construction staking (setting-out) report |
| Estaca | Station. Either 20 m stations or kilometre format |
| Cota: Projeto, Terreno | Elevation: design profile, existing ground |
| Vermelha | Design elevation minus ground elevation at the axis |
| Afast. | Offset from the main axis, negative to the left |
| Incl. (V:H) | Side slope, vertical to horizontal |
| Corte, Aterro | Cut, fill |
| PC; PCV, PIV, PTV | Start of circular curve; start, intersection and end of vertical curve |

## Current features

| Feature | What it does |
| --- | --- |
| Data from the model | Corridors, baselines, point codes and surfaces are read from the open drawing and picked from lists. |
| Section viewer | Draws the corridor section at each station, with ground line, zoom and pan. Click a point to add it to the report. |
| Several baselines | A column can come from the main axis, from a baseline in any corridor, or from any baseline. |
| Repeated codes | When a code appears more than once on a side, the designer picks which occurrence to use, counted from the axis. |
| Stations | Fixed interval or corridor stations, plus horizontal and vertical geometry points. |
| Side slopes | Slope as a percentage and as V:H, with cut or fill identified from its sign. |
| Excel output | Formatted workbook written without Excel. Offsets and elevations are stored as numbers. |
| Templates | The mapping can be saved and reused, with or without opening the window. |

## Method

1. At each station, draw the line perpendicular to the **main axis**, like a sample line.
2. Intersect that line with the corridor **feature lines** (the 3D lines that join points with the same code).
3. Measure each intersection as an offset from the main axis, and read its elevation from the feature line.

The search uses geometry and not baseline ownership, so a ramp edge lands in the main road section with its true offset. Where a point does not exist, the report leaves a merged blank cell.

![Generated staking report: left side, axis and right side, with ramp columns filled only where the ramp exists](assets/staking-report.png)

*Click the image to enlarge it.*

## Worked verification example

The demonstration model is a main road with a 2 % crown and a ramp in a second corridor, diverging at 1:10. The values below were calculated by hand from the model definition and compared with the generated report.

### Case N-01: station 0+100

| Item | Hand calculation | Report |
| --- | --- | --- |
| Design elevation | 100 + 0.02 × 100 = 102.000 m | 102.000 |
| Ground elevation | 100 + 0.005 × 100 = 100.500 m | 100.500 |
| *Vermelha* | 102.000 − 100.500 = 1.500 m | 1.500 |
| Lane edge | 102.000 − 0.02 × 3.60 = 101.928 m | 101.928 |
| Shoulder edge | 101.928 − 0.05 × 2.50 = 101.803 m | 101.803 |
| Left fill slope, 1:1.5 | Meets the ground at offset −7.820 m, elevation 100.656 m | −7.820; 100.656 |
| Ramp, near edge | Ramp axis at 14.000 m, minus 2.00 × √1.01 = 11.990 m | 11.990 |
| Ramp, far edge | 14.000 + 2.00 × √1.01 = 16.010 m | 16.010 |

The ramp fill slope appears as 1:1.51, although it was modelled as 1:1.5. That is expected: the section is perpendicular to the main axis, so it crosses the ramp slope at a small skew.

This checks that the implementation follows its method. It is not an independent certification.

## Engineering workflow

1. **Rebuild the corridor**, so that the model is up to date.
2. **Open the graph in Dynamo** and run it. The window opens with the drawing data loaded.
3. **Choose the main axis**, the ground surface and the stations.
4. **Pick the points** on the section and set their names and order.
5. **Generate the report**, then compare a few stations with the model before using it.

## How it is built

Python on Dynamo for Civil 3D, using the Civil 3D .NET API and a Windows Forms interface. The Excel file is written directly, with no Excel installation or add-in. The tool runs from a single Dynamo file and needs no administrator rights, which matters on managed company computers.

Developed for Civil 3D 2026 (Dynamo 3.4).

## Technical scope and status

- The window has been opened and used inside Civil 3D 2026. The example on this page was generated outside Civil 3D, from simulated corridor objects.
- Between corridor stations the feature line is a straight segment. Values are exact only where the report station is also a corridor station.
- Station equations are not handled. Raw stations are used.
- Occurrences are counted among the points found at each station. If one of two repeated points is missing near the end of a ramp, the remaining one becomes the first.

Results must be verified by the responsible engineer. The project makes no claim of certification or measured productivity gains.

## Roadmap

These are possible next steps, not commitments:

- English interface and report headings.
- Support for station equations.
- Automatic comparison with the Civil 3D corridor points report.

## About the developer

**Filipe Berbert Miranda**  
**Road Design Engineer | Digital Engineering | Automation | Computational Workflows**

I am a Brazilian civil engineer with experience in road geometric design and infrastructure projects. I build tools that reduce repetitive engineering tasks, and I am interested in opportunities in road design, digital engineering and automation, including international roles and relocation.

[LinkedIn](https://www.linkedin.com/in/filipe-b-6b13359a/) · [GitHub](https://github.com/TheVoidDweller)

## Feedback

Technical feedback is welcome, especially on how staking reports are organized in other countries. Please use fictional or anonymized examples when describing a workflow.

---

*Independent project. Autodesk, AutoCAD and Civil 3D are trademarks of Autodesk, Inc., which has no connection with this tool.*
