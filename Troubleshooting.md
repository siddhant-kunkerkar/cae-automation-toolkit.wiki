# Troubleshooting

## `No module named 'openpyxl'`

META Post v23 uses embedded Python 3.8. Make `openpyxl` and `et_xmlfile` available to **that interpreter**, not just a separate system Python installation.

## `No META group found with name ...`

Enter the exact **META group name**, not its numeric set ID. The default text is `front`.

## `No folders containing 'a_fz_d3plot' were found`

Check the selected root folder and exact filename. The script searches recursively but only recognizes files named `a_fz_d3plot`.

## `State Start/End is outside the available resultset indexes`

Indexes start at **0**, and both endpoints are included. For 10 loaded resultsets, valid indexes are **0–9**. The default range 8–14 requires at least 15 resultsets.

## A case is marked `FAILED`

Check the Excel `Status` column. Common causes include displacement loading failure, insufficient resultsets or missing coordinate data. Other cases continue processing.

## The Excel report cannot be saved

Confirm the output directory exists, you have write permission and the workbook is not locked by Excel. Export saves to a temporary file before replacing the selected destination.

## Existing META results disappeared

This is a known limitation: the script **deletes all existing resultsets in the active model** before each case. Save your session and use a dedicated model/session when necessary.

## The lowest Z does not match maximum displacement

These are different measurements. `Zmin` is the lowest **deformed coordinate**; `dZ` is the displacement of that same node at the selected time. Neither automatically gives battery clearance. Confirm the coordinate system, initial geometry and selected state range.
