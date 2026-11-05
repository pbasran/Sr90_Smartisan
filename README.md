# Sr90_Smartisan

Local, browser-based GUI that generates Snapmaker Artisan G-code and trajectory plans for raster irradiation of a 48-well plate with the RADAR Sr-90/Y-90 source.

Release 1.0.0 is the RADAR Artisan Control v1.3 GUI.

## [▶ Launch the GUI](https://pbasran.github.io/Sr90_Smartisan/)

Runs entirely in your browser (hosted with GitHub Pages). Nothing is uploaded; all calculations and exports happen locally. To run it offline, download `index.html` and open it.

## Use

1. Open `index.html` in Safari, Chrome or Firefox. It is a single file and needs no server or network.
2. Edit the calibration values in the GUI, or load `RADAR_calibration.txt`.
3. Check geometry, travel-limit and speed validation and the raster preview.
4. Export horizontal or vertical dry-run G-code, the trajectory CSVs, and the updated calibration file.

## Calibration

`RADAR_calibration.txt` is the single source of truth: source dose rate, dose prescriptions, raster offsets, plate geometry, source-reference geometry, machine limits and feed rates.

With `dry_run_use_source_reference_geometry = true`, the commanded initial/return Y is `source_reference_y_machine_mm` and the raster head Z is `source_end_height_above_bed_mm`.

## Status and safety

This generates dry-run proxy-motion G-code only. It is not commissioned control of a live radioactive source.

- The dose rate (0.2123 Gy/s) is a provisional literature value, not a commissioned cell-plane dose rate.
- Source-to-head offsets are unmeasured (`source_geometry_validated = false`).
- Transit dose, shielding and shutter geometry are not modeled.

Verify the generated G-code starts with `G1 Z280.000` and `G1 X175.000 Y400.000` at the default calibration, and that changing the source-reference values changes those commands. If not, do not run it.
