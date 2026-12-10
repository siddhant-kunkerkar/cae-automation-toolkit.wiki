# META: Vehicle Floor Impact | Batch post processing

**BETA CAE META Post · Python 3.8 and above

A single reference page for the Zmin Batch automation tool: purpose, usage, processing logic, and common problems.

**On this page:** [Overview](#overview) · [User Guide](#user-guide) · [How It Works](#how-it-works) · [Troubleshooting](#troubleshooting)

---

## Overview

A GUI-based Python tool for **BETA CAE META Post** that finds the node with the **lowest deformed Z coordinate** across selected result states and exports one row per LS-DYNA case to Excel.

- **Script:** `Download Zmin_Batch_v2.2_GUI_PROD.py`
- **Version:** `2.3.1_GUI_PROD` (as declared in the supplied Python script)
- **Environment:** META Post v23, embedded Python 3.8

## Engineering application

Developed to support CAE post-processing of **vehicle floor strength under heavy-object impact**. In the example study, a **30 kg dumbbell is dropped from 3 m**, and floor-panel movement is assessed for possible contact with the battery pack beneath the floor.

**Measurement note:** The tool reports the **minimum deformed Z coordinate**, not automatically the maximum downward displacement or the clearance to the battery. Those require separate interpretation using the model's coordinate system and reference geometry.

## Features

- Recursively discovers result-case folders; no fixed case count or folder naming pattern.
- Loads LS-DYNA displacement results for each case.
- Searches a selected META node group and resultset range for the minimum Z coordinate.
- Exports node ID, time, Z displacement (`dZ`), minimum Z (`Zmin`) and status to a formatted Excel workbook.
- Records failed cases and continues with the remaining cases.

## Requirements

- META Post window with the relevant model and node group loaded.
- Embedded Python 3.8 with `openpyxl` and its dependency `et_xmlfile` available.
- Result folders containing a file named **`a_fz_d3plot`** (exact name expected by the script).

## Quick start

1. Open the model in META and run `Download Zmin_Batch_v2.2_GUI_PROD.py` in the Script Editor.
2. Select the **Results root folder** and **Excel output file**.
3. Enter the **META Set Name** (group name, not numeric ID; default `front`).
4. Enter **State Start** and **State End** The result states (time-steps) between which the desired output is available. 

   Selecting fewer resultsets reduces coordinate comparisons, but **does not reduce the number of resultsets loaded** and can miss the true minimum if it occurs outside the selected range.
5. Click **Run**. Review the completion summary and Excel report.


## Example results layout

```text
Results/
├── Drop_A/
│   └── a_fz_d3plot
├── Drop_B/
│   └── a_fz_d3plot
└── Other/
    └── Nested_Case/
        └── a_fz_d3plot
```

The tool searches recursively. The **Case** column uses the final folder name (`Drop_A`, `Drop_B`, `Nested_Case`).

## Excel output

| Column | Meaning |
| --- | --- |
| Case | Result-case folder name |
| NodeID | Node with the minimum deformed Z coordinate |
| Time | Simulation time at that minimum |
| dZ | Z-direction displacement of the same node at that time |
| Zmin | Minimum deformed Z coordinate |
| Status | `OK` or `FAILED` with a reason |

## Important precautions

- **Existing META resultsets are deleted** before each case is loaded. Save your session or run in a dedicated session.
- **The selected Excel file is replaced** when export succeeds. Back it up first if needed.
- State indexes are positions in the loaded resultset list, **not necessarily solver state IDs**.
- Two folders with the same final name can produce duplicate Case labels.
- If an individual case fails, its failure is recorded and the batch continues. If no matching cases exist, processing stops.

> **Publication note:** Check company/customer approval before publishing project-specific impact details or proprietary models/results in a public repository.

---

## User Guide

### 1. Prepare META

- Open the relevant model in **META Post v23**.
- Confirm the target node group exists.
- Ensure embedded Python 3.8 can import `openpyxl`.
- Save your current META session: the batch **clears loaded resultsets**.

### 2. Prepare results

Choose a parent folder containing one or more result-case folders. The script searches **recursively** for files named exactly `a_fz_d3plot`.

```text
Results/
  Drop_A/a_fz_d3plot
  Drop_B/a_fz_d3plot
  Other/Nested_Case/a_fz_d3plot
```

### 3. Run the script

Run `Download Zmin_Batch_v2.2_GUI_PROD.py` from META's Script Editor.

| GUI field | Enter |
| --- | --- |
| Results root folder | Parent folder to search |
| Excel output file | Destination `.xlsx` file |
| META Set Name | Existing **group name**, e.g. `front` (not numeric ID) |
| State Start | First resultset index, starting at 0 |
| State End | Last resultset index, **inclusive** |

Default state indexes: **8–14**, including 8, 9, 10, 11, 12, 13 and 14, if available.

The range is chosen manually based on the expected impact period. A smaller range reduces node/state comparisons but **all displacement resultsets are still loaded**. Check that the true minimum does not occur outside the range.

### 4. Review results

Click **Run**. The completion message shows cases found, succeeded and failed. Open the Excel file and check:

| Column | Meaning |
| --- | --- |
| Case | Name of the folder containing the result file |
| NodeID | Node at the minimum deformed Z |
| Time | Simulation time at that minimum |
| dZ | Z displacement of that node |
| Zmin | Minimum deformed Z coordinate |
| Status | `OK` or failure explanation |

**Interpretation:** Minimum Z is a coordinate, not automatically maximum downward displacement or battery clearance. Check the coordinate system and geometry before drawing engineering conclusions.

### Before rerunning

The selected Excel file may be **overwritten**. Keep a backup if required. Existing META resultsets are deleted during processing.

---

## How It Works

### Processing workflow

1. **Validate:** check model, results folder, Excel destination, group name and state indexes.
2. **Discover:** recursively find every folder containing `a_fz_d3plot`.
3. **Select nodes:** collect nodes from the specified META group.
4. **Load case:** delete existing resultsets, then load all LS-DYNA displacement resultsets.
5. **Analyze:** compare each selected node's deformed Z coordinate at every selected resultset index.
6. **Record:** store the minimum-Z node, time, Z displacement and status.
7. **Export:** format the Excel workbook and save through a temporary file before replacing the destination.

### Main classes

| Class | Responsibility |
| --- | --- |
| `BatchConfig` | Validate and store GUI settings |
| `ZMinBatchProcessor` | Find cases, load results and coordinate the batch |
| `ZMinAnalyzer` | Identify minimum Z over nodes and resultsets |
| `ExcelExporter` | Format and save the `.xlsx` report |
| `BatchWindow` | Display BCGUI controls and handle Run/Close |

### Key technical details

- `State Start` and `State End` are **zero-based inclusive list indexes**, not necessarily solver state IDs.
- Results are loaded using `results.LoadDeformations(..., 'DYNA', 'all', 'Displacements')`.
- Narrowing the analysis range reduces comparisons **after loading**, not the load itself.
- The Case label is the final folder name; different paths can share the same label.
- Per-case errors are written as `FAILED`; the batch continues.

### Known risks and possible improvements

- **Current behavior:** deletes all resultsets in the active model before each case. **Improvement:** track and delete only resultsets created by the tool.
- **Current behavior:** existing Excel output may be replaced. **Improvement:** add an overwrite confirmation.
- **Current behavior:** duplicate final folder names can be ambiguous. **Improvement:** export paths relative to the selected root.
- **Current behavior:** minimum Z alone does not prove contact. **Improvement:** add reference geometry/clearance calculations if required by the engineering method.

---

## Troubleshooting

### `No module named 'openpyxl'`

META Post v23 uses embedded Python 3.8. Make `openpyxl` and `et_xmlfile` available to **that interpreter**, not just a separate system Python installation.

### `No META group found with name ...`

Enter the exact **META group name**, not its numeric set ID. The default text is `front`.

### `No folders containing 'a_fz_d3plot' were found`

Check the selected root folder and exact filename. The script searches recursively but only recognizes files named `a_fz_d3plot`.

### `State Start/End is outside the available resultset indexes`

Indexes start at **0**, and both endpoints are included. For 10 loaded resultsets, valid indexes are **0–9**. The default range 8–14 requires at least 15 resultsets.

### A case is marked `FAILED`

Check the Excel `Status` column. Common causes include displacement loading failure, insufficient resultsets or missing coordinate data. Other cases continue processing.

### The Excel report cannot be saved

Confirm the output directory exists, you have write permission and the workbook is not locked by Excel. Export saves to a temporary file before replacing the selected destination.

### Existing META results disappeared

This is a known limitation: the script **deletes all existing resultsets in the active model** before each case. Save your session and use a dedicated model/session when necessary.

### The lowest Z does not match maximum displacement

These are different measurements. `Zmin` is the lowest **deformed coordinate**; `dZ` is the displacement of that same node at the selected time. Neither automatically gives battery clearance. Confirm the coordinate system, initial geometry and selected state range.
