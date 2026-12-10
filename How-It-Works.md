# How It Works

## Engineering objective

The tool supports vehicle-floor impact analysis, such as a 30 kg dumbbell dropped from 3 m. It identifies the **lowest deformed Z coordinate** in a selected node group and state range. It does **not** directly calculate maximum displacement or the gap to the battery pack.

## Processing workflow

1. **Validate:** check model, results folder, Excel destination, group name and state indexes.
2. **Discover:** recursively find every folder containing `a_fz_d3plot`.
3. **Select nodes:** collect nodes from the specified META group.
4. **Load case:** delete existing resultsets, then load all LS-DYNA displacement resultsets.
5. **Analyze:** compare each selected node's deformed Z coordinate at every selected resultset index.
6. **Record:** store the minimum-Z node, time, Z displacement and status.
7. **Export:** format the Excel workbook and save through a temporary file before replacing the destination.

## Main classes

| Class | Responsibility |
| --- | --- |
| `BatchConfig` | Validate and store GUI settings |
| `ZMinBatchProcessor` | Find cases, load results and coordinate the batch |
| `ZMinAnalyzer` | Identify minimum Z over nodes and resultsets |
| `ExcelExporter` | Format and save the `.xlsx` report |
| `BatchWindow` | Display BCGUI controls and handle Run/Close |

## Key technical details

- `State Start` and `State End` are **zero-based inclusive list indexes**, not necessarily solver state IDs.
- Results are loaded using `results.LoadDeformations(..., 'DYNA', 'all', 'Displacements')`.
- Narrowing the analysis range reduces comparisons **after loading**, not the load itself.
- The Case label is the final folder name; different paths can share the same label.
- Per-case errors are written as `FAILED`; the batch continues.

## Known risks and possible improvements

- **Current behavior:** deletes all resultsets in the active model before each case. **Improvement:** track and delete only resultsets created by the tool.
- **Current behavior:** existing Excel output may be replaced. **Improvement:** add an overwrite confirmation.
- **Current behavior:** duplicate final folder names can be ambiguous. **Improvement:** export paths relative to the selected root.
- **Current behavior:** minimum Z alone does not prove contact. **Improvement:** add reference geometry/clearance calculations if required by the engineering method.