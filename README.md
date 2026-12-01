# Lake anomaly analysis: CHL-A and TSM from ESA CCI Lakes

R Markdown notebook developed for the **Geoinformatics Project** (Politecnico di Milano, A.Y. 2026–2027):
*Implementation of Algorithms for the Analysis of Spatial and Temporal variability of Chlorophyll-a and Total Suspended Matter derived from Remotely Sensed Data over lakes*.

**Author:** Giorgia Galvan

**Supervisors:** Prof. Giovanna Venuti (Politecnico di Milano), Dr. Daniela Stroppiana (CNR-IREA)

The notebook detects anomalous values and structural changes in two satellite-derived water-quality parameters, **Chlorophyll-a (CHL-A)** and **Total Suspended Matter (TSM)**, using the weekly per-pixel products of the ESA Climate Change Initiative [Lakes_cci](https://climate.esa.int/en/projects/lakes/) project. It was developed and tested on **Lake Skadar/Scutari** (Montenegro–Albania, 2002–2023) and is written to be reused on other lakes by changing only the parameters in the YAML header.

## What the notebook does

| Section | Content |
|---|---|
| 00 – Shared functions | Data loading and validation, weekly calendar, robust statistics (median/MAD), BEAST wrappers, maps and export |
| 01 – Preliminary data exploration | Active pixels, coverage maps, observation gaps |
| 02, 02b, 02c | Lake-level anomaly detection: seasonal threshold, rolling median/MAD, 61-day lagged climatology |
| 03 – BEAST | Lake-level changepoint detection (Rbeast) |
| 04, 04b, 04c, 04d | Pixel-level spatial variability: the three methods above plus the season-trend residual z-score (ZSTR) |
| 05 – Comparing detection methods | Agreement between detectors (Jaccard index) and distance from the BEAST changepoints |
| 06 – BEAST (pixel level) | Per-pixel changepoints with `beast123()`, prior sensitivity analysis and run-to-run stability check |

All detectors produce anomaly tables with the same structure, so they can be compared directly. Pixels or weeks with too few observations are never silently dropped: they are labelled `not evaluable` or `low_support`.

## Requirements

- R ≥ 4.3 (RStudio recommended)
- R packages: `dplyr`, `tidyr`, `tibble`, `sf`, `zoo`, `Rbeast`, `ggplot2`, `ggnewscale`, `gt`, `rmarkdown`, `knitr`

```r
install.packages(c("dplyr", "tidyr", "tibble", "sf", "zoo", "Rbeast",
                   "ggplot2", "ggnewscale", "gt", "rmarkdown", "knitr"))
```

## Input data

The input data are **not included** in this repository. Two files are needed:

1. **Weekly pixel-level table (CSV)**, one row per pixel and week, with the columns:

   | Column | Content |
   |---|---|
   | `cell_id` | Pixel identifier |
   | `lat`, `lon` | Pixel coordinates in degrees (WGS84) |
   | `date_start` | Start date of the weekly composite |
   | `week` | Week number |
   | `chla` | CHL-A value (empty or NA if missing) |
   | `tsm` | TSM value (empty or NA if missing) |

   Comma or semicolon separators, decimal points or commas and the most common date formats are recognised automatically. Weeks can follow a continuous 7-day calendar or restart on 1 January of every year.

2. **Lake mask** (vector file, e.g. GeoPackage) with the lake polygon. The layer and the column holding the lake identifier are set with `mask_layer` and `mask_id_col`.

The original CHL-A and TSM products are distributed by the ESA CCI Lakes project: <https://climate.esa.int/en/projects/lakes/>.

## How to run

1. Put `lake_anomaly_analysis.Rmd`, the CSV and the lake mask in the same folder (or set `data_dir`).
2. Edit the YAML header: `lake_name`, `lake_id`, `data_path`, `mask_path` and, if needed, `mask_layer` and `mask_id_col`. The other parameters can usually keep their defaults.
3. For tropical lakes, replace `season_map: auto` with a named list of seasons (e.g. wet/dry months).
4. **Save the file**, then either click **Knit** in RStudio or run:

   ```r
   rmarkdown::render("lake_anomaly_analysis.Rmd",
                     params = list(lake_name = "Hume", lake_id = 300001694,
                                   data_path = "hume_weekly.csv"))
   ```

   Chunks can also be run one by one, in order (setup, shared functions, section 01, …).
5. Results (tables as CSV/HTML and figures as PNG) are saved in `output/<lake>_<id>/`.

The notebook stops with an explicit message when an assumption is not met (missing parameters, wrong paths, unrecognised dates, no active pixels, sections run out of order).

## Example output

The knitted report for Lake Skadar is available in the [Releases](../../releases) section of this repository (`lake_anomaly_analysis.html`, to be downloaded and opened in a web browser).

## License

Code released under the MIT License (see `LICENSE`). The ESA CCI Lakes data are subject to their own terms of use.
