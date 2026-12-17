---
name: cl-tiff-analyser
description: "Analyse ODEMIS / Delmic cathodoluminescence (CL) spectral TIFF files through the CL TIFF Analyser MCP server: read a TIFF, compute per-pixel spectral maps (intensity, peak wavelength, peak intensity, centroid, band ratio, integrated intensity, Gaussian R2, FWHM half-max / Gaussian / Lorentzian), extract pixel or ROI spectra, fit multi-peak spectra, fit trends (Varshni, Arrhenius, linear, quadratic, power), apply denoise, and export map PNGs, spectrum CSVs and cropped OME-TIFF. Use when the user mentions ODEMIS / Delmic CL TIFF, CL TIFF Analyser, cathodoluminescence mapping, or wants an AI agent to analyse such data through the cl-tiff-analyser MCP tools."
---

# CL TIFF Analyser (MCP)

CL TIFF Analyser is a Windows desktop tool for ODEMIS / Delmic SPARC cathodoluminescence
spectral TIFFs. It ships a headless MCP server (stdio JSON-RPC) exposing its core as 8 tools.

## Prerequisites

The MCP client must be able to launch the server. Either:

- **Installed build (Windows, no Python needed)**: install CL TIFF Analyser, then point the MCP client at the installed exe:

  ```json
  {
    "mcpServers": {
      "cl-tiff-analyser": {
        "command": "C:/Program Files/CL TIFF Analyser/CL-Analyser.exe",
        "args": ["--mcp"]
      }
    }
  }
  ```

  (Default install paths: `C:\Program Files\CL TIFF Analyser\CL-Analyser.exe` for a machine-wide install, `%LOCALAPPDATA%\Programs\CL TIFF Analyser\CL-Analyser.exe` for a per-user install. Use the actual install folder if customised.)

- **From source**: `python mcp_server.py` (Python 3.11 + `pip install -r requirements.txt`; no PyQt needed).

The server is stateless between calls except for a small per-process cache of the last two opened TIFFs. It never needs the GUI window to be open.

## Tools

| Tool | What it does |
| --- | --- |
| `read_tiff` | shape (rows, cols, bands), wavelength range, pixel size, layers, warnings |
| `compute_mapping` | per-pixel map for any mapping mode; optional PNG (with export preset) and/or `.npy` |
| `get_spectrum` | pixel spectrum (row+col) or ROI mean spectrum + peak/centroid/total; optional CSV or spectrum PNG (`output_png`) |
| `fit_spectrum` | multi-peak Gaussian/Lorentzian fit of a pixel or ROI spectrum; optional fitted-spectrum PNG (`output_png`) |
| `fit_trend` | Varshni / Arrhenius / linear / quadratic / power fit of x/y pairs |
| `denoise` | SG or PCA denoise statistics for the whole cube |
| `export_ome_tiff` | ODEMIS-compatible OME-TIFF with preview / SEM survey / concurrent layers; `roi` zeroes the spectrum outside the ROI |
| `get_preset` | current map export preset (background, font, dpi, scale bar, legend frame, grid...) |

Full parameter list: [references/tools.md](references/tools.md).

## Conventions

- **Coordinates are 1-based** and inclusive. `row`/`col` address a pixel (or a point on the map).
- `roi` = `[row_start, col_start, row_end, col_end]` (1-based inclusive; corners in any order).
- `band` = `[low, high]` in nm. For angle-resolved data (no wavelength calibration) the axis is the **channel index** 1..N, not nm.
- `mode` values: `intensity`, `peak_wl`, `peak_intensity`, `centroid`, `band_ratio`, `integrated_top`, `fit_rsquare`, `fwhm`, `fwhm_gauss`, `fwhm_lorentz`.
- `denoise` values: `off`, `sg11`, `sg21`, `pca4`, `pca8`, `pca16`.
- `smooth_window`: odd Hann window over the spectral axis, `1` = off (allowed 1..25).
- Every tool returns one `text` content block containing JSON. Parse it; errors come back as `isError: true` with a short `ValueError`/`TypeError` message.

## Standard workflows

### 1. Inspect a file first

Call `read_tiff` before anything else and read `rows`, `cols`, `bands`, `wavelength_min/max`, `pixel_size_um`, `axis` and `warnings`. Use the wavelength range to choose `band` (for intensity / band_ratio) instead of guessing.

### 2. Compute a map and save a figure

```json
{"path": "D:/data/scan.ome.tiff", "mode": "peak_wl", "output_png": "D:/out/peak_wl.png"}
```

Add `band: [400, 500]` for intensity/band_ratio, `roi: [10, 10, 40, 40]` to map only a region, `colormap` + `vmin`/`vmax` to fix the colour axis, `output_npy` to keep the raw float64 array. FWHM modes (`fwhm*`) and `fit_rsquare` are the slow ones - keep the image small or use an ROI.

### 3. Spectra and peak fitting

- Pixel: `get_spectrum {path, row, col}`
- ROI mean: `get_spectrum {path, roi}` (add `output_csv` for a file)
- Fit: `fit_spectrum {path, row, col}` or `{path, roi}`, `model: "gaussian" | "lorentzian"`, `max_peaks` (1..8). Returns peaks with `centre_nm`, `fwhm_nm`, `amplitude`, `rsquare`.
- Figures: both tools take `output_png` and write a spectrum PNG styled with the GUI's spectrum export preset; `fit_spectrum` adds the fit curve, components and per-peak labels (ROI mode also draws the min-max band).

### 4. Trend fits

`fit_trend {x: [...], y: [...], kind: "varshni" | "arrhenius" | "linear" | "quadratic" | "power"}`. Varshni/Arrhenius need x > 0 (temperature in K), at least 4 points.

### 5. Denoise and export

- `denoise {path, mode}` returns mean/max delta and the % of changed samples.
- `export_ome_tiff {path, output, roi?}` writes an ODEMIS-compatible OME-TIFF keeping the SEM layers; `roi` zeroes the spectrum outside the ROI (grid kept).

## Pitfalls

- **Angle-resolved files** (`axis: "channel"`): the axis is the channel number, not nm - do not label it nm.
- **Slow modes**: `fwhm_gauss`, `fwhm_lorentz`, `fit_rsquare` fit every pixel; 345x326 takes about 30-45 s (75x75 about 1-2 s). `fwhm` (half-max) is fast (about 2 s for 345x326).
- **PNG styling** comes from the GUI's saved Export Preset (`get_preset` shows it: background, font, dpi, scale bar, legend frame, grid). Pass `colormap`, `vmin`, `vmax` explicitly for a stable colour axis.
- `get_spectrum` returns the full wavelength and intensity arrays (1024 entries typically) in the JSON text - do not print them into a chat response; summarise or write `output_csv`.
- Only two files are cached per server process; opening a third evicts the oldest.
- OME-TIFF export keeps the preview, SEM survey and concurrent layers (same as the GUI export); with `roi` the spectrum is zeroed outside the ROI and the original grid / geometry are kept.
- The MCP server does not expose the GUI's interactive tools (ROI dialog, line scan, trend panel, guided export windows) - only the 8 functions above.
