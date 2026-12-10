# Batch post processing for Vehicle Floor Strength under Heavy Object Drop Impact simulation

A META Post v23 tool for finding the **lowest deformed Z coordinate** across LS-DYNA result cases and exporting the results to Excel.

The tool was developed for vehicle-floor heavy-object impact post-processing. In the example study, a 30 kg dumbbell drops from 3 m; the resulting floor movement is evaluated for possible battery-pack contact. The script measures minimum Z, **not clearance or maximum displacement directly**.

## Pages

- [User Guide](User-Guide): setup, GUI inputs and Excel output.
- [How It Works](How-It-Works): processing logic and code structure.
- [Troubleshooting](Troubleshooting): common errors and fixes.

**Script:** `Download Zmin_Batch_v2.2_GUI_PROD.py`  
**Internal version:** `2.3.1_GUI_PROD`  
**Target:** META Post v23 / Python 3.8

**Important:** The script clears existing resultsets in the active META model. Use a dedicated session when necessary.
