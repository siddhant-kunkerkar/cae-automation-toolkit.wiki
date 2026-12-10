# User Guide

## 1. Prepare META

- Open the relevant model in **META Post v23**.
- Confirm the target node group exists.
- Ensure embedded Python 3.8 can import `openpyxl`.
- Save your current META session: the batch **clears loaded resultsets**.

## 2. Prepare results

Choose a parent folder containing one or more result-case folders. The script searches **recursively** for files named exactly `a_fz_d3plot`.

```text
Results/
  Drop_A/a_fz_d3plot
  Drop_B/a_fz_d3plot
  Other/Nested_Case/a_fz_d3plot
```

## 3. Run the script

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

## 4. Review results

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

## Before rerunning

The selected Excel file may be **overwritten**. Keep a backup if required. Existing META resultsets are deleted during processing.