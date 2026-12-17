# cl-tiff-analyser MCP tool reference

All tools take a JSON object and return one text block with JSON. Coordinates are 1-based;
`roi` is `[row_start, col_start, row_end, col_end]` (inclusive, corners in any order).

## read_tiff

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| path | string | yes | ODEMIS CL TIFF (.ome.tiff / .tif) |

Returns: file, rows, cols, bands, wavelength_min, wavelength_max, wavelength_count,
axis ("wavelength" | "channel"), axis_label, pixel_size_um, mode, layers
{survey, concurrent, preview}, layer_geometry, pages, acquisition_date, warnings.

## compute_mapping

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| path | string | yes | |
| mode | string | yes | intensity, peak_wl, peak_intensity, centroid, band_ratio, integrated_top, fit_rsquare, fwhm, fwhm_gauss, fwhm_lorentz |
| band | [low, high] nm | no | integral window for intensity / band_ratio |
| ratio_bands | [[l1,h1],[l2,h2]] | no | band_ratio bands |
| smooth_window | int 1..25 | no | Hann smoothing, default 1 |
| denoise | string | no | off, sg11, sg21, pca4, pca8, pca16 |
| roi | [r0,c0,r1,c1] | no | compute on a crop only |
| colormap | string | no | parula (default), viridis, turbo, jet, hsv, gray, hot, bone |
| vmin / vmax | number | no | colour axis range for the PNG |
| output_png | string | no | write a map PNG (export preset styling) |
| output_npy | string | no | write raw float64 .npy |

Returns: mode, label, units, shape, stats {count, min, max, mean, median, nonzero},
roi (if given), output_png / output_npy (if written).

## get_spectrum

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| path | string | yes | |
| row, col | int | pixel mode | 1-based |
| roi | [r0,c0,r1,c1] | ROI mode | mean spectrum over the ROI |
| band | [low, high] nm | no | trim the returned arrays to the band |
| smooth_window | int | no | 1..25 |
| denoise | string | no | off / sg11 / sg21 / pca4 / pca8 / pca16 |
| output_csv | string | no | wavelength_nm,intensity CSV |
| output_png | string | no | rendered spectrum PNG (spectrum export preset) |

Returns: kind (pixel | roi_mean), wavelengths_nm[], intensity[], total,
peak_wavelength_nm, peak_intensity, centroid_nm, output_csv / output_png (if written).

## fit_spectrum

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| path | string | yes | |
| row, col | int | pixel mode | |
| roi | [r0,c0,r1,c1] | ROI mode | |
| band | [low, high] nm | no | fit on a band only |
| model | string | no | gaussian (default) / lorentzian |
| max_peaks | int 1..8 | no | default 4 |
| smooth_window | int | no | |
| denoise | string | no | |
| output_png | string | no | fitted-spectrum PNG (fit curve, components, peak labels, min-max band on ROI) |

Returns: model, valid, rsquare, baseline, peaks [{centre_nm, fwhm_nm, amplitude, rsquare}],
output_png (if written).

## fit_trend

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| x | number[] | yes | excitation (T in K for varshni / arrhenius, > 0) |
| y | number[] | yes | same length as x |
| kind | string | no | varshni, arrhenius, linear (default), quadratic, power |

Returns: kind, equation, valid, rsquare, params {}, detail [].

## denoise

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| path | string | yes | |
| mode | string | yes | sg11, sg21, pca4, pca8, pca16 (not off) |

Returns: mode, label, explained_variance (PCA only), stats {mean_delta, max_delta, changed_pct}.

## export_ome_tiff

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| path | string | yes | |
| output | string | yes | destination .tiff |
| roi | [r0,c0,r1,c1] | no | zero the spectrum outside this ROI (grid, SEM layers and geometry kept) |
| denoise | string | no | |

Returns: output, pages (spectral bands + preview + survey + concurrent), size_bytes,
layers {survey, concurrent, preview}, roi, warnings.

## get_preset

No parameters. Returns the saved map export preset: background, transparent, font_family,
font_size, bold, dpi, grid, legend_frame, scale_bar {}, ruler {}, spectrum {}.
